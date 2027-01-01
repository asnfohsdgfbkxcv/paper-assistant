<script setup lang="ts">
import {useStore} from "../../../../../store/useStore";
import {watch} from "vue";
import InputFuncButtons from "./InputFuncButtons.vue";
import TextInput from "./components/TextInput.vue";

const store = useStore();

watch(() => store.copy.inputText, () => {
  if (store.storage.copy.autoOutput) store.transformText();
});
</script>

<template>
  <div class="input-area">
    <TextInput placeholder="在此输入文本" v-model:value="store.copy.inputText" focus handle-selection>
      <template #default="{ compact, expanded, toggleExpanded }">
        <InputFuncButtons>
          <n-button v-if="compact" size="large" :aria-expanded="expanded" :aria-label="expanded ? '收起输入框' : '展开输入框'" @click="toggleExpanded">{{ expanded ? '收起' : '展开' }}</n-button>
        </InputFuncButtons>
      </template>
    </TextInput>
    <p v-if="store.copy.conversionState === 'loading'" role="status">正在加载本地繁简转换模块…</p>
    <p v-else-if="store.copy.conversionState === 'error'" role="alert">繁简转换模块加载失败，请重试输出或刷新页面。</p>
  </div>
</template>

<style lang="scss">
.input-area {
  flex: 1;

  .n-input__placeholder {
    text-align: center !important;
    font-size: max(16px, min(5vw, 64px)) !important;
  }
}
</style>
