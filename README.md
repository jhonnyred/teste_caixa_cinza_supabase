# Teste Caixa Cinza com Supabase e Postman

- **Aluno:** Giovanni Rodrigues Galli (RA 248702)
- **Disciplina:** AS406TSN1 UX/UI e Testes de Software (UniFacens, 2026/2)
- **Repositório:** https://github.com/jhonnyred/teste_caixa_cinza_supabase
- **Data de execução dos testes:** 30/11/2026

## Estrutura do repositório

```
/README.md        este documento
/postman/         collection e environment exportados do Postman
/prints/          evidências (Supabase, Postman e planilha)
/planilha/        planilha de registro dos testes (.xlsx e .csv)
```

# Introdução

Este repositório documenta testes de caixa cinza sobre a API de autenticação do Supabase. No teste caixa cinza o testador não vê o código-fonte do sistema, mas conhece parte da sua estrutura: o endpoint, o método HTTP, os headers exigidos, o formato do body e as respostas esperadas. Com esse conhecimento parcial é possível montar cenários mais precisos do que num teste caixa preta, sem depender da implementação interna.

O sistema testado foi o serviço de login por e-mail e senha (`POST /auth/v1/token?grant_type=password`) de um projeto Supabase criado especificamente para esta atividade. As requisições foram montadas e executadas no Postman Desktop.

# Objetivo da Atividade

- Configurar um ambiente de autenticação real no Supabase, com um usuário de teste.
- Entender a composição de uma requisição HTTP de autenticação (endpoint, headers, body JSON).
- Usar o Postman para organizar e executar os testes, com variáveis de ambiente e testes automáticos.
- Validar status HTTP, respostas JSON, mensagens de erro e emissão do access token.
- Registrar os testes em planilha e documentar o processo e os resultados.

# Configuração do Supabase

**Como o projeto foi criado.** Acessei o painel do Supabase (login com a conta GitHub), criei a organização **Giovanni Galli RA 248702** no plano gratuito e, dentro dela, o projeto **teste-caixa-cinza-248702** na região West US (Oregon). Ao final da criação o projeto ficou com status *Healthy* e a API disponível em `https://ayrzyjggkylcvcruyspg.supabase.co`.

**Tipo de autenticação.** Foi usada a autenticação nativa do Supabase Auth por **e-mail e senha** (provedor *Email*, que já vem habilitado). Os demais provedores (telefone, SAML, Web3 etc.) ficaram desabilitados.

**Como o usuário foi criado.** Em *Authentication → Users → Add user → Create new user* cadastrei o usuário `248702@facens.br` com senha definida manualmente e a opção **Auto Confirm User** marcada. Assim o usuário já fica confirmado e pode fazer login sem precisar abrir o e-mail de confirmação.

**Credenciais da API.** Em *Project Settings → API Keys* foram obtidos:

| Informação | Valor |
|---|---|
| API URL | `https://ayrzyjggkylcvcruyspg.supabase.co` |
| API KEY (publishable) | `sb_publishable_Vl4krZimf0fBwZkRob43Pw_0T7tq2Bn` |

A chave usada é a **publishable key**, que o próprio Supabase indica como segura para uso público (ela identifica o projeto, mas não dá acesso privilegiado). A *secret key* não foi usada nem exposta.

**Objetivo da configuração.** Ter um serviço de autenticação real, isolado e controlado, com um usuário conhecido, para que cada cenário de teste tenha um resultado esperado bem definido.

**Evidências:**

Projeto criado e painel do Supabase (a organização identifica o aluno: *Giovanni Galli RA 248702*):

![Projeto criado](prints/01_supabase_projeto_criado.png)

Autenticação por e-mail habilitada:

![Autenticação habilitada](prints/02_supabase_autenticacao_email.png)

Usuário de teste criado:

![Usuário criado](prints/03_supabase_usuario_criado.png)

Credenciais da API:

![Credenciais da API](prints/04_supabase_credenciais_api.png)

# Configuração do Postman

**Workspace.** No Postman Desktop criei o workspace **Teste Caixa Cinza - RA 248702**, separado do workspace pessoal, para concentrar só o que pertence a esta atividade.

