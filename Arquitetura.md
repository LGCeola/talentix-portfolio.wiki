# Arquitetura

Arquitetura **cliente-servidor**: uma SPA em Vue consome uma API REST em FastAPI, organizada em **camadas**. Seção 5 do [RFC](https://github.com/LGCeola/talentix-portfolio/blob/main/docs/RFC.md).

## Diagramas C4

### Nível 1 — Contexto

![C4 nível 1](https://raw.githubusercontent.com/LGCeola/talentix-portfolio/main/docs/imgs/Diagrama_C1.png)

### Nível 2 — Containers

![C4 nível 2](https://raw.githubusercontent.com/LGCeola/talentix-portfolio/main/docs/imgs/Diagrama_C2.png)

### Nível 3 — Componentes

![C4 nível 3](https://raw.githubusercontent.com/LGCeola/talentix-portfolio/main/docs/imgs/Diagrama_C3.png)

### Implantação (Azure)

```
Navegador ──HTTPS──▶ talentix-web (Nginx + Vue, público)
                          │ /api, rede interna da Azure
                          ▼
                     talentix-api (FastAPI, interno)
                      │          │            │             │
                      ▼          ▼            ▼             ▼
                 PostgreSQL  Blob Storage  App Insights   Jev (TypeSafe)
```

Detalhes em [[Deploy e Infraestrutura]].

## Backend em camadas

Uma requisição percorre `api → services → repositories → models`:

| Pasta | Responsabilidade |
| --- | --- |
| `api/` | Rotas HTTP, autenticação e perfil exigido, status de resposta |
| `schemas/` | Contratos Pydantic de entrada e saída |
| `services/` | Regras de negócio, sem conhecer HTTP |
| `repositories/` | Consultas e gravação no banco |
| `models/` | Entidades SQLAlchemy (tabelas) |
| `core/` | Configuração, segurança (JWT, hash de senha), exceções de domínio, monitoramento |
| `algorithm/` | Análise do currículo: extração de texto, busca, anonimização, cálculo da nota, sugestões |
| `integrations/` | Serviços externos: Jev (`jev.py`) e armazenamento de arquivos (`storage.py`) |
| `migrations/` | Versões do banco (Alembic) |

Os services lançam **exceções de domínio** (ex.: `VagaNaoEncontrada`); um handler central as converte em status HTTP (`404`, `409`, `422`...).

## Frontend modular

SPA em Vue 3 com vue-router, organizada por módulos de negócio em `apps/web/src/modules/`: `auth` (login e cadastro), `dashboard` (painéis do candidato e do recrutador), `vagas` (formulário de vaga), `candidaturas` (vagas abertas, candidaturas, detalhamento da nota) e `conta` (dados e exclusão). Componentes compartilhados ficam em `src/components/`, e as chamadas à API em `src/services/api.js`.

## Componentes principais

1. **AuthController** — cadastro, login e proteção das rotas por perfil (JWT).
2. **Parser de documentos** — extrai e normaliza o texto de PDF ou TXT.
3. **Core Engine** — algoritmo próprio que calcula a nota com critérios explícitos.
4. **Gerador de feedback** — transforma o resultado em sugestões de melhoria.
5. **Detector semântico** — consulta o Jev para estimar o nível do candidato em cada critério.

## Modelo de dados

![Modelo entidade-relacionamento](https://raw.githubusercontent.com/LGCeola/talentix-portfolio/main/docs/imgs/Diagrama_entidade_relacional.png)

Tabelas principais: `usuarios`, `curriculos`, `vagas`, `criterios_vaga` e `candidaturas_ranking` (nota, detalhes em JSONB, sugestões, consentimento e decisão do recrutador).

## Stack e justificativas

| Camada | Tecnologia | Por quê |
| --- | --- | --- |
| Frontend | Vue 3 + Vite | SPA fluida e simples de modularizar |
| API e algoritmo | Python 3.14 + FastAPI | Bibliotecas maduras de texto e PDF; API e algoritmo no mesmo ecossistema |
| Banco | PostgreSQL 18 | Consistência relacional e JSONB para os detalhes da nota |
| Análise de texto | Jev (`jev-1.14.0`) | Reconhece sinônimos e negações que a busca não reconhece; versão fixada |
| Autenticação | JWT | Sem sessão no servidor |
| Cache | Não utilizado | A nota é calculada uma vez e gravada; o JWT dispensa sessão. Um cache só entraria se medições indicassem necessidade |
| Infraestrutura | Azure Container Apps, Bicep, GitHub Actions | Contêineres gerenciados, infraestrutura versionada e deploy automático |
