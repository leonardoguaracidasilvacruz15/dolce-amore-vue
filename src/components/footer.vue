<script setup lang="ts">

import { Heart, Camera, MessageCircle, Mail, ArrowUp } from '@lucide/vue'

function voltarTopo() {
    window.scrollTo({
        top: 0,
        behavior: 'smooth'
    })
}

</script>

<template>

    <footer class="footer">

        <!-- MENSAGEM DE DESPEDIDA -->

        <div class="despedida">

            <Heart :size="45" :stroke-width="1.5" />

            <h2>A vida é mais doce com amor.</h2>

            <p>Obrigado por conhecer a Dolce Amore!</p>

        </div>

        <!-- RODAPÉ PRINCIPAL -->

        <div class="footer-principal">

            <div class="footer-conteudo">

                <div class="marca">
                    <h2>Dolce Amore</h2>
                    <p>Confeitaria Artesanal</p>
                </div>

                <div class="redes-sociais">

                    <a href="#" @click.prevent aria-label="Instagram">
                        <Camera :size="28" />
                    </a>

                    <a href="#" @click.prevent aria-label="WhatsApp">
                        <MessageCircle :size="28" />
                    </a>

                    <a href="#" @click.prevent aria-label="E-mail">
                        <Mail :size="28" />
                    </a>

                </div>

            </div>

            <hr />

            <!-- DIREITOS AUTORAIS -->

            <div class="footer-final">

                <p>
                    © 2026 Dolce Amore — Todos os direitos reservados.
                </p>

                <button class="voltar" @click="voltarTopo">

                    Voltar ao topo

                    <ArrowUp :size="20" />

                </button>

            </div>

        </div>

    </footer>

</template>

<style scoped>

.footer {
    width: 100%;
}

/* MENSAGEM DE DESPEDIDA */

.despedida {
    background-color: #F5C6D6;
    color: #A66070;
    padding: 60px 20px;
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    gap: 20px;
}

.despedida h2 {
    font-family: Georgia, serif;
    font-size: 38px;
    font-style: italic;
    color: #59382D;
}

.despedida p {
    font-size: 18px;
    color: #59382D;
}

/* RODAPÉ PRINCIPAL */

.footer-principal {
    background-color: #59382D;
    padding: 45px 8% 25px;
    color: #FFF8F0;
}

.footer-conteudo {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 30px;
}

/* MARCA */

.marca h2 {
    font-family: Georgia, serif;
    font-size: 36px;
    font-style: italic;
}

.marca p {
    color: #F5C6D6;
    font-size: 12px;
    letter-spacing: 3px;
    text-transform: uppercase;
    margin-top: 10px;
}

/* REDES SOCIAIS */

.redes-sociais {
    display: flex;
    align-items: center;
    gap: 30px;
}

.redes-sociais a {
    color: #F5C6D6;
    transition: all 0.3s ease;
}

.redes-sociais a:hover {
    color: #FFFFFF;
    transform: translateY(-5px);
}

/* LINHA DIVISÓRIA */

hr {
    border: none;
    height: 1px;
    background-color: #A66070;
    margin: 35px 0 25px;
}

/* DIREITOS AUTORAIS */

.footer-final {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 20px;
}

.footer-final p {
    font-size: 14px;
    color: #F5C6D6;
}

/* VOLTAR AO TOPO */

.voltar {
    display: flex;
    align-items: center;
    gap: 10px;
    background: transparent;
    border: none;
    color: #FFF8F0;
    font-size: 15px;
    cursor: pointer;
    transition: color 0.3s ease;
}

.voltar:hover {
    color: #F5C6D6;
}

/* RESPONSIVIDADE */

@media (max-width: 768px) {

    .despedida h2 {
        font-size: 28px;
    }

    .footer-conteudo,
    .footer-final {
        flex-direction: column;
        text-align: center;
    }

    .footer-principal {
        padding: 35px 5%;
    }

}

</style>