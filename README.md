# IBURA — retratos do morro

Site do projeto **Retratos do Morro**: fotolivro coletivo com trabalhos
autorais de fotógrafos/as, ilustradores/as, designers e artistas visuais e
plásticos do território do Ibura (Recife / Jaboatão dos Guararapes — PE).

Site estático puro (HTML + CSS + um pouco de JS) — sem build, sem
dependências de instalação. Feito para hospedar direto no **GitHub Pages**.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub (ex.: `retratos-do-morro`) e suba todos os
   arquivos desta pasta para a branch `main` (pela interface do GitHub —
   "Add file → Upload files" — ou por `git push`, se preferir usar o Git).
2. No repositório, vá em **Settings → Pages**.
3. Em "Build and deployment", selecione **Deploy from a branch**, branch
   `main`, pasta `/ (root)`. Salve.
4. Em alguns minutos o site estará no ar em
   `https://SEU-USUARIO.github.io/retratos-do-morro/`.

Qualquer alteração enviada para a branch `main` atualiza o site automaticamente.

## Estrutura

```
index.html         Início
sobre.html          Sobre o projeto (conceito, objetivos, justificativa, compromissos)
territorio.html     O território (dados do Ibura, etimologia, história)
artistas.html       Chamada para artistas (critérios, processo, como participar)
cronograma.html     Cronograma de execução, lançamentos e plano de difusão
galeria.html        Galeria de imagens (com placeholders — ver assets/gallery/README.txt)
livro.html          Ficha técnica do livro + leitor de PDF embutido
contato.html        Equipe, parceiros e contato
404.html            Página de erro (ativada automaticamente pelo GitHub Pages)

assets/css/style.css   Todo o sistema de design (cores, tipografia, componentes)
assets/js/main.js      Menu mobile, animações de entrada, traço do herói, lightbox
assets/img/            Ícones e logotipo — ver README-logo.txt
assets/pdf/            Onde entra o PDF final do livro — ver README.txt
assets/gallery/        Onde entram as fotos da galeria — ver README.txt
```

Cada página HTML é independente (o menu e o rodapé são repetidos em cada
arquivo) — isso deixa o site simples de hospedar e editar sem exigir
nenhuma ferramenta de build, mas significa que, ao editar o menu de
navegação, é preciso repetir a alteração nas 9 páginas.

## O que falta você preencher

- **Logotipo manuscrito real** — o herói da home usa uma recriação em CSS
  do logotipo (fonte YellowPills não pode ser carregada num site público).
  Ver `assets/img/README-logo.txt` para trocar pela arte original.
- **PDF do livro** — salve como `assets/pdf/retratos-do-morro.pdf`; a
  página `livro.html` detecta e exibe automaticamente.
- **Fotos da galeria** — hoje são blocos de cor com o padrão de curvas de
  nível, no lugar de imagens reais. Ver `assets/gallery/README.txt`.
- **Contato** — o e-mail em `contato.html` é um placeholder
  (`contato@retratosdomorro.art`); troque pelo e-mail oficial e adicione
  links de redes sociais, se houver.
- **Link de inscrição da chamada pública** — como é um site estático (sem
  servidor), ele não recebe uploads diretamente. Quando a chamada abrir,
  publique um formulário externo (ex. Google Forms) e adicione o link em
  `artistas.html`, no botão "Falar com a equipe" ou em um novo botão
  "Inscreva-se".

## Identidade visual

Extraída do seu guia de marca (fundo creme, tinta navy, vermelho de
destaque, azul secundário; tipografia Poppins + SUSE; motivo gráfico de
curvas de nível). Os tokens de cor e tipografia estão centralizados no
topo de `assets/css/style.css`, em `:root` — mudar uma cor ali atualiza o
site inteiro.

```css
--cream:  #E8E6B5   /* fundo base */
--ink:    #19192F   /* texto e logotipo */
--red:    #DB0E15   /* destaque, chamadas para ação */
--blue:   #2B4A9A   /* seções de dados/território */
--olive:  #6E6F45   /* rótulos e legendas */
```

## Conteúdo

Os textos vêm do seu documento de projeto (objeto, objetivos, justificativa,
cronograma, acessibilidade, sustentabilidade, equipe) com tratamento de
tom mais poético nas aberturas de seção, como pedido. O nome do fotolivro
usado em todo o site é **Retratos do Morro** — não "Aqua Matriz — Ensaios
Visuais da Margem", que aparecia em parte do texto original.
