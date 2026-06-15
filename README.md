# Portal de Encomiendas Retenidas — Correo Argentino

Pressel estática pronta para deploy no Vercel ou qualquer hosting.

## Arquivos

```
index.html        ← Página principal (pressel com CAPTCHA)
style.css         ← Estilos da página principal
script.js         ← Lógica do CAPTCHA e redirecionamento
legal.css         ← Estilos compartilhados das páginas legais
vercel.json       ← Configuração do Vercel
privacidad.html
terminos.html
aviso-legal.html
cookies.html
contacto.html
```

## Alterar o link de destino

Em `script.js`, linha 3:
```js
var REDIRECT_URL = 'https://recetasdepasteles.online/';
```
Troque pela URL desejada.

## Deploy no Vercel

### Opção 1 — Via GitHub (recomendado)

1. Crie um repositório no GitHub e faça push de todos os arquivos
2. Acesse [vercel.com](https://vercel.com) e clique em **Add New → Project**
3. Importe o repositório
4. Clique em **Deploy** — pronto!

### Opção 2 — Via Vercel CLI

```bash
npm i -g vercel
cd correo-pressel
vercel
```

### Opção 3 — Drag & drop

Acesse [vercel.com/new](https://vercel.com/new) e arraste a pasta do projeto direto no browser.

## Configurar domínio personalizado

No painel do Vercel: **Settings → Domains → Add Domain**.
