<template>
  <div class="container">
    <Navbar/>
  </div>
</template>

<script>
import Navbar from './components/Navbar.vue';
  export default {
    components:{
      Navbar,
    }
  }
</script>
  
<style  scoped>

  .container{
    max-width: 1440px;
    padding: 0 20px;
    margin: 0 auto;
    /* border: 1px solid red; */
  }

</style>