# Algoritmo de Análise

O coração do Talentix é um **algoritmo próprio e explícito** (`apps/backend/algorithm/`). O modelo externo só estima o nível do candidato em cada critério; **quem define os pesos e calcula a nota é o algoritmo**.

## Fórmula da nota

Cada critério da vaga tem um **peso** (percentual da nota, somando 100%) e um **nível exigido** (1 a 5). A nota vai de 0 a 100:

```
pontos do critério = peso × mínimo(nível do candidato ÷ nível exigido, 1)
nota = soma dos pontos de todos os critérios
```

Quem passa do nível exigido não ganha pontos extras. Critérios não encontrados ou "a revisar" não pontuam.

**Exemplo:** vaga com Python (peso 60, exige nível 4) e SQL (peso 40, exige nível 3). Um candidato com Python nível 2 e SQL nível 3 tira `60 × 2/4 + 40 × 3/3 = 30 + 40 = 70`.

## Níveis

| Nível | Habilidade e experiência | Formação |
| --- | --- | --- |
| 0 | Não encontrado | Não encontrado |
| 1 | Citado no currículo | Curso livre ou técnico (ou graduação trancada) |
| 2 | Estudou (curso ou disciplina) | Graduação em andamento |
| 3 | Aplicou em projeto | Graduação concluída |
| 4 | Uso profissional | Pós-graduação |
| 5 | Referência (liderou, ensinou, responsável técnico) | Mestrado ou doutorado |

## Etapas

1. **Extração** (`parser.py`): texto do PDF ou TXT, normalizado.
2. **Busca por termos** (`keyword_matcher.py`): procura o nome do critério ignorando maiúsculas e acentos e guarda o trecho como evidência. É sempre determinística.
3. **Anonimização** (`anonymizer.py`): antes de sair do sistema, o texto perde nome, e-mail, telefone, CPF, CEP, links de perfil e datas completas.
4. **Estimativa de nível** (`integrations/jev.py`): uma pergunta do tipo *Score* por critério ao Jev, com a escala de níveis acima; volta o nível mais provável (0 a 5) e a confiança.
5. **Cálculo** (`score_calculator.py`) e **sugestões** (`report_generator.py`): para critérios ausentes ou abaixo do nível exigido.

## Regras de segurança da nota

- **Confiança baixa:** resposta com confiança abaixo de **0,7** deixa o critério **"a revisar"** (não pontua). O valor foi calibrado com currículos fictícios: em 0,7, nenhuma resposta errada pontuou.
- **Conflito:** se a busca acha o termo e o modelo diz nível 0 (ex.: "não tenho experiência com Python"), o critério fica **"a revisar"**.
- **Modelo indisponível:** se o Jev falhar ou estiver desligado, a análise usa só a busca: cada critério encontrado vale o peso inteiro, e a tela avisa que a análise foi apenas por termos.
- **Determinismo (RNF07):** a nota é calculada uma vez, na candidatura, e gravada com a versão do algoritmo (`algorithm_version = 3`) e do modelo. Ela não muda depois.
- **Decisão humana (RN08):** o recrutador vê os critérios "a revisar", pode baixar o currículo original e decide. O sistema nunca aprova nem reprova.

## Avaliação do modelo

`apps/backend/evaluation/compare_levels.py` mede se o Jev acerta o nível em 25 currículos fictícios rotulados pela equipe (`levels.json`). Resultado: 100% de acerto no conjunto simples e cerca de 96% no conjunto difícil.

## Limitações conhecidas

- A busca só reconhece o termo exato (sem sinônimos) e não entende negação; por isso existe a regra de conflito.
- Habilidades autodeclaradas em listas (ex.: "Python (Intermediário)") tendem a receber nível 1 ("citado"), pois não há evidência de uso.
- **Trabalho futuro:** o recrutador confirmar o nível de um critério "a revisar" para somar pontos, com registro de autor e data, e considerar a data da experiência.
