# AGENTS.md

## Arquitetura
Site 100% estático publicado a partir de `public/` (ver `netlify.toml`, sem comando de build).
É um espelho de um app TanStack Start/React já compilado: `index.html` contém o HTML pré-renderizado
e o estado do roteador; `public/assets/index-*.js` e `routes-*.js` hidratam a página no navegador.

## Diretórios
- `public/index.html` — página única (SSR congelado)
- `public/assets/` — bundles minificados (não há código-fonte)
- `public/images/` — imagens dos produtos (`mkpods/`) e banners (`destaques/`)

## Decisões não óbvias
- Não existe código-fonte; edições de texto/produtos precisam ser feitas tanto no HTML quanto em
  `routes-*.js` (o catálogo está embutido no bundle), senão a hidratação sobrescreve o HTML.
- O selo "Edit with Lovable" e o script de eventos da plataforma de origem foram removidos.
- Os banners foram movidos de `/__l5e/assets-v1/<uuid>/` para `/images/destaques/`, e as referências
  foram reescritas no HTML e no bundle.
- Pedidos são enviados por links `https://wa.me/`; não há backend.
