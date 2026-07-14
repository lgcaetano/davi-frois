# Backlog — pendências antes de produção

Itens que faltam do Davi. Cada um tem um marcador `[PLACEHOLDER]` correspondente nos HTMLs.

## Conteúdo obrigatório

- [ ] **Foto profissional do Davi** (hero) — ideal: fundo neutro/escuro, alta resolução, vertical. Substituir o placeholder `.hero-photo` nas 3 variações.
- [ ] **Fotos antes/depois** — 3 a 6 pares, **com consentimento por escrito dos pacientes**. Substituir os frames do carrossel.
- [ ] **Depoimentos reais** — 3+, com primeiro nome e resultado (ex.: "perdi 12kg em 6 meses"). Os atuais são texto de exemplo marcado com `[DEPOIMENTO — SUBSTITUIR]`.
- [ ] **Número do WhatsApp** — trocar `5531999999999` em TODOS os links `wa.me` (buscar por `wa.me/` nos arquivos).
- [ ] **CRN** — número de registro no Conselho Regional de Nutricionistas (aparece no hero e no rodapé como `CRN-9 00000`). Importante para credibilidade e exigência do conselho em publicidade.
- [x] **Mini-bio real** — recebida do Davi (wireframe de jul/2026) e aplicada com correções de gramática/ortografia. Pendente: confirmar com ele o número "**mais de 400 pacientes**" (é uma alegação pública — precisa ser verdadeira) e as correções de texto.

## Infra

- [ ] **Domínio** — sugestão: `davifrois.com.br` (verificar disponibilidade no registro.br). Atualizar `og:url` e JSON-LD.
- [ ] **Hospedagem** — Cloudflare Pages ou GitHub Pages (grátis). 
- [ ] **Favicon** — gerar a partir da logo (32px + 180px apple-touch).
- [ ] **Imagens otimizadas** — quando as fotos chegarem, converter para WebP/AVIF, max ~200KB cada, `loading="lazy"` fora do hero.
- [ ] **Google Search Console + sitemap** após deploy.

## Decisões pendentes do Davi

- [ ] Escolher variação de estilo (v1 escura / v2 clara / v3 híbrida) — abrir `index.html`.
- [ ] Validar preços/planos: página atual NÃO tem seção de planos (não estava nos requisitos). Adicionar?
- [ ] Confirmar texto do disclaimer de resultados com ele.
