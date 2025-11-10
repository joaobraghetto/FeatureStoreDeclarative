<template>
  <div class="min-h-screen bg-slate-950 text-slate-100 flex flex-col">
    <!-- Header -->
    <header
      class="border-b border-slate-800 px-6 py-4 flex items-center justify-between"
    >
      <div>
        <h1 class="text-xl font-semibold tracking-tight">
          Nessie Feature Builder
        </h1>
        <p class="text-xs text-slate-400">
          Construa features declarativas sem código. O Nessie cuida do resto.
        </p>
      </div>
      <div class="flex gap-2 items-center">
        <span
          class="px-2 py-1 text-[10px] uppercase tracking-wide bg-emerald-500/10 text-emerald-400 rounded-full border border-emerald-500/30"
        >
          Beta • BA-Friendly
        </span>
      </div>
    </header>

    <!-- Main Layout -->
    <main class="flex-1 flex flex-row gap-4 px-6 py-4">
      <!-- Left: Form -->
      <section class="w-[40%] flex flex-col gap-3">
        <!-- Data Source -->
        <div
          class="bg-slate-900/60 border border-slate-800 rounded-2xl p-4 shadow-lg shadow-black/40"
        >
          <h2 class="text-sm font-semibold mb-2 flex items-center gap-2">
            <span class="w-1.5 h-1.5 rounded-full bg-emerald-400"></span>
            Fonte & Entidade
          </h2>

          <!-- Source -->
          <label class="block text-[10px] text-slate-400 mb-1"
            >Fonte de Dados</label
          >
          <select
            v-model="form.source"
            class="w-full bg-slate-950/80 border border-slate-700 rounded-lg px-2 py-1.5 text-xs focus:outline-none focus:ring-1 focus:ring-emerald-500 mb-2"
          >
            <option disabled value="">Selecione...</option>
            <option v-for="s in sources" :key="s.id" :value="s.id">
              {{ s.label }}
            </option>
          </select>

          <!-- Entity -->
          <label class="block text-[10px] text-slate-400 mb-1"
            >Entidade (chave de negócio)</label
          >
          <select
            v-model="form.entity"
            class="w-full bg-slate-950/80 border border-slate-700 rounded-lg px-2 py-1.5 text-xs focus:outline-none focus:ring-1 focus:ring-emerald-500 mb-2"
          >
            <option disabled value="">Selecione...</option>
            <option
              v-for="e in currentSource?.entities || []"
              :key="e"
              :value="e"
            >
              {{ e }}
            </option>
          </select>

          <!-- Group By -->
          <label class="block text-[10px] text-slate-400 mb-1"
            >Agrupar por</label
          >
          <div class="flex flex-wrap gap-1 mb-1">
            <button
              v-for="col in currentSource?.suggestedGroupBy || []"
              :key="col"
              type="button"
              @click="toggleGroupBy(col)"
              class="px-2 py-0.5 text-[9px] rounded-full border"
              :class="
                form.groupBy.includes(col)
                  ? 'bg-emerald-500/15 border-emerald-400 text-emerald-300'
                  : 'bg-slate-950/60 border-slate-700 text-slate-400 hover:border-emerald-500/40'
              "
            >
              {{ col }}
            </button>
          </div>
          <p class="text-[9px] text-slate-500">
            A entidade e o agrupamento definem “quem” recebe a feature.
          </p>
        </div>

        <!-- Metric & Aggregation -->
        <div
          class="bg-slate-900/60 border border-slate-800 rounded-2xl p-4 shadow-lg shadow-black/40"
        >
          <h2 class="text-sm font-semibold mb-2">Métrica & Agregação</h2>

          <label class="block text-[10px] text-slate-400 mb-1"
            >Coluna de valor</label
          >
          <select
            v-model="form.valueColumn"
            class="w-full bg-slate-950/80 border border-slate-700 rounded-lg px-2 py-1.5 text-xs mb-2 focus:outline-none focus:ring-1 focus:ring-emerald-500"
          >
            <option disabled value="">Selecione...</option>
            <option
              v-for="c in currentSource?.metrics || []"
              :key="c"
              :value="c"
            >
              {{ c }}
            </option>
          </select>

          <label class="block text-[10px] text-slate-400 mb-1"
            >Função de agregação</label
          >
          <select
            v-model="form.aggFn"
            class="w-full bg-slate-950/80 border border-slate-700 rounded-lg px-2 py-1.5 text-xs mb-2 focus:outline-none focus:ring-1 focus:ring-emerald-500"
          >
            <option disabled value="">Selecione...</option>
            <option v-for="fn in aggFns" :key="fn" :value="fn">{{ fn }}</option>
          </select>

          <!-- Windows -->
          <label class="block text-[10px] text-slate-400 mb-1"
            >Janelas temporais</label
          >
          <div class="flex flex-wrap gap-1 mb-1">
            <button
              v-for="w in windowPresets"
              :key="w.id"
              type="button"
              @click="toggleWindow(w.id)"
              class="px-2 py-0.5 text-[9px] rounded-full border"
              :class="
                form.windows.includes(w.id)
                  ? 'bg-emerald-500/15 border-emerald-400 text-emerald-300'
                  : 'bg-slate-950/60 border-slate-700 text-slate-400 hover:border-emerald-500/40'
              "
            >
              {{ w.label }}
            </button>
          </div>
          <p class="text-[9px] text-slate-500">
            Você pode escolher múltiplas janelas. O Nessie otimiza em um único
            job (tree aggregation).
          </p>
        </div>

        <!-- Destinations & Metadata -->
        <div
          class="bg-slate-900/60 border border-slate-800 rounded-2xl p-4 shadow-lg shadow-black/40 flex flex-col gap-2"
        >
          <h2 class="text-sm font-semibold">Destino & Metadados</h2>

          <div class="flex items-center gap-3 text-[10px]">
            <label class="flex items-center gap-1 cursor-pointer">
              <input
                type="checkbox"
                v-model="form.destinations.redis"
                class="w-3 h-3"
              />
              <span>Disponível Online (Redis)</span>
            </label>
            <label class="flex items-center gap-1 cursor-pointer">
              <input
                type="checkbox"
                v-model="form.destinations.delta"
                class="w-3 h-3"
              />
              <span>Histórico Offline (Delta)</span>
            </label>
          </div>

          <label class="flex items-center gap-1 text-[10px] cursor-pointer">
            <input
              type="checkbox"
              v-model="form.realtimeEnabled"
              class="w-3 h-3"
            />
            <span>Ativar Realtime Mode (dual path) para esta feature</span>
          </label>

          <label class="block text-[10px] text-slate-400 mt-1"
            >Nome base da feature</label
          >
          <input
            v-model="form.baseName"
            type="text"
            class="w-full bg-slate-950/80 border border-slate-700 rounded-lg px-2 py-1.5 text-xs focus:outline-none focus:ring-1 focus:ring-emerald-500"
            :placeholder="suggestedBaseName || 'ex: total_orders_amount'"
          />

          <label class="block text-[10px] text-slate-400 mt-2">Descrição</label>
          <textarea
            v-model="form.description"
            rows="2"
            class="w-full bg-slate-950/80 border border-slate-700 rounded-lg px-2 py-1.5 text-[10px] focus:outline-none focus:ring-1 focus:ring-emerald-500"
            placeholder="Descreva o objetivo da feature em linguagem de negócio..."
          ></textarea>

          <label class="block text-[10px] text-slate-400 mt-2">Tags</label>
          <input
            v-model="tagsInput"
            @keyup.enter.prevent="addTag"
            type="text"
            class="w-full bg-slate-950/80 border border-slate-700 rounded-lg px-2 py-1.5 text-[10px] focus:outline-none focus:ring-1 focus:ring-emerald-500 mb-1"
            placeholder="Digite e pressione Enter (ex: churn, risco, receita)"
          />
          <div class="flex flex-wrap gap-1">
            <span
              v-for="tag in form.tags"
              :key="tag"
              class="px-2 py-0.5 text-[9px] rounded-full bg-slate-800 text-emerald-300 border border-emerald-500/30 flex items-center gap-1"
            >
              {{ tag }}
              <button
                @click="removeTag(tag)"
                class="text-[9px] text-slate-400 hover:text-red-400"
              >
                ✕
              </button>
            </span>
          </div>
        </div>

        <!-- Actions -->
        <div class="flex gap-2 mt-1">
          <button
            @click="validateFeature"
            class="flex-1 bg-slate-900 border border-slate-700 hover:border-emerald-500/60 text-xs rounded-xl py-2 transition-colors"
          >
            🔍 Validar
          </button>
          <button
            @click="submitFeature"
            class="flex-1 bg-emerald-500 hover:bg-emerald-400 text-slate-900 text-xs font-semibold rounded-xl py-2 disabled:opacity-30 disabled:cursor-not-allowed"
            :disabled="!isValid"
          >
            🚀 Gerar Definição
          </button>
        </div>

        <p
          v-if="validationMessage"
          class="text-[9px] mt-1"
          :class="isValid ? 'text-emerald-400' : 'text-red-400'"
        >
          {{ validationMessage }}
        </p>
      </section>

      <!-- Right: Preview -->
      <section class="flex-1 flex flex-col gap-3">
        <!-- Summary -->
        <div
          class="bg-slate-900/70 border border-slate-800 rounded-2xl p-4 shadow-lg shadow-black/40"
        >
          <h2 class="text-sm font-semibold mb-2">Resumo da Feature</h2>
          <p v-if="!isFormStarted" class="text-[10px] text-slate-500">
            Preencha os campos à esquerda para ver o resumo e a definição
            técnica aqui.
          </p>
          <div v-else class="space-y-1 text-[10px] text-slate-300">
            <p>
              <span class="text-slate-500">Nome base:</span>
              {{ effectiveBaseName || "—" }}
            </p>
            <p>
              <span class="text-slate-500">Janelas:</span>
              {{ readableWindows || "—" }}
            </p>
            <p>
              <span class="text-slate-500">Métrica:</span>
              {{ form.valueColumn || "—" }}
            </p>
            <p>
              <span class="text-slate-500">Agregação:</span>
              {{ form.aggFn || "—" }}
            </p>
            <p>
              <span class="text-slate-500">Destinos:</span>
              {{ readableDestinations || "Nenhum selecionado" }}
            </p>
            <p>
              <span class="text-slate-500">Realtime Mode:</span>
              <span
                :class="
                  form.realtimeEnabled ? 'text-emerald-400' : 'text-slate-500'
                "
              >
                {{
                  form.realtimeEnabled
                    ? "Ativado para esta feature"
                    : "Desativado"
                }}
              </span>
            </p>
            <p v-if="form.tags.length">
              <span class="text-slate-500">Tags:</span>
              {{ form.tags.join(", ") }}
            </p>
          </div>
        </div>

        <!-- JSON Preview -->
        <div
          class="bg-slate-900/70 border border-slate-800 rounded-2xl p-4 shadow-lg shadow-black/40 flex-1"
        >
          <div class="flex items-center justify-between mb-2">
            <h2 class="text-sm font-semibold">Definição (JSON para Nessie)</h2>
            <span class="text-[8px] text-slate-500">
              Esse payload alimenta o metadata store / pipeline CI.
            </span>
          </div>
          <pre
            class="w-full h-40 overflow-auto bg-slate-950/80 text-[9px] p-2 rounded-lg border border-slate-800"
            >{{ featureJson }}
          </pre>
        </div>

        <!-- SQL / DSL Preview -->
        <div
          class="bg-slate-900/70 border border-slate-800 rounded-2xl p-4 shadow-lg shadow-black/40 flex-1"
        >
          <div class="flex items-center justify-between mb-2">
            <h2 class="text-sm font-semibold">Preview Técnico (SQL / DSL)</h2>
            <span class="text-[8px] text-slate-500">
              Gerado automaticamente. Usado pelo Nessie-core.
            </span>
          </div>
          <pre
            class="w-full h-40 overflow-auto bg-slate-950/80 text-[9px] p-2 rounded-lg border border-slate-800"
            >{{ sqlPreview }}
          </pre>
        </div>
      </section>
    </main>
  </div>
