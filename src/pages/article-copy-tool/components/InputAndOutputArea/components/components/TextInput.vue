<script setup lang="ts">
import {computed, onBeforeUnmount, onMounted, ref} from "vue";
import {useStore} from "../../../../../../store/useStore";

const store = useStore();

const props = defineProps<{ value: string, placeholder: string, focus?: boolean, handleSelection?: boolean }>();
const emits = defineEmits(["update:value"]);

const valueLocal = computed<string>({
  get: () => props.value,
  set: (newValue) => emits("update:value", newValue),
});

const innerInputArea = ref();
const narrowScreen = window.matchMedia("(max-width: 839px)");
const isNarrow = ref(narrowScreen.matches);
const compact = computed(() => isNarrow.value || !store.storage.copy.horizontalLayout);
const expanded = ref(false);
function onScreenChange(event: MediaQueryListEvent) {
  isNarrow.value = event.matches;
}
function toggleExpanded() {
  innerInputArea.value?.$el?.querySelector('textarea')?.style.removeProperty('height');
  expanded.value = !expanded.value;
}


function focus() {
  if (props.focus) innerInputArea?.value?.focus();
}

function focusAfterComeBack() {
  setTimeout(focus, 100);
}

function getRangeString(_?: Event) {
  let selection = document.getSelection()?.toString() ?? "";
  if (selection && store.copy.selection.couples.map(c => c.from).indexOf(selection) === -1) {
    store.copy.selection.temp = {active: true, from: selection, to: ""};
  }
}

onMounted(() => {
  narrowScreen.addEventListener("change", onScreenChange);
  if (props.focus) focus();
  if (props.focus) window.addEventListener("focus", focusAfterComeBack);
  if (props.handleSelection) innerInputArea?.value?.$el?.addEventListener("select", getRangeString);
});

onBeforeUnmount(() => {
  narrowScreen.removeEventListener("change", onScreenChange);
  if (props.focus) window.removeEventListener("focus", focusAfterComeBack);
  if (props.handleSelection) innerInputArea?.value?.$el?.removeEventListener("select", getRangeString);
});

defineExpose({focus});
</script>

<template>
  <div class="editor-field" :class="{ 'editor-compact': compact, 'editor-expanded': compact && expanded }">
  <n-input ref="innerInputArea"
           type="textarea"
           :show-count="true"
           :placeholder="placeholder"
           size="large"
           :autosize="compact ? false : {minRows: 5}"
           :rows="5"
           :resizable="false"
           v-model:value.lazy="valueLocal"/>
  <slot :compact="compact" :expanded="expanded" :toggle-expanded="toggleExpanded"/>
  </div>
</template>

<style scoped>

</style>
