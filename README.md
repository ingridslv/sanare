# Sanare Mulher

Site institucional estático em HTML, CSS e JavaScript.

## Rodar localmente

Com Node.js instalado, execute na raiz do projeto:

```sh
npx --yes http-server . -a 127.0.0.1 -p 8000 -c-1
```

Abra [localhost:8000](http://127.0.0.1:8000/).

## Estrutura

- `index.html` — página inicial.
- `links/` — página de links.
- `inicio/` — redirecionamento para a página inicial.
- `404.html` — página de erro.
- `assets/` — imagens, fontes, marca, estilos e dependências estáticas da exportação.
- `vercel.json` — configuração de hospedagem estática.

## Vercel

Importe o repositório usando a raiz do projeto. O `vercel.json` configura a publicação dos arquivos estáticos sem instalação de dependências ou etapa de build.
