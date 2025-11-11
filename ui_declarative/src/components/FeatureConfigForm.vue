<template>
  <div
    class="bg-slate-900/60 border border-slate-800 rounded-2xl p-4 shadow-lg shadow-black/40 flex flex-col gap-2"
  >
    <h2 class="text-sm font-semibold">Métrica, Janelas, Filtros & Destinos</h2>

    <!-- MÉTRICA -->
    <label class="block text-[10px] text-slate-400 mb-1">Coluna de valor</label>
    <select
      v-model="localValueColumn"
      class="w-full bg-slate-950/80 border border-slate-700 rounded-lg px-2 py-1.5 text-xs mb-2 focus:outline-none focus:ring-1 focus:ring-emerald-500"
      :disabled="!currentSource"
    >
      <option disabled value="">Selecione...</option>
      <option v-for="c in currentSource?.metrics || []" :key="c" :value="c">
        {{ c }}
      </option>
    </select>

    <!-- AGREGAÇÃO -->
    <label class="block text-[10px] text-slate-400 mb-1"
      >Função de agregação</label
    >
    <select
      v-model="localAggFn"
      class="w-full bg-slate-950/80 border border-slate-700 rounded-lg px-2 py-1.5 text-xs mb-2 focus:outline-none focus:ring-1 focus:ring-emerald-500"
    >
      <option disabled value="">Selecione...</option>
      <option v-for="fn in aggFns" :key="fn" :value="fn">
        {{ fn }}
      </option>
    </select>

    <!-- JANELAS -->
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
          localWindows.includes(w.id)
            ? 'bg-emerald-500/15 border-emerald-400 text-emerald-300'
            : 'bg-slate-950/60 border-slate-700 text-slate-400 hover:border-emerald-500/40'
        "
      >
        {{ w.label }}
      </button>
    </div>
    <p class="text-[9px] text-slate-500">
      Se marcar múltiplas janelas, o Nessie gera um único job otimizado (<span
        class="text-emerald-400"
        >tree aggregation</span
      >).
    </p>

    <!-- FILTROS -->
    <FeatureFilters
      v-model="localFilters"
      :available-fields="filterableFields"
    />

    <!-- DESTINOS -->
    <div class="flex items-center gap-3 text-[10px] mt-1">
      <label class="flex items-center gap-1 cursor-pointer">
        <input
          type="checkbox"
          v-model="localDestinations.redis"
          class="w-3 h-3"
        />
        <span>Online (Redis / APIs de decisão)</span>
      </label>
      <label class="flex items-center gap-1 cursor-pointer">
        <input
          type="checkbox"
          v-model="localDestinations.delta"
          class="w-3 h-3"
        />
        <span>Offline (Delta / treino / auditoria)</span>
      </label>
    </div>

    <!-- REALTIME -->
    <label class="flex items-center gap-1 text-[10px] cursor-pointer mt-1">
      <input type="checkbox" v-model="localRealtimeEnabled" class="w-3 h-3" />
      <span>Ativar Realtime Mode (dual path) para esta feature</span>
    </label>

    <!-- NOME BASE -->
    <label class="block text-[10px] text-slate-400 mt-2">
      Nome base da feature
    </label>
    <input
      v-model="localBaseName"
      type="text"
      class="w-full bg-slate-950/80 border border-slate-700 rounded-lg px-2 py-1.5 text-xs focus:outline-none focus:ring-1 focus:ring-emerald-500"
      :placeholder="suggestedBaseName || 'ex: total_orders_amount'"
    />

    <!-- DESCRIÇÃO -->
    <label class="block text-[10px] text-slate-400 mt-2">Descrição</label>
    <textarea
      v-model="localDescription"
      rows="2"
      class="w-full bg-slate-950/80 border border-slate-700 rounded-lg px-2 py-1.5 text-[10px] focus:outline-none focus:ring-1 focus:ring-emerald-500"
      placeholder="Ex: Soma do valor de pedidos aprovados do cliente nas janelas selecionadas, aplicando filtros (CPF, Email, Cartão etc)."
    ></textarea>

    <!-- TAGS -->
    <label class="block text-[10px] text-slate-400 mt-2">Tags</label>
    <input
      v-model="tagsInput"
      @keyup.enter.prevent="addTag"
      type="text"
      class="w-full bg-slate-950/80 border border-slate-700 rounded-lg px-2 py-1.5 text-[10px] focus:outline-none focus:ring-1 focus:ring-emerald-500 mb-1"
      placeholder="Digite e Enter (ex: risco, fraude, receita, alta_prioridade)"
    />
    <div class="flex flex-wrap gap-1">
      <span
        v-for="tag in localTags"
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

    <!-- ERROS -->
    <div v-if="validationErrors.length" class="mt-1 text-[9px] text-red-400">
      {{ validationErrors.join(" ") }}
    </div>

    <!-- AÇÕES -->
    <div class="flex gap-2 mt-2">
      <button
        @click="$emit('validate')"
        class="flex-1 bg-slate-900 border border-slate-700 hover:border-emerald-500/60 text-xs rounded-xl py-2 transition-colors"
      >
        🔍 Validar
      </button>
      <button
        @click="$emit('submit')"
        class="flex-1 bg-emerald-500 hover:bg-emerald-400 text-slate-900 text-xs font-semibold rounded-xl py-2"
      >
        🚀 Enviar para revisão (PR Nessie)
      </button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed, ref, watch } from "vue";
