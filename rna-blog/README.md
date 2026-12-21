# RNA bytes — blog

## Ver no seu computador
1. Abra esta pasta no VS Code.
2. No terminal: `quarto preview`

## Publicar no GitHub Pages
1. Crie um repositório vazio chamado `rna-blog` no GitHub.
2. Nesta pasta:
   ```
   git init
   git add .
   git commit -m "Primeira versão do RNA bytes"
   git branch -M main
   git remote add origin https://github.com/SEU-USUARIO/rna-blog.git
   git push -u origin main
   quarto publish gh-pages
   ```
3. O site fica em `https://SEU-USUARIO.github.io/rna-blog`.

## Escrever um post novo
Copie a pasta de um post em `posts/`, troque o nome da pasta, edite o `index.qmd` e a `capa.svg` (ou coloque uma `capa.png`).
Para destacar na capa, use `destaque: true` no cabeçalho (só um post por vez).
A versão em inglês fica em `en/posts/`.
