<template>
  <div class="flex flex-col gap-3">
    <!-- Resumo -->
    <div
      class="bg-slate-900/70 border border-slate-800 rounded-2xl p-4 shadow-lg shadow-black/40"
    >
      <h2 class="text-sm font-semibold mb-2">Resumo</h2>
      <p v-if="!started" class="text-[10px] text-slate-500">
        Comece escolhendo uma fonte, entidade, métrica e janelas para ver o
        desenho técnico aqui.
      </p>
      <div v-else class="space-y-1 text-[10px] text-slate-300">
        <p>
          <span class="text-slate-500">Fonte:</span>
          {{ currentSource?.label || "—" }}
        </p>
        <p>
          <span class="text-slate-500">Entidade:</span>
          {{ state.entity || "—" }}
        </p>
        <p>
          <span class="text-slate-500">Nome base:</span>
          {{ effectiveBaseName || "—" }}
        </p>
        <p>
          <span class="text-slate-500">Métrica:</span>
          {{ state.valueColumn || "—" }}
        </p>
        <p>
          <span class="text-slate-500">Agregação:</span>
          {{ state.aggFn || "—" }}
        </p>
        <p>
          <span class="text-slate-500">Janelas:</span>
          {{ state.windows.join(", ") || "—" }}
        </p>
        <p>
          <span class="text-slate-500">Destinos:</span>
          {{ readableDestinations || "Nenhum" }}
        </p>
        <p>
          <span class="text-slate-500">Realtime Mode:</span>
          <span
            :class="
              state.realtimeEnabled ? 'text-emerald-400' : 'text-slate-500'
            "
          >
            {{ state.realtimeEnabled ? "Ativado" : "Desativado" }}
          </span>
        </p>
        <p v-if="state.tags.length">
          <span class="text-slate-500">Tags:</span> {{ state.tags.join(", ") }}
        </p>
        <p v-if="!valid && validationErrors.length" class="text-red-400">
          {{ validationErrors.join(" ") }}
        </p>
      </div>
    </div>

    <!-- JSON -->
    <div
      class="bg-slate-900/70 border border-slate-800 rounded-2xl p-4 shadow-lg shadow-black/40"
    >
      <div class="flex items-center justify-between mb-2">
        <h2 class="text-sm font-semibold">Definição JSON (Nessie)</h2>
        <span class="text-[8px] text-slate-500"
          >Base para metadata store / PR no nessie-features</span
        >
      </div>
      <pre
        class="w-full h-40 overflow-auto bg-slate-950/80 text-[9px] p-2 rounded-lg border border-slate-800"
        >{{ jsonPreview }}
      </pre>
    </div>

    <!-- SQL / DSL -->
    <div
      class="bg-slate-900/70 border border-slate-800 rounded-2xl p-4 shadow-lg shadow-black/40"
    >
      <div class="flex items-center justify-between mb-2">
        <h2 class="text-sm font-semibold">Preview Técnico (SQL / lógica)</h2>
        <span class="text-[8px] text-slate-500">
          Exemplo de como o Nessie-core executa (planner + tree aggregation)
        </span>
      </div>
      <pre
        class="w-full h-40 overflow-auto bg-slate-950/80 text-[9px] p-2 rounded-lg border border-slate-800"
        >{{ sqlPreview }}
      </pre>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from "vue";

const props = defineProps<{
  state: any;
  currentSource: any | null;
  valid: boolean;
  validationErrors: string[];
}>();

const started = computed(
  () =>
    !!(
      props.state.sourceId ||
      props.state.valueColumn ||
      props.state.aggFn ||
      props.state.windows?.length
    )
);

const effectiveBaseName = computed(() => {
  if (props.state.baseName) return props.state.baseName;
  if (props.state.valueColumn && props.state.aggFn) {
    return `${props.state.valueColumn.toLowerCase()}_${props.state.aggFn.toLowerCase()}`;
  }
  return "";
});

const readableDestinations = computed(() => {
  const d: string[] = [];
  if (props.state.destinations?.redis) d.push("Online (Redis)");
  if (props.state.destinations?.delta) d.push("Offline (Delta)");
  return d.join(" + ");
});

const jsonPreview = computed(() => {
  if (!started.value) return "// Definição aparecerá aqui.";
  const windowPresets: Record<string, number> = {
    "1d": 1 * 24 * 60 * 60,
    "7d": 7 * 24 * 60 * 60,
    "30d": 30 * 24 * 60 * 60,
  };

  const src = props.currentSource;
  const base = effectiveBaseName.value || "feature";

  const features = (props.state.windows || []).map((wId: string) => ({
    name: `${base}_${wId}`,
    group: `${props.state.sourceId}.${base}`,
    source: {
      name: src?.id || "",
      domain: src?.domain || "",
      entity: props.state.entity,
      grouped_by: props.state.groupBy?.length
        ? props.state.groupBy
        : src?.suggestedGroupBy || [],
      timestamp_column: src?.timestampColumn || "event_ts",
    },
    agg_fn: props.state.aggFn,
    window: {
      name: wId,
      duration_sec: windowPresets[wId] || null,
    },
    value: {
      column: props.state.valueColumn,
      dtype: "double",
    },
    materializers: [
      ...(props.state.destinations?.redis
        ? [
            {
              type: "redis_online",
              key_space: `nessie:${src?.domain || "default"}:${base}`,
            },
          ]
        : []),
      ...(props.state.destinations?.delta
        ? [
            {
              type: "delta_offline",
              database: "feature_store",
              table: `${base}_agg`,
            },
          ]
        : []),
    ],
    tags: [
      ...(props.state.tags || []),
      src?.domain || "",
      ...(props.state.realtimeEnabled ? ["realtime_enabled"] : []),
    ],
    description: props.state.description || "",
  }));

  return JSON.stringify(
    {
      source_id: props.state.sourceId,
      base_name: base,
      realtime_enabled: props.state.realtimeEnabled,
      features,
    },
    null,
    2
  );
});

const sqlPreview = computed(() => {
  if (
    !started.value ||
    !props.currentSource ||
    !props.state.valueColumn ||
    !props.state.aggFn
  ) {
    return "-- Defina fonte, entidade, métrica, agregação e janelas para ver o plano.";
  }

  const src = props.currentSource;
  const base = effectiveBaseName.value || "feature";
  const groupCols = (
    props.state.groupBy?.length
      ? props.state.groupBy
      : src.suggestedGroupBy || ["<group_by>"]
  ).join(", ");

  const lines: string[] = [];

  (props.state.windows || []).forEach((wId: string) => {
    const label =
      wId === "1d"
        ? "1 DAY"
        : wId === "7d"
        ? "7 DAYS"
        : wId === "30d"
        ? "30 DAYS"
        : wId;
    const fname = `${base}_${wId}`;

    lines.push(
      `-- ${fname}
SELECT
  ${groupCols},
  ${props.state.aggFn}(${props.state.valueColumn}) AS ${fname}
FROM ${src.id}
WHERE ${src.timestampColumn} >= NOW() - INTERVAL ${label}
GROUP BY ${groupCols};`
    );
  });

  if (props.state.realtimeEnabled) {
    lines.push(
      `-- Realtime Mode (Nessie Realtime)
-- Heavy path: Spark/Delta mantém big_tile + last_processed_ts.
-- Light path: consumidor Kafka + Redis aplica deltas em tempo real.`
    );
  }

  return lines.join("\n\n");
});
</script>
