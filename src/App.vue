<script setup>

  import {ref, computed} from 'vue'

  import Editor from './components/editor.vue';
  import Preview from './components/preview.vue';


  const contents = ref([
    {
      type: "html aqui",
      value : '<h1>Hola Mundo</h1>',
      id: "htmlCode",
      label : "HTML"
    },
    {
      type: "css aqui",
      value : '',
      id: "cssCode",
      label : "CSS"
    },
    {
      type: "js aqui",
      value : '',
      id: "jsCode",
      label : "JS"
    }
  ])

  const html = computed(() =>
    contents.value.find(c => c.id === 'htmlCode')?.value || ''
  )

  const css = computed(() =>
    contents.value.find(c => c.id === 'cssCode')?.value || ''
  )

  const js = computed(() =>
    contents.value.find(c => c.id === 'jsCode')?.value || ''
  )

</script>

<template>
  <div class="container">
    <div class="left">
      <Editor v-for="item in contents"
       :key="item.id"
       :type="item.type"
       v-model="item.value"
      >
      {{ item.label }}
      </Editor>
    </div>
  
    <div class="right">
      <Preview  :html="html" :css="css" :js="js" />
    </div>
  </div>

</template>

<style scoped></style>
