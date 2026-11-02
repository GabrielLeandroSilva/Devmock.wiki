# Roadmap

O que está **planejado** para as próximas versões. Itens **sem data** e sujeitos a mudança — priorizamos por feedback.

## Entregue na 1.2.0
- **Painel de controle na Tree**: editar `errorRate` na Settings; cenário ativo no Schema e nos Endpoints; clique num endpoint GET abre no navegador; botões Start/Stop com ícone
- **Detect from project** — cria Schemas a partir das interfaces do seu código e sugere endpoints das chamadas de API
- **HTML docs** — documentação do contrato em página única, offline

## Entregue na 1.3.0
- **Cenário por requisição** — force `Empty`, `403`, etc. via `?scenario=…` ou header `X-Mock-Scenario`, sem trocar o cenário global (request > ativo > Default)
- **Detect ampliado** — clientes `http/ky/got/request`, config-object (`axios({url,method})`), `fetch` com método e base em template
- **Qualidade** — Tree com builder puro testado e cobertura do CLI medida (c8) no CI

## Entregue na 1.4.0
- **Ações na Tree** — botão no header concentra os comandos (agrupados e sensíveis ao estado); New Schema saiu do header; Refresh e Start/Stop ficaram
- **Cenário por clique** — clique num cenário e escolha um ou mais Schemas; aplica no `GET` de coleção, sem restart, com `✓` e `N schema(s)` na Tree

## Entregue na 1.5.0
- **Rotas por Schema** — mapa completo (`method`/`path`/`kind`), com paths como `/v1/users` e ações fora do CRUD (`POST /auth/login`); ausente = CRUD padrão
- **Router e semântica** — `:param`, estático vence param, rotas aninhadas; PUT substitui, PATCH faz merge, JSON inválido → 400, `DELETE` de coleção → 405 com `Allow`, POST 201 com `Location`
- **Tree e Studio por rota** — POST/PUT/PATCH/DELETE/custom com cenário/cURL/browser; editor de rotas no Studio
- **Export e validate por rota** — OpenAPI/MD/HTML com `summary`/resposta custom; `validate` usa a rota `kind: list` e pula com aviso quando não há list

## Depois (ideias)
- Mais padrões de detecção (ex.: Nest/graphql)
- Enriquecer relatórios de validação do contrato

## Infra
- **Mínimo Node 24** (futuro) — hoje o build/CLI exige Node ≥ 22; sem data para subir o mínimo.

> Tem uma sugestão? Abra uma [issue](https://github.com/GabrielLeandroSilva/Devmock/issues) ou comente. Já publicado: [[Versões]] · Correções: [[Correções]].
