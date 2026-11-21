# Requisitos

Seção 2 do [RFC](https://github.com/LGCeola/talentix-portfolio/blob/main/docs/RFC.md), com a situação de cada requisito.

## Requisitos funcionais

### Candidatos

| ID | Requisito | Situação |
| --- | --- | --- |
| RF01 | Cadastro de candidatos | ✅ |
| RF02 | Autenticação (login/logout) | ✅ JWT |
| RF03 | Envio de currículo (PDF ou texto) | ✅ até 5 MB, texto extraído no envio |
| RF04 | Análise automática do currículo para cada vaga | ✅ na candidatura |
| RF05 | Pontuação por critérios (habilidades, experiência, formação) | ✅ |
| RF06 | Relatório por vaga: pontuação, critérios avaliados, sugestões de melhoria | ✅ |
| RF07 | Visualizar vagas disponíveis | ✅ |
| RF08 | Comparar o currículo com os requisitos de uma vaga | ✅ simulação de compatibilidade, sem compartilhar nada |

### Recrutadores

| ID | Requisito | Situação |
| --- | --- | --- |
| RF09 | Cadastro de recrutadores | ✅ |
| RF10 | Criar vagas com requisitos | ✅ rascunho, publicação e encerramento |
| RF11 | Definir critérios, pesos e nível exigido (1 a 5) | ✅ pesos somam 100% para publicar |
| RF12 | Receber currículos vinculados às vagas | ✅ com consentimento do candidato |
| RF13 | Ranking automático, sem desclassificação definitiva | ✅ |
| RF14 | Visualizar os detalhes da pontuação de cada candidato | ✅ e baixar o currículo original |

### Sistema

| ID | Requisito | Situação |
| --- | --- | --- |
| RF15 | Algoritmo próprio: cada critério soma o peso proporcional ao nível do candidato, até o nível exigido; o nível combina busca por termos e um modelo externo, que não define pesos nem calcula a nota | ✅ ver [[Algoritmo de Análise]] |
| RF16 | Avaliação baseada em critérios explícitos e configuráveis | ✅ |
| RF17 | Armazenar usuários, currículos e vagas | ✅ PostgreSQL e Blob Storage |

## Requisitos não funcionais

| ID | Requisito | Como é atendido |
| --- | --- | --- |
| RNF01 | Análise em até 2 segundos | Busca por termos local; o Jev tem tempo limite de 1,5 s e, se exceder, a análise usa só a busca |
| RNF02 | 20 usuários simultâneos | Contêineres com escala automática na Azure |
| RNF03/04 | Autenticação segura e proteção de dados | JWT, senhas com hash Argon2, HTTPS, OWASP — ver [[Segurança e LGPD]] |
| RNF05/06 | Interface intuitiva e nota compreensível | Detalhamento por critério, textos de nível em linguagem simples |
| RNF07 | Nota determinística e imutável | A nota é calculada uma vez, na candidatura, e gravada com a versão do algoritmo |
| RNF08 | Navegadores modernos | SPA em Vue 3 |
| RNF09 | Expansão futura | Arquitetura em camadas, contêineres e infraestrutura como código |

## Regras de negócio

- **RN01** Só usuários autenticados acessam as funções internas.
- **RN02** Currículos em PDF ou texto.
- **RN03** Toda vaga publicada tem ao menos um critério.
- **RN04** O ranking é gerado automaticamente após a análise.
- **RN05** A pontuação usa critérios explícitos.
- **RN06** Não há dois cadastros com o mesmo e-mail.
- **RN07** Sugestões de melhoria só aparecem depois da análise.
- **RN08** O sistema apoia a decisão; nenhuma contratação ou eliminação é feita automaticamente.

## Fora do escopo

Entrevistas online, comunicação direta entre candidato e recrutador, integração com outras plataformas de recrutamento, folha de pagamento/RH completo, análise comportamental em vídeo, aplicativo mobile nativo, uso de IA generativa para gerar conteúdo ou decidir candidaturas (o Jev só estima níveis) e suporte multilíngue.
