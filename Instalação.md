# Instalação

## Marketplace (recomendado)

1. No VS Code: `Ctrl+Shift+X`, procure **DevMock** (publisher `devmock`) e instale.
2. Ou direto: [DevMock na Marketplace](https://marketplace.visualstudio.com/items?itemName=devmock.devmock-vscode).
3. Recarregue a janela. A DevMock aparece na Activity Bar.

Requisito: VS Code `^1.101.0`. Sem telemetria; 100% local.

## Via VSIX (versão específica)

```powershell
code --install-extension .\devmock-vscode-1.0.0.vsix --force
```

Para desinstalar/voltar ao modo dev: Extensions → DevMock → Uninstall.

## CLI (opcional)

O mesmo Core via terminal (init/start/generate/export/import/validate) — ver [[Comandos]] e o README do repositório.
