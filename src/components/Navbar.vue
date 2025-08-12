<template>
    <nav class="nav">
        <div class="nav_logo">
            <h1> <router-link to="/" class="link" active-class="active">DS</router-link></h1>
        </div>
        <ul class="nav_links">
            <li> <router-link to="/" class="link " active-class="active">Home</router-link></li>
            <li> <router-link to="about" class="link" active-class="active">About me</router-link></li>
            <li> <router-link to="portfolio" class="link" active-class="active">Portfolio</router-link></li>
            <li> <router-link to="contact" class="link" active-class="active">Contact me</router-link></li>
        </ul>
        <div class="nav_toggle">

            <Darklingt />
        </div>
    </nav>
</template>

<script>
import Darklingt from './Darklingt.vue';
export default {
    components: {
        Darklingt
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
@media (max-width: 750px) {
    
}
</style>