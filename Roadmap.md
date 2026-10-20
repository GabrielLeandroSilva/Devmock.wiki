# Roadmap

O que está **planejado** para as próximas versões. Itens **sem data** e sujeitos a mudança — priorizamos por feedback.

## Entregue na 1.2.0
- **Painel de controle na Tree**: editar `errorRate` na Settings; cenário ativo no Schema e nos Endpoints; clique num endpoint GET abre no navegador; botões Start/Stop com ícone
- **Detect from project** — cria Schemas a partir das interfaces do seu código e sugere endpoints das chamadas de API
- **HTML docs** — documentação do contrato em página única, offline

## v1.3.0 (planejado)
- **Cenários por requisição** — forçar `Empty`, `403`, etc. via `?scenario=…` ou header `X-Mock-Scenario`, sem trocar o cenário global
- **Qualidade** — tornar a árvore do projeto testável e medir a cobertura do CLI

## Depois (ideias)
- Mais padrões de detecção (frameworks, clientes HTTP variados)
- Enriquecer relatórios de validação do contrato

## Infra
- **Mínimo Node 24** (futuro) — hoje o build/CLI exige Node ≥ 22; sem data para subir o mínimo.

> Tem uma sugestão? Abra uma [issue](https://github.com/GabrielLeandroSilva/Devmock/issues) ou comente. Já publicado: [[Versões]] · Correções: [[Correções]].
