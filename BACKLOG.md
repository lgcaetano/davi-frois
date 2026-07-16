# Backlog — pendências antes de produção

Itens que ainda faltam para a versão final. Os itens concluídos registram o que já foi integrado.

## Conteúdo obrigatório

- [x] **Foto profissional do Davi** — recebida, otimizada em WebP e aplicada ao hero das 3 variações.
- [x] **Fotos antes/depois** — 5 pares recebidos, otimizados em WebP e aplicados ao carrossel. As cópias publicadas têm tarjas pretas opacas achatadas sobre os olhos; os originais não são referenciados nem versionados.
- [ ] **Consentimento por escrito dos 5 pacientes** — confirmar antes de tratar a página como produção, mesmo com a identidade visualmente preservada.
- [ ] **Descrição e período de cada evolução** — hoje os cartões usam apenas "Paciente N · evolução individual" para não inventar dados.
- [x] **Fotos de competição do Davi** — 5 imagens recebidas, otimizadas e aplicadas à galeria responsiva da seção "Quem é".
- [ ] **Depoimentos reais** — 3+, com primeiro nome e resultado (ex.: "perdi 12kg em 6 meses"). Os atuais são texto de exemplo marcado com `[DEPOIMENTO — SUBSTITUIR]`.
- [ ] **Número do WhatsApp** — trocar `5531999999999` em TODOS os links `wa.me` (buscar por `wa.me/` nos arquivos).
- [ ] **CRN** — número de registro no Conselho Regional de Nutricionistas (aparece no hero e no rodapé como `CRN-9 00000`). Importante para credibilidade e exigência do conselho em publicidade.
- [x] **Mini-bio real** — recebida do Davi (wireframe de jul/2026) e aplicada com correções de gramática/ortografia. Pendente: confirmar com ele o número "**mais de 400 pacientes**" (é uma alegação pública — precisa ser verdadeira) e as correções de texto.

## Infra

- [ ] **Domínio** — sugestão: `davifrois.com.br` (verificar disponibilidade no registro.br). Atualizar `og:url` e JSON-LD.
- [x] **Hospedagem provisória** — GitHub Pages em `https://lgcaetano.github.io/davi-frois/`.
- [ ] **Favicon** — gerar a partir da logo (32px + 180px apple-touch).
- [x] **Imagens otimizadas** — WebP entre 28–136 KB; carrossel com `loading="lazy"` e hero prioritário.
- [ ] **Google Search Console + sitemap** após deploy.

## Decisões pendentes do Davi

- [ ] Escolher variação de estilo (v1 escura / v2 clara / v3 híbrida) — abrir `index.html`.
- [ ] Validar preços/planos: página atual NÃO tem seção de planos (não estava nos requisitos). Adicionar?
- [ ] Confirmar texto do disclaimer de resultados com ele.
