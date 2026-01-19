<script setup lang="ts">

</script>

<template>
  <h1>You did it!</h1>
  <p>
    Visit <a href="https://vuejs.org/" target="_blank" rel="noopener">vuejs.org</a> to read the
    documentation
  </p>
  <!-- This should throw an error because NFlex is not imported, but it is not, and throw an error in runtime only -->
  <!-- Additionaly, you can try to run "npm run lint" -->
  <n-flex>
    <div>:-(</div>
  </n-flex>
</template>

<style scoped></style>
