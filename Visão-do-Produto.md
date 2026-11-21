# Visão do Produto

Resumo das seções 1 e 2.1 do [RFC](https://github.com/LGCeola/talentix-portfolio/blob/main/docs/RFC.md).

## Contexto e problema

Com a digitalização dos processos seletivos, empresas recebem grandes volumes de currículos por vaga. A triagem inicial é manual, lenta, sujeita a erros e, em empresas maiores, passa por vários colaboradores. Pequenas e médias empresas raramente têm ferramentas para isso.

Do lado do candidato, faltam retorno sobre o currículo, clareza sobre os critérios usados e indicação do que melhorar.

As soluções existentes (sistemas ATS, plataformas de testes e pontuação) dependem de palavras-chave, explicam pouco como a nota é calculada e costumam ser caras.

## Evidências: pesquisa com usuários

Formulário online com 9 candidatos:

| Resultado | % |
| --- | --- |
| Dificuldade pela falta de feedback | 77,8% |
| Não sabem o que melhorar no currículo | 44,4% |
| Dificuldade em destacar habilidades | 55,6% |
| Acham interessante a "nota do currículo" | 66,7% |
| Acham interessante a "sugestão de melhoria" | 88,9% |
| Acham interessante a "comparação de vagas" | 88,9% |

## Benchmark

| Solução | Pontos fortes | Limitações |
| --- | --- | --- |
| LinkedIn | Alcance, integração candidato–recrutador | Sem análise estruturada nem critérios explícitos |
| Jobscan | Feedback imediato contra a descrição da vaga | Não compara candidatos, ignora contexto |
| Workable | Pipeline de candidatos, múltiplas vagas | Custo alto, pouca explicação da nota |
| HireVue | Escala, análise comportamental | Barreira para pequenas empresas, foco fora da triagem inicial |

**Diferencial do Talentix:** algoritmo próprio com critérios explícitos e configuráveis, nota explicada critério a critério, ranking automático e foco em pequenas e médias empresas, atendendo candidato e recrutador na mesma plataforma.

## Objetivos

**Geral:** desenvolver uma plataforma web de análise e ranqueamento de currículos, com algoritmo próprio, automatizada, transparente e acessível.

**Específicos:**
- Analisar currículos automaticamente, reduzindo a triagem manual.
- Calcular a nota com critérios explícitos de habilidades, experiência e formação.
- Permitir vagas com requisitos, pesos e níveis exigidos.
- Gerar o ranking dos candidatos, deixando a decisão **integralmente** com o recrutador.
- Mostrar o detalhamento da nota ao candidato e ao recrutador.

## Público-alvo

- **Candidatos:** estudantes e profissionais em busca de oportunidades, com conhecimento técnico básico a intermediário.
- **Recrutadores:** profissionais de RH e gestores, principalmente de pequenas e médias empresas.

## Personas

**João Silva, 23 anos — candidato.** Estudante de Engenharia de Software e desenvolvedor júnior. Quer a primeira oportunidade na área e entender o que as empresas valorizam. Raramente recebe retorno e não sabe se o perfil combina com a vaga.

**Mariana Souza, 34 anos — recrutadora.** Analista de RH. Recebe muitos currículos por vaga, acha a triagem repetitiva e tem dificuldade de comparar candidatos com critérios consistentes e de justificar escolhas.

## Métricas de sucesso (KPIs)

- Análise de um currículo em até 2 segundos.
- Redução de pelo menos 50% no tempo de triagem inicial.
- Nota determinística: a nota gravada na candidatura não muda.
- Pelo menos 20 usuários simultâneos sem degradação.
- Pelo menos 80% dos usuários entendem a pontuação; 75% avaliam o sistema como útil.