**Collection.** A collection **Teste Caixa Cinza - Supabase Auth** reúne as requisições, uma para cada cenário (CT01 a CT06). Cada requisição tem um script na aba *Scripts → Post-response* com testes automáticos (`pm.test`) que conferem o status HTTP, o formato JSON, a presença ou ausência do token e o código de erro. O arquivo está em [`postman/Teste_Caixa_Cinza_Supabase.postman_collection.json`](postman/Teste_Caixa_Cinza_Supabase.postman_collection.json).

**Environment.** O environment **Supabase - teste-caixa-cinza-248702** guarda os dados que mudam de um ambiente para outro, para que as requisições não tenham nenhum valor fixo. Arquivo: [`postman/Supabase_teste-caixa-cinza-248702.postman_environment.json`](postman/Supabase_teste-caixa-cinza-248702.postman_environment.json).

| Variável | Descrição | Valor |
|---|---|---|
| `base_url` | URL da API do Supabase | `https://ayrzyjggkylcvcruyspg.supabase.co` |
| `api_key` | API KEY (publishable) | `sb_publishable_Vl4krZimf0fBwZkRob43Pw_0T7tq2Bn` |
| `email` | Usuário criado | `248702@facens.br` |
| `password` | Senha criada | `CaixaCinza#2026` (tipo *secret*) |
| `access_token` | Preenchida automaticamente pelo CT01 | definida em tempo de execução |

**Finalidade das variáveis.** Com as variáveis, trocar de projeto ou de usuário exige alterar só o environment, e não cada requisição. Elas também evitam erros de digitação repetida e deixam a senha mascarada na interface. O teste do CT01 grava o token recebido em `{{access_token}}`, deixando-o pronto para chamadas autenticadas.

**Como o Postman foi usado.** Cada cenário foi executado individualmente com *Send*. Para cada execução foram conferidos o status HTTP, o corpo JSON da resposta e a aba *Test Results*.

> Observação: a senha do usuário de teste aparece aqui porque pertence a um projeto criado só para esta atividade, sem nenhum dado real.

**Evidências:**

Workspace criado e organização do Postman (collection com as requisições e environment selecionado):

![Workspace e collection](prints/05_postman_workspace_collection.png)

Environment com as variáveis configuradas:

![Environment](prints/06_postman_environment.png)

# Configuração das Requisições

| Item | Valor |
|---|---|
| Endpoint | `{{base_url}}/auth/v1/token?grant_type=password` |
| Método HTTP | `POST` |
| Parâmetro de query | `grant_type=password` (login por senha) |
| Finalidade | Autenticar o usuário com e-mail e senha e obter um access token (JWT) |

### Headers

| Header | Valor | Função |
|---|---|---|
| `apikey` | `{{api_key}}` | Identifica o projeto no gateway do Supabase |
| `Authorization` | `Bearer {{api_key}}` | Credencial enviada ao gateway junto com a apikey |
| `Content-Type` | `application/json` | Informa que o body está em JSON |

Exemplo com valores:

| Header | Valor |
|---|---|
| apikey | `sb_publishable_Vl4krZimf0fBwZkRob43Pw_0T7tq2Bn` |
| Content-Type | `application/json` |

### Body JSON

Na requisição do Postman o body usa as variáveis:

```json
{
  "email": "{{email}}",
  "password": "{{password}}"
}
```

Exemplo com os valores resolvidos:

```json
{
  "email": "248702@facens.br",
  "password": "CaixaCinza#2026"
}
```

Nos cenários de erro apenas o body muda (e, no CT06, os headers de chave são removidos). Endpoint e método continuam os mesmos.

**Evidências:**

Endpoint configurado:

![Endpoint](prints/07_postman_endpoint.png)

Headers:

![Headers](prints/08_postman_headers.png)

Body JSON:

![Body JSON](prints/09_postman_body.png)

# Execução dos Testes

Foram executados os 5 cenários obrigatórios e um cenário extra (CT06), que verifica o comportamento sem a chave de API.

