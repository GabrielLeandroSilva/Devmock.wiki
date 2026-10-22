# Comandos

Paleta: `Ctrl+Shift+P` → `DevMock: …`

| Comando | O que faz |
|---|---|
| Initialize Project | Cria `.devmock/` versionável no projeto |
| New Schema… / Edit Schema… | Studio: edita campos, preview com seed, salva (rename troca o arquivo) |
| Create API… | From scratch, Import OpenAPI ou **Detect from project** |
| Import OpenAPI… | Gera Schemas de `openapi.yaml/json` (avisa lacunas, não sobrescreve sem confirmar) |
| Generate / Save Fake Data… | Preview em aba ou salva em `docs/examples/` (determinístico por seed) |
| Start / Stop Mock Server | Sobe/derruba `:4010`; Stop mostra o request log |
| Switch Scenario… | 7 cenários: Default, Empty, 401, **403**, 429, 500, Slow — sem restart |
| Set Error Rate… | Define `errorRate` (0–100) no `config.json`; cenário ativo tem precedência |
| Export Contract… | OpenAPI JSON+YAML, JSON Schema, `types.ts`, Markdown, **HTML** (avisa stale por artefato) |
| Validate Real API… | Compara a API real com o contrato (Compatible/Warning/Breaking) |
| Show Request Log | Método, rota, status, ms, cenário e bodies (request/response, truncados em 1KB) |
| Refresh View | Recarrega a Tree |
| Ações (header da Tree) | QuickPick com os comandos, conforme o estado (sem projeto, sem Schema, parado/rodando); New Schema vive aqui |

### Cenário por clique

Clique num cenário na Tree → escolha um ou mais Schemas → o cenário é aplicado no `GET` de coleção de cada um, sem restart.
A Tree mostra `✓` e `N schema(s)` para o cenário ativo.

### Cenário por requisição

Force um cenário só naquela chamada: `GET /users?scenario=Empty` ou header `X-Mock-Scenario: Forbidden`.
Precedência: **request (query/header) > cenário ativo > Default**; cenário desconhecido cai no ativo (nunca quebra).

## CLI equivalente

```bash
devmock init [dir]                                            # cria .devmock/
devmock start [dir]                                           # sobe :4010
devmock generate <schema> [dir] [--records N] [--seed S] [--out arq]
devmock export [dir]                                          # 6 artefatos + hashes
devmock import <arquivo> [dir] [--force]                      # OpenAPI → schemas/
devmock validate <baseUrl> [dir]                              # exit 1 com breaking
```
