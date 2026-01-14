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
  <label>
    <slot></slot>
  </label>
  <textarea
    v-model="content"
    :placeholder="`Escribe tu ${type}`"
    class="w-full p-2 border rounded"
  ></textarea>
</template>