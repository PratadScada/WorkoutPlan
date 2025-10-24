<script setup>
    import { Teleport } from 'vue';
    const {handleCloseModal} = defineProps({
        handleCloseModal: Function
    });
</script>

<template>
    <Teleport to="#portal">
        <div class="portal-container">
            <div role="button" tabindex="0" @click="handleCloseModal" 
            class="portal-underlay"></div>
            <div class="portal-content">
                <slot/>
            </div>
        </div>
    </Teleport>
</template>

<style scoped>
    .portal-container {
        position: fixed;
        top: 0;
        left: 0;
        width: 100vw;
        height: 100vh;
        display: flex;
        align-items: center;
        justify-content: center;
        z-index: 1000;
    }

    .portal-underlay {
        position: absolute;
        inset:0;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background: rgba(0, 0, 0, 0.5);
    }

    .portal-content {
        position: relative;
        background: white;
        padding: 2rem;
        border-radius: 8px;
        box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
        z-index: 1001;
        max-width: 90vw;
        max-height: 80vh;
        display: grid;
        place-items: center;        
    }
</style>
