<script setup lang="ts">
import {useStore} from "../../../../../store/useStore";
import TextInput from "./components/TextInput.vue";
import OutputFuncButtons from "./OutputFuncButtons.vue";

const store = useStore();
</script>

<template>
  <div class="output-area">
    <TextInput placeholder="输出文本" v-model:value="store.copy.outputText" handle-selection>
      <template #default="{ compact, expanded, toggleExpanded }">
        <OutputFuncButtons>
          <n-button v-if="compact" size="large" :aria-expanded="expanded" :aria-label="expanded ? '收起输出框' : '展开输出框'" @click="toggleExpanded">{{ expanded ? '收起' : '展开' }}</n-button>
        </OutputFuncButtons>
      </template>
    </TextInput>
  </div>
</template>

<style scoped>

</style>