| Cenário | Entrada Utilizada | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|---|
| CT01 Login válido | `248702@facens.br` + senha correta | Status 200 + access token | `200 OK`, `access_token` JWT, `token_type: bearer`, `expires_in: 3600` | OK |
| CT02 Senha incorreta | `248702@facens.br` + `SenhaErrada#2026` | Erro de autenticação | `400 Bad Request`, `invalid_credentials`, "Invalid login credentials" | OK |
| CT03 Usuário inexistente | `usuario.inexistente.248702@exemplo.com` + senha | Acesso negado | `400 Bad Request`, `invalid_credentials`, "Invalid login credentials" | OK |
| CT04 Campos vazios | `email: ""`, `password: ""` | Erro de validação | `400 Bad Request`, `validation_failed`, "missing email or phone" | OK |
| CT05 Credenciais inválidas | `email-sem-arroba` + `123` | Mensagem de erro | `400 Bad Request`, `invalid_credentials`, "Invalid login credentials" | OK |
| CT06 Sem apikey (extra) | Body válido, sem `apikey` e `Authorization` | Acesso bloqueado (401) | `401 Unauthorized`, "No API key found in request" | OK |

**O que foi validado em cada execução:**

- **Status HTTP**: 200 no login válido, 400 nos erros de credencial e validação, 401 sem chave de API.
- **Resposta JSON**: todas as respostas vieram em JSON. As de erro do Auth seguem o formato `{ code, error_code, msg }`.
- **Mensagens de erro**: conferidas pelo campo `error_code` (`invalid_credentials`, `validation_failed`) e pela mensagem.
- **Access token**: emitido só no CT01. O teste confere que é um JWT (três partes separadas por ponto), que `token_type` é `bearer` e que o usuário autenticado é o do environment. Em nenhum cenário de erro foi retornado token.
- **Comportamento da autenticação**: senha errada e usuário inexistente recebem a mesma resposta, sem indicar qual dos dois falhou.

**Testes automáticos do Postman:** todos passaram (CT01 4/4, CT02 5/5, CT03 5/5, CT04 5/5, CT05 4/4, CT06 2/2).

**Erros encontrados:** nenhum cenário teve resultado diferente do esperado. Durante a análise das respostas surgiram dois pontos de atenção, descritos em *Registro dos Testes* e *Conclusão*.

**Evidências:**

CT01, login válido (status 200 e access token retornado):

![CT01](prints/10_ct01_login_valido.png)

Testes automáticos do CT01:

![Test Results](prints/16_postman_test_results.png)

CT02, senha incorreta:

![CT02](prints/11_ct02_senha_incorreta.png)

CT03, usuário inexistente:

![CT03](prints/12_ct03_usuario_inexistente.png)

CT04, campos vazios:

![CT04](prints/13_ct04_campos_vazios.png)

CT05, credenciais inválidas:

![CT05](prints/14_ct05_credenciais_invalidas.png)

CT06, requisição sem apikey:

![CT06](prints/15_ct06_sem_apikey.png)

# Registro dos Testes

**Como os testes foram registrados.** Depois de cada execução no Postman, os dados reais da resposta (status, tempo, `error_code`, mensagem e resultado dos testes automáticos) foram lançados na planilha [`planilha/registro_testes.xlsx`](planilha/registro_testes.xlsx), também disponível em [`.csv`](planilha/registro_testes.csv). Cada linha tem: ID do teste, cenário, entrada, resultado esperado, resultado obtido, status (Sucesso/Falha) e observações.

**Importância da documentação.** O registro permite que outra pessoa repita exatamente o mesmo teste e compare o resultado, serve de base para testes de regressão (se uma atualização do Supabase mudar o comportamento, a diferença aparece na comparação com a planilha) e transforma impressões soltas em evidência rastreável.

**Falhas identificadas.** Todos os cenários terminaram com status *Sucesso*, ou seja, a API se comportou como esperado. Os pontos de melhoria anotados na coluna *Observações* foram:

- **CT04:** com e-mail e senha vazios, a mensagem é só "missing email or phone". Ela não avisa que a senha também está vazia, então o usuário só descobre o segundo erro numa nova tentativa.
- **CT05:** um e-mail sem `@` não é rejeitado como erro de formato. Ele cai no mesmo `invalid_credentials` de uma senha errada, e a aplicação cliente precisa validar o formato antes de chamar a API.

