<template>
  <div
    class="bg-slate-900/60 border border-slate-800 rounded-2xl p-4 shadow-lg shadow-black/40"
  >
    <h2 class="text-sm font-semibold mb-2">Fonte & Entidade</h2>

    <!-- Fonte -->
    <label class="block text-[10px] text-slate-400 mb-1"
      >Fonte de dados (catálogo Nessie)</label
    >
    <select
      v-model="localSourceId"
      class="w-full bg-slate-950/80 border border-slate-700 rounded-lg px-2 py-1.5 text-xs mb-2 focus:outline-none focus:ring-1 focus:ring-emerald-500"
    >
      <option disabled value="">Selecione...</option>
      <option v-for="s in sources" :key="s.id" :value="s.id">
        {{ s.label }}
      </option>
    </select>

    <!-- Entidade -->
    <label class="block text-[10px] text-slate-400 mb-1"
      >Entidade de negócio</label
    >
    <select
      v-model="localEntity"
      class="w-full bg-slate-950/80 border border-slate-700 rounded-lg px-2 py-1.5 text-xs mb-2 focus:outline-none focus:ring-1 focus:ring-emerald-500"
      :disabled="!currentSource"
    >
      <option disabled value="">Selecione...</option>
      <option v-for="e in currentSource?.entities || []" :key="e" :value="e">
        {{ e }}
      </option>
    </select>

    <!-- Group by -->
    <label class="block text-[10px] text-slate-400 mb-1"
      >Agrupar por (chaves técnicas)</label
    >
    <div class="flex flex-wrap gap-1 mb-1">
      <button
        v-for="col in currentSource?.suggestedGroupBy || []"
        :key="col"
        type="button"
        @click="toggleGroupBy(col)"
        class="px-2 py-0.5 text-[9px] rounded-full border"
        :class="
          localGroupBy.includes(col)
            ? 'bg-emerald-500/15 border-emerald-400 text-emerald-300'
            : 'bg-slate-950/60 border-slate-700 text-slate-400 hover:border-emerald-500/40'
        "
      >
        {{ col }}
      </button>
    </div>

    <p class="text-[9px] text-slate-500">
      A fonte e a entidade seguem o catálogo governado do Nessie (Squad de
      Governança).
    </p>
  </div>
</template>

<script setup lang="ts">
import { computed, ref, watch } from "vue";

const props = defineProps<{
  sources: any[];
  sourceId: string;
  entity: string;
  groupBy: string[];
}>();

const emit = defineEmits<{
  (e: "update:source-id", value: string): void;
  (e: "update:entity", value: string): void;
  (e: "update:group-by", value: string[]): void;
}>();

const localSourceId = ref(props.sourceId || "");
const localEntity = ref(props.entity || "");
const localGroupBy = ref<string[]>(props.groupBy || []);

const currentSource = computed(
  () => props.sources.find((s) => s.id === localSourceId.value) || null
);

watch(localSourceId, (val) => {
  emit("update:source-id", val);
  // reset quando troca fonte
  localEntity.value = "";
  localGroupBy.value = [];
  emit("update:entity", "");
  emit("update:group-by", []);
});

watch(localEntity, (val) => {
  emit("update:entity", val);
});

watch(localGroupBy, (val) => {
  emit("update:group-by", val);
});

function toggleGroupBy(col: string) {
  if (localGroupBy.value.includes(col)) {
    localGroupBy.value = localGroupBy.value.filter((c) => c !== col);
  } else {
    localGroupBy.value = [...localGroupBy.value, col];
  }
}
</script>