import FeatureFilters from "./FeatureFilters.vue";

const props = defineProps<{
  currentSource: any | null;
  valueColumn: string;
  aggFn: string;
  windows: string[];
  destinations: { redis: boolean; delta: boolean };
  realtimeEnabled: boolean;
  baseName: string;
  description: string;
  tags: string[];
  filters: { field: string; operator: string; value: string }[];
  validationErrors: string[];
}>();

const emit = defineEmits([
  "update:value-column",
  "update:agg-fn",
  "update:windows",
  "update:destinations",
  "update:realtime-enabled",
  "update:base-name",
  "update:description",
  "update:tags",
  "update:filters",
  "validate",
  "submit",
]);

const aggFns = ["SUM", "COUNT", "AVG", "MAX", "MIN", "COUNT_DISTINCT"];

const windowPresets = [
  { id: "1d", label: "Último 1 dia" },
  { id: "7d", label: "Últimos 7 dias" },
  { id: "30d", label: "Últimos 30 dias" },
];

// STATE LOCAL (ligado aos props via watchers)
const localValueColumn = ref(props.valueColumn);
const localAggFn = ref(props.aggFn);
const localWindows = ref<string[]>([...props.windows]);
const localDestinations = ref({ ...props.destinations });
const localRealtimeEnabled = ref(props.realtimeEnabled);
const localBaseName = ref(props.baseName);
const localDescription = ref(props.description);
const localTags = ref<string[]>([...props.tags]);
const localFilters = ref(
  props.filters && props.filters.length
    ? JSON.parse(JSON.stringify(props.filters))
    : []
);
const tagsInput = ref("");

// Campos filtráveis (do backend ou default)
const filterableFields = computed(() => {
  if (props.currentSource?.filterableFields?.length) {
    return props.currentSource.filterableFields;
  }
  return ["CPF", "Email", "Telefone", "Endereco", "Cartao"];
});

// Base name sugerido
const suggestedBaseName = computed(() => {
  if (!localValueColumn.value || !localAggFn.value) return "";
  return `${localValueColumn.value.toLowerCase()}_${localAggFn.value.toLowerCase()}`;
});

/**
 * Sincroniza estado local -> emits para o App.vue
 */
watch(localValueColumn, (v) => emit("update:value-column", v));
watch(localAggFn, (v) => emit("update:agg-fn", v));
watch(localWindows, (v) => emit("update:windows", v));
watch(localDestinations, (v) => emit("update:destinations", v), { deep: true });
watch(localRealtimeEnabled, (v) => emit("update:realtime-enabled", v));
watch(localBaseName, (v) => emit("update:base-name", v));
watch(localDescription, (v) => emit("update:description", v));
watch(localTags, (v) => emit("update:tags", v));
watch(localFilters, (v) => emit("update:filters", v), { deep: true });

/**
 * Se props mudarem de fora (reset ou troca de fonte), ajusta local
 */
watch(
  () => props.valueColumn,
  (v) => (localValueColumn.value = v)
);
watch(
  () => props.aggFn,
  (v) => (localAggFn.value = v)
);
watch(
  () => props.windows,
  (v) => (localWindows.value = [...v])
);
watch(
  () => props.destinations,
  (v) => (localDestinations.value = { ...v }),
  { deep: true }
);
watch(
  () => props.realtimeEnabled,
  (v) => (localRealtimeEnabled.value = v)
);
watch(
  () => props.baseName,
  (v) => (localBaseName.value = v)
);
watch(
  () => props.description,
  (v) => (localDescription.value = v)
);
watch(
  () => props.tags,
  (v) => (localTags.value = [...v])
);
watch(
  () => props.filters,
  (v) => {
    if (JSON.stringify(v) !== JSON.stringify(localFilters.value)) {
      localFilters.value = v ? JSON.parse(JSON.stringify(v)) : [];
    }
  },
  { deep: true }
);

/**
 * Helpers UI
 */
function toggleWindow(id: string) {
  if (localWindows.value.includes(id)) {
    localWindows.value = localWindows.value.filter((w) => w !== id);
  } else {
    localWindows.value = [...localWindows.value, id];
  }
}

function addTag() {
  const v = tagsInput.value.trim();
  if (!v) return;
  if (!localTags.value.includes(v)) {
    localTags.value = [...localTags.value, v];
  }
  tagsInput.value = "";
}

function removeTag(tag: string) {
  localTags.value = localTags.value.filter((t) => t !== tag);
}
</script>
