<script>

  export default {

    name: 'App-Header',
    props: {
      msg: {
        type: String,
        required: true,
        default: "default",
        validator(value) {
          console.log(value)
          return true
        }
      }
    },
    emits: {
      'component-clicked'(num) {
        if (num)   return true
      }
    },
    data() {
      return {
        content: "AppHeader Content"
      }
    }
  }
</script>

<template>
 <div>
  <h1 @click="$emit('component-clicked', 42)">{{ msg }}</h1>
  <p>{{ this.content }}</p>
 </div>
</template>

<style scoped>

</style>