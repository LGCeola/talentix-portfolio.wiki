# API

API REST em FastAPI, sob o prefixo `/api`. Todas as rotas, exceto cadastro, login e saúde, exigem o header `Authorization: Bearer <token>`. A referência completa, com as regras de cada rota, está em [`docs/BACKEND.md`](https://github.com/LGCeola/talentix-portfolio/blob/main/docs/BACKEND.md); localmente, a documentação interativa fica em `http://localhost:8000/docs`.

## Autenticação e conta

| Método | Rota | Finalidade |
| --- | --- | --- |
| `POST` | `/api/auth/register` | Cria candidato ou recrutador |
| `POST` | `/api/auth/login` | Devolve o token JWT |
| `GET` | `/api/auth/me` | Usuário autenticado |
| `PATCH` | `/api/usuarios/me` | Atualiza nome e e-mail (trocar o e-mail exige a senha) |
| `POST` | `/api/usuarios/me/exclusao` | Exclui a conta e todos os dados (LGPD) |

## Currículos (candidato)

| Método | Rota | Finalidade |
| --- | --- | --- |
| `POST` | `/api/curriculos` | Envia PDF ou TXT (até 5 MB) |
| `GET` | `/api/curriculos` | Lista os próprios currículos |
| `GET` | `/api/curriculos/{id}` | Detalhe, com o texto extraído |
| `DELETE` | `/api/curriculos/{id}` | Exclui (bloqueado se houver candidaturas) |

## Vagas

| Método | Rota | Perfil | Finalidade |
| --- | --- | --- | --- |
| `GET` | `/api/vagas` | Candidato | Vagas publicadas, com critérios, pesos e níveis |
| `GET` | `/api/vagas/{id}/compatibilidade?resume_id=` | Candidato | Simula a nota, sem gravar nem compartilhar |
| `GET` | `/api/vagas/minhas` | Recrutador | Vagas próprias, com contagem de candidaturas |
| `POST` | `/api/vagas` | Recrutador | Cria vaga (rascunho ou publicada) |
| `GET` / `PUT` | `/api/vagas/{id}` | Recrutador | Detalhe e edição |
| `PATCH` | `/api/vagas/{id}/status` | Recrutador | Publica ou encerra |
| `DELETE` | `/api/vagas/{id}` | Recrutador | Exclui rascunho |
| `GET` | `/api/vagas/{id}/candidaturas` | Recrutador | Ranking com o detalhe da nota |

## Candidaturas

| Método | Rota | Perfil | Finalidade |
| --- | --- | --- | --- |
| `POST` | `/api/candidaturas` | Candidato | Candidata-se, com `consent: true` |
| `GET` | `/api/candidaturas/consentimento` | Candidato | Informa se o consentimento cita o envio à TypeSafe |
| `GET` | `/api/candidaturas/minhas` | Candidato | Candidaturas, status e nota |
| `DELETE` | `/api/candidaturas/{id}` | Candidato | Desiste (enquanto aguarda avaliação) |
| `GET` | `/api/candidaturas/{id}/curriculo` | Recrutador | Baixa o currículo original |
| `PATCH` | `/api/candidaturas/{id}/status` | Recrutador | Aprova, reprova ou desfaz |

## Saúde

`GET /api/health` (pública) responde `200` com `{"status": "ok", "database": "up"}` ou `503` se o banco estiver fora. É usada pela Azure e pelo teste de disponibilidade.

## Erros

Sempre no formato `{"detail": "mensagem"}`: `401` não autenticado, `403` sem permissão, `404` não encontrado, `409` conflito (ex.: e-mail já cadastrado, candidatura duplicada), `413` arquivo grande demais, `415` formato não suportado, `422` regra de negócio violada.
