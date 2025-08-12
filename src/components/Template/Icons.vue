<template>
    <div v-if="IconSvg" v-html="IconSvg"></div>
    <span v-else=""> <!-- Icon topilmadi --></span>
</template>

<script>
export default {
    name: "AppIconsPage",
    props: {
        name: {
            type: String,
            requred: true,
        },
    },
    data() {
        return {
            icons: {
                light: `<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none">
                    <path d="M19.01 4.99L19.14 4.86M4.86 19.14L4.99 19.01M12 2.08V2M12 22V21.92M2.08 12H2M22 12H21.92M4.99 4.99L4.86 4.86M19.14 19.14L19.01 19.01M18.5 12C18.5 15.5899 15.5899 18.5 12 18.5C8.41015 18.5 5.5 15.5899 5.5 12C5.5 8.41015 8.41015 5.5 12 5.5C15.5899 5.5 18.5 8.41015 18.5 12Z" stroke="yellow" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" />
                </svg>`,
                dark: `<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none">
                    <path d="M2.03 12.42C2.39 17.57 6.76 21.76 11.99 21.99C15.68 22.15 18.98 20.43 20.96 17.72C21.78 16.61 21.34 15.87 19.97 16.12C19.3 16.24 18.61 16.29 17.89 16.26C13 16.06 9 11.97 8.98 7.13996C8.97 5.83996 9.24 4.60996 9.73 3.48996C10.27 2.24996 9.62 1.65996 8.37 2.18996C4.41 3.85996 1.7 7.84996 2.03 12.42Z" stroke="gray" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" />
                </svg>`,
                nav_bars: `<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none">
               <path d="M3 4.5H21M3 9.5H12.47M3 14.5H21M3 19.5H12.47" stroke="white" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
               </svg>`,
                x_mark: `<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none">
                <path d="M9.57 5.93005L3.5 12.0001L9.57 18.0701M20.5 12.0001H3.67" stroke="white" stroke-width="1.5" stroke-miterlimit="10" stroke-linecap="round" stroke-linejoin="round"/>
                      </svg>`
            },
        };
    },
    computed: {
        IconSvg() {
            return this.icons[this.name] || "";
        },
    },
};
</script>

<style scoped></style>
