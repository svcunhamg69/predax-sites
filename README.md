# Predax CNPJ base

Fatias estáticas de contabilidades ativas não-MEI (Receita Federal dados abertos, publicação 2026-11), com sócios, para busca e exportação Excel/CSV no Predax. Total: 144.981 empresas, 115.919 com sócios nomeados, 27 UFs.

- Por cidade: `cnpj-base/{uf}/{cidade}/contabilidade.json`
- Por estado inteiro (cidade vazia no Predax): `cnpj-base/{uf}/contabilidade.json` (+ `contabilidade-2.json` etc. em estados grandes, campo `partes`)
