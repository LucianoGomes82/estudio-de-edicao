# Estúdio de Edição

Editor de bottons e papelaria personalizada: bottons redondos, quadrados, retangulares e ovais,
cartões, convites, tags, capas, adesivos e tamanho personalizado. Tem modelos, elementos, texto em arco,
uploads, IA, imagem → editável, páginas e montagem de folhas A4 para impressão.

É um app web instalável (PWA): funciona no Android e no notebook e abre sem internet depois do primeiro acesso.

## Estrutura

```
public/                  ← tudo o que vai para o ar
  index.html             ← o app inteiro
  sw.js                  ← funcionamento offline
  manifest.webmanifest   ← nome, ícone e cores do app instalado
  icon-*.png             ← ícones
  _headers               ← regras de cache
wrangler.jsonc           ← configuração do deploy no Cloudflare
README.md
```

Não há etapa de build: os arquivos de `public/` são publicados como estão.

## 1. Subir no GitHub

**Pelo site (sem instalar nada):**
1. Entre em github.com › **New repository** › nome `estudio-de-edicao` › **Create repository**.
2. Clique em **uploading an existing file**, arraste o conteúdo desta pasta (a pasta `public`, o `README.md` e o `.gitignore`) e clique em **Commit changes**.

**Pelo terminal:**
```sh
git init
git add .
git commit -m "Estúdio de Edição"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/estudio-de-edicao.git
git push -u origin main
```

## 2. Publicar no Cloudflare (automático a cada push)

O repositório já tem o `wrangler.jsonc`, que diz ao Cloudflare que o app está na pasta `public`.

1. dash.cloudflare.com › **Workers & Pages** › **Create application** › **Import a repository** (ou **Connect to Git**).
2. Autorize o GitHub e escolha o repositório `estudio-de-edicao`.
3. Deixe os comandos como o Cloudflare sugerir (deploy: `npx wrangler deploy`) e clique em **Deploy**.
4. O endereço fica parecido com `https://estudio-de-edicao.SEU-USUARIO.workers.dev`.

Se preferir criar como **Pages**: Framework preset `None`, Build command `exit 0`, Build output directory `public`.

Depois disso, cada `git push` (ou cada arquivo alterado pelo site do GitHub) publica a versão nova sozinho.

## 3. Instalar

- **Android:** abra o endereço no Chrome › ⋮ › **Instalar app** (ou Arquivo › “Instalar app neste aparelho” dentro do app).
- **Notebook:** Chrome ou Edge › ícone de instalar na barra de endereço.

## IA no app instalado (opcional)

Fora do Claude, as funções de IA (Criar com IA, Imagem → editável, Sugerir frases) usam uma chave da API da Anthropic,
colada em **Ajuda › IA no app instalado**. A chave fica só no aparelho (não vai para o repositório) e cada uso é cobrado na conta da API.
Sem a chave, todo o resto funciona.

## Atualizar o app

Troque `public/index.html` pela versão nova e faça push. Se mudar os ícones, troque também o número em `V` no `sw.js`
(ex.: `estudio-edicao-v3`).

## Dados

Os trabalhos ficam salvos no próprio aparelho. Para levar para outro: **Arquivo › Salvar projeto** e **Arquivo › Abrir projeto**.
