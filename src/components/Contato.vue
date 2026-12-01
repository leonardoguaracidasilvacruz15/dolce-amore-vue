<script setup lang="ts">

import { Heart, MessageCircle, Camera, Mail, ArrowRight } from '@lucide/vue'

</script>

<template>

    <section id="contato" class="contato">

        <!-- TÍTULO -->

        <div class="contato-topo">

            <Heart :size="45" :stroke-width="1.5" />

            <span class="subtitulo">
                Estamos esperando por você
            </span>

            <h2>Vamos conversar?</h2>

            <div class="linha"></div>

            <p>Seu próximo momento especial começa aqui.</p>

        </div>

        <!-- CARTÕES -->

        <div class="contato-cards">

            <article class="card">

                <div class="icone">
                    <MessageCircle :size="32" />
                </div>

                <h3>WhatsApp</h3>

                <p>Faça sua encomenda</p>

                <a href="#" @click.prevent>
                    Fale conosco
                    <ArrowRight :size="16" />
                </a>

            </article>

            <article class="card">

                <div class="icone">
                    <Camera :size="32" />
                </div>

                <h3>Instagram</h3>

                <p>Conheça nossas criações</p>

                <a href="#" @click.prevent>
                    Siga nosso perfil
                    <ArrowRight :size="16" />
                </a>

            </article>

            <article class="card">

                <div class="icone">
                    <Mail :size="32" />
                </div>

                <h3>E-mail</h3>

                <p>Envie sua mensagem</p>

                <a href="#" @click.prevent>
                    Entre em contato
                    <ArrowRight :size="16" />
                </a>

            </article>

        </div>

    </section>

</template>

<style scoped>

.contato {
    background-color: #FFF8F0;
    padding: 80px 8%;
}

/* TÍTULO */

.contato-topo {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 20px;
    color: #A66070;
    text-align: center;
    margin-bottom: 50px;
}

.subtitulo {
    font-size: 14px;
    letter-spacing: 3px;
    text-transform: uppercase;
}

.contato-topo h2 {
    font-family: Georgia, serif;
    font-size: 48px;
    color: #59382D;
}

.linha {
    width: 70px;
    height: 3px;
    background-color: #A66070;
}

.contato-topo p {
    color: #795548;
    font-size: 20px;
}

/* CARTÕES */

.contato-cards {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 30px;
}

.card {
    background-color: #FFFFFF;
    border: 1px solid #F5C6D6;
    border-radius: 20px;
    padding: 45px 25px;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 20px;
    text-align: center;
    transition: all 0.3s ease;
}

.card:hover {
    transform: translateY(-8px);
    box-shadow: 0 10px 25px rgba(89, 56, 45, 0.12);
}

/* ÍCONES */

.icone {
    background-color: #F5C6D6;
    color: #59382D;
    width: 70px;
    height: 70px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
}

/* TEXTOS */

.card h3 {
    font-family: Georgia, serif;
    font-size: 26px;
    color: #59382D;
}

.card p {
    color: #795548;
    font-size: 17px;
}

/* LINKS */

.card a {
    display: flex;
    align-items: center;
    gap: 8px;
    text-decoration: none;
    color: #A66070;
    font-size: 16px;
    font-weight: bold;
    transition: color 0.3s ease;
}

.card a:hover {
    color: #59382D;
}

/* RESPONSIVIDADE */

@media (max-width: 768px) {

    .contato {
        padding: 50px 5%;
    }

    .contato-cards {
        grid-template-columns: 1fr;
    }

    .contato-topo h2 {
        font-size: 36px;
    }
}

</style>