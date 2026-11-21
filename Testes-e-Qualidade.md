# Testes e Qualidade

## Metas de cobertura

| Parte | Ferramenta | Meta | Atual |
| --- | --- | --- | --- |
| Backend | pytest + pytest-cov | 75% | ~95% |
| Frontend | Vitest + istanbul | 25% | ~55% |

As metas estão configuradas no próprio projeto (`.coveragerc` e `vite.config.js`): abaixo delas, o comando de testes **falha**, e o CI também.

## O que é testado

**Backend** (`apps/backend/tests/`):
- **Algoritmo:** fórmula da nota, níveis, confiança mínima, regra de conflito, modo só por termos, anonimização, sugestões, determinismo.
- **Integração com o Jev:** montagem das perguntas e leitura das respostas, sem chamar a API real.
- **API (integração):** cadastro, login, permissões por perfil, vagas, candidaturas, consentimento, ranking, decisão do recrutador, download do currículo e exclusão de conta. Rodam contra um PostgreSQL real, dentro de uma transação desfeita no fim de cada teste.
- **Infraestrutura da aplicação:** armazenamento local e no Blob Storage (com um cliente falso), falhas do armazenamento, monitoramento e rota de saúde.

**Frontend** (`apps/web/src/**/*.spec.js`): regras de vaga e de candidatura, cliente da API, guarda das rotas, formulário de vaga (pesos, níveis, publicação), login, painel do candidato (envio e exclusão de currículos) e detalhamento da nota.

## Integração contínua

A cada push e pull request em `develop` e `main`, o workflow [`ci.yml`](https://github.com/LGCeola/talentix-portfolio/blob/main/.github/workflows/ci.yml) roda:

1. **Backend:** cria um PostgreSQL 18 do zero com as migrações e roda os testes com cobertura.
2. **Frontend:** testes com cobertura e build de produção.
3. **Qualidade:** envia o código e as coberturas ao SonarQube Cloud.
4. **Imagens Docker:** constrói as imagens e testa API e frontend juntos (teste de fumaça).
5. **Deploy** (só em push): publica no ambiente correspondente — ver [[Deploy e Infraestrutura]].

A branch `main` é protegida: só recebe código por pull request, e só com Backend, Frontend e Qualidade aprovados.

## Análise estática e de segurança

O [SonarQube Cloud](https://sonarcloud.io/project/overview?id=LGCeola_talentix-portfolio) analisa Python, Vue/JavaScript, CSS, os Dockerfiles, os workflows e a infraestrutura (Bicep). O **Quality Gate** exige, no código novo, nota A em segurança, confiabilidade e manutenibilidade, 80% de cobertura e no máximo 3% de duplicação; o resultado aparece em cada pull request.

Situação da `main`: Quality Gate aprovado, 0 bugs, 0 vulnerabilidades, 0 code smells, 0% de duplicação.

Exceções aceitas ficam em `sonar-project.properties`, cada uma com o motivo.

## Cadeia de dependências

- `requirements.txt` com versões fixas e **hash SHA-256** de cada pacote; o CI instala só pacotes já compilados.
- `pnpm-lock.yaml` com instalação congelada (`--frozen-lockfile`).
- Ações de terceiros nos workflows fixadas pelo SHA do commit.
