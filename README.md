# Mk Pod's — Catálogo

Site de catálogo da Mk Pod's (Centro de SP): destaques, cardápio de produtos e pedidos via WhatsApp.

## Tecnologias
- Site estático (HTML pré-renderizado + bundle React/TanStack já compilado + Tailwind CSS)
- Hospedado na Netlify, sem etapa de build

## Rodar localmente
```bash
netlify dev --port 8889
# ou qualquer servidor estático apontando para ./public
npx serve public
```

## Estrutura
- `public/index.html` — página única
- `public/assets/` — JS e CSS compilados
- `public/images/mkpods/` — logo e fotos dos produtos
- `public/images/destaques/` — banners dos destaques (Pix, entrega SP, envios Brasil)
