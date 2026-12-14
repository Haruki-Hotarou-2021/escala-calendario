# Escala em Calendário

Aplicativo web (PWA) que lê o PDF da escala mensal de funcionários e gera um calendário em PNG para o funcionário escolhido.

## Como usar
1. Abra `index.html` no navegador (ou publique via GitHub Pages).
2. Envie o PDF da escala. O mês e o ano são lidos do próprio PDF.
3. Escolha o funcionário na lista.
4. Baixe ou compartilhe o PNG.

## Detalhes
- Tudo é processado no navegador; o PDF não é enviado a nenhum servidor.
- Usa [pdf.js](https://mozilla.github.io/pdf.js/) (carregado via cdnjs) para ler o PDF.
- Reconhece: T, F, FF (folga de feriado), BH, C, A, D, T1/T2/T3, férias e afastado.
