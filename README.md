# Blog Preview Card

Cartão de prévia de um artigo de blog, desenvolvido com HTML e CSS a partir do [desafio Blog Preview Card do Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS).

A página apresenta ilustração, categoria, data de publicação, título, descrição e identificação do autor sobre um fundo amarelo.

## Implementação

- **HTML:** conteúdo organizado em `main` e `section`, com um `h1`, parágrafos e imagens com atributos `alt` e dimensões declaradas.
- **Layout:** Flexbox para posicionar o cartão e alinhar o autor; Grid para organizar os textos. O cartão usa `width: 100%` e `max-width: 327px`, com espaçamento interno de 24px.
- **CSS compartilhado:** redefinição de margens, preenchimentos e `box-sizing: border-box`, incluindo os pseudoelementos `::before` e `::after`.
- **Tipografia:** fonte variável Figtree carregada localmente com `@font-face`, nas versões normal e itálica, com faixa declarada de pesos de 100 a 900. Os textos usam pesos 500 e 800.
- **Responsividade:** estilos iniciais para telas pequenas e uma media query a partir de 1024px que aumenta os tamanhos dos textos. A largura máxima do cartão permanece em 327px.
- **Acabamento:** cantos arredondados, superfície branca deslocada sobre uma sombra interna escura e título amarelo ao passar o cursor sobre o cartão em telas a partir de 1024px.

O projeto não utiliza JavaScript, bibliotecas, dependências de instalação ou etapa de compilação.

## Como executar

1. Clone ou baixe este repositório.
2. Abra o [index.html](./index.html) no navegador, mantendo a pasta `assets` na mesma posição.

Os estilos estão em [assets/styles/base.css](./assets/styles/base.css); imagens e fontes ficam nas respectivas pastas dentro de `assets`.

## Validação realizada

Na revisão estática do HTML e do CSS, foram conferidos:

- A existência de todos os arquivos locais referenciados: folha de estilos, imagens e fontes.
- A presença de um único `main` e um único `h1`.
- As regras de dimensionamento, os pesos da fonte e a media query descritos acima.

Essa conferência não comprova a fidelidade visual ou a ausência de transbordamento. Ainda falta testar a página no navegador em 320px, 375px, larguras intermediárias e 1440px, além de verificar carregamento da fonte, ampliação e comportamento do hover.

O título é um `h1` sem link, e o cartão não contém elementos interativos. O efeito de hover é apenas visual; não há navegação para o artigo nem estado de foco por teclado implementados.

## Aprendizados

- Combinar largura fluida com `max-width` limita o crescimento do cartão; a media query pode alterar a tipografia sem mudar esse limite.
- Aplicar `border-box` também aos pseudoelementos mantém uma regra comum para o cálculo das dimensões.
- Declarar a faixa de pesos em `@font-face` permite usar pesos diferentes com o mesmo arquivo de fonte variável.
- Um efeito visual de hover não cria uma interação acessível: uma futura navegação pelo título precisa de um link e de foco visível.

## Melhorias pendentes

- Concluir a validação visual e de responsividade no navegador.
- Revisar os textos alternativos conforme a função de cada imagem.
- Caso o cartão passe a navegar para um artigo, implementar o link e verificar o uso por teclado.
- Adicionar uma captura de tela e o endereço da versão publicada quando estiverem disponíveis.

## Colaboração com IA

O ChatGPT apoiou a tradução dos materiais do desafio e a preparação inicial da documentação. O Codex auxiliou nesta revisão do README, conferindo o HTML, o CSS e os caminhos dos recursos para descrever a implementação existente e explicitar as verificações pendentes.

## Autor e créditos

**Bruno Neves** — Desenvolvedor Frontend.

Design e proposta do desafio: [Frontend Mentor](https://www.frontendmentor.io).
