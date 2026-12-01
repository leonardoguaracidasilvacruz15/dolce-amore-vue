<script setup lang="ts">

import { Heart, Award, Gift } from '@lucide/vue'

</script>

<template>

    <section id="sobre" class="sobre">

        <div class="sobre-conteudo">

            <!-- LOGO -->

            <div class="sobre-logo">

                <img
                    src="/images/logodoce.png"
                    alt="Dolce Amore Confeitaria Artesanal"
                />

            </div>

            <!-- HISTÓRIA -->

            <article class="sobre-texto">

                <span class="subtitulo">
                    Conheça nossa história
                </span>

                <h2>Sobre nós</h2>

                <div class="linha"></div>

                <h3>
                    Transformamos ingredientes em momentos especiais
                </h3>

                <p>
                    A Dolce Amore nasceu da paixão pela confeitaria
                    e do desejo de transformar pequenos momentos
                    em grandes lembranças.
                </p>

                <p>
                    Nossos doces são preparados artesanalmente,
                    com ingredientes selecionados, dedicação
                    e carinho em cada detalhe.
                </p>

                <p>
                    Dos brigadeiros aos bolos mais elaborados,
                    nossa essência está na combinação entre
                    sabor, qualidade e amor pela confeitaria.
                </p>

                <strong class="frase">
                    Mais do que doces, criamos memórias afetivas.
                </strong>

            </article>

        </div>

        <!-- DIFERENCIAIS -->

        <div class="diferenciais">

            <article>
                <Heart :size="40" :stroke-width="1.5" />
                <h3>Feito com amor</h3>
            </article>

            <article>
                <Award :size="40" :stroke-width="1.5" />
                <h3>Qualidade artesanal</h3>
            </article>

            <article>
                <Gift :size="40" :stroke-width="1.5" />
                <h3>Momentos especiais</h3>
            </article>

        </div>

    </section>

</template>

<style scoped>

.sobre {
    background-color: #FFF8F0;
    padding: 80px 8%;
}

/* CONTEÚDO PRINCIPAL */

.sobre-conteudo {
    display: grid;
    grid-template-columns: 1fr 1.2fr;
    align-items: center;
    gap: 70px;
}

/* LOGO */

.sobre-logo img {
    width: 100%;
    display: block;
    border-radius: 15px;
}

/* TEXTOS */

.subtitulo {
    color: #A66070;
    font-size: 14px;
    letter-spacing: 3px;
    text-transform: uppercase;
}

.sobre-texto h2 {
    font-family: Georgia, serif;
    font-size: 48px;
    color: #59382D;
    margin: 15px 0;
}

.linha {
    width: 70px;
    height: 3px;
    background-color: #A66070;
    margin-bottom: 25px;
}

.sobre-texto h3 {
    color: #59382D;
    font-size: 23px;
    margin-bottom: 20px;
}

.sobre-texto p {
    color: #795548;
    font-size: 18px;
    line-height: 1.8;
    margin-bottom: 18px;
}

.frase {
    color: #A66070;
    font-size: 19px;
    font-style: italic;
}

/* DIFERENCIAIS */

.diferenciais {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 30px;
    border-top: 1px solid #F5C6D6;
    margin-top: 60px;
    padding-top: 40px;
}

.diferenciais article {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 15px;
    color: #A66070;
}

.diferenciais h3 {
    color: #59382D;
    font-size: 19px;
    text-align: center;
}

/* RESPONSIVIDADE */

@media (max-width: 768px) {

    .sobre {
        padding: 40px 5%;
    }

    .sobre-conteudo {
        grid-template-columns: 1fr;
        gap: 35px;
    }

    .sobre-texto h2 {
        font-size: 36px;
    }

    .diferenciais {
        grid-template-columns: 1fr;
        gap: 35px;
    }
}

</style>