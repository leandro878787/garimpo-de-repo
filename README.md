# Garimpo de Repo — site dos achados

**No ar:** https://leandro878787.github.io/garimpo-de-repo/

Site estático com todos os repositórios que já passaram pelo canal.
Sem build: `index.html` + `capas/` + `videos/`. As animações usam GSAP via CDN
(carregado com `defer`); se o CDN falhar ou o sistema pedir menos movimento, o
site funciona igual, só que sem transição.

## Rodar local

```powershell
cd site-garimpo
python -m http.server 8080
# abre http://localhost:8080
```

Também funciona abrindo `index.html` direto no navegador.

## Publicar

O site já está publicado no GitHub Pages a partir da branch `main` (raiz).
Para atualizar, é só commitar e dar `git push` — o Pages reconstrói sozinho em ~1 minuto.

### GitHub Pages
1. Crie um repositório público (ex.: `garimpo-de-repo`).
2. Envie o conteúdo **desta pasta** para a branch `main`.
3. No repositório: Settings → Pages → Source: *Deploy from a branch* → `main` / `/ (root)`.
4. O site fica em `https://SEU-USUARIO.github.io/garimpo-de-repo/`.

### Cloudflare Pages
1. `npx wrangler pages deploy . --project-name garimpo-de-repo`
2. Autorize no navegador. O site fica em `https://garimpo-de-repo.pages.dev`.
   Limite de 25 MB por arquivo — os vídeos daqui têm ~7 MB.

### Netlify Drop
Arraste esta pasta em <https://app.netlify.com/drop>. Sem conta para testar;
depois é só reivindicar o site.

## Conteúdo

- `index.html` — página única: hero com o último achado, ficha, busca, filtros, placas e modal com vídeo.
- `capas/` — capa de cada achado (extraída dos vídeos).
- `videos/` — episódios em 720×1280, H.264, ~2,3 Mbps (versão web).
- `fonts/` — Inter em WOFF2 (latin e latin-ext), servida localmente.
- `og.jpg` — cartão social 1200×630 usado em `og:image`.
- Animações: hero e reveals em CSS; GSAP 3 + Flip (CDN jsDelivr) só no FLIP ao filtrar/ordenar e na timeline do modal. Com `prefers-reduced-motion`, tudo vira fade ou nada.

Estrelas/forks/licenças: API do GitHub em 13/12/2026.
