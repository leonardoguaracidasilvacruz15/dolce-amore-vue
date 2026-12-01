<div align="center">
  <img src="public/images/logodoce.png" alt="Dolce Amore" width="250" />
  <h1>Dolce Amore | Confeitaria Artesanal</h1>
  <p>Landing page institucional desenvolvida com Vue 3 e TypeScript.</p>
  <p>
    <img src="https://img.shields.io/badge/Vue.js-3-42B883?style=for-the-badge&logo=vuedotjs&logoColor=white" alt="Vue 3" />
    <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
    <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
    <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white" alt="CSS" />
  </p>
</div>

## Sobre o projeto

A **Dolce Amore** é uma landing page de uma confeitaria fictícia, criada como projeto de portfólio e estudo de desenvolvimento frontend. A proposta combina uma identidade visual em tons de creme, rosa e chocolate com uma interface organizada em componentes reutilizáveis.

O projeto tem como objetivo praticar Vue.js, TypeScript, HTML semântico, CSS e técnicas de construção de interfaces, explorando as diferenças de sintaxe e arquitetura entre Vue, React e Angular.

## Demonstração visual

### Página inicial e carrossel

![Página inicial da Dolce Amore](docs/images/inicio.webp)

Carrossel com três banners, troca automática a cada cinco segundos, setas de navegação, indicadores e transição suave.

### Identidade visual e favicon

![Favicon e título da página](docs/images/favicon.webp)

### Sobre nós

![Seção Sobre nós](docs/images/sobre.webp)

![Diferenciais da confeitaria](docs/images/diferenciais.webp)

### Mural de doces

![Mural de bolos e cupcakes](docs/images/mural-bolos.webp)

![Mural de brigadeiros, cookies, doces finos e sobremesas](docs/images/mural-doces.webp)

Galeria assimétrica desenvolvida com CSS Grid, imagens em diferentes proporções e efeitos de hover.

### Contato

![Seção de contato](docs/images/contato.webp)

### Rodapé

![Rodapé da Dolce Amore](docs/images/footer.webp)

## Funcionalidades

- Header com logo personalizada e navegação por âncoras.
- Rolagem suave entre as seções.
- Carrossel automático com controle manual e indicadores.
- Seção institucional com história e diferenciais.
- Mural fotográfico assimétrico com seis categorias de doces.
- Cartões demonstrativos de WhatsApp, Instagram e e-mail.
- Footer personalizado com botão funcional de voltar ao topo.
- Regras de responsividade por media queries.
- Favicon e identidade visual personalizada.

## Tecnologias utilizadas

| Tecnologia | Aplicação |
| --- | --- |
| Vue 3 | Componentização e renderização da interface |
| TypeScript | Tipagem e lógica do frontend |
| Vite | Ambiente de desenvolvimento e build |
| HTML5 | Estrutura semântica |
| CSS3 | Estilização, Flexbox, Grid e animações |
| Lucide Icons | Ícones da interface |
| Git e GitHub | Versionamento e publicação do código |

## Conceitos praticados

- Single File Components (`.vue`) com `script setup`, `template` e `style scoped`.
- Reatividade com `ref()` e ciclo de vida com `onMounted()` e `onUnmounted()`.
- Diretivas `v-for`, `v-bind` (`:`) e eventos `@click`.
- Temporizadores com `setInterval()` e `clearInterval()`.
- Renderização dinâmica, CSS Grid com `grid-auto-flow: dense` e Flexbox.
- Organização de componentes, imagens estáticas e navegação entre seções.

## Estrutura do projeto

```text
 doceria-vue/
 ├── docs/images/           # Capturas de tela do README
 ├── public/images/         # Imagens da confeitaria
 ├── src/
 │   ├── assets/main.css    # Estilos globais
 │   ├── components/
 │   │   ├── Header.vue
 │   │   ├── Banner.vue
 │   │   ├── Sobre.vue
 │   │   ├── NossosDoces.vue
 │   │   ├── Contato.vue
 │   │   └── footer.vue
 │   ├── App.vue
 │   └── main.ts
 ├── index.html
 ├── package.json
 ├── vite.config.ts
 └── README.md
```

## Como executar localmente

Pré-requisitos: Node.js em versão compatível com o projeto, npm e Git.

```bash
git clone https://github.com/leonardoguaracidasilvacruz15/dolce-amore-vue.git
cd dolce-amore-vue
npm install
npm run dev
```

Abra `http://localhost:5173` (ou o endereço indicado pelo Vite no terminal).

### Build de produção

```bash
npm run build
```

Os arquivos compilados são gerados na pasta `dist/`.

## Status do projeto

- Desenvolvimento frontend concluído.
- Build de produção validado localmente.
- Código publicado no GitHub.
- Deploy público planejado para uma etapa futura.

**Observação:** trata-se de um projeto educacional, sem backend, pagamentos ou canais reais de atendimento. As imagens da confeitaria foram geradas com auxílio de inteligência artificial. Os links de contato são demonstrativos.

## Autor

Desenvolvido por [Leonardo Silva](https://github.com/leonardoguaracidasilvacruz15) como parte do portfólio de desenvolvimento de software.

---

<div align="center">
  <em>A vida é mais doce com amor.</em>
</div>
