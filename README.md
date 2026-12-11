## 📝 Últimos posts do blog
name: Atualizar posts do Camada Zero no README

on:
  schedule:
    - cron: "0 */6 * * *"
  workflow_dispatch:

permissions:
  contents: write

jobs:
  update-readme:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout do repositório
        uses: actions/checkout@v4

      - name: Sincronizar feed do Blogger no README
        uses: gautamkrishnar/blog-post-workflow@v1
        with:
          feed_list: "https://camadazeroblog.blogspot.com/feeds/posts/default?alt=rss"
          readme_path: "README.md"
          commit_message: "chore: atualiza lista de artigos do Camada Zero"

<!-- BLOG-POST-LIST:START -->
- [ZERO](https://camadazeroblog.blogspot.com/2026/12/zero.html)
- [Parte 2 — Os bastidores da automação Front-End: quando a simplicidade dá trabalho](https://camadazeroblog.blogspot.com/2026/10/parte-2-os-bastidores-da-automacao.html)
- [PARTE 1: A Ilusão da Simplicidade nas Interfaces Modernas](https://camadazeroblog.blogspot.com/2026/10/parte-1-ilusao-da-simplicidade-nas.html)
- [Do funciona na minha máquina ao está no ar: uma pequena automação para quem cria projetos](https://camadazeroblog.blogspot.com/2026/09/do-funciona-na-minha-maquina-ao-esta-no.html)
- [Automação de Software: quando a complexidade desaparece para o usuário](https://camadazeroblog.blogspot.com/2026/09/automacao-de-software-quando.html)
<!-- BLOG-POST-LIST:END -->