</template>

<script setup lang="ts">
import { computed, reactive, ref } from "vue";

/**
 * Mock de fontes disponíveis - em produção vem de uma API do Nessie
 */
const sources = [
  {
    id: "raw.orders",
    label: "raw.orders • Pedidos",
    entities: ["CUSTOMER_ID"],
    suggestedGroupBy: ["CUSTOMER_ID"],
    metrics: ["order_amount", "orders_count"],
    timestampColumn: "event_ts",
  },
  {
    id: "velocity.transactions",
    label: "velocity.transactions • Transações de Risco",
    entities: ["ACCOUNT_ID", "CUSTOMER_ID"],
    suggestedGroupBy: ["ACCOUNT_ID"],
    metrics: ["amount", "tx_count"],
    timestampColumn: "tx_ts",
  },
];

const aggFns = ["SUM", "COUNT", "AVG", "MAX", "MIN", "COUNT_DISTINCT"];

const windowPresets = [
  { id: "1d", label: "Último 1 dia", duration_sec: 1 * 24 * 60 * 60 },
  { id: "7d", label: "Últimos 7 dias", duration_sec: 7 * 24 * 60 * 60 },
  { id: "30d", label: "Últimos 30 dias", duration_sec: 30 * 24 * 60 * 60 },
];

const form = reactive({
  source: "",
  entity: "",
  groupBy: [] as string[],
  valueColumn: "",
  aggFn: "",
  windows: [] as string[],
  destinations: {
    redis: true,
    delta: true,
  },
  realtimeEnabled: false,
  baseName: "",
  description: "",
  tags: [] as string[],
});

