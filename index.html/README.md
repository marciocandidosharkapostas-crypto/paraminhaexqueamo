# Canvas Heart

Esta página exibe uma animação em canvas adaptada para dispositivos móveis, incluindo iPhone. O arquivo `index.html` foi ajustado para usar o `viewport` correto, estilizar `html`/`body` para ocupar toda a tela e escalar o canvas de acordo com `devicePixelRatio`.

## Publicar no GitHub

1. Crie um repositório no GitHub (por exemplo `canvas-heart`).
2. No seu terminal, inicialize git:
   ```powershell
   cd "C:\Users\Administrator\Desktop\index.html"
   git init
   git add index.html README.md
   git commit -m "Initial commit with responsive canvas"
   git branch -M main
   git remote add origin https://github.com/<seu-usuario>/canvas-heart.git
   git push -u origin main
   ```
3. O arquivo ficará disponível em `https://<seu-usuario>.github.io/canvas-heart/index.html` caso você habilite o GitHub Pages.

Pronto! Seu projeto estará no GitHub e pronto para ser aberto corretamente em um iPhone.