<script setup lang="ts">

const doces = [
  {
    titulo: 'Bolos Artesanais',
    descricao: 'Bolos feitos com carinho para momentos especiais.',
    imagem: '/images/bolo.png',
    classe: 'grande'
  },
  {
    titulo: 'Cupcakes',
    descricao: 'Delicados, fofinhos e cheios de sabor.',
    imagem: '/images/cupcakes.png',
    classe: 'alta'
  },
  {
    titulo: 'Brigadeiros Gourmet',
    descricao: 'Sabores incríveis para adoçar qualquer ocasião.',
    imagem: '/images/brigadeiros.png',
    classe: 'media'
  },
  {
    titulo: 'Cookies',
    descricao: 'Crocantes por fora e macios por dentro.',
    imagem: '/images/cookies.png',
    classe: 'media'
  },
  {
    titulo: 'Doces Finos',
    descricao: 'Elegância e sabor em cada detalhe.',
    imagem: '/images/DocesFinos.png',
    classe: 'larga'
  },
  {
    titulo: 'Sobremesas Especiais',
    descricao: 'Uma explosão de sabor e delicadeza.',
    imagem: '/images/Sobremesas.png',
    classe: 'alta'
  }
]

</script>

<template>

  <section id="doces" class="doces">

    <div class="doces-topo">

      <p class="subtitulo">SABORES QUE ENCANTAM</p>

      <h2>Nossos doces</h2>

      <p class="descricao-topo">
        Um mural especial com algumas das delícias 
        preparadas pela Dolce Amore.
      </p>

    </div>

    <div class="mural">

      <article
        v-for="(doce, index) in doces"
        :key="index"
        class="card"
        :class="doce.classe"
      >

        <img :src="doce.imagem" :alt="doce.titulo" />

        <div class="overlay">
          <h3>{{ doce.titulo }}</h3>
          <p>{{ doce.descricao }}</p>
        </div>

      </article>

    </div>

  </section>

</template>

<style scoped>

.doces {
  padding: 90px 8%;
  background-color: #fff8f2;
}

.doces-topo {
  text-align: center;
  margin-bottom: 50px;
}

.subtitulo {
  font-size: 14px;
  letter-spacing: 4px;
  color: #a66070;
  margin-bottom: 15px;
}

.doces-topo h2 {
  font-size: 52px;
  color: #59382d;
  margin-bottom: 15px;
  font-family: Georgia, serif;
}

.descricao-topo {
  font-size: 18px;
  color: #7a5c52;
  max-width: 700px;
  margin: 0 auto;
  line-height: 1.6;
}

/* MURAL */

.mural {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-auto-rows: 300px;
  grid-auto-flow: dense;
  gap: 5px;
}

/* CARTÕES */

.card {
  position: relative;
  overflow: hidden;
  border-radius: 24px;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.08);
  cursor: pointer;
}

.card img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  transition: transform 0.5s ease;
}

.card:hover img {
  transform: scale(1.06);
}

/* AJUSTE EXCLUSIVO DOS CUPCAKES */

.card img[src="/images/cupcakes.png"] {
  transform: scale(1.12);
  transform-origin: 20% 80%;
}

.card:hover img[src="/images/cupcakes.png"] {
  transform: scale(1.18);
}

/* AJUSTE EXCLUSIVO DOS DOCES FINOS */

.card.larga img {
  object-fit: fill;
}

.card.larga:hover img {
  transform: scale(1);
}

/* SOBREPOSIÇÃO DE TEXTO */

.overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to top,
    rgba(89, 56, 45, 0.88),
    rgba(89, 56, 45, 0.18)
  );
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  padding: 25px;
  color: white;
  opacity: 0;
  transition: opacity 0.4s ease;
}

.card:hover .overlay {
  opacity: 1;
}

.overlay h3 {
  font-size: 28px;
  margin-bottom: 10px;
  font-family: Georgia, serif;
}

.overlay p {
  font-size: 16px;
  line-height: 1.5;
}

/* TAMANHOS DIFERENTES */

.grande {
  grid-column: span 2;
  grid-row: span 2;
}

.alta {
  grid-row: span 2;
}

.larga {
  grid-column: span 2;
}

.media {
  grid-column: span 1;
  grid-row: span 1;
}

/* RESPONSIVIDADE */

@media (max-width: 900px) {

  .mural {
    grid-template-columns: repeat(2, 1fr);
    grid-auto-rows: 220px;
  }

  .doces-topo h2 {
    font-size: 40px;
  }

}

@media (max-width: 600px) {

  .mural {
    grid-template-columns: 1fr;
    grid-auto-rows: 250px;
  }

  .grande,
  .alta,
  .larga,
  .media {
    grid-column: span 1;
    grid-row: span 1;
  }

  .doces-topo h2 {
    font-size: 34px;
  }

  .descricao-topo {
    font-size: 16px;
  }

}

</style>