const tagsInput = ref("");
const validationMessage = ref("");
const isValid = ref(false);

/**
 * Derivados
 */
const currentSource = computed(
  () => sources.find((s) => s.id === form.source) || null
);

const isFormStarted = computed(
  () => !!(form.source || form.valueColumn || form.aggFn || form.windows.length)
);

const suggestedBaseName = computed(() => {
  if (!form.valueColumn || !form.aggFn) return "";
  return `${form.valueColumn.toLowerCase()}_${form.aggFn.toLowerCase()}`;
});

const effectiveBaseName = computed(
  () => form.baseName || suggestedBaseName.value
);

const readableWindows = computed(() =>
  form.windows.length ? form.windows.join(", ") : ""
);

const readableDestinations = computed(() => {
  const d: string[] = [];
  if (form.destinations.redis) d.push("Online (Redis)");
  if (form.destinations.delta) d.push("Offline (Delta)");
  return d.join(" + ");
});

/**
 * JSON de definição para o Nessie
 */
const featureJson = computed(() => {
  if (!isFormStarted.value) return "// Preencha os campos para ver a definição";
  const defs = form.windows.map((wId) => {
    const w = windowPresets.find((w) => w.id === wId);
    return {
      name: `${effectiveBaseName.value || "feature"}_${wId}`,
      group: `${form.source || "source"}.${
        effectiveBaseName.value || "feature"
      }`,
      source: {
        name: currentSource.value?.id || "",
        entity: form.entity,
        grouped_by: form.groupBy,
        timestamp_column: currentSource.value?.timestampColumn || "event_ts",
      },
      agg_fn: form.aggFn || "",
      window: {
        name: wId,
        duration_sec: w?.duration_sec || null,
      },
      value: {
        column: form.valueColumn || "",
        dtype: "double",
      },
      materializers: [
        ...(form.destinations.redis
          ? [
              {
                type: "redis_online",
                key_space: `features:${form.source || "domain"}`,
              },
            ]
          : []),
        ...(form.destinations.delta
          ? [
              {
                type: "delta_offline",
                database: "feature_store",
                table: `${effectiveBaseName.value || "feature"}_agg`,
              },
            ]
          : []),
      ],
      tags: [
        ...form.tags,
        ...(form.realtimeEnabled ? ["realtime_enabled"] : []),
      ],
      description: form.description || "",
    };
  });
  return JSON.stringify(defs, null, 2);
});

