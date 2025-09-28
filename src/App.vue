<template>
<!--  <img alt="Vue logo" src="./assets/logo.png">-->
  <Header @component-clicked="clickHandler" msg="AppHeader"/>
  <Body msg="init body"/>
  <Footer msg="init footer"/>
</template>

<script>
import AppHeader from './components/AppHeader.vue'
import AppBody from './components/AppBody.vue'
import AppFooter from './components/AppFooter.vue'

export default {
  name: 'App',
  data() {
    return {
      name: 'app'
    }
  },
  methods: {
    clickHandler(event){
      console.log(event)

    }
  },
  computed: {

  },
  components: {
    Body: AppBody, Header: AppHeader, Footer: AppFooter
  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
</style>
