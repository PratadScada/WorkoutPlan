<script setup>
</script>

<template>
    <header>
        <h1 class="text-gradient">Gain Your Potential</h1>
    </header>
    <main>
        <slot/>
    </main>
    <footer>
        <small>Created by</small>
        <a href="./" target="_blank">
            <img src="https://scontent.fhlz2-1.fna.fbcdn.net/v/t39.30808-6/478327672_2930755497082728_2512771557555167362_n.jpg?_nc_cat=103&ccb=1-7&_nc_sid=6ee11a&_nc_ohc=orMpJF4g8U4Q7kNvwFEooQ4&_nc_oc=AdnAMs7t0mBfKgBO0Ysh1Zc505VHNQziKoN-F2_Rz_6q0RTZBq-ot0mpGmZc63Ol6WM&_nc_zt=23&_nc_ht=scontent.fhlz2-1.fna&_nc_gid=rn-WnX7CnT7dfMAiVasjEg&oh=00_AfeXyU6gILe70QS_s5ekrgBUY9ryfZFNQ2_L_73ovDVeeQ&oe=6900BFF5"></img>
            <p>PeterWong</p>
            <i class="fa-brands fa-github"></i>
        </a>
    </footer>
</template>

<style scoped>
    header,
    footer,
    main {
        padding: 1rem;
        width: 100%;
        max-width: 700px;
        margin: 0 auto;
    }

    main{
        flex: 1;
    }
    footer {
        display: flex;
        flex-direction: column;
        gap: 0.5rem;
        align-items: center;
    }

    footer a {
        display: flex;
        align-items: center;
        gap: 0.5rem;
        padding: 0.3rem;
        padding-right: 0.5rem;
        background: var(--background-muted);
        border-radius: 4rem;
        border: 1px solid transparent;
        transition-duration: 200ms;
        text-decoration: none;
    }

    footer a:hover {
        border-color: var(--color-link);
    }
    footer a img {
        max-width: 30px;
        aspect-ratio: 1/1;
        border-radius: 100%;
    }
</style>
