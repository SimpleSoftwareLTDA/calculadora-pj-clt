# Calculadora CLT vs PJ (dominio legado)

Este repositorio foi consolidado no projeto do Descomplica DEV Na Gringa.

- Calculadora ativa: https://nagringa.robsoncassiano.software/calculadora-clt-vs-pj/
- Codigo-fonte ativo: repositorio `nagringa`, em `src/pages/calculadora-clt-vs-pj.astro` e `src/lib/tools/finance.ts`.
- Dominio antigo `https://calculadora.robsoncassiano.software/` responde com redirecionamento 301 para a rota canonica, preservando a query string das simulacoes compartilhadas.

## Estrutura

- `public/_redirects`: regra `301` de qualquer caminho do dominio antigo para a calculadora atualizada.
- `public/_headers`: cabecalhos basicos de seguranca.
- `wrangler.toml`: Worker com assets estaticos do projeto `calculadora-pj-clt`.

## Comandos

```bash
bun run dev
bun run deploy
```

Licenca MIT.
