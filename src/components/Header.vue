<script setup lang="ts">
   import { Cake } from '@lucide/vue'
</script>

<template>

    <header class="header">
        <img
    src="/images/logodoce.png"
    alt="Logo Dolce Amore"
    class="logo-header"
/>

        <div class="marca">
             
            <Cake :size="48" color="#A66070" :stroke-width="1.5" />

            <h1>Dolce Amore</h1>
            <p>Confeitaria Artesanal</p>
        </div>

        <nav class="menu">
            <a href="#inicio">Início</a>
            <a href="#sobre">Sobre nós</a>
            <a href="#doces">Nossos doces</a>
            <a href="#contato">Contato</a>
        </nav>

    </header>

</template>

<style scoped>

.header {
    position: relative;
    background-color: #FFF8F0;
    width: 100%;
    border-bottom: 3px solid #F5C6D6;
}

.logo-header {
    position: absolute;
    top: 15px;
    left: 25px;
    width: 300px;
    height: auto;
    object-fit: contain;
}
.marca {
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 30px 20px;
    gap: 8px;
}

.marca h1 {
    font-family: Georgia, serif;
    font-size: 42px;
    font-style: italic;
    color: #59382D;
}

.marca p {
    font-family: Arial, sans-serif;
    font-size: 12px;
    letter-spacing: 4px;
    text-transform: uppercase;
    color: #A66070;
}

.menu {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 40px;
    padding: 20px;
    border-top: 1px solid #F5C6D6;
}

.menu a {
    font-family: Arial, sans-serif;
    font-size: 17px;
    color: #59382D;
    text-decoration: none;
    transition: color 0.3s;
}

.menu a:hover {
    color: #A66070;
}

@media (max-width: 600px) {
    .marca h1 {
        font-size: 34px;
    }

    .menu {
        gap: 20px;
    }

    .menu a {
        font-size: 14px;
    }
}

</style>