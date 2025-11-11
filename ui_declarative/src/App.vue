<template>
  <div class="min-h-screen bg-slate-950 text-slate-100 flex flex-col">
    <!-- HEADER -->
    <header
      class="border-b border-slate-800 px-6 py-4 flex items-center justify-between"
    >
      <div>
        <h1 class="text-xl font-semibold tracking-tight">
          Nessie Feature Builder
        </h1>
        <p class="text-xs text-slate-400">
          Interface declarativa para criação de features por Business Analytics
          • Nessie Realtime Mode.
        </p>
      </div>
      <div class="flex gap-2 items-center text-[9px] text-slate-400">
        <span
          class="px-2 py-1 rounded-full border border-emerald-500/40 text-emerald-400"
        >
          Catálogo Nessie
        </span>
        <span v-if="loadingSources">Carregando fontes...</span>
        <span v-else-if="sources.length === 0" class="text-red-400">
          Nenhuma fonte encontrada (ver API /api/nessie/sources)
        </span>
      </div>
    </header>

    <!-- MAIN -->
    <main class="flex-1 flex flex-row gap-4 px-6 py-4">
      <!-- ESQUERDA: FONTE + CONFIG -->
      <section class="w-[40%] flex flex-col gap-3">
        <SourceSelector
          :sources="sources"
          v-model:source-id="state.sourceId"
          v-model:entity="state.entity"
          v-model:group-by="state.groupBy"
        />

        <FeatureConfigForm
          :current-source="currentSource"
          v-model:value-column="state.valueColumn"
          v-model:agg-fn="state.aggFn"
          v-model:windows="state.windows"
          v-model:destinations="state.destinations"
          v-model:realtime-enabled="state.realtimeEnabled"
          v-model:base-name="state.baseName"
          v-model:description="state.description"
          v-model:tags="state.tags"
          v-model:filters="state.filters"
          :validation-errors="validationErrors"
          @validate="validate"
          @submit="submit"
        />
      </section>

      <!-- DIREITA: PREVIEW -->
      <section class="flex-1 flex flex-col gap-3">
        <FeaturePreviewPanel
          :state="state"
          :current-source="currentSource"
          :valid="isValid"
          :validation-errors="validationErrors"
        />
      </section>
    </main>
  </div>
</template>

<script setup lang="ts">
import { reactive, ref, computed, onMounted } from "vue";
import axios from "axios";

import SourceSelector from "./components/SourceSelector.vue";
import FeatureConfigForm from "./components/FeatureConfigForm.vue";
import FeaturePreviewPanel from "./components/FeaturePreviewPanel.vue";

type NessieSource = {
  id: string;
  label: string;
  domain: string;
  entities: string[];
  suggestedGroupBy: string[];
  metrics: string[];
  timestampColumn: string;
  filterableFields?: string[];
};

type Destinations = {
  redis: boolean;
  delta: boolean;
};

type Filter = {
  field: string;
  operator: string;
  value: string;
};

type BuilderState = {
  sourceId: string;
  entity: string;
  groupBy: string[];
  valueColumn: string;
  aggFn: string;
  windows: string[];
  destinations: Destinations;
  realtimeEnabled: boolean;
  baseName: string;
  description: string;
  tags: string[];
  filters: Filter[];
};

const sources = ref<NessieSource[]>([]);
const loadingSources = ref(false);

const state = reactive<BuilderState>({
  sourceId: "",
  entity: "",
  groupBy: [],
  valueColumn: "",
  aggFn: "",
  windows: [],
  destinations: {
    redis: true,
    delta: true,
  },
  realtimeEnabled: false,
  baseName: "",
  description: "",
  tags: [],
  filters: [],
});

const validationErrors = ref<string[]>([]);
const isValid = ref(false);

const currentSource = computed<NessieSource | null>(
  () => sources.value.find((s) => s.id === state.sourceId) || null
);

