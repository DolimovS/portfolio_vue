<template>
    <nav class="nav">

        <Icons class="nav_bars" name="nav_bars"  @click="nav_bars_toggle" />
        <div class="nav_logo">
            <h1> <router-link to="/" class="link" active-class="active">DS</router-link></h1>
        </div>
        <div ref="myDiv" @click.self="nav_bars_toggle" class="nav_links_container ">
            <ul  class="nav_links">
            <div class="nav_icons">
                <Icons class="x_mark" name="x_mark"  @click="nav_bars_toggle" />
            </div>
            <li> <router-link to="/" class="link " active-class="active">Home</router-link></li>
            <li> <router-link to="about" class="link" active-class="active">About me</router-link></li>
            <li> <router-link to="portfolio" class="link" active-class="active">Portfolio</router-link></li>
            <li> <router-link to="contact" class="link" active-class="active">Contact me</router-link></li>
        </ul>
        </div>
        <div class="nav_toggle">

            <Darklingt />
        </div>
    </nav>
</template>

<script>
import Darklingt from './Darklingt.vue';
import Icons from './Template/Icons.vue';
export default {
    components: {
        Darklingt,
        Icons,
    },
    methods:{
        nav_bars_toggle(){
            this.$refs.myDiv.classList.toggle("nav_links_container_avtive")
        }
    }
}
</script>

<style scoped>
ul {
    list-style: none;
}

.nav {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 20px;
    /* border: 1px solid red; */
    background-color: var(--nav-bg-color-gray);
    border-bottom-left-radius: 20px;
    border-bottom-right-radius: 20px;
}

.nav_logo h1 {
    background: linear-gradient(90deg, rgba(250,110,0,1), rgba(230,0,38,1) 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    color: transparent;
    font-size: 30px;
    font-weight: 600;
    line-height: 1;
    letter-spacing: 0.03em;
    text-align: justify;
}

.nav_links {
    display: flex;
    align-items: center;
    gap: 20px;
    background-color: transparent;
}

.nav_links li {
    padding: 7px 13px;
    border-radius: 20px;
    font-weight: 700;
    /* border: 1px solid gray; */
    font-family: Lato, sans-serif;
    cursor: pointer;
    transition: .3s all;
}

.nav_links li:hover {
    background-color: rgb(19, 18, 18);
}


.active {
    color: #fd6f00;
    font-size: 20px;
    font-weight: 600;
    line-height: 1;
    letter-spacing: 0.03em;
    text-align: justify;
}
.nav_bars,
.x_mark{
    display: none;
}
@media (max-width: 750px) {
    .nav_bars,
    .x_mark{
        display: block;
    }
    .x_mark{
        width: 40px;
        height: 40px;
        display: flex;
        align-items: center;
        justify-content: center;
        border-radius: 50%;
        box-shadow: rgba(6, 24, 44, 0.4) 0px 0px 0px 2px, rgba(6, 24, 44, 0.65) 0px 4px 6px -1px, rgba(255, 255, 255, 0.08) 0px 1px 0px inset;
        cursor: pointer;
    }
    .nav_links_container{
        position: absolute;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        /* opacity: 0.2; */
        /* border: 1px solid red; */
        transform: translateX(-100%);
        transition: 0.5s;
    }
    .nav_links_container_avtive{
        transform: translateX(0);
    }
    .nav_links{
        /* opacity: 1; */
        position: absolute;
        display: flex;
        top: 0;
        left: 0;
        background-color: black;
        /* opacity: 0.2; */
        flex-direction: column;
        /* border: 1px solid red; */
        box-shadow: 0 0 15px gray;
        min-height: 100vh;
        padding: 20px;
        border-top-right-radius: 20px;
        border-bottom-right-radius: 20px;
    }
    .nav_icons{
        opacity: 1;
        display: flex;
        align-items: center;
        justify-content: end;
        min-width: 250px;
        text-align: end;
        /* border: 1px solid red; */
    }
    .nav_links li{
        width: 100%;
    }
}
</style>