/**
 * Preview pseudo-SQL / DSL
 */
const sqlPreview = computed(() => {
  if (
    !currentSource.value ||
    !form.valueColumn ||
    !form.aggFn ||
    !form.windows.length
  ) {
    return "-- Aguarde: defina fonte, métrica, agregação e janelas.";
  }

  const src = currentSource.value;
  const groupCols =
    (form.groupBy.length ? form.groupBy : src.suggestedGroupBy).join(", ") ||
    "<group_by>";
  const parts: string[] = [];

  form.windows.forEach((wId) => {
    const w = windowPresets.find((w) => w.id === wId);
    const name = `${effectiveBaseName.value || "feature"}_${wId}`;
    parts.push(
      `-- ${name}
SELECT
${groupCols},
${form.aggFn}(${form.valueColumn}) AS ${name}
FROM ${src.id}
WHERE ${src.timestampColumn} >= now() - INTERVAL ${w ? w.label : wId}
GROUP BY ${groupCols};`
    );
  });

  if (form.realtimeEnabled) {
    parts.push(
      `-- Realtime Mode (conceito)
-- 1) Job pesado mantém big_tile + last_processed_ts em Redis.
-- 2) Consumidor leve lê Kafka e aplica deltas em cima do big_tile para subsegundo.`
    );
  }

  return parts.join("\n\n");
});

