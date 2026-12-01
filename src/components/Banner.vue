<script setup lang="ts">

import { ref, onMounted, onUnmounted } from 'vue'
import { ChevronLeft, ChevronRight } from '@lucide/vue'

// IMAGENS

const imagens = [
    '/images/banner1.png',
    '/images/banner2.png',
    '/images/banner3.png'
]

// ESTADO

const atual = ref(0)

let intervalo: ReturnType<typeof setInterval>

// PRÓXIMA IMAGEM

function proximo() {
    atual.value = (atual.value + 1) % imagens.length
}

// IMAGEM ANTERIOR

function anterior() {
    atual.value = (atual.value - 1 + imagens.length) % imagens.length
}

// SELECIONAR IMAGEM

function selecionar(index: number) {
    atual.value = index
}

// CARROSSEL AUTOMÁTICO

onMounted(() => {
    intervalo = setInterval(proximo, 5000)
})

// LIMPAR TEMPORIZADOR

onUnmounted(() => {
    clearInterval(intervalo)
})

</script>

<template>

    <section id="inicio" class="banner">

        <Transition name="fade">

            <img
                :key="atual"
                :src="imagens[atual]"
                :alt="`Banner ${atual + 1}`"
                class="banner-imagem"
            />

        </Transition>

        <button
            class="seta esquerda"
            @click="anterior"
            aria-label="Banner anterior"
        >
            <ChevronLeft :size="32" />
        </button>

        <button
            class="seta direita"
            @click="proximo"
            aria-label="Próximo banner"
        >
            <ChevronRight :size="32" />
        </button>

        <div class="indicadores">

            <button
                v-for="(_, index) in imagens"
                :key="index"
                :class="{ ativo: atual === index }"
                :aria-label="`Exibir banner ${index + 1}`"
                :aria-current="atual === index ? 'true' : undefined"
                @click="selecionar(index)"
            ></button>

        </div>

    </section>

</template>

<style scoped>

.banner {
    position: relative;
    width: 100%;
    aspect-ratio: 2.3 / 1;
    overflow: hidden;
}

.banner-imagem {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    object-fit: cover;
}

/* SETAS */

.seta {
    position: absolute;
    top: 50%;
    transform: translateY(-50%);
    background-color: #59382D;
    color: #FFFFFF;
    border: none;
    border-radius: 8px;
    width: 48px;
    height: 48px;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    z-index: 2;
    transition: all 0.3s ease;
}

.seta:hover {
    background-color: #A66070;
    transform: translateY(-50%) scale(1.1);
}

.esquerda {
    left: 20px;
}

.direita {
    right: 20px;
}

/* INDICADORES */

.indicadores {
    position: absolute;
    bottom: 20px;
    left: 50%;
    transform: translateX(-50%);
    display: flex;
    gap: 12px;
    z-index: 2;
}

.indicadores button {
    width: 12px;
    height: 12px;
    border-radius: 50%;
    background-color: white;
    border: 1px solid #A66070;
    cursor: pointer;
}

.indicadores button.ativo {
    background-color: #A66070;
}

/* ANIMAÇÃO */

.fade-enter-active,
.fade-leave-active {
    transition: opacity 0.8s ease;
}

.fade-enter-from,
.fade-leave-to {
    opacity: 0;
}

/* RESPONSIVIDADE */

@media (max-width: 600px) {

    .seta {
        width: 32px;
        height: 32px;
    }

    .esquerda {
        left: 8px;
    }

    .direita {
        right: 8px;
    }

    .indicadores {
        bottom: 10px;
    }
}

</style>