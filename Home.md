# Talentix

**Plataforma web de análise e ranqueamento de currículos**, com algoritmo próprio, critérios explícitos e nota explicada para candidatos e recrutadores.

Projeto de Portfólio de Engenharia de Software (Católica SC), linha **Web Apps**, por Lucas Grimes Ceola.

| | |
| --- | --- |
| 🌐 **Produção** | https://talentix-web-prod.gentletree-0b635665.brazilsouth.azurecontainerapps.io |
| 🧪 **Desenvolvimento** | https://talentix-web-dev.gentletree-0b635665.brazilsouth.azurecontainerapps.io |
| 📄 **RFC completo** | [`docs/RFC.md`](https://github.com/LGCeola/talentix-portfolio/blob/main/docs/RFC.md) |
| 🔍 **Qualidade (SonarQube Cloud)** | https://sonarcloud.io/project/overview?id=LGCeola_talentix-portfolio |
| ⚙️ **Pipeline (GitHub Actions)** | https://github.com/LGCeola/talentix-portfolio/actions |

> O Talentix é um projeto acadêmico em testes: use apenas **currículos fictícios**.

## O problema

Recrutadores recebem muitos currículos por vaga e fazem a triagem inicial à mão, com critérios pouco padronizados. Candidatos raramente recebem retorno e não sabem por que não avançaram. Na pesquisa com usuários, 77,8% relataram dificuldade pela falta de feedback e 88,9% acharam útil receber sugestões de melhoria.

## A solução

- O **recrutador** cria a vaga com critérios (habilidade, experiência, formação), o peso de cada um na nota e o nível exigido (1 a 5).
- O **candidato** envia o currículo, simula a compatibilidade com a vaga e se candidata.
- O sistema calcula a nota de 0 a 100 com uma fórmula explícita, mostra critério a critério o que foi encontrado e sugere melhorias.
- O recrutador vê o **ranking** com a justificativa de cada nota e decide. **O sistema nunca aprova nem reprova sozinho.**

## Páginas

| Página | Conteúdo |
| --- | --- |
| [[Visão do Produto]] | Problema, objetivos, público-alvo, personas e métricas de sucesso |
| [[Requisitos]] | Requisitos funcionais e não funcionais, regras de negócio, fora do escopo |
| [[Casos de Uso e Fluxos]] | Diagrama de casos de uso e os fluxos de negócio completos |
| [[Arquitetura]] | Diagramas C4, camadas, componentes, modelo de dados e stack |
| [[Algoritmo de Análise]] | Como a nota é calculada, níveis, uso do Jev e limitações |
| [[API]] | Rotas da API REST |
| [[Como Rodar Localmente]] | Ambiente de desenvolvimento passo a passo |
| [[Testes e Qualidade]] | TDD, cobertura, CI e análise estática |
| [[Deploy e Infraestrutura]] | Azure, infraestrutura como código e entrega contínua |
| [[Monitoramento]] | Application Insights, disponibilidade e alertas |
| [[Segurança e LGPD]] | Autenticação, proteção dos dados e privacidade |

## Stack

Vue 3 · FastAPI (Python 3.14) · PostgreSQL 18 · SQLAlchemy/Alembic · JWT · Docker · Azure Container Apps · Bicep · GitHub Actions · SonarQube Cloud · Application Insights (OpenTelemetry) · Jev (TypeSafe)
