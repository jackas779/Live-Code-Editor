<script setup>

  import { computed } from 'vue'

  const props = defineProps({
    html: String,
    css: String,
    js: String
  })

  const srcdoc = computed(() => `
    <!DOCTYPE html>
    <html>
      <head>
        <style>
          ${props.css}
        </style>
      </head>
      <body>
        ${props.html}
        <script >${props.js}<\/script>
      </body>
    </html>
  `)

</script>


<template>
  <iframe 
    :srcdoc="srcdoc"
    :key="srcdoc" />
</template>

<style scoped>
  iframe{
    height: 100%;
  }
</style>