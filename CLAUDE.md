# Limpacondutas

Site estático de captação local para limpeza de condutas e hottes de restaurantes em Lisboa.

## Página do projecto (a verdade)

Portfólio de Projectos no Notion, linha "Sites de leads (2 sites em teste)":
https://app.notion.com/p/3ed31bdae07a8174b052d0233652aaaf

Antes de mexer em nada, lê essa página do princípio ao fim. É lá que está o estado, o âmbito, as decisões em aberto e o registo.

## Estrutura

- `index.html`, página única com o CSS embutido.
- `assets/`, imagens e logótipo.
- `robots.txt` e `sitemap.xml`.
- `input/`, `output/`, `qa/` e `tools/` não pertencem a este site: são restos de uma tarefa de propostas da Escola de Línguas. Não os uses como referência e não os apagues sem instrução do Mauro.

## Publicação

Cloudflare Pages ligado ao git. Preset nenhum, build command vazio, output directory na raiz.

O ramo `main` é a produção: qualquer commit enviado publica o site. Não faças push sem instrução explícita do Mauro.

## Regras

- Português europeu pré-acordo, sem travessões.
- Chaves de API, palavras-passe e `.env` nunca vão para o repo, para o Notion, para o Drive nem para o chat.
- Código fica no git, nunca no Drive.
- Acrescenta, não apagues.
