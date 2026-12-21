# nextjs-blog

Blog pessoal de estudo construído seguindo o tutorial oficial
[Learn Next.js](https://nextjs.org/learn). A página inicial apresenta o autor
(Edson Junior) e lista os posts; cada post é um arquivo Markdown renderizado
como página estática.

> **Status:** projeto de estudo, sem manutenção ativa de conteúdo. As
> dependências foram atualizadas (Next.js 16 / React 19) e o build passa, mas
> os posts e textos são os do tutorial original, de 2020.

## O que tem aqui

- **Home (`/`)** — apresentação do autor e lista de posts ordenada por data
  (mais recente primeiro), gerada com `getStaticProps`.
- **Post (`/posts/[id]`)** — página estática por post, com rotas geradas em
  build via `getStaticPaths` (`fallback: false`).
- **API de exemplo (`/api/hello`)** — rota de API do tutorial que responde
  `{ "text": "Hello" }`.

## Como os posts funcionam

Os posts ficam em `posts/*.md`, com front matter YAML:

```markdown
---
title: "Two Forms of Pre-rendering"
date: "2020-01-01"
---

Conteúdo em Markdown...
```

O nome do arquivo (sem `.md`) vira o `id` e a URL do post
(ex.: `posts/ssg-ssr.md` → `/posts/ssg-ssr`). Em `lib/posts.js`:

- `getSortedPostsData()` lê a pasta `posts/`, extrai `title`/`date` com
  [gray-matter](https://github.com/jonschlinkert/gray-matter) e ordena por data;
- `getAllPostIds()` lista os ids para o `getStaticPaths`;
- `getPostData(id)` converte o Markdown em HTML com
  [unified](https://github.com/unifiedjs/unified) +
  [remark-parse](https://github.com/remarkjs/remark/tree/main/packages/remark-parse) +
  [remark-html](https://github.com/remarkjs/remark-html).

Para publicar um post novo, basta adicionar um arquivo `.md` em `posts/` com
`title` e `date` no front matter e rebuildar.

As datas são formatadas com [date-fns](https://date-fns.org/)
(`components/date.js`, formato `LLLL d, yyyy`).

## Como rodar

Pré-requisito: Node.js 20.9 ou superior (exigido pelo Next.js 16).

```bash
npm install
npm run dev     # desenvolvimento em http://localhost:3000
npm run build   # build de produção
npm start       # serve o build de produção
```

## Estrutura

```
components/
  date.js            # formata a data do post (date-fns)
  layout.js          # layout compartilhado (header, foto, voltar p/ home)
  layout.module.css
lib/
  posts.js           # leitura e conversão dos posts Markdown
pages/
  _app.js            # importa o CSS global
  index.js           # home: apresentação + lista de posts
  posts/[id].js      # página de um post (SSG)
  api/hello.js       # rota de API de exemplo
posts/
  pre-rendering.md   # post do tutorial
  ssg-ssr.md         # post do tutorial
public/
  favicon.ico
  images/profile.jpg
styles/
  global.css
  utils.module.css
```

## Stack

| Pacote        | Versão  | Uso                                        |
| ------------- | ------- | ------------------------------------------ |
| next          | ^16.5.3 | framework (Pages Router, SSG, API routes)  |
| react         | ^19.3.1 | UI                                         |
| react-dom     | ^19.3.1 | renderização                               |
| gray-matter   | ^4.0.3  | front matter dos posts                     |
| unified       | ^11.0.5 | pipeline de processamento do Markdown      |
| remark-parse  | ^11.0.0 | Markdown → AST                             |
| remark-html   | ^16.0.1 | AST → HTML                                 |
| date-fns      | ^4.4.0  | formatação de datas                        |

Notas da atualização: o projeto nasceu no Next.js 10 / React 17 com
`remark` 12 + `remark-html` 12. Na atualização, o pipeline antigo foi trocado
por `unified` + `remark-parse` + `remark-html` (os pacotes atuais são
ESM-only) e os `<Link>` deixaram de envolver um `<a>` interno, como o
Next.js moderno exige. O gerenciador de pacotes é o npm
(`package-lock.json`); o antigo `yarn.lock` foi removido.
