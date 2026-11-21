# Segurança e LGPD

Seção 6 do [RFC](https://github.com/LGCeola/talentix-portfolio/blob/main/docs/RFC.md).

## Aplicação

- **Autenticação:** JWT assinado; senhas guardadas com **hash Argon2**, nunca em texto.
- **Autorização por perfil:** candidatos só acessam os próprios currículos e candidaturas; recrutadores só as próprias vagas e as candidaturas recebidas. Acesso a recurso de outra pessoa responde `404`, sem revelar que ele existe.
- **Validação de entradas:** contratos Pydantic em todas as rotas (tamanhos, formatos, faixas), práticas OWASP contra injeção (consultas parametrizadas pelo SQLAlchemy).
- **Upload seguro:** só PDF ou TXT, até 5 MB; o nome do arquivo é gerado pelo servidor; o download do currículo vai com `Cache-Control: no-store` e `X-Content-Type-Options: nosniff`.
- **Cabeçalhos no Nginx:** `X-Content-Type-Options`, `X-Frame-Options: DENY`, `Referrer-Policy`.

## Infraestrutura

- **HTTPS obrigatório:** acesso por `http://` é redirecionado para `https://`.
- **Rede:** só o frontend é público. A API tem endereço interno; o PostgreSQL aceita só conexões vindas da Azure, por TLS, com usuário próprio de cada ambiente.
- **Sem senhas no código nem no GitHub:** segredos (URL do banco, chave JWT, chave do Jev) ficam nos *secrets* dos contêineres; o GitHub entra na Azure por OIDC; a API acessa o armazenamento pela identidade gerenciada.
- **Currículos:** armazenamento sem acesso público, **sem chaves de acesso** e **criptografado em repouso em duas camadas**.
- **Contêineres sem root**; dependências conferidas por hash; análise de segurança do código, Dockerfiles e infraestrutura no SonarQube Cloud.

## Privacidade (LGPD)

- **Finalidade:** os dados são usados só para análise de currículos e gestão de processos seletivos.
- **Consentimento:** o currículo só é compartilhado com o recrutador depois de o candidato autorizar, na candidatura; o momento do aceite é registrado.
- **Dados no Brasil:** banco e arquivos ficam na região Brazil South.
- **Direito ao esquecimento:** o usuário exclui a conta e **todos** os dados (cadastro, currículos e arquivos, candidaturas e análises) numa única ação.
- **Transparência e decisão humana:** a nota é explicada critério a critério e nenhuma decisão é automática (RN08).

### Análise por terceiro (Jev / TypeSafe)

- Com a autorização do candidato, o texto do currículo e os critérios da vaga são enviados à **TypeSafe, nos Estados Unidos**, para estimar o nível em cada critério.
- **Antes do envio**, o sistema remove nome, e-mail, telefone, CPF, CEP, links de perfil e datas completas. A remoção é por padrões e pode não alcançar outros dados escritos no currículo.
- O **prazo de retenção** da TypeSafe ainda está **a confirmar**. Por isso, a tela de envio avisa que o Talentix é um projeto acadêmico em testes e pede **apenas currículos fictícios**.
- O envio pode ser desligado a qualquer momento pela configuração `JEV_ENABLED`; a análise passa a usar só a busca por termos.