**Exemplos de registros:**

| ID do teste | Cenário | Entrada | Resultado esperado | Resultado obtido | Status | Observações |
|---|---|---|---|---|---|---|
| CT01 | Login válido | `248702@facens.br` / senha correta | Status 200 + access_token | 200 OK (1,63 s), access_token JWT, testes 4/4 | Sucesso | Token salvo em `{{access_token}}` |
| CT03 | Usuário inexistente | `usuario.inexistente.248702@exemplo.com` | Acesso negado | 400, `invalid_credentials`, testes 5/5 | Sucesso | Resposta igual ao CT02, não revela se o e-mail existe |
| CT05 | Credenciais inválidas | `email-sem-arroba` / `123` | Mensagem de erro | 400, `invalid_credentials`, testes 4/4 | Sucesso | Formato do e-mail não é validado |

**Evidência (planilha preenchida):**

![Planilha de testes](prints/17_planilha_registro_testes.png)

# Resultados Obtidos

| Indicador | Resultado |
|---|---|
| Cenários executados | 6 (5 obrigatórios + 1 extra) |
| Cenários com resultado igual ao esperado | 6 de 6 |
| Testes automáticos (`pm.test`) | 25 de 25 aprovados |
| Access token emitido | Só no login válido (CT01) |
| Tempo de resposta | de 59 ms (CT06) a 1,63 s (CT01) |

Resumo do comportamento observado:

- O login com credenciais corretas devolve um JWT com validade de 1 hora (`expires_in: 3600`) e um `refresh_token`.
- Credenciais erradas, de usuário existente ou não, recebem sempre `400 invalid_credentials`, sem token.
- Campos vazios são barrados por validação (`validation_failed`) antes da verificação de senha.
- Sem a `apikey`, o gateway responde `401` e a requisição nem chega ao serviço de autenticação.

# Conclusão

**Os testes foram executados corretamente?** Sim. Os seis cenários foram executados no Postman Desktop contra o projeto real do Supabase, e todos os 25 testes automáticos passaram. As evidências deste repositório são os prints dessas execuções.

**A autenticação funcionou?** Sim. O usuário válido recebeu o access token, e todas as tentativas inválidas foram recusadas com o código e a mensagem adequados, sem emissão de token.

**Dificuldades encontradas.**
- Na primeira tentativa, a pasta `postman/` foi aberta no Postman pelo *Open Folder*, que ativa o *Local Mode* e pede para converter os arquivos para YAML. O correto era usar *Import* no modo Cloud.
- O Supabase está migrando das chaves *legacy* (`anon`/`service_role`) para as chaves *publishable*/*secret*. Foi preciso entender que a publishable key substitui a antiga `anon` e pode ser enviada nos headers `apikey` e `Authorization`.

**Falhas identificadas.** Não houve falha funcional. Os pontos de atenção foram a mensagem incompleta para campos vazios (CT04) e a ausência de validação de formato do e-mail (CT05).

**Melhorias possíveis.**
- Validar o formato do e-mail e o preenchimento dos campos na aplicação cliente, antes de chamar a API, com mensagens específicas para cada campo.
- Configurar *rate limiting* e CAPTCHA (*Attack Protection* no Supabase) para dificultar ataques de força bruta no endpoint de login.
- Exigir senhas mais fortes e habilitar MFA para contas sensíveis.
- Rodar a collection automaticamente (Postman Collection Runner ou Newman em CI) a cada mudança, como teste de regressão.

**Importância dos testes caixa cinza em APIs.** Conhecer o contrato da API (endpoint, headers, formato do body e códigos de resposta) permite escolher entradas que exercitam exatamente as regras importantes, como credencial errada, campo vazio e ausência de chave, e verificar não só *se* o sistema recusa, mas *como* recusa. Foi esse olhar que revelou, por exemplo, que a API não permite descobrir quais e-mails estão cadastrados (CT02 e CT03 iguais), um detalhe de segurança que um teste puramente caixa preta dificilmente avaliaria. Ao mesmo tempo, o teste continua independente do código interno, então serve para validar qualquer serviço que siga o mesmo contrato.
