# Versões

A extension versiona independente do monorepo (`package.json` dela manda).

| Extension | Destaques |
|---|---|
| **1.5.0** | **Rotas completas por Schema** (`routes`): paths custom/`/v1`, POST/PUT/PATCH/DELETE, `custom` com `response`, `Location` no 201, Tree/Studio por rota, export/validate por rota (skip sem list) |
| **1.4.0** | Mouse-first: botão **Ações** no header da Tree (comandos agrupados e sensíveis ao estado) e **cenário por clique** com multi-seleção de Schemas (GET de coleção) |
| **1.3.0** | Cenário por requisição (`?scenario=` / `X-Mock-Scenario`), Detect ampliado (clientes, config-object, `fetch` com método), cobertura do CLI no CI |
| **1.2.0** | Tree UX (editar `errorRate`, cenário no Schema/Endpoints, abrir GET no navegador, Start/Stop), Detect from project, HTML docs (6 artefatos) |
| **1.1.1** | Patch: Stop do Mock Server rápido (<1s) |
| **1.1.0** | Cenários completos (403/429 na UI), `errorRate` determinístico, request log com body, stale por artefato, CLI grava hashes |
| **1.0.0** | Lançamento Marketplace: Studio, Mock Server, cenários, export (5 artefatos), validate, import OpenAPI, CLI completo |

Histórico completo do monorepo (tags `v*`): [releases](https://github.com/GabrielLeandroSilva/Devmock/releases) e `Log-Versionamento.md` no vault. Detalhe por versão: [CHANGELOG](../blob/main/apps/extension/CHANGELOG.md).
