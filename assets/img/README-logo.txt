Este site usa DOIS tipos de marca:

1. Ícone do "morro" (assets/img/morro-icon.svg) — usado pequeno, ao lado do
   nome, no menu e no rodapé. Já está pronto, inspirado no seu guia de marca.

2. Logotipo manuscrito "IBURA" (fonte YellowPills, do Dafont) — reservado
   exclusivamente à peça de marca em si. Como é uma fonte de uso pessoal
   baixada do Dafont, ela não pode ser carregada de forma confiável num site
   público. Por isso, o herói da home (index.html) recria o efeito à mão com
   CSS (letras levemente giradas, cor tinta/navy) em vez de depender da fonte.

   Se quiser usar o logotipo manuscrito de verdade:
   - Exporte-o do Illustrator como SVG (ideal) ou PNG com fundo transparente,
     em alta resolução, e salve aqui como logo-ibura.svg (ou .png).
   - Em index.html, troque o bloco:
       <h1 class="h-hero hero-word" aria-label="IBURA"> ... </h1>
     por uma tag de imagem simples:
       <img src="assets/img/logo-ibura.svg" alt="IBURA — retratos do morro"
            style="max-width:min(600px,80vw);">
   - O mesmo vale para o ícone pequeno do menu/rodapé (troque o <svg> do
     "morro" pela sua marca real, se preferir).
