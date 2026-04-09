<template>
  <div id="app">
    <Task v-bind:tasks="tasks"></Task>
  </div>
</template>

<script>
import Task from "./components/Task";

export default {
  name: "App",
  components: {
    Task,
  },
  data() {
    return {
      tasks: [],
    };
  },
};
</script>