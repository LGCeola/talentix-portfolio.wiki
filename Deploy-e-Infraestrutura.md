# Deploy e Infraestrutura

O Talentix roda na **Microsoft Azure**, região **Brazil South** (São Paulo), o que mantém os dados pessoais no Brasil. A infraestrutura é **código** (Bicep, pasta [`infra/`](https://github.com/LGCeola/talentix-portfolio/tree/main/infra)) e cada versão é publicada **automaticamente** pelo GitHub Actions: não há deploy manual por SSH, FTP ou portal.

Instruções completas, inclusive como recriar tudo do zero: [`docs/DEPLOY.md`](https://github.com/LGCeola/talentix-portfolio/blob/main/docs/DEPLOY.md).

## Ambientes

| Ambiente | Publicado quando | Endereço |
| --- | --- | --- |
| **dev** | push na `develop` | https://talentix-web-dev.gentletree-0b635665.brazilsouth.azurecontainerapps.io |
| **prod** | merge na `main` (só por pull request aprovado no CI) | https://talentix-web-prod.gentletree-0b635665.brazilsouth.azurecontainerapps.io |

Cada ambiente tem **seus próprios** apps, banco de dados, usuário do banco, armazenamento de currículos, chave JWT e Application Insights: a API de dev não consegue ler os dados de prod.

## Recursos

| Grupo | Recursos |
| --- | --- |
| `rg-talentix-shared` | PostgreSQL Flexible Server 18 (B1ms) com um banco e um usuário por ambiente; ambiente de contêineres `cae-talentix`; Log Analytics; identidade do GitHub Actions |
| `rg-talentix-dev` / `rg-talentix-prod` | Container Apps `talentix-web-*` (Nginx + Vue, público) e `talentix-api-*` (FastAPI, interno); Storage Account dos currículos; Application Insights; em prod, teste de disponibilidade e alerta |

**Por que compartilhar o servidor do banco e o ambiente de contêineres?** A assinatura Azure for Students permite um único ambiente de contêineres por região, e um único servidor PostgreSQL reduz o custo. A separação entre dev e prod é mantida em apps, bancos, usuários, armazenamento e segredos.

**Por que o modo "Workload Profiles"?** O modo padrão novo da Azure (Express) não tem rede interna entre os apps; sem ela, a API teria de ser pública.

## Entrega contínua

```
push ─▶ testes backend/frontend ─▶ SonarQube + imagens Docker ─▶ publicar imagens (ghcr.io) ─▶ atualizar API ─▶ atualizar frontend ─▶ conferir /api/health
```

- As imagens são publicadas no GitHub Container Registry com o **commit como tag**, para saber exatamente qual versão está no ar.
- O GitHub entra na Azure por **OIDC**: nenhuma senha da Azure fica guardada no GitHub. A identidade só aceita este repositório, nos ambientes `dev` e `prod`, e só altera os grupos desses ambientes.
- A API é atualizada primeiro e aplica as migrações do banco ao iniciar.
- O deploy só termina com sucesso se o site e o `/api/health` responderem.

## Contêineres

- `apps/backend/Dockerfile`: Python 3.14, dependências conferidas por hash, usuário sem privilégios; aplica as migrações e sobe o Uvicorn.
- `apps/web/Dockerfile`: build do Vue sem scripts de instalação de pacotes; Nginx sem root, com cabeçalhos de segurança, servindo a SPA e repassando `/api` para a API interna.

## Custo e operação

Os contêineres **desligam sozinhos** quando não há acesso e ligam na próxima visita, o que leva alguns segundos. A assinatura de estudante tem **limite de gastos**: se o crédito acabar, os recursos param, sem cobrança.

Antes de uma apresentação, deixe a produção sempre ligada:

```powershell
az containerapp update -g rg-talentix-prod -n talentix-api-prod --min-replicas 1
az containerapp update -g rg-talentix-prod -n talentix-web-prod --min-replicas 1
```

Para voltar uma versão, reverta o commit (`git revert`) e faça push: o pipeline publica a versão anterior com os mesmos testes.
