<template>
  <div
    class="bg-slate-900/60 border border-slate-800 rounded-2xl p-4 shadow-lg shadow-black/40 mt-2"
  >
    <h2 class="text-sm font-semibold mb-2">Filtros de Dados (Opcional)</h2>

    <p class="text-[9px] text-slate-500 mb-2">
      Use filtros para restringir quais registros entram na feature. Ex.:
      somente transações do mesmo CPF, e-mails específicos, cartões suspeitos,
      etc.
    </p>

    <div
      v-for="(f, i) in localFilters"
      :key="i"
      class="flex items-center gap-2 mb-2"
    >
      <!-- Campo -->
      <select
        v-model="f.field"
        class="w-32 bg-slate-950/80 border border-slate-700 rounded px-2 py-1 text-[10px]"
      >
        <option disabled value="">Campo</option>
        <option v-for="c in availableFields" :key="c" :value="c">
          {{ c }}
        </option>
      </select>

      <!-- Operador -->
      <select
        v-model="f.operator"
        class="w-20 bg-slate-950/80 border border-slate-700 rounded px-2 py-1 text-[10px]"
      >
        <option value="=">=</option>
        <option value="!=">≠</option>
        <option value="LIKE">contém</option>
        <option value=">">&gt;</option>
        <option value="<">&lt;</option>
      </select>

      <!-- Valor -->
      <input
        v-model="f.value"
        placeholder="valor..."
        class="flex-1 bg-slate-950/80 border border-slate-700 rounded px-2 py-1 text-[10px]"
      />

      <!-- Remover -->
      <button
        @click="removeFilter(i)"
        class="text-slate-500 hover:text-red-400 text-xs"
      >
        ✕
      </button>
    </div>

    <button
      @click="addFilter"
      class="mt-1 text-[10px] px-2 py-1 rounded border border-slate-700 hover:border-emerald-500/50 text-slate-200"
    >
      ➕ Adicionar filtro
    </button>

    <p v-if="localFiltersValid.length" class="mt-2 text-[9px] text-slate-500">
      Será aplicado como:
      <span class="text-emerald-400">WHERE {{ sqlPreview }}</span>
    </p>
  </div>
</template>

<script setup lang="ts">
import { computed, ref, watch } from "vue";

interface Filter {
  field: string;
  operator: string;
  value: string;
}

const props = defineProps<{
  availableFields: string[];
  modelValue: Filter[];
}>();

const emit = defineEmits<{
  (e: "update:modelValue", value: Filter[]): void;
}>();

const localFilters = ref<Filter[]>(
  props.modelValue && props.modelValue.length
    ? JSON.parse(JSON.stringify(props.modelValue))
    : []
);

watch(
  () => props.modelValue,
  (nv) => {
    if (JSON.stringify(nv) !== JSON.stringify(localFilters.value)) {
      localFilters.value = JSON.parse(JSON.stringify(nv || []));
    }
  }
);

watch(
  localFilters,
  (val) => {
    emit("update:modelValue", val);
  },
  { deep: true }
);

function addFilter() {
  localFilters.value.push({ field: "", operator: "=", value: "" });
}

function removeFilter(index: number) {
  localFilters.value.splice(index, 1);
}

const localFiltersValid = computed(() =>
  localFilters.value.filter((f) => f.field && f.operator && f.value)
);

const sqlPreview = computed(() => {
  if (!localFiltersValid.value.length) return "";
  return localFiltersValid.value
    .map((f) => {
      if (f.operator === "LIKE") {
        return `${f.field} LIKE '${f.value}'`;
      }
      return `${f.field} ${f.operator} '${f.value}'`;
    })
    .join(" AND ");
});
</script>