onMounted(async () => {
  loadingSources.value = true;
  try {
    // Produção: buscar do Nessie Services
    const { data } = await axios.get("/api/nessie/sources");
    sources.value = data;
  } catch {
    // Mock para dev local
    sources.value = [
      {
        id: "raw.orders",
        label: "raw.orders • Pedidos E-commerce",
        domain: "E_COMMERCE",
        entities: ["CUSTOMER_ID"],
        suggestedGroupBy: ["CUSTOMER_ID"],
        metrics: ["order_amount", "orders_count"],
        timestampColumn: "event_ts",
        filterableFields: ["CPF", "Email", "Telefone", "Endereco", "Cartao"],
      },
      {
        id: "velocity.tx_risk",
        label: "velocity.tx_risk • Transações de Risco",
        domain: "RISK",
        entities: ["ACCOUNT_ID", "CUSTOMER_ID"],
        suggestedGroupBy: ["ACCOUNT_ID"],
        metrics: ["amount", "tx_count"],
        timestampColumn: "tx_ts",
        filterableFields: ["CPF", "Email", "Telefone", "Endereco", "Cartao"],
      },
    ];
  } finally {
    loadingSources.value = false;
  }
});

function validate() {
  const errors: string[] = [];

  if (!state.sourceId) errors.push("Selecione uma fonte de dados. ");
  if (!state.entity) errors.push("Selecione a entidade de negócio. ");
  if (!state.valueColumn) errors.push("Selecione a coluna de valor. ");
  if (!state.aggFn) errors.push("Selecione a função de agregação. ");
  if (!state.windows.length)
    errors.push("Escolha ao menos uma janela temporal. ");
  if (!state.destinations.redis && !state.destinations.delta) {
    errors.push("Selecione pelo menos um destino (Online ou Offline). ");
  }

  validationErrors.value = errors;
  isValid.value = errors.length === 0;
}

async function submit() {
  validate();
  if (!isValid.value) return;

  const payload = buildFeatureDefinitionsPayload();

  try {
    await axios.post("/api/nessie/features/create", payload);
    console.log("Definição enviada para o Nessie:", payload);
    // aqui você pode disparar um toast de sucesso
  } catch (e) {
    validationErrors.value = [
      "Erro ao enviar definição para o Nessie. Verifique a API / CI.",
    ];
    isValid.value = false;
  }
}

/**
 * Monta o JSON alinhado com o Nessie Realtime Mode,
 * incluindo filtros declarativos.
 */
function buildFeatureDefinitionsPayload() {
  const windowPresets: Record<string, number> = {
    "1d": 1 * 24 * 60 * 60,
    "7d": 7 * 24 * 60 * 60,
    "30d": 30 * 24 * 60 * 60,
  };

  const src = currentSource.value;
  const baseName =
    state.baseName ||
    `${state.valueColumn || "metric"}_${(state.aggFn || "").toLowerCase()}`;

  const activeFilters = (state.filters || []).filter(
    (f) => f.field && f.operator && f.value
  );

  const defs = state.windows.map((wId) => {
    const duration = windowPresets[wId] || null;
    const name = `${baseName}_${wId}`;

    return {
      name,
      group: `${state.sourceId}.${baseName}`,
      source: {
        name: src?.id || "",
        domain: src?.domain || "",
        entity: state.entity,
        grouped_by: state.groupBy.length
          ? state.groupBy
          : src?.suggestedGroupBy || [],
        timestamp_column: src?.timestampColumn || "event_ts",
      },
      agg_fn: state.aggFn,
      window: {
        name: wId,
        duration_sec: duration,
      },
      value: {
        column: state.valueColumn,
        dtype: "double",
      },
      filters: activeFilters,
      materializers: [
        ...(state.destinations.redis
          ? [
              {
                type: "redis_online",
                key_space: `nessie:${src?.domain || "default"}:${baseName}`,
              },
            ]
          : []),
        ...(state.destinations.delta
          ? [
              {
                type: "delta_offline",
                database: "feature_store",
                table: `${baseName}_agg`,
              },
            ]
          : []),
      ],
      tags: [
        ...state.tags,
        src?.domain || "",
        ...(state.realtimeEnabled ? ["realtime_enabled"] : []),
      ],
      description: state.description,
    };
  });

  return {
    source_id: state.sourceId,
    base_name: baseName,
    realtime_enabled: state.realtimeEnabled,
    filters: activeFilters,
    features: defs,
  };
}
</script>

<style>
body {
  margin: 0;
  font-family: system-ui, -apple-system, BlinkMacSystemFont, -system-ui,
    -apple-system, BlinkMacSystemFont, "SF Pro Text", sans-serif;
}
</style>
