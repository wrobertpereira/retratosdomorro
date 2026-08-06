Como adicionar fotos reais à Galeria (galeria.html):

1. Coloque os arquivos de imagem aqui (assets/gallery/), por exemplo:
   assets/gallery/territorio-01.jpg
   assets/gallery/artista-fulano-obra1.jpg

2. Em galeria.html, cada foto é um bloco assim:

   <button class="gallery-item" type="button"
           data-full="assets/gallery/territorio-01.jpg"
           data-alt="Descrição curta da imagem para leitores de tela">
     <img src="assets/gallery/territorio-01.jpg" alt="Descrição curta da imagem">
     <span class="gallery-cap">Nome do/a artista — título da obra</span>
   </button>

   Copie um bloco <button class="gallery-item">...</button> existente
   (são os placeholders com fundo colorido) e substitua o conteúdo do
   "ph-tile" pelo <img> e pela legenda acima. Sempre credite o nome do/a
   artista na legenda (.gallery-cap) — é a base ética do projeto.

3. Ao adicionar a primeira foto real, apague o cartão "As imagens desta
   galeria são placeholders" (.gallery-empty) no final da grade.
