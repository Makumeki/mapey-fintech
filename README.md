# Mapey · Map of Your Money

Fintech de gestão financeira pensada para **mostrar o fluxo do dinheiro**, não só o saldo. A ideia é ajudar a pessoa a se organizar e juntar para comprar o que quer com o próprio dinheiro, em vez de incentivar crédito e parcelamento.

Projeto da FIAP (ADS · Fase 4): tela **Home** em HTML e Tailwind CSS, a partir do protótipo feito no Figma.

<!-- Coloque aqui um print da tela: arraste a imagem para este arquivo no GitHub -->
<!-- ![Tela Home do Mapey](docs/print-home.png) -->

## Funcionalidades da tela Home

- Saldo em destaque, com cor que muda conforme a situação (verde, amarelo ou vermelho)
- Entrada de salário e movimentações recentes visíveis logo na tela principal
- Categorias de gastos nas movimentações
- Gráfico de evolução do saldo

## Protótipo

Telas desenhadas no Figma: Home, Extrato (com filtro por mês, tipo e busca), Transferência e Configurações.

## Tecnologias

HTML5 · Tailwind CSS v4 (CLI) · Font Awesome · Figma

## Como abrir

Abra o arquivo **`dist/index.html`** no navegador.

Para editar os estilos, rode o Tailwind:

```bash
npm install
npm run build
```

## Estrutura

- `src/input.css`: entrada do Tailwind, com as cores do Mapey (`@theme`)
- `dist/index.html`: a tela Home
- `dist/css/styles.css`: CSS gerado pelo Tailwind
- `dist/images/`: logo, favicon e gráfico
- `dist/vendor/fontawesome/`: ícones

## Próximos passos

- Telas de Extrato, Transferência e Configurações em código
- Interatividade com JavaScript
- Back-end e API

---

Feito por [João Vitor Kmieczik Percoski](https://github.com/Makumeki)
