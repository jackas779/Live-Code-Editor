<script setup>

  import { computed } from 'vue'

  const props = defineProps({
    type: { 
      type: String,
      required: true
    },
    modelValue: { 
      type: String, 
      default: ''
    }
  })

  const emit = defineEmits(['update:modelValue'])

  const content = computed({
    get(){
      return props.modelValue
    },
    set(val) {
      emit('update:modelValue', val)
    }
  })
</script>



<template>
  <div class="editor-container">
    <div class="editor-header">
      <span class="editor-label"><slot></slot></span>
    </div>
    <textarea
      v-model="content"
      :placeholder="`Escribe tu ${type}`"
      spellcheck="false"
    ></textarea>
  </div>
</template>

<style scoped>
  .editor-container {
    display: flex;
    flex-direction: column;
    height: 100%;
    width: 100%;
    background-color: #1e1e1e;
  }

  .editor-header {
    background-color: #252526;
    padding: 8px 16px;
    border-bottom: 1px solid #1e1e1e;
    display: flex;
    align-items: center;
  }

  .editor-label {
    color: #cccccc;
    font-family: sans-serif;
    font-size: 12px;
    font-weight: bold;
    text-transform: uppercase;
    letter-spacing: 0.5px;
  }

  textarea {
    flex: 1;
    width: 100%;
    background: #1e1e1e;
    color: #d4d4d4;
    padding: 15px;
    border: none;
    outline: none;
    font-family: 'Consolas', 'Monaco', monospace;
    font-size: 14px;
    line-height: 1.5;
    resize: none;
    box-sizing: border-box;
  }
  
  textarea::placeholder {
    color: #505050;
  }
</style>