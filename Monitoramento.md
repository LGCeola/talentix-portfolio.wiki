# Monitoramento

O Talentix usa o **Azure Monitor / Application Insights**, alimentado por **OpenTelemetry** a partir da própria API (`apps/backend/core/monitoring.py`). Cada ambiente tem o seu: `appi-talentix-dev` e `appi-talentix-prod`.

## O que é coletado

| Sinal | Exemplos |
| --- | --- |
| **Requisições** | Rota, método, status, duração (ex.: `POST /api/candidaturas` 201 em 850 ms) |
| **Exceções** | Erros não tratados, com a pilha de chamadas |
| **Dependências** | Consultas ao PostgreSQL e chamadas externas (Jev, Blob Storage), com duração e falhas |
| **Logs** | Logs da aplicação (`apps.backend`), como falhas na remoção de arquivos |
| **Métricas** | CPU, memória, taxa de requisições e de falhas, *Live Metrics* |
| **Logs dos contêineres** | Saída do Uvicorn e do Nginx, no Log Analytics `log-talentix` |

Cada dado leva o ambiente (`deployment.environment = dev/prod`) e a versão. A rota `/api/health` fica de fora para não gerar ruído.

**Privacidade:** a telemetria descreve as requisições (rota, status, tempo); o conteúdo dos currículos não é registrado.

## Disponibilidade e alerta (prod)

- Um **teste de disponibilidade** abre `https://<site>/api/health` **a cada 15 minutos**, de duas regiões (Brazil South e East US). Como o pedido passa pelo frontend, pela API e pelo banco, ele confirma o sistema inteiro.
- Se as duas regiões falharem, um **alerta** envia e-mail ao responsável.

## Onde ver (portal da Azure → `appi-talentix-prod`)

| Tela | Para quê |
| --- | --- |
| **Application map** | Mapa: frontend → API → PostgreSQL / Blob / Jev, com tempos e falhas |
| **Failures** | Erros por rota e exceções |
| **Performance** | Tempo de resposta por rota (ex.: verificar o RNF01, análise em até 2 s) |
| **Availability** | Histórico do teste de disponibilidade |
| **Live Metrics** | Requisições e erros em tempo real |
| **Logs** | Consultas KQL |

Exemplos de consultas (KQL):

```kusto
// Rotas mais lentas nas últimas 24 horas
requests
| where timestamp > ago(24h)
| summarize p95 = percentile(duration, 95), total = count() by name
| order by p95 desc

// Taxa de sucesso do teste de disponibilidade
availabilityResults
| where timestamp > ago(7d)
| summarize sucesso = avg(todouble(success)) * 100 by bin(timestamp, 1d), location
```

## Observabilidade no desenvolvimento

Localmente e nos testes, o monitoramento fica desligado (sem `APPLICATIONINSIGHTS_CONNECTION_STRING`). O CI verifica que a ligação ao Application Insights e a rota de saúde funcionam.
