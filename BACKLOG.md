# Backlog — pendências antes de produção

Itens que ainda faltam para a versão final. Os itens concluídos registram o que já foi integrado.

## Conteúdo obrigatório

- [x] **Foto profissional do Davi** — recebida, otimizada em WebP e aplicada ao hero das 3 variações.
- [x] **Fotos antes/depois** — 6 pares recebidos, otimizados em WebP e aplicados ao carrossel. As cópias publicadas têm tarjas pretas opacas achatadas sobre os olhos; os originais não são referenciados nem versionados.
- [ ] **Consentimento por escrito dos 6 pacientes** — confirmar antes de tratar a página como produção, mesmo com a identidade visualmente preservada.
- [ ] **Descrição e período de cada evolução** — hoje os cartões usam apenas "Paciente N · evolução individual" para não inventar dados.
- [x] **Fotos de competição do Davi** — 5 imagens recebidas, otimizadas e aplicadas à galeria responsiva da seção "Por que confiar em mim?".
- [ ] **Depoimentos reais** — a seção de exemplos foi mantida com `hidden` e não aparece na página. Reativar somente quando houver 3+ depoimentos reais aprovados, removendo o atributo `hidden`.
- [x] **Número do WhatsApp** — `+55 31 9522-2552`, aplicado como `553195222552` em todos os links `wa.me` das 3 variações.
- [ ] **CRN** — número de registro no Conselho Regional de Nutricionistas. O placeholder foi removido da interface; incluir o número real no hero e no rodapé quando recebido.
- [x] **Bloco de confiança e experiência** — conteúdo recebido do Davi e aplicado: pós-graduação pela UniGuaçu, 7 competições, mais de 400 pacientes e mais de 500 atendimentos. As alegações são fornecidas pelo cliente e devem ser documentalmente verdadeiras.
- [x] **Perguntas frequentes** — 12 respostas recebidas do Davi e aplicadas nas 3 variações no lugar visível dos depoimentos.
- [x] **Atendimento 100% online** — referências anteriores a atendimento presencial removidas da interface, metadados e dados estruturados.

## Infra

- [ ] **Domínio** — sugestão: `davifrois.com.br` (verificar disponibilidade no registro.br). Atualizar `og:url` e JSON-LD.
- [x] **Hospedagem provisória** — GitHub Pages em `https://lgcaetano.github.io/davi-frois/`.
- [ ] **Favicon** — gerar a partir da logo (32px + 180px apple-touch).
- [x] **Imagens otimizadas** — WebP entre 28–136 KB; carrossel com `loading="lazy"` e hero prioritário.
- [ ] **Google Search Console + sitemap** após deploy.

## Decisões pendentes do Davi

- [ ] Escolher variação de estilo (v1 escura / v2 clara / v3 híbrida) — abrir `index.html`.
- [x] **Oferta definida pelo Davi** — acompanhamento 100% online por 60 dias, no valor de R$ 349; conteúdo aplicado no processo, FAQ, CTA e dados estruturados.
- [ ] Confirmar texto do disclaimer de resultados com ele.
