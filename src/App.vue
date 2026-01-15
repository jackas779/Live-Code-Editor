<script setup>

  import {ref, computed} from 'vue'
  import { Splitpanes, Pane } from 'splitpanes'
  import 'splitpanes/dist/splitpanes.css'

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
    <splitpanes vertical class="full-height">
      <!-- IZQUIERDA -->
      <pane size="50">
        <splitpanes horizontal class="full-height">
          <pane
            v-for="item in contents"
            :key="item.id"
            size="33"
          >
            <Editor
              :type="item.type"
              v-model="item.value"
            >
              {{ item.label }}
            </Editor>
          </pane>
        </splitpanes>
      </pane>

      <!-- DERECHA -->
      <pane size="50">
        <Preview :html="html" :css="css" :js="js" />
      </pane>
    </splitpanes>
  </div>
</template>


<style >
.splitpanes--vertical > .splitpanes__splitter {
  min-width: 3px;
  background: linear-gradient(0deg, #111, #ccc);
}

.splitpanes--horizontal > .splitpanes__splitter {
  min-height: 4px;
  /* background: linear-gradient(0deg, #ccc, #111); */
}

.container,
.full-height {
  height: 100vh;
}


</style>
