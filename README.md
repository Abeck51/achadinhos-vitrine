# Vitrine — Achadinhos da Lu

Gerada por `python3 007_achadinhos/gerar_vitrine.py`.

- 148 produtos (85 Shopee, 63 Mercado Livre)
- Todos os links são os oficiais do pool/coletor (sem inventar link).
- Para atualizar: rode o gerador de novo e republicar.

## Publicar (opções gratuitas)

1. **Netlify Drop**: abra https://app.netlify.com/drop e arraste a pasta `vitrine/`.
2. **Cloudflare Pages**: crie um projeto e faça upload da pasta `vitrine/`.
3. **GitHub Pages**: suba a pasta `vitrine/` num repositório e ative Pages.

Depois coloque a URL pública no link da bio do Instagram e nos CTAs.

## Vitrines oficiais

- Lista pública do Mercado Livre (65 produtos): https://meli.la/1qQkpQu
- Shopee: ativar a Vitrine do Afiliado no app (Eu > Programa de Criadores e
  Afiliados > Conta > Vitrine do Afiliado); a URL fica em `vitrines.json`.

## Preview público temporário (18/12/2026)

- URL atual: https://rebecca-thousand-proceed-pope.trycloudflare.com
- Serviços: `achadinhos-vitrine.service` (http.server :8080) e
  `achadinhos-vitrine-tunnel.service` (cloudflared quick tunnel).
- A URL muda se o túnel for reiniciado; para a bio do Instagram, publicar em
  um host permanente (Netlify Drop / Cloudflare Pages / GitHub Pages).
