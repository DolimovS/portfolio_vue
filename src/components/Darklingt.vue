<template>
        <div @click="darklighttoggle" class="darklight_containers">
         <div class="light darklight_container" v-if="darklight"><Icons name="light"/></div>
        <div class="dark darklight_container"  v-else="darklight"><Icons name="dark"/></div>
        </div>
        
</template>

<script>
import Icons from './Template/Icons.vue';

    export default {
        data(){
            return{
                darklight:false,
            }
        },
        components:{
            Icons
        },
        methods:{
            darklighttoggle(){
                this.darklight=!this.darklight
            }
        }
    }
</script>

<style scoped>
.darklight_containers{
    /* border: 1px solid red; */
    cursor: pointer;
    border-radius: 50%;
}
.darklight_container{
    width: 40px;
    height: 40px;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: 50%;
}
.light{
    border: 2px dotted  rgb(241, 199, 7);
}
.dark{
    border: 1px solid  gray;
}
</style>