/**
 * Funções helpers
 */
function toggleGroupBy(col: string) {
  if (form.groupBy.includes(col)) {
    form.groupBy = form.groupBy.filter((c) => c !== col);
  } else {
    form.groupBy.push(col);
  }
}

function toggleWindow(id: string) {
  if (form.windows.includes(id)) {
    form.windows = form.windows.filter((w) => w !== id);
  } else {
    form.windows.push(id);
  }
}

function addTag() {
  const val = tagsInput.value.trim();
  if (!val) return;
  if (!form.tags.includes(val)) {
    form.tags.push(val);
  }
  tagsInput.value = "";
}

function removeTag(tag: string) {
  form.tags = form.tags.filter((t) => t !== tag);
}

function validateFeature() {
  const errors: string[] = [];

  if (!form.source) errors.push("Selecione uma fonte.");
  if (!form.entity) errors.push("Selecione a entidade.");
  if (!form.valueColumn) errors.push("Selecione a coluna de valor.");
  if (!form.aggFn) errors.push("Selecione a função de agregação.");
  if (!form.windows.length)
    errors.push("Escolha ao menos uma janela temporal.");
  if (!form.destinations.redis && !form.destinations.delta) {
    errors.push("Selecione pelo menos um destino (Online ou Offline).");
  }

  if (errors.length) {
    isValid.value = false;
    validationMessage.value = errors.join(" ");
  } else {
    isValid.value = true;
    validationMessage.value =
      "Configuração válida. Pronta para gerar definição e abrir PR no Nessie.";
  }
}

function submitFeature() {
  if (!isValid.value) {
    validateFeature();
    return;
  }
  // Aqui em produção:
  // - chamar API para registrar feature
  // - gerar arquivo DSL
  // - abrir PR no repositório nessie-features
  console.log("Feature definition payload:", featureJson.value);
  validationMessage.value =
    "Definição gerada (mock). Em produção, isso abriria um PR no repositório do Nessie.";
}
</script>

<style scoped>
/* Apenas ajustes finos, todo o resto é Tailwind */
</style>
