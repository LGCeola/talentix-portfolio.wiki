# Casos de Uso e Fluxos

## Diagrama de casos de uso

![Diagrama de casos de uso](https://raw.githubusercontent.com/LGCeola/talentix-portfolio/main/docs/imgs/Diagrama_de_caso_de_uso.jpg)

## User stories

- **Como candidato**, quero enviar meu currículo e ver quanto ele atende a uma vaga, para saber se vale a pena me candidatar e o que melhorar.
- **Como candidato**, quero entender critério a critério como minha nota foi calculada, para não depender de um retorno que nunca chega.
- **Como recrutadora**, quero definir os critérios da vaga, o peso e o nível exigido de cada um, para que a triagem siga o que importa para a empresa.
- **Como recrutadora**, quero um ranking com a justificativa de cada nota e o currículo original à mão, para decidir mais rápido sem abrir mão da decisão.
- **Como usuário**, quero editar meus dados e excluir minha conta e meus currículos, para ter controle sobre meus dados pessoais (LGPD).

## Fluxos de negócio completos

O sistema tem quatro fluxos de negócio completos, do início ao resultado final. Todos estão publicados e funcionando em produção.

### 1. Recrutador publica uma vaga

1. A recrutadora se cadastra como **recrutador** e entra no sistema.
2. Em **Nova vaga**, informa título e descrição.
3. Adiciona os critérios: nome (ex.: "Python"), tipo (habilidade, experiência ou formação) e **nível exigido** (1 a 5, com o nome de cada nível na tela, como "Aplicou em projeto").
4. Os pesos são divididos igualmente; ela pode ajustá-los à mão (o total precisa dar exatamente 100% para publicar).
5. Salva como **rascunho** ou **publica**. A tela explica o que falta quando ainda não é possível publicar.
6. Depois, pode encerrar e reabrir a vaga. Vagas com candidaturas não podem ter os critérios alterados, para não mudar notas já calculadas.

### 2. Candidato envia o currículo, simula e se candidata

1. O candidato se cadastra e entra no sistema.
2. Envia o currículo (PDF ou TXT, até 5 MB) — o texto é extraído no envio.
3. Vê as vagas abertas, com os critérios, o peso de cada um ("vale 30% da nota") e o nível exigido.
4. Ao escolher uma vaga e um currículo, vê a **compatibilidade estimada**: a nota simulada, critério a critério, com sugestões. Nada é compartilhado nessa etapa.
5. Para se candidatar, marca o **consentimento** de compartilhar o currículo com o recrutador e, com o Jev ligado, de enviar o texto anonimizado à TypeSafe.
6. A análise roda na hora e grava nota, detalhes e sugestões. O candidato acompanha a candidatura e o status (aguardando avaliação, aprovada, não selecionada) e pode desistir enquanto ela estiver em análise.

![Fluxo principal do candidato](https://raw.githubusercontent.com/LGCeola/talentix-portfolio/main/docs/imgs/Fluxo_principal_candidato.jpg)

### 3. Recrutador analisa o ranking e decide

1. No painel, a recrutadora vê suas vagas com o número de candidaturas e a média das notas.
2. Abre as candidaturas de uma vaga: os candidatos aparecem **ordenados pela nota**.
3. Em cada candidato, vê o detalhamento: nível encontrado em cada critério, evidência no texto, critérios "a revisar" e pontos obtidos.
4. Pode **baixar o currículo original** para conferir os critérios "a revisar".
5. **Aprova** ou **reprova** o candidato (ou desfaz a decisão). A decisão é sempre humana e não altera a nota nem o ranking (RN08).

![Fluxo do recrutador](https://raw.githubusercontent.com/LGCeola/talentix-portfolio/main/docs/imgs/Fluxo_alternativo_recrutador.jpg)

### 4. Usuário gerencia a própria conta (LGPD)

1. Em **Minha conta**, o usuário altera nome e e-mail (trocar o e-mail exige a senha atual).
2. Pode **excluir a conta definitivamente** confirmando a senha. Tudo é removido numa única transação: currículos (inclusive os arquivos), candidaturas e, para recrutadores, as vagas e candidaturas recebidas.

## Fluxo de navegação

![Fluxo de navegação](https://raw.githubusercontent.com/LGCeola/talentix-portfolio/main/docs/imgs/Fluxo_de_navegacao.png)
