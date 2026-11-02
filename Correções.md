# Correções

Bugs já corrigidos, por versão da extensão. Se você está com um sintoma, veja também o [[Diagnóstico]].

| Versão | Sintoma | Correção |
|---|---|---|
| 1.5.0 | `validate` acusava Breaking em coleção aninhada/custom | Passa a usar a rota `kind: list` não aninhada e **pula com aviso** quando não há list |
| 1.1.1 | Ao **parar o Mock Server**, demorava ~5s para encerrar | O Stop encerra as conexões abertas imediatamente (para em <1s) |
| 1.1.0 | Exportar **só um artefato** marcava os demais como "sincronizados" | O aviso de "desatualizado" passou a ser **por artefato** — export parcial não sincroniza o resto |
| 1.1.0 | `devmock export` (CLI) não gerava o `.hashes.json` | O CLI passou a gravar os hashes do contrato, em paridade com a extensão |

> Encontrou um bug? Abra uma [issue](https://github.com/GabrielLeandroSilva/Devmock/issues) com os passos para reproduzir.

Histórico de recursos por versão: [[Versões]].
