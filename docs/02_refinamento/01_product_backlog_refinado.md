# ETAPA 2: BACKLOG DO PRODUTO REFINADO — DESPERRENGUE

> **Projeto / Produto:** **Desperrengue** — Marketplace Mobile de Serviços Residenciais Verificados  
> **Disciplina:** Requisitos de Software — **Prof.** Luiz Gomes (Grupo 14 — Etapa 1: Descoberta · Etapa 2: Refinamento · Etapa 3: Análise de Sistemas)  
> **Alunos:** Wagner Oliveira, Washington Freitas, Gabriel de Araújo  
> **Autor:** Wagner Oliveira Claudiano ([@WagnerxOliveira](https://github.com/WagnerxOliveira))  
> **Repositório Oficial:** [`https://github.com/WagnerxOliveira/desperrengue-requisitos`](https://github.com/WagnerxOliveira/desperrengue-requisitos)  
> **Artefato:** `docs/02_refinamento/01_product_backlog_refinado.md`  
> **Referenciais Normativos:** IEEE 29148:2018 · ISO/IEC 25010:2011 · Padrão Connextra · BDD/Gherkin · INVEST · Planning Poker (Fibonacci)

---

## 1. Artefatos da Etapa 1

Consulte os seguintes artefatos da etapa anterior para alinhar o contexto estratégico, os perfis de usuários e as regras de negócio que fundamentam esta etapa:

| Artefato | Localização | Propósito |
| :---- | :---- | :---- |
| **Visão do Produto** | [`../01_descoberta/01_visao_do_produto.md`](../01_descoberta/01_visao_do_produto.md) | Estabelece o problema oficial registrado, proposta de valor bilateral, matriz competitiva, KPIs (`OBJ-01`..`OBJ-05`) e fronteiras de escopo |
| **Personas** | [`../01_descoberta/02_personas.md`](../01_descoberta/02_personas.md) | Define os públicos-alvo (`P1` Ana Lima, `P2` Roberto Mendes, `P3` Carlos Souza e `P4` Mariana Costa), dores, hábitos e critérios de confiança |
| **Product Backlog (v1)** | [`../01_descoberta/03_product_backlog.md`](../01_descoberta/03_product_backlog.md) | Lista os épicos (`EP-01`..`EP-05`), funcionalidades (`FN-01`..`FN-14`), regras de negócio (`RN-01`..`RN-15`), `RNF-01`..`RNF-10` e priorização MoSCoW |

---

## 2. BACKLOG DO PRODUTO REFINADO

> **Esta tabela consolida todas as histórias de usuário do MVP (`HU-001` a `HU-028`)**, resultantes do desdobramento disciplinado das **7 Funcionalidades `MUST` (`FN-01` a `FN-07`)**, priorizadas por sequência acíclica de desenvolvimento e totalizando **114 Story Points** e **112 cenários BDD/Gherkin**.

### 2.1. Legenda de prioridade da tabela

- 🔴 **CRÍTICA**: Essencial para o MVP; sem ela o produto não funciona com segurança transacional, documental ou probatória.
- 🟠 **ALTA**: Muito importante; afeta significativamente a experiência de decisão, a transparência ou a reputação mútua.
- 🟡 **MÉDIA**: Importante; agrega valor complementar relevante à proteção de privacidade e previsibilidade financeira.
- 🟢 **BAIXA**: Implementar se houver capacidade na sprint; conveniência operacional de baixo esforço dentro do MVP.

> **Calibração Planning Poker (Escala Fibonacci — zero histórias de `13 SP`):**  
> `1 SP` ≈ 0,5 dia ideal · `2 SP` ≈ 1,0 dia · `3 SP` ≈ 1,5 dia · `5 SP` ≈ 2,5 dias · `8 SP` ≈ 3,0 dias (teto máximo admitido no refinamento; épicos e histórias maiores foram fatiados verticalmente para atender ao critério **Small** do INVEST).

### 2.2. Tabela Consolidada

| ID | Funcionalidade | História de Usuário (Connextra) | Prioridade | Estimativa | Status |
| :---- | :---- | :---- | :---- | :----: | :---- |
| **HU-001** | [`FN-01`](#fn-01-cadastro-autenticação-otp-e-conta-multi-modo) | Como uma cliente residencial (Ana Lima — P1), eu quero criar minha conta com nome completo, CPF, data de nascimento, e-mail, celular e senha forte validada por código OTP de 6 dígitos, para que eu acesse o Desperrengue com identidade verificada e segura. | 🔴 CRÍTICA | 3 | ⬜ Não iniciado |
| **HU-002** | [`FN-01`](#fn-01-cadastro-autenticação-otp-e-conta-multi-modo) | Como um profissional autônomo (Roberto Mendes — P2), eu quero autenticar-me no aplicativo mantendo sessão segura entre aberturas e proteção contra tentativas abusivas de acesso, para que eu acompanhe convites e serviços com rapidez e segurança. | 🔴 CRÍTICA | 3 | ⬜ Não iniciado |
| **HU-003** | [`FN-01`](#fn-01-cadastro-autenticação-otp-e-conta-multi-modo) | Como um usuário dual (Carlos Souza — P3), eu quero alternar entre os modos Cliente e Profissional na mesma conta única com bloqueio automático contra autocontratação, para que eu oferte serviços de pintura e contrate outros reparos sem duplicar cadastros nem gerar conflito de interesses. | 🔴 CRÍTICA | 5 | ⬜ Não iniciado |
| **HU-004** | [`FN-01`](#fn-01-cadastro-autenticação-otp-e-conta-multi-modo) | Como uma cliente residencial (Ana Lima — P1), eu quero cadastrar meu endereço residencial com preenchimento por CEP e sigilo prévio de complemento antes da contratação, para que os prestadores estimem deslocamento sem expor prematuramente os dados exatos do meu apartamento. | 🟡 MÉDIA | 2 | ⬜ Não iniciado |
| **HU-005** | [`FN-02`](#fn-02-verificação-rigorosa-de-identidade-e-registro-profissional-kyc) | Como um profissional autônomo (Roberto Mendes — P2), eu quero enviar a frente e o verso legíveis do meu documento oficial de identidade, capturar uma selfie de confirmação facial e aceitar integralmente os Termos de Prestação de Serviços, para que minha identidade civil seja verificada com segurança. | 🔴 CRÍTICA | 5 | ⬜ Não iniciado |
| **HU-006** | [`FN-02`](#fn-02-verificação-rigorosa-de-identidade-e-registro-profissional-kyc) | Como um profissional autônomo (Roberto Mendes — P2), eu quero informar e comprovar meu registro profissional técnico (CREA, CFT e NR-10) ou CNPJ/MEI conforme as categorias selecionadas, para que minha qualificação formal seja validada e exibida como selo verificado aos clientes. | 🔴 CRÍTICA | 5 | ⬜ Não iniciado |
| **HU-007** | [`FN-02`](#fn-02-verificação-rigorosa-de-identidade-e-registro-profissional-kyc) | Como uma analista de operações, KYC e mediação (Mariana Costa — P4), eu quero auditar os dossiês de verificação submetidos aprovando credenciais válidas ou reprovando itens específicos com motivo fundamentado, para que somente prestadores idôneos e habilitados operem na plataforma. | 🔴 CRÍTICA | 5 | ⬜ Não iniciado |
| **HU-008** | [`FN-02`](#fn-02-verificação-rigorosa-de-identidade-e-registro-profissional-kyc) | Como um usuário dual (Carlos Souza — P3), eu quero acompanhar em tempo real o status da minha verificação KYC e reenviar apenas o documento reprovado após notificação, para que eu ative meu perfil profissional de pintor sem refazer etapas já validadas. | 🟠 ALTA | 3 | ⬜ Não iniciado |
| **HU-009** | [`FN-03`](#fn-03-solicitação-estruturada-de-serviço-residencial) | Como uma cliente residencial (Ana Lima — P1), eu quero criar uma solicitação de serviço em etapas informando categoria, descrição detalhada do reparo, até 4 fotos do problema e endereço com rascunho automático, para que os profissionais compreendam a demanda sem cobrar visita de orçamento. | 🔴 CRÍTICA | 5 | ⬜ Não iniciado |
| **HU-010** | [`FN-03`](#fn-03-solicitação-estruturada-de-serviço-residencial) | Como uma cliente residencial (Ana Lima — P1), eu quero escolher entre serviço Agendado (com convite direto de 2h ou abertura para até 3 orçamentos) e Emergência (com radar imediato de 5 minutos), para que eu resolva tanto manutenções planejadas quanto urgências domésticas. | 🔴 CRÍTICA | 5 | ⬜ Não iniciado |
| **HU-011** | [`FN-03`](#fn-03-solicitação-estruturada-de-serviço-residencial) | Como um profissional autônomo (Roberto Mendes — P2), eu quero buscar demandas compatíveis com minha especialidade verificada e receber alertas em tempo real de convites diretos e emergências com contagem regressiva, para que eu aproveite oportunidades reais na minha região. | 🟠 ALTA | 3 | ⬜ Não iniciado |
| **HU-012** | [`FN-03`](#fn-03-solicitação-estruturada-de-serviço-residencial) | Como um usuário dual (Carlos Souza — P3), eu quero inspecionar o perfil público verificado dos prestadores e cancelar sem custos uma solicitação aberta antes do pagamento em custódia, para que eu contrate um encanador qualificado com flexibilidade e sem risco de autoatendimento. | 🟢 BAIXA | 2 | ⬜ Não iniciado |
| **HU-013** | [`FN-04`](#fn-04-envio-de-orçamentos-gratuitos-transparência-de-comissão-e-aceite-atômico) | Como um profissional autônomo (Roberto Mendes — P2), eu quero enviar gratuitamente um orçamento único por demanda visualizando ao vivo a comissão de 12% e o valor líquido de 88% que receberei, para que eu precifique meu serviço com total transparência e sem pagar por anúncios. | 🔴 CRÍTICA | 5 | ⬜ Não iniciado |
| **HU-014** | [`FN-04`](#fn-04-envio-de-orçamentos-gratuitos-transparência-de-comissão-e-aceite-atômico) | Como uma cliente residencial (Ana Lima — P1), eu quero comparar lado a lado até 3 orçamentos gratuitos recebidos analisando preço fechado, registro profissional verificado e reputação de cada prestador, para que eu escolha a proposta mais confiável sem sofrer cobranças abusivas. | 🟠 ALTA | 3 | ⬜ Não iniciado |
| **HU-015** | [`FN-04`](#fn-04-envio-de-orçamentos-gratuitos-transparência-de-comissão-e-aceite-atômico) | Como um usuário dual no modo cliente (Carlos Souza — P3), eu quero aceitar atomicamente um orçamento encerrando automaticamente as demais propostas concorrentes e abrindo a reserva de 30 minutos para pagamento, para que a contratação seja exclusiva e livre de duplicidade. | 🔴 CRÍTICA | 5 | ⬜ Não iniciado |
| **HU-016** | [`FN-05`](#fn-05-carteira-digital-recarga-via-pix-e-custódia-financeira-escrow) | Como uma cliente residencial (Ana Lima — P1), eu quero consultar o saldo da minha carteira digital e recarregá-la via Pix com QR Code, código copia-e-cola e confirmação simulada em sandbox, para que eu disponha de fundos imediatos para contratar reparos com segurança. | 🔴 CRÍTICA | 3 | ⬜ Não iniciado |
| **HU-017** | [`FN-05`](#fn-05-carteira-digital-recarga-via-pix-e-custódia-financeira-escrow) | Como uma cliente residencial (Ana Lima — P1), eu quero pagar o orçamento aceito ou a solicitação de emergência debitando minha carteira e retendo 100% do valor em custódia até a validação do PIN, para que meu dinheiro fique protegido contra serviços incompletos ou abandono. | 🔴 CRÍTICA | 5 | ⬜ Não iniciado |
| **HU-018** | [`FN-05`](#fn-05-carteira-digital-recarga-via-pix-e-custódia-financeira-escrow) | Como um profissional autônomo (Roberto Mendes — P2), eu quero visualizar o valor garantido em custódia antes de sair para o atendimento e receber automaticamente 88% líquidos na minha carteira disponível após a validação do PIN, para que eu trabalhe com risco zero de inadimplência. | 🔴 CRÍTICA | 5 | ⬜ Não iniciado |
| **HU-019** | [`FN-05`](#fn-05-carteira-digital-recarga-via-pix-e-custódia-financeira-escrow) | Como um usuário dual (Carlos Souza — P3), eu quero que cancelamentos de pedidos pagos ou emergências expiradas apliquem automaticamente estorno integral (≥ 6h, recusa em 5 min ou no-show) ou compensação de 20% (< 6h), para que ambos os lados tenham previsibilidade financeira justa. | 🟡 MÉDIA | 3 | ⬜ Não iniciado |
| **HU-020** | [`FN-06`](#fn-06-acompanhamento-da-execução-evidências-fotográficas-e-liberação-por-pin) | Como uma cliente residencial (Ana Lima — P1), eu quero acompanhar em tempo real a linha do tempo do meu pedido (aguardando orçamento, aceito, pago em custódia, em andamento e concluído) e o aceite imediato de emergências em até 5 minutos, para que eu saiba exatamente em que etapa está o atendimento. | 🟠 ALTA | 3 | ⬜ Não iniciado |
| **HU-021** | [`FN-06`](#fn-06-acompanhamento-da-execução-evidências-fotográficas-e-liberação-por-pin) | Como um profissional autônomo (Roberto Mendes — P2), eu quero registrar e anexar obrigatoriamente 4 evidências fotográficas da execução concluída com salvamento resiliente antes da liberação do teclado de PIN, para que a qualidade técnica da entrega fique comprovada. | 🔴 CRÍTICA | 5 | ⬜ Não iniciado |
| **HU-022** | [`FN-06`](#fn-06-acompanhamento-da-execução-evidências-fotográficas-e-liberação-por-pin) | Como um profissional autônomo (Roberto Mendes — P2), eu quero inserir no teclado numérico o PIN de presença de 6 dígitos informado pelo cliente com limite persistido de 5 tentativas no servidor, para que o serviço seja concluído presencialmente e meu pagamento em custódia seja liberado. | 🔴 CRÍTICA | 5 | ⬜ Não iniciado |
| **HU-023** | [`FN-06`](#fn-06-acompanhamento-da-execução-evidências-fotográficas-e-liberação-por-pin) | Como uma cliente residencial (Ana Lima — P1), eu quero inspecionar as 4 evidências fotográficas anexadas pelo prestador antes de visualizar na minha tela o código PIN de presença para informá-lo, para que eu só autorize a liberação da custódia após conferir o serviço pronto. | 🟡 MÉDIA | 2 | ⬜ Não iniciado |
| **HU-024** | [`FN-07`](#fn-07-reputação-mútua-em-duplo-cego-e-mediação-estruturada-de-disputas) | Como uma cliente residencial (Ana Lima — P1), eu quero avaliar o profissional após a conclusão do serviço atribuindo de 1 a 5 estrelas, etiquetas dinâmicas de contexto e comentário descritivo, para que eu reconheça bons prestadores e ajude outros moradores a contratar com confiança. | 🟠 ALTA | 3 | ⬜ Não iniciado |
| **HU-025** | [`FN-07`](#fn-07-reputação-mútua-em-duplo-cego-e-mediação-estruturada-de-disputas) | Como um profissional autônomo (Roberto Mendes — P2), eu quero avaliar o cliente após o serviço com nota de 1 a 5 estrelas, 5 critérios objetivos de convivência e relato opcional, para que outros prestadores conheçam a reputação de respeito e pontualidade do contratante. | 🟠 ALTA | 3 | ⬜ Não iniciado |
| **HU-026** | [`FN-07`](#fn-07-reputação-mútua-em-duplo-cego-e-mediação-estruturada-de-disputas) | Como um usuário dual (Carlos Souza — P3), eu quero que as avaliações de cliente e profissional permaneçam ocultas em duplo-cego até que ambos enviem suas notas ou se completem 48 horas, para que a reputação mútua seja sincera e livre de retaliações. | 🟠 ALTA | 5 | ⬜ Não iniciado |
| **HU-027** | [`FN-07`](#fn-07-reputação-mútua-em-duplo-cego-e-mediação-estruturada-de-disputas) | Como uma cliente residencial (Ana Lima — P1), eu quero relatar um problema abrindo chamado estruturado de disputa com motivo, fotos probatórias e congelamento imediato da custódia durante a execução ou em até 24 horas em pedidos não quitados por PIN, para que falhas graves sejam mediadas com garantia financeira. | 🔴 CRÍTICA | 5 | ⬜ Não iniciado |
| **HU-028** | [`FN-07`](#fn-07-reputação-mútua-em-duplo-cego-e-mediação-estruturada-de-disputas) | Como uma analista de operações, KYC e mediação (Mariana Costa — P4), eu quero instruir e julgar disputas analisando as 4 evidências fotográficas, a linha do tempo, o contraditório de 24h e os logs de tentativas de PIN para executar liberação, estorno ou partilha proporcional da custódia, para que conflitos sejam resolvidos com imparcialidade e lastro probatório. | 🔴 CRÍTICA | 8 | ⬜ Não iniciado |

---

## 2.3. ESPECIFICAÇÃO DETALHADA DAS HISTÓRIAS DE USUÁRIO

### FN-01: Cadastro, Autenticação OTP e Conta Multi-Modo

> **Valor de Negócio:** Garante a identificação civil única por CPF/CNPJ (`RN-01`), viabiliza a operação unificada de usuários duais nos modos Cliente e Profissional com trava anti-autocontratação (`RN-05`) e protege o endereço exato do morador antes da custódia (`RN-10`), sustentando os objetivos `OBJ-01` e `OBJ-04`.

#### HU-001: Cadastro individual validado por código OTP de 6 dígitos

**Descrição (Padrão Connextra):**

```text
Como uma cliente residencial (Ana Lima — P1),
eu quero criar minha conta com nome completo, CPF, data de nascimento, e-mail, celular e senha forte validada por código OTP de 6 dígitos,
para que eu acesse o Desperrengue com identidade verificada e segura.
```

**Dependências:**

- [x] Nenhuma (história independente)
- [ ] Depende de: —

**Rastreabilidade:** `OBJ-01` · `RN-01` · `RNF-01`, `RNF-02`, `RNF-06`, `RNF-07`, `RNF-08`, `RNF-10`

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** 🔴 CRÍTICA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Cadastro de conta com confirmação por código OTP

  Cenário 1: Cadastro concluído com dados válidos e confirmação OTP dentro do prazo [Sucesso]
    Dado que a visitante Ana Lima está na tela "Criar Conta" do Desperrengue
    E o CPF "348.912.508-87" e o e-mail "ana.lima@email.com" não possuem cadastro prévio
    Quando ela preenche os campos obrigatórios:
      | Campo                | Valor               |
      | Nome Completo        | Ana Carolina Lima   |
      | CPF                  | 348.912.508-87      |
      | Data de Nascimento   | 18/04/1992          |
      | E-mail               | ana.lima@email.com  |
      | Celular              | (11) 98742-3109     |
      | Senha                | Desperrengue@2026   |
      | Confirmação de Senha | Desperrengue@2026   |
    E aciona o botão "Criar Conta" e insere o código OTP "739148" em até 10 minutos
    Então o sistema valida os dígitos verificadores do CPF e a maioridade civil (RN-01)
    E armazena a senha com hash criptográfico forte sob conexão TLS 1.3 (RNF-01)
    E ativa a conta exibindo a mensagem "Conta verificada com sucesso!"

  Cenário 2: Bloqueio de cadastro com CPF ou e-mail já registrado na plataforma [Regra RN-01]
    Dado que o CPF "348.912.508-87" já pertence a uma conta ativa na plataforma
    Quando um visitante submete o formulário de registro informando o CPF "348.912.508-87"
    Então o sistema impede a criação de cadastro duplicado (RN-01)
    E exibe a mensagem "Já existe uma conta vinculada a este CPF ou e-mail."
    E mantém o visitante na tela de registro com opção de recuperação de acesso

  Cenário 3: Rejeição de cadastro com CPF inválido no módulo-11 ou menor de 18 anos [Validação RN-01]
    Dado que um visitante preenche o formulário na tela "Criar Conta"
    Quando ele informa data de nascimento "15/06/2011" com idade inferior a 18 anos completos ou dígitos verificadores de CPF incompatíveis com o cálculo módulo-11
    E aciona o botão "Criar Conta"
    Então o sistema rejeita a submissão conforme as regras de integridade cadastral e maioridade civil (RN-01)
    E exibe a mensagem "Informe um CPF válido e comprove idade mínima de 18 anos completos."
    E nenhum código OTP é disparado

  Cenário 4: Tentativa de ativação com código OTP expirado e reenvio controlado [Exceção RNF-02]
    Dado que Ana Lima recebeu um código OTP de 6 dígitos há 11 minutos
    Quando ela digita o código expirado e aciona "Confirmar Código OTP"
    Então o sistema recusa a validação por expiração do prazo de 10 minutos (RNF-02)
    E exibe a mensagem "Código expirado. Solicite um novo código."
    E habilita o botão "Reenviar Código" invalidando imediatamente o código anterior após 60 segundos
```

---

#### HU-002: Autenticação segura com persistência de sessão e bloqueio anti-abuso

**Descrição (Padrão Connextra):**

```text
Como um profissional autônomo (Roberto Mendes — P2),
eu quero autenticar-me no aplicativo mantendo sessão segura entre aberturas e proteção contra tentativas abusivas de acesso,
para que eu acompanhe convites e serviços com rapidez e segurança.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: `HU-001`

**Rastreabilidade:** `OBJ-01` · `RN-01` · `RNF-01`, `RNF-02`, `RNF-07`, `RNF-08`

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** 🔴 CRÍTICA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Autenticação e persistência segura de sessão

  Cenário 1: Login válido com armazenamento seguro de sessão entre aberturas [Sucesso]
    Dado que Roberto Mendes possui conta única ativa (CPF "274.615.838-83" — RN-01) vinculada ao e-mail "roberto.mendes@email.com"
    Quando ele informa credenciais válidas na tela "Entrar":
      | Campo  | Valor                     |
      | E-mail | roberto.mendes@email.com  |
      | Senha  | Eletrica@2026!            |
    E aciona o botão "Entrar"
    Então o sistema autentica o titular único sob TLS 1.3 (RN-01, RNF-01)
    E persiste o token de sessão no cofre criptografado nativo do dispositivo (RNF-02)
    E restaura automaticamente o último modo utilizado nas aberturas seguintes

  Cenário 2: Encerramento explícito de sessão no logout [Validação RNF-02]
    Dado que Roberto Mendes está autenticado no aplicativo
    Quando ele acessa "Perfil" e aciona o botão "Sair da Conta"
    Então o sistema revoga o token de sessão ativo no servidor e limpa o cofre local
    E redireciona o usuário imediatamente para a tela "Entrar"

  Cenário 3: Bloqueio temporário após 5 tentativas consecutivas de senha inválida [Regra RNF-02]
    Dado que a conta "roberto.mendes@email.com" acumulou 4 falhas seguidas de senha
    Quando uma 5ª tentativa consecutiva com senha incorreta é submetida
    Então o sistema aplica bloqueio temporário de autenticação por 15 minutos (RNF-02)
    E exibe a mensagem "Acesso temporariamente bloqueado por 15 minutos após 5 tentativas inválidas."

  Cenário 4: Recuperação limpa diante de token de sessão expirado ou corrompido [Exceção RNF-02]
    Dado que o aplicativo é aberto com um token de sessão local expirado ou corrompido
    Quando o sistema valida a integridade da sessão na inicialização
    Então o sistema descarta com segurança o cache inválido sem encerrar abruptamente o aplicativo
    E solicita nova autenticação exibindo "Sua sessão expirou. Faça login novamente."
```

---

#### HU-003: Seleção e alternância de conta multi-modo com trava anti-autocontratação

**Descrição (Padrão Connextra):**

```text
Como um usuário dual (Carlos Souza — P3),
eu quero alternar entre os modos Cliente e Profissional na mesma conta única com bloqueio automático contra autocontratação,
para que eu oferte serviços de pintura e contrate outros reparos sem duplicar cadastros nem gerar conflito de interesses.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: `HU-002`

**Rastreabilidade:** `OBJ-01`, `OBJ-04` · `RN-01`, `RN-05` · `RNF-02`, `RNF-03`, `RNF-07`, `RNF-10`

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** 🔴 CRÍTICA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Alternância de conta multi-modo e trava anti-autocontratação

  Cenário 1: Alternância instantânea entre modo Cliente e modo Profissional sem novo login [Sucesso]
    Dado que Carlos Souza possui conta única autenticada no modo "Cliente" (RN-01):
      | Campo             | Valor                |
      | CPF Titular Único | 419.527.368-46       |
      | CNPJ MEI Vinculado| 38.614.920/0001-72   |
      | Modo Inicial      | Cliente              |
      | Modo Destino      | Profissional         |
    Quando ele acessa o seletor de contexto e aciona "Alternar para Modo Profissional"
    Então o sistema altera imediatamente o cabeçalho e a identidade visual para "Modo Profissional Ativo" (RN-05, RNF-07)
    E exibe os indicadores do perfil profissional sem exigir nova digitação de senha (RNF-02)
    E memoriza "Profissional" como modo padrão para a próxima abertura

  Cenário 2: Exibição de etiqueta informativa ao visualizar o próprio perfil na busca [Regra RN-05]
    Dado que Carlos Souza está navegando no modo "Cliente" pesquisando prestadores de pintura em Campinas
    Quando seu próprio perfil profissional aparece na listagem de resultados
    Então o cartão exibe a etiqueta destacada "Você — Visão do Cliente" (RN-05)
    E desabilita o botão "Convidar para Orçamento" na interface

  Cenário 3: Rejeição transacional ao tentar enviar orçamento para pedido do próprio CPF ou CNPJ [Exceção RN-05]
    Dado que Carlos Souza abriu o pedido "PED-1042" de reparo hidráulico atuando no modo "Cliente"
    Quando ele alterna para o modo "Profissional" e tenta submeter orçamento via requisição direta para o pedido "PED-1042"
    Então o servidor rejeita a operação por coincidência de titularidade CPF "419.527.368-46" / CNPJ "38.614.920/0001-72" (RN-01, RN-05, RNF-03)
    E exibe a mensagem "Não é permitido enviar orçamento ou contratar a si mesmo."

  Cenário 4: Indicação de cadastro incompleto ao selecionar modo Profissional sem KYC enviado [Validação]
    Dado que um usuário recém-cadastrado possui apenas perfil de Cliente configurado
    Quando ele seleciona o cartão "Atuar como Profissional" na tela de seleção de modo
    Então o sistema exibe o status do perfil profissional como "Verificação KYC Pendente"
    E direciona o usuário para o fluxo guiado de envio de documentos antes de liberar ofertas
```

---

#### HU-004: Configuração de endereço residencial por CEP com sigilo progressivo

**Descrição (Padrão Connextra):**

```text
Como uma cliente residencial (Ana Lima — P1),
eu quero cadastrar meu endereço residencial com preenchimento por CEP e sigilo prévio de complemento antes da contratação,
para que os prestadores estimem deslocamento sem expor prematuramente os dados exatos do meu apartamento.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: `HU-001`

**Rastreabilidade:** `OBJ-04` · `RN-10` · `RNF-01`, `RNF-03`, `RNF-06`, `RNF-07`, `RNF-10`

**Estimativa (Planning Poker):** `2` pontos

**Prioridade:** 🟡 MÉDIA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Cadastro de endereço com autopreenchimento por CEP e sigilo pré-custódia

  Cenário 1: Preenchimento automático por CEP válido e gravação com máscara de privacidade [Sucesso]
    Dado que Ana Lima está na tela "Meu Endereço" autenticada no modo "Cliente"
    Quando ela informa o CEP "04101-300" e completa os dados do imóvel:
      | Campo       | Valor                        |
      | CEP         | 04101-300                    |
      | Logradouro  | Rua Vergueiro                |
      | Número      | 2450                         |
      | Complemento | Apto 82 Bloco B              |
      | Bairro      | Vila Mariana                 |
      | Cidade / UF | São Paulo / SP               |
    E aciona o botão "Salvar Endereço"
    Então o sistema persiste o endereço completo em até 800 ms (RNF-06)
    E exibe o aviso de privacidade "Seu número e complemento só serão revelados após pagamento em custódia (RN-10)."

  Cenário 2: Ocultação de logradouro exato e complemento para profissionais antes da custódia [Regra RN-10]
    Dado que o endereço de Ana Lima na "Vila Mariana, São Paulo / SP" está vinculado a uma demanda em fase de orçamento
    Quando o profissional Roberto Mendes consulta os detalhes da demanda antes do pagamento
    Então a API retorna apenas o bairro "Vila Mariana", a cidade "São Paulo / SP" e a distância aproximada (RNF-03, RN-10)
    E omite integralmente "Rua Vergueiro, 2450, Apto 82 Bloco B"

  Cenário 3: Tratamento de CEP inexistente com fallback para digitação manual assistida [Exceção]
    Dado que Ana Lima digita o CEP "00000-000" não localizado na base postal
    Quando a consulta retorna CEP inexistente
    Então o sistema exibe a mensagem "CEP não encontrado. Confira os dígitos ou preencha bairro, rua e cidade manualmente."
    E mantém os campos editáveis sem perda dos dados já digitados

  Cenário 4: Rejeição de endereço sem número predial obrigatório [Validação RNF-07]
    Dado que Ana Lima preencheu o CEP "04101-300" mas deixou o campo "Número" vazio
    Quando ela aciona o botão "Salvar Endereço"
    Então o sistema destaca o campo obrigatório e exibe "Informe o número do imóvel ou marque Sem Número."
```

#### Especificação de Interface para a Funcionalidade (`FN-01` — Wireframe):

> **Localização da imagem:** `docs/02_refinamento/img/wireframe-fn01-cadastro-autenticacao-multimodo.png`

![Wireframe - Cadastro, Autenticação OTP e Conta Multi-Modo](./img/wireframe-fn01-cadastro-autenticacao-multimodo.png)

---

### FN-02: Verificação Rigorosa de Identidade e Registro Profissional (KYC)

> **Valor de Negócio:** Materializa o primeiro pilar da declaração oficial do **Desperrengue**, barrando perfis anônimos ou sem habilitação técnica antes que possam ofertar serviços (`RN-02`, `RN-03`) e sustentando diretamente `OBJ-01` e `OBJ-04`.

#### HU-005: Submissão de documento frente e verso, selfie facial e aceite de termos

**Descrição (Padrão Connextra):**

```text
Como um profissional autônomo (Roberto Mendes — P2),
eu quero enviar a frente e o verso legíveis do meu documento oficial de identidade, capturar uma selfie de confirmação facial e aceitar integralmente os Termos de Prestação de Serviços,
para que minha identidade civil seja verificada com segurança.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: `HU-002`

**Rastreabilidade:** `OBJ-01`, `OBJ-04` · `RN-02` · `RNF-01`, `RNF-03`, `RNF-06`, `RNF-07`, `RNF-09`

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** 🔴 CRÍTICA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Submissão sequencial de documentos civis, selfie e termos de KYC

  Cenário 1: Envio sequencial de frente, verso, selfie e aceite integral dos termos [Sucesso]
    Dado que Roberto Mendes (CPF "274.615.838-83") acessa "Verificação de Identidade (KYC)" no modo Profissional
    Quando ele envia os arquivos válidos respeitando o fluxo sequencial:
      | Etapa                     | Arquivo / Ação                          | Tamanho |
      | 1. Frente do Documento    | cnh_roberto_frente.jpg                  | 1,8 MB  |
      | 2. Verso do Documento     | cnh_roberto_verso.jpg                   | 1,7 MB  |
      | 3. Selfie de Confirmação  | selfie_frontal_roberto.jpg              | 1,4 MB  |
      | 4. Termos de Serviço      | Leitura até o fim da página confirmada  | —       |
    E aciona o botão habilitado "Aceitar e Enviar KYC"
    Então o sistema criptografa as imagens em repouso sob AES-256 em repositório privado (RNF-01, RNF-03)
    E registra o aceite dos termos com carimbo de tempo UTC
    E atualiza o status da etapa civil para "Em Análise"

  Cenário 2: Botão de envio bloqueado antes da rolagem integral dos Termos de Prestação [Regra RN-02]
    Dado que Roberto Mendes concluiu o upload da frente, do verso e da selfie
    Quando ele abre a tela "Termos de Prestação de Serviços" sem rolar o texto até o final
    Então o botão "Aceitar e Enviar KYC" permanece desabilitado (RN-02)
    E exibe a instrução "Leia os termos até o final da tela para habilitar o aceite."

  Cenário 3: Rejeição de arquivo acima de 5 MB ou em formato não suportado [Validação RNF-06]
    Dado que Roberto Mendes está na etapa "1. Frente do Documento"
    Quando ele seleciona um arquivo de 7,2 MB ou extensão executável inválida
    Então o sistema recusa o arquivo antes do envio (RNF-06)
    E exibe a mensagem "Envie imagem legível nos formatos JPG, PNG ou PDF com até 5 MB."

  Cenário 4: Preservação automática de rascunho local em queda temporária de rede [Exceção RNF-09]
    Dado que Roberto Mendes já anexou a frente e o verso do documento
    Quando a conexão móvel 4G oscila durante a captura da selfie
    Então o sistema preserva localmente o rascunho criptografado das etapas já concluídas (RNF-09)
    E retoma o envio exatamente da etapa "3. Selfie de Confirmação" assim que o sinal é restabelecido
```

---

#### HU-006: Registro e comprovação de credencial profissional técnica ou CNPJ/MEI

**Descrição (Padrão Connextra):**

```text
Como um profissional autônomo (Roberto Mendes — P2),
eu quero informar e comprovar meu registro profissional técnico (CREA, CFT e NR-10) ou CNPJ/MEI conforme as categorias selecionadas,
para que minha qualificação formal seja validada e exibida como selo verificado aos clientes.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: `HU-005`

**Rastreabilidade:** `OBJ-01`, `OBJ-04` · `RN-02`, `RN-03` · `RNF-01`, `RNF-06`, `RNF-07`, `RNF-10`

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** 🔴 CRÍTICA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Cadastro de registro técnico profissional por categoria de atuação

  Cenário 1: Cadastro completo de registro CFT/CREA, NR-10 e CNPJ MEI para Instalações Elétricas [Sucesso]
    Dado que Roberto Mendes selecionou a categoria normatizada "Instalações Elétricas"
    Quando ele preenche os dados de qualificação profissional:
      | Campo                  | Valor                        |
      | Tipo de Registro       | CFT / CREA Ativo             |
      | Número do Registro     | CFT-SP 04819273-5            |
      | Certificação Adicional | NR-10 Vigente (anexo PDF)    |
      | CNPJ MEI Opcional      | 41.827.365/0001-71           |
    E anexa os comprovantes legíveis acionando "Salvar Qualificação Técnica"
    Então o sistema valida os dígitos verificadores módulo-11 do CNPJ "41.827.365/0001-71"
    E vincula as credenciais ao dossiê de verificação para auditoria da mesa P4 (RN-03)

  Cenário 2: Bloqueio de seleção da categoria Instalações Elétricas sem credencial técnica [Regra RN-03]
    Dado que um prestador seleciona a categoria "Instalações Elétricas" ou "Gás Canalizado"
    Quando ele tenta concluir o envio marcando "Não possuo CREA, CFT ou certificação técnica"
    Então o sistema impede a habilitação na categoria normatizada (RN-03)
    E exibe a mensagem "Categorias de Elétrica e Gás exigem comprovação de registro técnico ativo (CREA/CFT e NR-10)."

  Cenário 3: Cadastro de categoria geral de Pintura com CNPJ MEI válido [Validação RN-03]
    Dado que Carlos Souza (CPF "419.527.368-46") seleciona apenas a categoria não regulamentada "Pintura Residencial"
    Quando ele informa o CNPJ MEI válido "38.614.920/0001-72" sem necessidade de CREA ou CFT
    Então o sistema aceita a qualificação para "Pintura Residencial" encaminhando o dossiê para análise (RN-03)

  Cenário 4: Tentativa de ofertar serviços com dossiê ainda pendente de aprovação [Exceção RN-02]
    Dado que o dossiê de Roberto Mendes encontra-se com status "Em Análise"
    Quando ele tenta enviar um orçamento ou ativar disponibilidade no radar de emergências
    Então o sistema bloqueia a operação retornando exceção de elegibilidade (RN-02)
    E exibe o aviso "Seu perfil profissional aguarda aprovação da verificação KYC (prazo de até 24h úteis)."
```

---

#### HU-007: Mesa de auditoria operacional de dossiês KYC e registros profissionais

**Descrição (Padrão Connextra):**

```text
Como uma analista de operações, KYC e mediação (Mariana Costa — P4),
eu quero auditar os dossiês de verificação submetidos aprovando credenciais válidas ou reprovando itens específicos com motivo fundamentado,
para que somente prestadores idôneos e habilitados operem na plataforma.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: `HU-006`

**Rastreabilidade:** `OBJ-01`, `OBJ-04` · `RN-02`, `RN-03` · `RNF-01`, `RNF-03`, `RNF-05`, `RNF-08`, `RNF-10`

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** 🔴 CRÍTICA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Auditoria operacional de dossiês de KYC e credenciais pela analista P4

  Cenário 1: Aprovação integral de dossiê válido com ativação e notificação ao profissional [Sucesso]
    Dado que a analista Mariana Costa (CPF "392.841.678-25") acessa a fila "Auditoria KYC" no painel administrativo web
    E abre o dossiê de Roberto Mendes (CPF "274.615.838-83") carregado via URL assinada com validade de 15 minutos (RNF-01)
    Quando ela audita e aprova cada item do checklist documental:
      | Item Auditado           | Resultado Conferido                     | Decisão  |
      | Frente do Documento     | CNH legível e dentro da validade        | Aprovado |
      | Verso do Documento      | QR Code e filiação íntegros             | Aprovado |
      | Selfie de Confirmação   | Correspondência facial confirmada       | Aprovado |
      | Credencial Profissional | CFT-SP 04819273-5 + NR-10 vigentes      | Aprovado |
    E aciona o botão "Aprovar Dossiê KYC"
    Então o sistema altera o status do perfil profissional de Roberto Mendes para "Aprovado" (RN-02, RN-03)
    E grava log de auditoria imutável com identificador de Mariana Costa e timestamp UTC (RNF-05)
    E dispara notificação e e-mail automático de aprovação com link de ativação da conta profissional

  Cenário 2: Reprovação granular de item específico com exigência de motivo fundamentado [Regra RN-02]
    Dado que Mariana Costa inspeciona o dossiê de Carlos Souza (CPF "419.527.368-46")
    E identifica que a imagem "Verso do Documento" está desfocada e ilegível, mas a frente e a selfie estão nítidas
    Quando ela marca "Aprovado" na frente e na selfie, marca "Reprovado" apenas no verso com motivo "Imagem desfocada: reenvie foto nítida do verso"
    E aciona "Registrar Parecer de Reprovação Parcial"
    Então o status do dossiê muda para "Reprovado — Aguardando Correção" mantendo o prestador bloqueado para ofertas (RN-02)
    E preserva os itens já aprovados sem exigir novo envio deles

  Cenário 3: Bloqueio de reprovação sem preenchimento de justificativa [Validação]
    Dado que Mariana Costa seleciona a opção "Reprovado" em um registro profissional vencido
    Quando ela tenta salvar o parecer com o campo "Motivo da Reprovação" em branco
    Então o sistema impede a gravação e exibe "Informe o motivo detalhado para orientar a regularização pelo profissional."

  Cenário 4: Negação de acesso direto às imagens de KYC por usuário não autorizado [Exceção RNF-03]
    Dado que um usuário comum sem papel de analista P4 tenta acessar o endereço privado de um documento de KYC
    Quando a requisição chega ao servidor de armazenamento
    Então o acesso é negado com erro de autorização (RNF-03) e o evento é registrado em trilha de segurança (RNF-05)
```

---

#### HU-008: Acompanhamento de status de verificação e reenvio cirúrgico de item reprovado

**Descrição (Padrão Connextra):**

```text
Como um usuário dual (Carlos Souza — P3),
eu quero acompanhar em tempo real o status da minha verificação KYC e reenviar apenas o documento reprovado após notificação,
para que eu ative meu perfil profissional de pintor sem refazer etapas já validadas.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: `HU-007`

**Rastreabilidade:** `OBJ-01` · `RN-02` · `RNF-01`, `RNF-05`, `RNF-06`, `RNF-07`, `RNF-08`, `RNF-09`

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** 🟠 ALTA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Acompanhamento de status KYC e substituição cirúrgica de documento reprovado

  Cenário 1: Visualização detalhada dos estados da verificação por item no perfil [Sucesso]
    Dado que Carlos Souza acessa a área "Status da Verificação KYC" no modo Profissional após análise parcial
    Quando a tela consulta a situação atualizada do dossiê:
      | Item do Dossiê        | Situação Atual | Observação Exibida                      |
      | Frente do Documento   | Validado       | Nenhuma ação necessária                 |
      | Verso do Documento    | Reprovado      | Imagem desfocada: reenvie foto nítida   |
      | Selfie de Confirmação | Validado       | Nenhuma ação necessária                 |
      | CNPJ MEI              | Validado       | 38.614.920/0001-72 ativo                |
    Então a interface apresenta o indicador consolidado ("Não Enviado", "Em Análise", "Reprovado" ou "Aprovado") em até 2 segundos (RNF-06)
    E habilita ação de substituição exclusivamente para o item reprovado (RNF-07)

  Cenário 2: Reenvio exclusivo do verso reprovado preservando itens já validados [Regra RN-02]
    Dado que o dossiê de Carlos Souza está "Reprovado" apenas no item "Verso do Documento" mantendo ofertas bloqueadas (RN-02)
    Quando ele aciona "Substituir Item Reprovado", captura nova foto nítida de 1,6 MB e confirma "Reenviar para Análise"
    Então o sistema substitui somente o arquivo do verso sob criptografia AES-256 (RNF-01)
    E mantém Frente, Selfie e CNPJ MEI "38.614.920/0001-72" marcados como validados
    E reposiciona o dossiê na fila da mesa P4 com status "Em Análise" gravando log imutável (RNF-05)

  Cenário 3: Ativação imediata do perfil profissional via link do e-mail de aprovação [Validação RN-02]
    Dado que a analista P4 aprovou o verso reenviado por Carlos Souza
    Quando Carlos recebe a notificação e aciona o botão "Ativar Perfil Profissional" no e-mail verificado
    Então o aplicativo abre diretamente no painel Profissional com selo "Identidade e MEI Verificados" ativo liberando ofertas (RN-02)

  Cenário 4: Preservação do reenvio em rascunho diante de falha momentânea de conexão [Exceção RNF-09]
    Dado que Carlos Souza capturou a nova imagem do verso reprovado
    Quando a internet móvel falha no instante do clique em "Reenviar para Análise"
    Então o aplicativo guarda a imagem localmente em rascunho seguro (RNF-09) e exibe botão "Tentar Reenvio Novamente"
```

#### Especificação de Interface para a Funcionalidade (`FN-02` — Wireframe):

> **Localização da imagem:** `docs/02_refinamento/img/wireframe-fn02-verificacao-kyc-credenciais.png`

![Wireframe - Verificação Rigorosa de Identidade e Registro Profissional (KYC)](./img/wireframe-fn02-verificacao-kyc-credenciais.png)

---

### FN-03: Solicitação Estruturada de Serviço Residencial

> **Valor de Negócio:** Elimina a necessidade de visitas presenciais pagas de orçamento ao estruturar a demanda com descrição detalhada e até 4 fotos reais do defeito (`RN-04`), atendendo tanto reparos agendados quanto emergências domésticas em radar de 5 minutos (`RN-08`) com respeito estrito às credenciais normatizadas (`RN-03`) e sigilo de endereço (`RN-10`), alavancando `OBJ-02` e `OBJ-04`.

#### HU-009: Criação assistida de pedido com descrição, até 4 fotos e rascunho automático

**Descrição (Padrão Connextra):**

```text
Como uma cliente residencial (Ana Lima — P1),
eu quero criar uma solicitação de serviço em etapas informando categoria, descrição detalhada do reparo, até 4 fotos do problema e endereço com rascunho automático,
para que os profissionais compreendam a demanda sem cobrar visita de orçamento.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: `HU-004`

**Rastreabilidade:** `OBJ-02`, `OBJ-04` · `RN-03`, `RN-04`, `RN-10` · `RNF-01`, `RNF-03`, `RNF-06`, `RNF-07`, `RNF-09`, `RNF-10`

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** 🔴 CRÍTICA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Criação estruturada de pedido de serviço residencial com fotos

  Cenário 1: Preenchimento assistido com problema, fotos e revisão de endereço mascarado [Sucesso]
    Dado que Ana Lima (CPF "348.912.508-87") está autenticada no modo Cliente com endereço salvo na Vila Mariana
    Quando ela inicia "Novo Pedido de Serviço" e preenche os dados estruturados do assistente:
      | Etapa do Assistente       | Conteúdo Informado                                               |
      | Passo 1: Problema e Fotos | Categoria: Instalações Elétricas; Disjuntor do chuveiro desarma  |
      | Anexos do Problema        | foto_quadro_1.jpg, foto_disjuntor_2.jpg, foto_chuveiro_3.jpg     |
      | Passo 3: Local e Revisão  | Vila Mariana, São Paulo / SP (complemento oculto até custódia)   |
      | Custo de Orçamento        | R$ 0,00 — Orçamentos 100% gratuitos                              |
    E aciona "Avançar para Passo 2" para definir a modalidade de atendimento
    Então o sistema armazena as fotos criptografadas em repositório privado (RNF-01, RNF-03)
    E preserva o sigilo prévio de logradouro, número e complemento antes da custódia (RN-10)
    E associa automaticamente a exigência de credencial técnica CREA/CFT + NR-10 por ser categoria elétrica (RN-03)
    E confirma que nenhuma taxa de orçamento será cobrada (RN-04)

  Cenário 2: Validação do limite máximo de 4 fotos anexadas ao pedido [Validação RNF-06]
    Dado que Ana Lima já anexou 4 fotos válidas de até 5 MB cada no Passo 1 do pedido
    Quando ela tenta adicionar uma 5ª fotografia ao mesmo pedido
    Então o sistema bloqueia a inclusão extra exibindo "Limite máximo de 4 fotos do problema atingido."

  Cenário 3: Recuperação automática de rascunho após fechamento involuntário do aplicativo [Exceção RNF-09]
    Dado que Ana Lima preencheu a descrição do defeito e anexou 2 fotos sem concluir o envio
    Quando o aplicativo é fechado inesperadamente ou perde conexão móvel e é reaberto
    Então o sistema restaura o rascunho criptografado local exibindo "Continuar pedido em rascunho?" (RNF-09)

  Cenário 4: Rejeição de pedido com descrição insuficiente para orçamento remoto [Validação RNF-07]
    Dado que Ana Lima selecionou a categoria "Hidráulica" mas digitou apenas "Consertar" na descrição
    Quando ela tenta avançar do Passo 1 para o Passo 2
    Então o sistema exige no mínimo 20 caracteres descritivos exibindo "Descreva o problema com detalhes para receber orçamentos precisos."
```

---

#### HU-010: Escolha entre modalidade Agendada (convite/aberta) e Emergência (radar 5 min)

**Descrição (Padrão Connextra):**

```text
Como uma cliente residencial (Ana Lima — P1),
eu quero escolher entre serviço Agendado (com convite direto de 2h ou abertura para até 3 orçamentos) e Emergência (com radar imediato de 5 minutos),
para que eu resolva tanto manutenções planejadas quanto urgências domésticas.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: `HU-007`, `HU-009`

**Rastreabilidade:** `OBJ-02`, `OBJ-04` · `RN-02`, `RN-03`, `RN-06`, `RN-08` · `RNF-05`, `RNF-06`, `RNF-07`, `RNF-08`, `RNF-10`

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** 🔴 CRÍTICA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Publicação de pedido Agendado ou acionamento de Emergência em 5 minutos

  Cenário 1: Publicação de serviço Agendado aberto para até 3 orçamentos gratuitos [Sucesso]
    Dado que Ana Lima concluiu a descrição do pedido elétrico para sua residência
    Quando ela seleciona no Passo 2 a modalidade "Agendado" com os parâmetros:
      | Campo                | Valor                                      |
      | Data e Horário       | Amanhã às 14:00                            |
      | Forma de Contratação | Pedido Aberto (até 3 orçamentos gratuitos) |
    E aciona o botão "Publicar Pedido Gratuito"
    Então o pedido muda para o estado "Aguardando Orçamentos" com teto de 3 vagas abertas (RN-06)
    E notifica apenas eletricistas com KYC e CFT/CREA + NR-10 aprovados na região (RN-02, RN-03)

  Cenário 2: Envio de pedido Agendado com convite direto e prazo de resposta de 2 horas [Regra RN-08]
    Dado que Ana Lima escolhe a modalidade "Agendado" na opção "Convite Direto"
    Quando ela seleciona o eletricista verificado Roberto Mendes e confirma o envio
    Então o sistema registra contagem regressiva de 2 horas para resposta do convidado (RN-08)
    E permite que Ana convide outros profissionais caso o convite expire ou até atingir 3 propostas (RN-06)

  Cenário 3: Acionamento de modalidade Emergência com radar imediato de 5 minutos [Validação RN-08]
    Dado que Ana Lima possui saldo suficiente em carteira e enfrenta falta de energia no quadro interno
    Quando ela seleciona a modalidade "Emergência Imediata" com valor pré-definido reservado em custódia
    E aciona "Acionar Radar de Emergência (5 min)"
    Então o sistema inicia cronômetro regressivo estrito de 05:00 minutos disparando alerta em até 2 segundos aos eletricistas ativos (RN-08, RNF-06)

  Cenário 4: Exceção ao tentar agendar horário retroativo ou disparar emergência sem saldo [Exceção RN-08 / RNF-07]
    Dado que Ana Lima seleciona um horário anterior ao momento atual no modo "Agendado" ou tenta disparar "Emergência Imediata" sem saldo disponível para reserva
    Quando ela tenta submeter a solicitação
    Então o sistema aborta a publicação registrando o bloqueio (RNF-05) e exibe "Selecione data e horário futuros ou recarregue saldo para acionar o Radar de Emergência (RN-08, RNF-07)."
```

---

#### HU-011: Busca de oportunidades compatíveis e recepção de alertas em tempo real

**Descrição (Padrão Connextra):**

```text
Como um profissional autônomo (Roberto Mendes — P2),
eu quero buscar demandas compatíveis com minha especialidade verificada e receber alertas em tempo real de convites diretos e emergências com contagem regressiva,
para que eu aproveite oportunidades reais na minha região.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: `HU-007`, `HU-010`

**Rastreabilidade:** `OBJ-02`, `OBJ-04` · `RN-02`, `RN-03`, `RN-05`, `RN-08`, `RN-10` · `RNF-03`, `RNF-06`, `RNF-07`, `RNF-08`

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** 🟠 ALTA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Painel de oportunidades elegíveis e notificações em tempo real para o profissional

  Cenário 1: Exibição de convites diretos e pedidos abertos compatíveis com a credencial [Sucesso]
    Dado que Roberto Mendes possui status KYC "Aprovado" (RN-02) e credencial "CFT-SP 04819273-5" ativa em São Paulo (RN-03)
    Quando ele abre o painel "Oportunidades" no modo Profissional:
      | Tipo de Demanda    | Bairro / Distância    | Anexos    | Cronômetro Restante |
      | Emergência Ativa   | Vila Mariana (3,1 km) | 3 fotos   | 03:42 min           |
      | Convite Direto     | Vila Mariana (3,1 km) | 3 fotos   | 01:48 h             |
    Então o sistema carrega em até 800 ms (RNF-06) apenas demandas compatíveis no seu raio de atendimento
    E mantém ocultos o logradouro exato, o número e o complemento antes da custódia (RN-08, RN-10, RNF-03)

  Cenário 2: Ocultação de demandas elétricas para prestador sem registro técnico [Regra RN-03]
    Dado que Carlos Souza possui KYC aprovado apenas para "Pintura Residencial" sem CREA ou CFT (RN-02, RN-03)
    Quando ele acessa o painel "Oportunidades" no modo Profissional
    Então nenhum pedido de "Instalações Elétricas" ou "Gás Canalizado" é listado para ele (RN-03)

  Cenário 3: Recebimento de alerta de Emergência com botão de aceite ou recusa em 5 minutos [Regra RN-08]
    Dado que Roberto Mendes está disponível no raio da Vila Mariana com KYC aprovado (RN-02)
    Quando Ana Lima dispara um chamado na modalidade "Emergência Imediata"
    Então Roberto recebe notificação em tempo real em até 2 segundos com cronômetro regressivo de 5 minutos (RN-08, RNF-06)
    E visualiza os botões "Aceitar Emergência Agora" e "Recusar Chamado"

  Cenário 4: Bloqueio de acesso a oportunidades para conta com KYC suspenso ou pedido próprio [Exceção RN-02 / RN-05]
    Dado que um prestador teve o KYC suspenso ou Carlos Souza consulta no modo Profissional um pedido aberto por seu próprio CPF "419.527.368-46"
    Quando a API filtra os chamados elegíveis para envio de proposta
    Então o sistema suprime a habilitação de oferta impedindo acesso indevido ou autocontratação (RN-02, RN-05, RNF-03)
```

---

#### HU-012: Descoberta de perfis verificados e cancelamento sem ônus pré-custódia

**Descrição (Padrão Connextra):**

```text
Como um usuário dual (Carlos Souza — P3),
eu quero inspecionar o perfil público verificado dos prestadores e cancelar sem custos uma solicitação aberta antes do pagamento em custódia,
para que eu contrate um encanador qualificado com flexibilidade e sem risco de autoatendimento.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: `HU-003`, `HU-010`

**Rastreabilidade:** `OBJ-02` · `RN-05`, `RN-06`, `RN-09` · `RNF-05`, `RNF-06`, `RNF-07`

**Estimativa (Planning Poker):** `2` pontos

**Prioridade:** 🟢 BAIXA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Consulta de perfil público verificado e cancelamento gratuito antes da custódia

  Cenário 1: Busca por categoria e inspeção de perfil público com selos verificados [Sucesso]
    Dado que Carlos Souza está no modo Cliente buscando prestadores ativos com vagas abertas no limite de até 3 propostas (RN-06)
    Quando ele seleciona o perfil público de Roberto Mendes na listagem de "Instalações Elétricas":
      | Atributo Exibido     | Valor Verificado                        |
      | Profissional         | Roberto Mendes                          |
      | Selo de Credencial   | KYC e CFT Verificados (CFT-SP Ativo)    |
      | Nota Reputacional    | 4,9 estrelas (38 avaliações públicas)   |
      | Vagas na Demanda     | Convite disponível (respeitado teto 3)  |
    Então a tela apresenta todos os indicadores públicos de confiança em até 800 ms (RN-06, RNF-06, RNF-07)

  Cenário 2: Cancelamento sem custos de solicitação aberta antes do pagamento em custódia [Regra RN-09]
    Dado que Carlos Souza possui o pedido "PED-2015" em estado "Aguardando Orçamentos" sem pagamento realizado
    Quando ele aciona "Cancelar Solicitação" e confirma o motivo "Resolvi adiar o reparo"
    Então o sistema altera o estado do pedido para "Cancelado sem Ônus" (RN-09)
    E encerra eventuais convites e propostas pendentes gravando registro de auditoria (RN-06, RNF-05)

  Cenário 3: Identificação visual do próprio perfil na busca por categoria [Regra RN-05]
    Dado que Carlos Souza pesquisa a categoria "Pintura Residencial" em Campinas atuando no modo Cliente
    Quando seu próprio cartão aparece nos resultados
    Então o sistema exibe a marcação "Você — Visão do Cliente" sem botão de contratação (RN-05)

  Cenário 4: Interceptação de tentativa de cancelamento simples em pedido já pago em custódia [Exceção RN-09]
    Dado que um pedido já teve orçamento aceito e pagamento confirmado em custódia
    Quando o cliente aciona "Cancelar Solicitação" pelo atalho de pedidos abertos
    Então o sistema intercepta o fluxo simples e exige ciência das regras escalonadas de prazo de 6 horas antes da confirmação final (RN-09)
```

#### Especificação de Interface para a Funcionalidade (`FN-03` — Wireframe):

> **Localização da imagem:** `docs/02_refinamento/img/wireframe-fn03-pedido-servico-emergencia.png`

![Wireframe - Solicitação Estruturada de Serviço Residencial](./img/wireframe-fn03-pedido-servico-emergencia.png)

---

### FN-04: Envio de Orçamentos Gratuitos, Transparência de Comissão e Aceite Atômico

> **Valor de Negócio:** Concretiza o segundo pilar oficial da solução ao garantir até **3 orçamentos 100% gratuitos** por demanda (`RN-04`, `RN-06`), demonstrando ao vivo a comissão única de **12%** no sucesso e o repasse líquido de **88%** ao prestador (`RN-07`), além de eliminar dupla contratação por transação atômica (`RNF-04`), atendendo `OBJ-02` e `OBJ-05`.

#### HU-013: Envio gratuito de orçamento com cálculo ao vivo da comissão de 12%

**Descrição (Padrão Connextra):**

```text
Como um profissional autônomo (Roberto Mendes — P2),
eu quero enviar gratuitamente um orçamento único por demanda visualizando ao vivo a comissão de 12% e o valor líquido de 88% que receberei,
para que eu precifique meu serviço com total transparência e sem pagar por anúncios.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: `HU-011`

**Rastreabilidade:** `OBJ-02`, `OBJ-05` · `RN-02`, `RN-03`, `RN-04`, `RN-05`, `RN-06`, `RN-07` · `RNF-05`, `RNF-06`, `RNF-07`, `RNF-08`, `RNF-10`

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** 🔴 CRÍTICA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Envio gratuito de orçamento pelo profissional com transparência de comissão

  Cenário 1: Submissão gratuita de orçamento válido com cálculo líquido instantâneo de 88% [Sucesso]
    Dado que Roberto Mendes possui KYC e CFT/NR-10 aprovados (RN-02, RN-03) e visualiza o pedido elétrico de Ana Lima (titularidade distinta — RN-05) com 1 de 3 vagas ocupadas
    Quando ele preenche o formulário de proposta comercial gratuita:
      | Campo                       | Valor Calculado / Informado                     |
      | Valor Total ao Cliente      | R$ 250,00                                       |
      | Comissão Desperrengue (12%) | R$ 30,00 (descontada apenas se concluído)       |
      | Você Receberá Líquido (88%) | R$ 220,00                                       |
      | Escopo e Prazo Estimado     | Troca de disjuntor bipolar 40A e reaperto geral |
      | Custo de Envio da Proposta  | R$ 0,00 (Orçamento Gratuito)                    |
    E aciona o botão "Enviar Orçamento Gratuito"
    Então o sistema registra a proposta sem qualquer cobrança ao profissional ou à cliente gravando trilha auditável (RN-04, RN-07, RNF-05)
    E atualiza o contador da demanda para "2 de 3 orçamentos recebidos" (RN-06)

  Cenário 2: Impedimento de segundo orçamento simultâneo pelo mesmo profissional ou acima do teto de 3 [Regra RN-06]
    Dado que Roberto Mendes já possui 1 orçamento ativo na demanda de Ana Lima (ou a demanda já atingiu 3 orçamentos ativos)
    Quando uma nova submissão de orçamento é tentada para a mesma demanda
    Então o sistema bloqueia o envio exibindo "Limite atingido: permitido 1 orçamento ativo por profissional e até 3 por pedido (RN-06)."
    E permite opcionalmente acionar "Retirar Proposta" antes do aceite para reabrir a vaga na demanda (RN-06)

  Cenário 3: Rejeição de orçamento abaixo do valor mínimo operacional de R$ 80,00 [Validação RN-07]
    Dado que Roberto Mendes digita o valor bruto "R$ 50,00" no campo de orçamento
    Quando ele tenta acionar "Enviar Orçamento Gratuito"
    Então o sistema bloqueia o envio e exibe "O valor mínimo para orçamento na plataforma é de R$ 80,00 (RN-07)."

  Cenário 4: Rejeição no servidor de proposta sem KYC/credencial ativa ou para o próprio CPF [Exceção RN-02 / RN-03 / RN-05]
    Dado que uma requisição de orçamento parte de conta sem KYC aprovado, sem credencial exigida pela categoria ou com mesmo CPF/CNPJ do solicitante
    Quando o servidor valida as regras de elegibilidade e conflito de interesses da demanda
    Então a submissão é recusada com erro de negócio auditado impedindo a gravação da proposta (RN-02, RN-03, RN-05, RNF-05)
```

---

#### HU-014: Comparação lado a lado de até 3 orçamentos gratuitos pelo cliente

**Descrição (Padrão Connextra):**

```text
Como uma cliente residencial (Ana Lima — P1),
eu quero comparar lado a lado até 3 orçamentos gratuitos recebidos analisando preço fechado, registro profissional verificado e reputação de cada prestador,
para que eu escolha a proposta mais confiável sem sofrer cobranças abusivas.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: `HU-013`

**Rastreabilidade:** `OBJ-02`, `OBJ-05` · `RN-02`, `RN-03`, `RN-04`, `RN-06` · `RNF-06`, `RNF-07`, `RNF-08`

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** 🟠 ALTA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Painel comparativo de até 3 orçamentos gratuitos recebidos

  Cenário 1: Comparação objetiva de 3 orçamentos gratuitos com credenciais e notas [Sucesso]
    Dado que o pedido elétrico de Ana Lima recebeu 3 orçamentos gratuitos de profissionais verificados:
      | Profissional   | Credencial Verificada     | Nota Média | Valor Fechado | Taxa de Orçamento |
      | Roberto Mendes | CFT-SP Ativo + NR-10      | 4,9 (38)   | R$ 250,00     | R$ 0,00           |
      | João Silva     | CREA-SP Ativo + NR-10     | 4,8 (24)   | R$ 280,00     | R$ 0,00           |
      | Marcos Rocha   | CFT-SP Ativo + NR-10      | 4,7 (19)   | R$ 230,00     | R$ 0,00           |
    Quando Ana Lima abre a tela "Comparar Orçamentos (3/3)"
    Então o sistema renderiza os três cartões comparativos em até 800 ms (RNF-06)
    E destaca que nenhum valor é cobrado pelos orçamentos não escolhidos (RN-04)

  Cenário 2: Exibição de vagas restantes quando há menos de 3 orçamentos e opção de convidar [Regra RN-06]
    Dado que o pedido de Ana Lima recebeu apenas 1 orçamento gratuito até o momento
    Quando ela visualiza a tela "Comparar Orçamentos (1/3)"
    Então a interface informa "Você ainda pode receber até 2 orçamentos gratuitos" e exibe botão "Convidar Mais Profissionais" (RN-06)

  Cenário 3: Garantia de exibição apenas de prestadores com KYC e credencial ativos [Validação RN-02 / RN-03]
    Dado que qualquer proposta é exibida na tela comparativa de Ana Lima
    Quando Ana toca em "Ver Qualificação" no cartão do prestador
    Então o sistema comprova o selo de auditoria P4 ativo correspondente à categoria do pedido (RN-02, RN-03)

  Cenário 4: Remoção imediata de cartão quando o profissional retira a proposta durante a análise [Exceção RN-06]
    Dado que Ana Lima está com a tela comparativa aberta visualizando 3 orçamentos
    Quando Marcos Rocha retira sua proposta antes da decisão de Ana
    Então o sistema remove em tempo real o cartão indisponível atualizando o contador para "2/3 orçamentos ativos" e reabrindo 1 vaga gratuita (RN-06)
```

---

#### HU-015: Aceite atômico de orçamento e abertura da reserva de pagamento

**Descrição (Padrão Connextra):**

```text
Como um usuário dual no modo cliente (Carlos Souza — P3),
eu quero aceitar atomicamente um orçamento encerrando automaticamente as demais propostas concorrentes e abrindo a reserva de 30 minutos para pagamento,
para que a contratação seja exclusiva e livre de duplicidade.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: `HU-014`

**Rastreabilidade:** `OBJ-02`, `OBJ-05` · `RN-06`, `RN-08` · `RNF-04`, `RNF-05`, `RNF-06`, `RNF-07`, `RNF-10`

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** 🔴 CRÍTICA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Aceite atômico de proposta comercial e reserva temporária para pagamento

  Cenário 1: Aceite atômico encerrando concorrentes e iniciando janela de 30 minutos [Sucesso]
    Dado que Carlos Souza no modo Cliente analisa 3 orçamentos ativos em seu pedido de encanamento "PED-3090"
    Quando ele seleciona a proposta escolhida e confirma "Aceitar Orçamento e Ir para Pagamento":
      | Parâmetro da Contratação | Valor Definido                              |
      | Pedido                   | PED-3090 (Reparo Hidráulico)                |
      | Profissional Escolhido   | João Silva (CPF 185.739.428-35)             |
      | Valor Fechado Aceito     | R$ 220,00 (Taxa dos demais: R$ 0,00)        |
      | Janela de Reserva        | 30:00 minutos para pagamento em custódia    |
    Então o sistema executa transação ACID atômica alterando o orçamento escolhido para "Aceito — Aguardando Custódia" (RN-06, RNF-04)
    E encerra automaticamente os outros 2 orçamentos com status "Encerrado — Outro Profissional Escolhido"
    E inicia contagem regressiva de 30 minutos para confirmação do pagamento em custódia (RN-08)

  Cenário 2: Prevenção de dupla aceitação por cliques simultâneos com chave de idempotência [Regra RNF-04]
    Dado que Carlos Souza toca duas vezes rapidamente em "Aceitar Orçamento e Ir para Pagamento" sob oscilação de rede
    Quando duas requisições com a mesma chave de idempotência chegam ao servidor
    Então apenas uma aceitação é efetivada sem erro duplicado nem criação de duas reservas (RNF-04)

  Cenário 3: Tratamento de concorrência se o profissional retirou o orçamento milissegundos antes [Exceção RN-06]
    Dado que o prestador retirou sua proposta instantes antes da confirmação de aceite pelo cliente
    Quando a transação de aceite verifica o estado atual da proposta no banco
    Então o sistema aborta o aceite com segurança exibindo "Esta proposta acabou de ser retirada pelo profissional. Escolha outro orçamento ativo."

  Cenário 4: Expiração automática da reserva após 30 minutos sem confirmação de custódia [Regra RN-08]
    Dado que o orçamento de "R$ 220,00" foi aceito há 30 minutos sem pagamento efetuado na carteira
    Quando o temporizador de reserva atinge 00:00
    Então o sistema cancela automaticamente a reserva sem cobrança de multa (RN-08) e grava log imutável (RNF-05)
```

#### Especificação de Interface para a Funcionalidade (`FN-04` — Wireframe):

> **Localização da imagem:** `docs/02_refinamento/img/wireframe-fn04-orcamentos-gratuitos-aceite.png`

![Wireframe - Envio de Orçamentos Gratuitos, Transparência de Comissão e Aceite Atômico](./img/wireframe-fn04-orcamentos-gratuitos-aceite.png)

---

### FN-05: Carteira Digital, Recarga via Pix e Custódia Financeira (Escrow)

> **Valor de Negócio:** Sustenta a proteção financeira bilateral do **Desperrengue** ao permitir recarga via Pix (*sandbox*), reter **100%** do pagamento em custódia inacessível antes da entrega, liquidar automaticamente **88%** ao prestador e **12%** à plataforma após validação presencial do PIN (`RN-07`, `RN-13`) e executar estornos justos em cancelamentos ou emergências expiradas (`RN-08`, `RN-09`), cumprindo `OBJ-03` e `OBJ-05`.

#### HU-016: Consulta de saldo segregado e recarga da carteira via Pix (sandbox)

**Descrição (Padrão Connextra):**

```text
Como uma cliente residencial (Ana Lima — P1),
eu quero consultar o saldo da minha carteira digital e recarregá-la via Pix com QR Code, código copia-e-cola e confirmação simulada em sandbox,
para que eu disponha de fundos imediatos para contratar reparos com segurança.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: `HU-001`

**Rastreabilidade:** `OBJ-03` · `RN-07` · `RNF-04`, `RNF-05`, `RNF-06`, `RNF-07`, `RNF-08`, `RNF-09`, `RNF-10`

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** 🔴 CRÍTICA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Consulta de carteira digital e recarga via Pix com suporte sandbox

  Cenário 1: Recarga via Pix com atalho rápido e confirmação automática em sandbox [Sucesso]
    Dado que Ana Lima acessa "Minha Carteira" com saldo inferior ao piso mínimo de serviço de R$ 80,00 (RN-07)
    Quando ela realiza uma recarga rápida via Pix em modo sandbox:
      | Parâmetro da Carteira     | Valor Registrado                         |
      | Saldo Disponível Inicial  | R$ 50,00                                 |
      | Retido em Custódia        | R$ 0,00                                  |
      | Atalho Pix Selecionado    | +R$ 200,00 (Cobrança PIX-99812)          |
      | Saldo Disponível Pós-Pix  | R$ 250,00 (apto para pedidos ≥ R$ 80,00) |
    E aciona "Gerar Cobrança Pix" seguido de "Simular Pagamento Pix (Sandbox)"
    Então o sistema gera o QR Code e o código Pix copia-e-cola e processa o crédito de forma atômica habilitando contratações acima do piso mínimo (RN-07, RNF-04)
    E atualiza em tempo real o saldo disponível para "R$ 250,00" tanto na carteira quanto no cabeçalho da tela inicial (RNF-06)
    E grava lançamento imutável de recarga com timestamp UTC (RNF-05)

  Cenário 2: Segregação clara entre saldo disponível para uso e saldo retido em custódia [Regra RNF-07]
    Dado que Ana Lima possui "R$ 100,00" livres e "R$ 250,00" vinculados a um pedido em andamento
    Quando ela consulta o painel "Minha Carteira"
    Então a interface exibe separadamente "Saldo Disponível: R$ 100,00" e "Retido em Custódia: R$ 250,00" (RNF-07)

  Cenário 3: Tratamento idempotente de reenvio duplicado de confirmação Pix [Exceção RNF-04 / RNF-09]
    Dado que a cobrança Pix de identificador "PIX-99812" no valor de "R$ 200,00" já foi creditada
    Quando uma notificação repetida de confirmação para "PIX-99812" chega ao servidor após oscilação de rede
    Então o sistema descarta a duplicata sem falha preservando o saldo exato de "R$ 250,00" sem crédito em dobro (RNF-04, RNF-09)

  Cenário 4: Rejeição de recarga com valor zerado ou inválido [Validação RNF-07]
    Dado que Ana Lima digita "R$ 0,00" no campo de valor de recarga
    Quando ela tenta acionar "Gerar Cobrança Pix"
    Então o sistema bloqueia a geração exibindo "Informe um valor de recarga válido maior que zero."
```

---

#### HU-017: Pagamento de pedido com retenção integral em custódia e geração de PIN

**Descrição (Padrão Connextra):**

```text
Como uma cliente residencial (Ana Lima — P1),
eu quero pagar o orçamento aceito ou a solicitação de emergência debitando minha carteira e retendo 100% do valor em custódia até a validação do PIN,
para que meu dinheiro fique protegido contra serviços incompletos ou abandono.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: `HU-015`, `HU-016`

**Rastreabilidade:** `OBJ-03`, `OBJ-05` · `RN-08`, `RN-10`, `RN-12` · `RNF-03`, `RNF-04`, `RNF-05`, `RNF-06`, `RNF-07`, `RNF-09`, `RNF-10`

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** 🔴 CRÍTICA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Pagamento com saldo da carteira e retenção integral em custódia (Escrow)

  Cenário 1: Débito imediato do saldo disponível e retenção em custódia com desbloqueio de endereço [Sucesso]
    Dado que Ana Lima aceitou o orçamento de "R$ 250,00" de Roberto Mendes dentro da janela de 30 minutos (RN-08)
    Quando ela aciona o botão "Pagar e Proteger em Custódia (R$ 250,00)":
      | Conta / Estado            | Antes do Pagamento | Após Confirmação da Custódia             |
      | Saldo Disponível Cliente  | R$ 250,00          | R$ 0,00                                  |
      | Valor Retido em Custódia  | R$ 0,00            | R$ 250,00 (100% protegido)               |
      | Endereço para Roberto     | Apenas Bairro      | Rua Vergueiro, 2450, Apto 82 Bloco B     |
    Então o sistema debita atomicamente "R$ 250,00" transferindo-os para "Em Custódia" com log imutável (RNF-04, RNF-05)
    E gera o código PIN numérico exclusivo de 6 dígitos vinculado ao pedido (RN-12)
    E desbloqueia o endereço completo exclusivamente para Roberto Mendes (RN-10, RNF-03)

  Cenário 2: Tratamento de saldo insuficiente com cálculo exato do valor faltante e atalho de recarga [Validação RNF-07]
    Dado que Ana Lima precisa pagar um orçamento aceito de "R$ 250,00", mas seu saldo disponível é de "R$ 180,00"
    Quando ela aciona "Pagar e Proteger em Custódia (R$ 250,00)"
    Então o sistema impede o débito parcial e exibe "Saldo insuficiente: faltam R$ 70,00 para confirmar a custódia."
    E apresenta o botão direto "Recarregar R$ 70,00 via Pix"

  Cenário 3: Inacessibilidade do valor em custódia pelo profissional antes do PIN [Regra RN-12]
    Dado que os "R$ 250,00" do pedido estão retidos em custódia
    Quando Roberto Mendes consulta sua carteira antes da conclusão do serviço
    Então o valor aparece apenas como "Garantido em Custódia" e permanece bloqueado para movimentação até a validação do PIN (RN-12)

  Cenário 4: Proteção contra cobrança duplicada em oscilação de rede no pagamento [Exceção RNF-04 / RNF-09]
    Dado que a conexão móvel de Ana Lima oscila no momento da confirmação de pagamento
    Quando o aplicativo reenvia a requisição com a mesma chave transacional
    Então o servidor confirma uma única retenção de "R$ 250,00" e sincroniza o estado do pedido sem duplicidade (RNF-04, RNF-09)
```

---

#### HU-018: Visualização de custódia pelo profissional e liquidação automática 88%/12%

**Descrição (Padrão Connextra):**

```text
Como um profissional autônomo (Roberto Mendes — P2),
eu quero visualizar o valor garantido em custódia antes de sair para o atendimento e receber automaticamente 88% líquidos na minha carteira disponível após a validação do PIN,
para que eu trabalhe com risco zero de inadimplência.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: `HU-017`

**Rastreabilidade:** `OBJ-03`, `OBJ-05` · `RN-07`, `RN-12`, `RN-13`, `RN-15` · `RNF-04`, `RNF-05`, `RNF-06`, `RNF-07`, `RNF-08`, `RNF-10`

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** 🔴 CRÍTICA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Painel de garantia do profissional e liquidação automática pós-PIN

  Cenário 1: Confirmação visual de custódia assegurada e liquidação automática 88% / 12% pós-PIN [Sucesso]
    Dado que Ana Lima confirmou "R$ 250,00" em custódia e Roberto Mendes visualizou "Pagamento 100% Garantido em Custódia: R$ 250,00" em até 800 ms (RNF-06)
    Quando o serviço é concluído com 4 fotos e validação presencial do PIN sem disputa ativa:
      | Parcela Financeira              | Percentual | Valor Contabilizado |
      | Custódia Bruta Liquidada        | 100%       | R$ 250,00           |
      | Crédito Líquido Profissional    | 88%        | R$ 220,00           |
      | Comissão de Sucesso Plataforma  | 12%        | R$ 30,00            |
    Então o sistema executa transação ACID atômica creditando "R$ 220,00" no saldo disponível de Roberto Mendes (RN-07, RN-13, RNF-04)
    E contabiliza "R$ 30,00" como receita de sucesso da plataforma gravando trilha de auditoria (RNF-05)

  Cenário 2: Precisão centesimal exata em valores quebrados de orçamento [Validação RNF-10]
    Dado que um orçamento aceito e concluído possui valor bruto de "R$ 185,50"
    Quando o sistema calcula a comissão de 12% ("R$ 22,26") e o repasse líquido de 88% ("R$ 163,24")
    Então a soma das parcelas ("R$ 22,26 + R$ 163,24") resulta exatamente em "R$ 185,50" sem perda ou criação de centavos (RN-07, RNF-10)

  Cenário 3: Exibição segregada de recebíveis futuros versus saldo líquido já liberado [Regra RNF-07]
    Dado que Roberto Mendes possui "R$ 220,00" já liquidados e outro pedido de "R$ 180,00" ainda em andamento
    Quando ele abre sua carteira profissional
    Então a tela distingue claramente "Disponível: R$ 220,00" de "Em Custódia (aguardando PIN): R$ 180,00" (RNF-07)

  Cenário 4: Congelamento cautelar da liquidação quando há disputa aberta ou 5 erros de PIN [Exceção RN-12 / RN-13 / RN-15]
    Dado que o pedido entrou em estado "Em Disputa" ou sofreu bloqueio cautelar por 5 erros de PIN (RN-12)
    Quando o motor financeiro avalia os pedidos elegíveis para repasse automático
    Então os "R$ 250,00" permanecem integralmente congelados em custódia aguardando decisão vinculante da analista P4 (RN-13, RN-15)
```

---

#### HU-019: Estornos automáticos em cancelamentos, emergências expiradas e no-show

**Descrição (Padrão Connextra):**

```text
Como um usuário dual (Carlos Souza — P3),
eu quero que cancelamentos de pedidos pagos ou emergências expiradas apliquem automaticamente estorno integral (≥ 6h, recusa em 5 min ou no-show) ou compensação de 20% (< 6h),
para que ambos os lados tenham previsibilidade financeira justa.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: `HU-017`

**Rastreabilidade:** `OBJ-03`, `OBJ-05` · `RN-08`, `RN-09` · `RNF-04`, `RNF-05`, `RNF-10`

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** 🟡 MÉDIA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Aplicação automática das regras de estorno e compensação sobre a custódia

  Cenário 1: Estorno integral de 100% em cancelamento planejado com antecedência mínima de 6 horas [Sucesso]
    Dado que Carlos Souza pagou "R$ 200,00" em custódia para um reparo agendado para daqui a 8 horas
    Quando ele solicita e confirma o cancelamento dentro da janela isenta:
      | Parâmetro do Cancelamento     | Valor Aplicado              |
      | Antecedência até o Agendado   | 8 horas (≥ 6 horas)         |
      | Estorno ao Cliente (100%)     | R$ 200,00                   |
      | Retenção Compensatória        | R$ 0,00                     |
    Então o sistema estorna atomicamente "R$ 200,00" (100%) para o saldo disponível da carteira de Carlos com registro auditável (RN-09, RNF-04, RNF-05)

  Cenário 2: Retenção compensatória de 20% ao profissional em cancelamento tardio com menos de 6 horas [Regra RN-09]
    Dado que Carlos Souza possui um pedido pago de "R$ 200,00" agendado para daqui a 2 horas
    Quando ele confirma o cancelamento tardio
    Então o sistema estorna "R$ 160,00" (80%) à carteira disponível de Carlos e repassa "R$ 40,00" (20%) ao profissional pela agenda bloqueada (RN-09, RNF-10)

  Cenário 3: Estorno imediato de 100% quando emergência expira em 5 minutos ou é recusada [Validação RN-08]
    Dado que um chamado de "Emergência Imediata" reservou "R$ 180,00" em custódia
    Quando o cronômetro de 5 minutos expira sem aceite (ou o profissional convidado recusa o chamado)
    Então o sistema cancela a reserva e devolve imediatamente "R$ 180,00" (100%) ao saldo disponível do cliente (RN-08)

  Cenário 4: Estorno integral de 100% e registro de falta grave em exceção de no-show do profissional [Exceção RN-09]
    Dado que o horário agendado do serviço foi ultrapassado em mais de 30 minutos sem comparecimento do prestador
    Quando o cliente reporta ausência confirmada (no-show)
    Então o sistema estorna "R$ 200,00" (100%) ao cliente e grava ocorrência de falta grave na trilha do prestador (RN-09, RNF-05)
```

#### Especificação de Interface para a Funcionalidade (`FN-05` — Wireframe):

> **Localização da imagem:** `docs/02_refinamento/img/wireframe-fn05-carteira-pix-custodia.png`

![Wireframe - Carteira Digital, Recarga via Pix e Custódia Financeira (Escrow)](./img/wireframe-fn05-carteira-pix-custodia.png)

---

### FN-06: Acompanhamento da Execução, Evidências Fotográficas e Liberação por PIN

> **Valor de Negócio:** Conecta o mundo físico ao contrato digital exigindo linha do tempo transparente em tempo real, **4 evidências fotográficas obrigatórias** da conclusão antes de habilitar o teclado de encerramento (`RN-11`) e validação presencial exclusiva via **PIN de 6 dígitos** com limite persistido de **5 tentativas** (`RN-12`, `RN-13`), garantindo `OBJ-03` e `OBJ-04`.

#### HU-020: Linha do tempo do pedido em tempo real e resposta de emergência em 5 minutos

**Descrição (Padrão Connextra):**

```text
Como uma cliente residencial (Ana Lima — P1),
eu quero acompanhar em tempo real a linha do tempo do meu pedido (aguardando orçamento, aceito, pago em custódia, em andamento e concluído) e o aceite imediato de emergências em até 5 minutos,
para que eu saiba exatamente em que etapa está o atendimento.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: `HU-017`

**Rastreabilidade:** `OBJ-03`, `OBJ-04` · `RN-08`, `RN-09`, `RN-10` · `RNF-03`, `RNF-05`, `RNF-06`, `RNF-07`, `RNF-08`

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** 🟠 ALTA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Acompanhamento em tempo real da linha do tempo do serviço e aceite de emergência

  Cenário 1: Atualização automática das 5 etapas da linha do tempo sem recarregar a tela [Sucesso]
    Dado que Ana Lima acompanha o pedido elétrico contratado com Roberto Mendes
    Quando o pedido transita sequencialmente pelos marcos operacionais:
      | Marco da Linha do Tempo | Gatilho Registrado                                |
      | 1. Aguardando Orçamento | Demanda publicada às 10:12                        |
      | 2. Aceito               | Proposta de Roberto Mendes aceita às 10:35        |
      | 3. Pago em Custódia     | R$ 250,00 protegidos às 10:38                     |
      | 4. Em Andamento         | Execução iniciada no imóvel às 14:02              |
      | 5. Concluído            | 4 fotos e PIN de presença validados às 15:18      |
    Então a linha do tempo atualiza visualmente em até 2 segundos a cada transição com carimbo de horário exato (RNF-05, RNF-06, RNF-07)

  Cenário 2: Transição imediata para Em Andamento no aceite de Emergência dentro de 5 minutos [Regra RN-08]
    Dado que Ana Lima acionou uma "Emergência Imediata" com cronômetro em 03:42 restantes
    Quando Roberto Mendes aciona "Aceitar Emergência Agora"
    Então o pedido salta imediatamente para o estado "Em Andamento" desbloqueando o endereço completo de Ana para Roberto (RN-08, RN-10)

  Cenário 3: Exibição de alerta de atraso após 30 minutos de tolerância no serviço agendado [Validação RN-09]
    Dado que um pedido pago em custódia estava agendado para iniciar às 14:00
    Quando o relógio atinge 14:31 sem início registrado pelo profissional
    Então a linha do tempo exibe alerta "Atraso superior a 30 minutos" habilitando opção de cancelamento com estorno de 100% por no-show (RN-09)

  Cenário 4: Negação de acesso à linha do tempo detalhada para terceiro não vinculado ao pedido [Exceção RNF-03]
    Dado que outro prestador não contratado está autenticado na plataforma sem vínculo com o pedido de Ana Lima
    Quando ele requisita os detalhes ou a linha do tempo daquele pedido na API
    Então o sistema bloqueia a leitura retornando erro de acesso não autorizado (RNF-03)
```

---

#### HU-021: Registro obrigatório de 4 evidências fotográficas da execução concluída

**Descrição (Padrão Connextra):**

```text
Como um profissional autônomo (Roberto Mendes — P2),
eu quero registrar e anexar obrigatoriamente 4 evidências fotográficas da execução concluída com salvamento resiliente antes da liberação do teclado de PIN,
para que a qualidade técnica da entrega fique comprovada.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: `HU-020`

**Rastreabilidade:** `OBJ-03`, `OBJ-04` · `RN-11` · `RNF-01`, `RNF-03`, `RNF-05`, `RNF-06`, `RNF-07`, `RNF-09`, `RNF-10`

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** 🔴 CRÍTICA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Registro das 4 evidências fotográficas obrigatórias ao finalizar a execução

  Cenário 1: Envio das 4 fotos obrigatórias habilitando a etapa de validação por PIN [Sucesso]
    Dado que Roberto Mendes finalizou o reparo elétrico no apartamento de Ana Lima com pedido "Em Andamento"
    Quando ele captura e envia exatamente as 4 evidências fotográficas obrigatórias:
      | Posição | Descrição da Evidência              | Arquivo                  |
      | Foto 1  | Visão geral do quadro finalizado    | exec_foto_01_quadro.jpg  |
      | Foto 2  | Detalhe do disjuntor 40A instalado  | exec_foto_02_detalhe.jpg |
      | Foto 3  | Acabamento e limpeza do local       | exec_foto_03_limpeza.jpg |
      | Foto 4  | Teste funcional com circuito ligado | exec_foto_04_teste.jpg   |
    E aciona "Salvar 4 Evidências e Solicitar PIN"
    Então o sistema armazena as 4 imagens em bucket privado criptografado sob AES-256 acessíveis apenas à cliente, ao profissional e à analista P4 (RNF-01, RNF-03)
    E desbloqueia imediatamente o botão "Inserir PIN de Presença" (RN-11)

  Cenário 2: Teclado de PIN mantido bloqueado com menos de 4 fotos anexadas [Regra RN-11]
    Dado que Roberto Mendes anexou apenas 3 evidências fotográficas da execução
    Quando ele tenta avançar para a tela "Inserir PIN de Presença"
    Então o sistema mantém o teclado de PIN bloqueado (RN-11)
    E exibe a mensagem "Envie obrigatoriamente as 4 evidências fotográficas (faltam: 1 foto) para liberar o PIN."

  Cenário 3: Rejeição de imagem corrompida ou superior a 5 MB [Validação RNF-06]
    Dado que Roberto Mendes seleciona uma imagem corrompida ou de 6,5 MB para a "Foto 4"
    Quando o aplicativo valida o anexo antes do upload
    Então o arquivo é recusado exibindo "Cada foto de evidência deve ser válida (JPG ou PNG) e ter no máximo 5 MB."

  Cenário 4: Persistência local criptografada das fotos já capturadas em queda de sinal [Exceção RNF-09]
    Dado que Roberto Mendes capturou as 4 fotos no corredor interno onde o sinal 4G caiu momentaneamente
    Quando a tentativa de envio falha por falta de rede
    Então o aplicativo mantém as 4 fotos salvas em rascunho local criptografado (RNF-09) e sincroniza o envio assim que a conexão retorna
```

---

#### HU-022: Validação presencial por PIN de 6 dígitos com limite persistido de 5 tentativas

**Descrição (Padrão Connextra):**

```text
Como um profissional autônomo (Roberto Mendes — P2),
eu quero inserir no teclado numérico o PIN de presença de 6 dígitos informado pelo cliente com limite persistido de 5 tentativas no servidor,
para que o serviço seja concluído presencialmente e meu pagamento em custódia seja liberado.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: `HU-018`, `HU-021`

**Rastreabilidade:** `OBJ-03` · `RN-11`, `RN-12`, `RN-13` · `RNF-04`, `RNF-05`, `RNF-06`, `RNF-07`, `RNF-10`

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** 🔴 CRÍTICA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Inserção presencial do PIN de 6 dígitos e controle persistido de tentativas

  Cenário 1: PIN válido inserido na 1ª tentativa concluindo o serviço e liberando o pagamento [Sucesso]
    Dado que as 4 evidências fotográficas foram salvas (RN-11) e Ana Lima informou verbalmente o PIN de presença
    Quando Roberto Mendes digita o código no teclado numérico dedicado e aciona "Confirmar PIN de Presença":
      | Parâmetro da Validação      | Valor Processado                         |
      | PIN Informado               | 482915 (1ª de até 5 tentativas)          |
      | Novo Estado do Pedido       | Concluído                                |
      | Repasse Líquido Liberado    | R$ 220,00 (88% de R$ 250,00)             |
    Então o servidor valida o PIN em transação atômica concluindo o pedido (RN-12, RNF-04)
    E dispara a liquidação imediata de 88% para a carteira de Roberto (RN-13)
    E exibe a confirmação "PIN validado! Serviço concluído e pagamento liberado."

  Cenário 2: Decremento persistido no servidor em tentativa incorreta de PIN [Regra RN-12 / RNF-04]
    Dado que Roberto Mendes está na tela de PIN com 5 tentativas disponíveis
    Quando ele digita o código incorreto "482910" e aciona "Confirmar PIN de Presença"
    Então o servidor persiste imediatamente a tentativa falha mesmo que o aplicativo seja fechado ou haja falha posterior (RN-12, RNF-04, RNF-05)
    E exibe "PIN incorreto. Você ainda possui 4 tentativas restantes."

  Cenário 3: Bloqueio cautelar na 5ª tentativa inválida e abertura automática para P4 [Validação RN-12]
    Dado que Roberto Mendes já errou o PIN 4 vezes neste pedido (1 tentativa restante)
    Quando ele submete um 5º código incorreto "111222"
    Então o sistema bloqueia definitivamente o teclado numérico do pedido (RN-12)
    E mantém os "R$ 250,00" congelados em custódia abrindo automaticamente protocolo de auditoria para a mesa P4 (RN-13)
    E exibe "Limite de 5 tentativas excedido. Custódia protegida e enviada para análise da equipe de mediação."

  Cenário 4: Impossibilidade de zerar contador de tentativas reinstalando ou reabrindo o app [Exceção RNF-04]
    Dado que o pedido acumulou 3 tentativas inválidas de PIN registradas no servidor
    Quando Roberto Mendes fecha e reabre o aplicativo em outro aparelho autenticado
    Então a tela carrega do servidor o contador exato "2 tentativas restantes" sem permitir burla local (RN-12, RNF-04)
```

---

#### HU-023: Conferência das 4 evidências pelo cliente antes da exibição do código PIN

**Descrição (Padrão Connextra):**

```text
Como uma cliente residencial (Ana Lima — P1),
eu quero inspecionar as 4 evidências fotográficas anexadas pelo prestador antes de visualizar na minha tela o código PIN de presença para informá-lo,
para que eu só autorize a liberação da custódia após conferir o serviço pronto.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: `HU-021`

**Rastreabilidade:** `OBJ-03`, `OBJ-04` · `RN-11`, `RN-12` · `RNF-01`, `RNF-03`, `RNF-06`, `RNF-07`, `RNF-08`

**Estimativa (Planning Poker):** `2` pontos

**Prioridade:** 🟡 MÉDIA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Inspeção prévia das 4 evidências fotográficas e exibição segura do PIN ao cliente

  Cenário 1: Visualização das 4 evidências e revelação controlada do PIN de 6 dígitos [Sucesso]
    Dado que Roberto Mendes concluiu o upload das 4 evidências fotográficas no pedido de Ana Lima
    Quando Ana abre a notificação "Confira as 4 fotos do reparo concluído", inspeciona a galeria assinada (RNF-01) e toca em "Conferi o Serviço — Exibir Meu PIN":
      | Etapa de Conferência Cliente | Resultado na Interface                    |
      | Galeria Assinada (≤ 15 min)  | 4/4 fotos da execução conferidas          |
      | Código PIN Exibido           | 482915 (exclusivo para Ana Lima)          |
    Então a tela apresenta o PIN em destaque legível em até 800 ms (RNF-06, RNF-07) com aviso "Informe este PIN apenas presencialmente ao profissional após aprovar o reparo (RN-12)."

  Cenário 2: Ocultação preventiva do PIN enquanto as 4 evidências não forem enviadas [Regra RN-11 / RN-12]
    Dado que o pedido de Ana Lima ainda está "Em Andamento" com 0 ou menos de 4 fotos anexadas pelo prestador
    Quando Ana consulta a tela de acompanhamento do pedido
    Então o código PIN permanece oculto com a mensagem "O PIN será liberado para exibição assim que o profissional registrar as 4 fotos da conclusão (RN-11)."

  Cenário 3: Atalho direto para relatar problema caso a cliente reprove o resultado presencialmente [Validação RNF-07]
    Dado que Ana Lima inspeciona o local e as 4 fotos e constata que o disjuntor continua desarmando
    Quando ela opta por não informar o PIN e aciona "Relatar Problema / Abrir Disputa"
    Então o sistema encaminha Ana diretamente à triagem de mediação mantendo 100% da custódia retida

  Cenário 4: Negação de leitura do PIN pela sessão autenticada do profissional [Exceção RNF-03]
    Dado que o PIN "482915" foi gerado para o pedido de Ana Lima
    Quando o profissional Roberto Mendes requisita qualquer endpoint do pedido em sua sessão
    Então o valor do PIN é omitido e protegido contra leitura indevida pelo perfil profissional (RN-12, RNF-03)
```

#### Especificação de Interface para a Funcionalidade (`FN-06` — Wireframe):

> **Localização da imagem:** `docs/02_refinamento/img/wireframe-fn06-execucao-evidencias-pin.png`

![Wireframe - Acompanhamento da Execução, Evidências Fotográficas e Liberação por PIN](./img/wireframe-fn06-execucao-evidencias-pin.png)

---

### FN-07: Reputação Mútua em Duplo-Cego e Mediação Estruturada de Disputas

> **Valor de Negócio:** Consolida o quarto pilar oficial do **Desperrengue** assegurando avaliações bilaterais sinceras sob **sigilo duplo-cego** até envio mútuo ou **48 horas** (`RN-14`) e protegendo ambas as partes em casos de falha técnica ou bloqueio de PIN mediante **congelamento imediato da custódia** e julgamento vinculante por `P4` (`RN-13`, `RN-15`), cumprindo `OBJ-03` e `OBJ-05`.

#### HU-024: Avaliação do profissional pelo cliente com etiquetas dinâmicas de contexto

**Descrição (Padrão Connextra):**

```text
Como uma cliente residencial (Ana Lima — P1),
eu quero avaliar o profissional após a conclusão do serviço atribuindo de 1 a 5 estrelas, etiquetas dinâmicas de contexto e comentário descritivo,
para que eu reconheça bons prestadores e ajude outros moradores a contratar com confiança.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: `HU-022`

**Rastreabilidade:** `OBJ-05` · `RN-14` · `RNF-05`, `RNF-06`, `RNF-07`, `RNF-08`

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** 🟠 ALTA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Avaliação estruturada do profissional pelo cliente após conclusão do serviço

  Cenário 1: Avaliação positiva 5 estrelas com etiquetas de elogio e comentário opcional [Sucesso]
    Dado que o pedido elétrico de Ana Lima com Roberto Mendes foi encerrado há menos de 7 dias corridos (RN-14)
    Quando Ana abre a tela "Avaliar Profissional" e preenche:
      | Campo                     | Valor Selecionado                                       |
      | Nota em Estrelas          | 5 estrelas                                              |
      | Pergunta Contextual       | O que mais te impressionou?                             |
      | Etiquetas Selecionadas    | Pontualidade, Limpeza impecável, Preço justo            |
      | Comentário Descritivo     | Resolveu o disjuntor rapidamente e deixou tudo limpo.   |
    E aciona "Enviar Avaliação"
    Então o sistema grava a avaliação vinculada ao pedido com timestamp UTC (RNF-05)
    E mantém o conteúdo oculto enquanto aguarda a avaliação de Roberto ou o prazo de 48h (RN-14)

  Cenário 2: Adaptação dinâmica das etiquetas ao selecionar de 1 a 3 estrelas [Validação RNF-07]
    Dado que Ana Lima está avaliando um atendimento insatisfatório
    Quando ela seleciona nota de "2 estrelas"
    Então a interface altera dinamicamente a pergunta para "O que deu errado?" exibindo etiquetas de diagnóstico ("Atraso", "Acabamento incompleto", "Falta de organização")

  Cenário 3: Bloqueio de envio de avaliação sem nota inteira de 1 a 5 estrelas [Validação RNF-07]
    Dado que Ana Lima digitou um comentário mas não selecionou nenhuma estrela
    Quando ela tenta acionar "Enviar Avaliação"
    Então o sistema impede o envio exibindo "Selecione uma nota de 1 a 5 estrelas para registrar sua avaliação."

  Cenário 4: Recusa de avaliação após expiração do prazo limite de 7 dias corridos [Exceção RN-14]
    Dado que um pedido concluído ultrapassou 7 dias corridos sem envio de avaliação pela cliente
    Quando Ana acessa o histórico do pedido e tenta abrir o envio tardio de nota
    Então o sistema bloqueia a submissão exibindo "Prazo de 7 dias para avaliação encerrado (RN-14)."
```

---

#### HU-025: Avaliação do cliente pelo profissional sobre convivência e condições do local

**Descrição (Padrão Connextra):**

```text
Como um profissional autônomo (Roberto Mendes — P2),
eu quero avaliar o cliente após o serviço com nota de 1 a 5 estrelas, 5 critérios objetivos de convivência e relato opcional,
para que outros prestadores conheçam a reputação de respeito e pontualidade do contratante.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: `HU-022`

**Rastreabilidade:** `OBJ-05` · `RN-09`, `RN-14` · `RNF-03`, `RNF-05`, `RNF-06`, `RNF-07`, `RNF-08`

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** 🟠 ALTA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Avaliação bidirecional do cliente pelo profissional após o reparo

  Cenário 1: Registro de avaliação do cliente nos 5 critérios objetivos [Sucesso]
    Dado que Roberto Mendes concluiu o serviço no apartamento de Ana Lima há menos de 7 dias
    Quando ele acessa "Avaliar Cliente" e preenche os 5 critérios objetivos:
      | Critério Avaliado                    | Avaliação            |
      | Nota Geral                           | 5 estrelas           |
      | Fidelidade das fotos e descrição     | Excelente            |
      | Pontualidade no recebimento / PIN    | Excelente            |
      | Segurança e acesso ao local          | Adequado             |
      | Cordialidade e respeito profissional | Excelente            |
    E aciona "Registrar Avaliação do Cliente"
    Então o sistema persiste a avaliação com trilha de auditoria (RNF-05) mantendo-a em sigilo duplo-cego até revelação (RN-14)

  Cenário 2: Visibilidade restrita da reputação do cliente apenas aos profissionais envolvidos [Regra RNF-03]
    Dado que Ana Lima possui nota média consolidada como cliente na plataforma
    Quando prestadores consultam um pedido ou convite aberto por Ana Lima
    Então apenas profissionais autenticados e elegíveis visualizam a nota reputacional de Ana sem exposição pública externa (RNF-03)

  Cenário 3: Impedimento de edição após envio e revelação da avaliação [Regra RN-14]
    Dado que a avaliação enviada por Roberto Mendes já foi revelada
    Quando ele tenta alterar a nota atribuída anteriormente
    Então o sistema bloqueia a edição exibindo "Avaliações publicadas são definitivas e imutáveis (RN-14)."

  Cenário 4: Tentativa de avaliar cliente em pedido cancelado sem execução [Exceção RN-09 / RN-14]
    Dado que um pedido foi cancelado antes do início do atendimento (RN-09)
    Quando o profissional tenta acessar o formulário de avaliação do pedido cancelado
    Então o sistema recusa a operação mantendo a avaliação bidirecional indisponível para demandas não executadas (RN-09, RN-14)
```

---

#### HU-026: Sigilo em duplo-cego e revelação simultânea mútua ou após 48 horas

**Descrição (Padrão Connextra):**

```text
Como um usuário dual (Carlos Souza — P3),
eu quero que as avaliações de cliente e profissional permaneçam ocultas em duplo-cego até que ambos enviem suas notas ou se completem 48 horas,
para que a reputação mútua seja sincera e livre de retaliações.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: `HU-024`, `HU-025`

**Rastreabilidade:** `OBJ-05` · `RN-14` · `RNF-05`, `RNF-06`, `RNF-07`, `RNF-10`

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** 🟠 ALTA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Motor de sigilo duplo-cego e revelação de avaliações em 48 horas

  Cenário 1: Revelação imediata e simultânea assim que a segunda parte conclui sua avaliação [Sucesso]
    Dado que Carlos Souza já havia enviado sua avaliação há 6 horas em pedido concluído
    Quando o profissional submete sua avaliação correspondente na 7ª hora pós-conclusão:
      | Parte Avaliadora       | Momento de Envio | Estado Antes do 2º Envio | Estado Após 2º Envio |
      | Cliente (Carlos Souza) | +06h00           | Oculta (Duplo-Cego)      | Revelada e Imutável  |
      | Profissional           | +07h00           | Pendente                 | Revelada e Imutável  |
    Então o sistema revela simultaneamente as duas avaliações recalculando as médias de ambos os perfis (RN-14, RNF-10)
    E envia notificação em tempo real às duas partes informando "As avaliações deste serviço foram reveladas!" (RNF-06)

  Cenário 2: Ocultação integral enquanto apenas uma das partes avaliou antes de 48 horas [Regra RN-14]
    Dado que o pedido concluído há 6 horas recebeu avaliação apenas do cliente Carlos Souza
    Quando o profissional consulta o pedido antes de enviar sua própria avaliação
    Então o sistema oculta nota e comentário de Carlos exibindo "Avaliação em sigilo duplo-cego: envie sua avaliação ou aguarde o fechamento de 48h (RN-14)."

  Cenário 3: Revelação automática por decurso de 48 horas quando apenas uma parte avaliou [Validação RN-14]
    Dado que apenas uma das partes enviou sua avaliação e a contraparte permaneceu inerte
    Quando completam-se exatamente 48 horas desde o encerramento do pedido
    Então a rotina automática publica a avaliação existente, registra o evento de auditoria (RNF-05) e notifica os envolvidos

  Cenário 4: Submissão tardia entre 48h e 7 dias quando nenhuma parte avaliou na janela inicial [Exceção RN-14]
    Dado que 48 horas transcorreram sem envio de avaliação por nenhuma das duas partes
    Quando qualquer parte envia avaliação posteriormente até o 7º dia corrido
    Então a avaliação enviada após a janela de sigilo de 48h é publicada de forma isolada sem alterar retroativamente outros pedidos (RN-14)
```

---

#### HU-027: Abertura estruturada de disputa com protocolo e congelamento da custódia

**Descrição (Padrão Connextra):**

```text
Como uma cliente residencial (Ana Lima — P1),
eu quero relatar um problema abrindo chamado estruturado de disputa com motivo, fotos probatórias e congelamento imediato da custódia durante a execução ou em até 24 horas em pedidos não quitados por PIN,
para que falhas graves sejam mediadas com garantia financeira.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: `HU-020`

**Rastreabilidade:** `OBJ-03` · `RN-12`, `RN-13`, `RN-15` · `RNF-01`, `RNF-03`, `RNF-04`, `RNF-05`, `RNF-06`, `RNF-07`

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** 🔴 CRÍTICA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Abertura formal de chamado de disputa e congelamento da custódia

  Cenário 1: Abertura de disputa pela cliente com anexos, revisão e protocolo de SLA 24h [Sucesso]
    Dado que o pedido elétrico de Ana Lima ("R$ 250,00" em custódia) não foi quitado por PIN por falha funcional constatada
    Quando Ana acessa "Relatar Problema", preenche a triagem de disputa e revisa os anexos antes do envio:
      | Campo                 | Conteúdo Informado                                        |
      | Motivo da Disputa     | Serviço incompleto ou defeito persistente após intervenção |
      | Relato Detalhado      | Disjuntor instalado desarma ao ligar o chuveiro em 5 min  |
      | Fotos Probatórias     | defeito_disjuntor_1.jpg, quadro_aberto_2.jpg              |
    E confirma em "Enviar Chamado de Mediação"
    Então o sistema congela atomicamente os "R$ 250,00" em custódia alterando o pedido para "Em Disputa" (RN-13, RNF-04)
    E armazena as provas sob criptografia AES-256 (RNF-01, RNF-03) gerando protocolo único com SLA inicial de 24 horas (RN-15)
    E notifica imediatamente Roberto Mendes abrindo prazo de 24 horas para contraditório (RNF-06)

  Cenário 2: Abertura automática de disputa ao atingir o bloqueio de 5 tentativas inválidas de PIN [Regra RN-12]
    Dado que o profissional errou o código PIN pela 5ª vez no pedido
    Quando o bloqueio cautelar é acionado pelo servidor
    Então um ticket de disputa é aberto automaticamente vinculando os logs de tentativas para análise da mesa P4 (RN-12, RNF-05)

  Cenário 3: Rejeição de tentativa tardia de disputa após quitação válida por PIN ou fora de 24h [Exceção RN-13]
    Dado que um pedido já foi validado presencialmente com PIN correto (ou transcorreram mais de 24 horas do término previsto sem PIN)
    Quando uma tentativa intempestiva de abertura de disputa sobre a custódia é submetida
    Então o sistema recusa o congelamento exibindo "A custódia já foi liquidada via PIN presencial ou o prazo de 24h expirou (RN-13)."

  Cenário 4: Acompanhamento visível do status do chamado dentro do pedido [Validação RNF-07]
    Dado que o protocolo de disputa "DSP-2026-0419" está em andamento
    Quando Ana Lima ou Roberto Mendes consulta os detalhes do pedido
    Então o status atualizado do ticket ("Aguardando Contraditório", "Em Análise P4" ou "Resolvido") é exibido com clareza
```

---

#### HU-028: Mesa de mediação vinculante por P4 com contraditório e liquidação/estorno

**Descrição (Padrão Connextra):**

```text
Como uma analista de operações, KYC e mediação (Mariana Costa — P4),
eu quero instruir e julgar disputas analisando as 4 evidências fotográficas, a linha do tempo, o contraditório de 24h e os logs de tentativas de PIN para executar liberação, estorno ou partilha proporcional da custódia,
para que conflitos sejam resolvidos com imparcialidade e lastro probatório.
```

**Dependências:**

- [ ] Nenhuma (história independente)
- [x] Depende de: `HU-022`, `HU-027`

**Rastreabilidade:** `OBJ-03` · `RN-12`, `RN-13`, `RN-15` · `RNF-01`, `RNF-03`, `RNF-04`, `RNF-05`, `RNF-07`, `RNF-08`, `RNF-10`

**Estimativa (Planning Poker):** `8` pontos

**Prioridade:** 🔴 CRÍTICA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Julgamento vinculante de disputas e destinação da custódia pela analista P4

  Cenário 1: Decisão vinculante de partilha proporcional com execução financeira atômica [Sucesso]
    Dado que Mariana Costa (CPF "392.841.678-25") abre o dossiê da disputa "DSP-2026-0419" sobre custódia congelada de "R$ 250,00" (RN-13)
    E analisa via URLs assinadas (RNF-01, RNF-03) as fotos originais do pedido, as 4 fotos da execução, o contraditório enviado em 24h e os logs de PIN
    Quando ela constata execução parcial de 50% do escopo e registra o parecer fundamentado:
      | Campo                     | Valor Definido                                                   |
      | Desfecho Vinculante       | Partilha Proporcional (50% Executado / 50% Estornado)            |
      | Estorno à Cliente (50%)   | R$ 125,00 creditados na carteira de Ana Lima                     |
      | Bruto Executado (50%)     | R$ 125,00 (R$ 110,00 líquidos a Roberto + R$ 15,00 comissão 12%) |
      | Fundamentação Técnica     | Disjuntor instalado, mas reaperto do barramento não concluído    |
    E aciona "Confirmar Decisão Vinculante e Liquidar Custódia"
    Então o sistema executa o rateio em transação ACID atômica zerando o saldo congelado sem sobra centesimal (RN-13, RN-15, RNF-04, RNF-10)
    E grava registro imutável da deliberação notificando ambas as partes (RNF-05)

  Cenário 2: Liberação integral ao profissional quando comprovada conclusão técnica em bloqueio de PIN [Regra RN-12 / RN-15]
    Dado que uma disputa decorreu de 5 erros acidentais de digitação do PIN (RN-12), mas as 4 evidências e a confirmação no contraditório atestam reparo perfeito
    Quando Mariana Costa seleciona "Liberação Integral ao Profissional (88% / 12%)" com justificativa formal
    Então o sistema credita "R$ 220,00" na carteira de Roberto Mendes e "R$ 30,00" à plataforma encerrando o ticket (RN-15)

  Cenário 3: Estorno integral de 100% ao cliente quando comprovada inexecução ou abandono [Validação RN-15]
    Dado que o dossiê comprova abandono do reparo sem entrega funcional sobre a custódia congelada (RN-13)
    Quando Mariana Costa seleciona "Estorno Integral ao Cliente (100%)" com parecer fundamentado
    Então o sistema devolve "R$ 250,00" integralmente à carteira disponível de Ana Lima sem cobrança de comissão (RN-15)

  Cenário 4: Tentativa de encerrar disputa antes da resposta ou do prazo de 24h de contraditório [Exceção RN-15]
    Dado que a contraparte foi notificada há apenas 4 horas e ainda não enviou manifestação
    Quando a analista tenta confirmar um veredito antes do encerramento do prazo de defesa
    Então o sistema bloqueia a decisão precoce exibindo "Aguarde a manifestação da contraparte ou o decurso do prazo de 24h de contraditório (RN-15)."
```

#### Especificação de Interface para a Funcionalidade (`FN-07` — Wireframe):

> **Localização da imagem:** `docs/02_refinamento/img/wireframe-fn07-reputacao-mutua-disputas.png`

![Wireframe - Reputação Mútua em Duplo-Cego e Mediação Estruturada de Disputas](./img/wireframe-fn07-reputacao-mutua-disputas.png)

---

## 3. VALIDAÇÃO INVEST, RESUMO QUANTITATIVO E RASTREABILIDADE

### 3.1. Auditoria de Qualidade INVEST por História de Usuário (`HU-001` a `HU-028`)

Cada uma das **28 Histórias de Usuário** do MVP foi auditada segundo os seis critérios **INVEST** (*Independent, Negotiable, Valuable, Estimable, Small, Testable*), explicitando a posição no grafo acíclico de dependências (DAG) e eliminando histórias épicas de `13 SP` por fatiamento vertical:

| ID | FN | **I** (Indep. / DAG) | **N** (Negoc.) | **V** (Valiosa) | **E** (Estim.) | **S** (Pequena) | **T** (Testável) | Justificativa Técnica de Decomposição e Conformidade |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **HU-001** | `FN-01` | ✅ (`Raiz`) | ✅ | ✅ | ✅ | ✅ (`3`) | ✅ | Raiz zero-dependência do DAG; isola registro civil único (`RN-01`) e validação OTP (`RNF-02`) em ~1,5 dia. |
| **HU-002** | `FN-01` | ✅ (`Após HU-001`) | ✅ | ✅ | ✅ | ✅ (`3`) | ✅ | Escopo coeso de login, cofre de sessão e trava de 5 falhas (`RNF-02`), desacoplado da troca de modo. |
| **HU-003** | `FN-01` | ✅ (`Após HU-002`) | ✅ | ✅ | ✅ | ✅ (`5`) | ✅ | Entrega a conta dual de `P3` e a trava transacional anti-autocontratação (`RN-05`) em fatia autocontida (~2,5 dias). |
| **HU-004** | `FN-01` | ✅ (`Após HU-001`) | ✅ | ✅ | ✅ | ✅ (`2`) | ✅ | Fatia paralela (~1 dia) dedicada ao endereço por CEP e sigilo pré-custódia (`RN-10`) sem acoplar criação de pedido. |
| **HU-005** | `FN-02` | ✅ (`Após HU-002`) | ✅ | ✅ | ✅ | ✅ (`5`) | ✅ | Unifica de forma enxuta documento frente/verso, selfie e scroll obrigatório dos termos (`RN-02`) com rascunho local. |
| **HU-006** | `FN-02` | ✅ (`Após HU-005`) | ✅ | ✅ | ✅ | ✅ (`5`) | ✅ | Modela com clareza a distinção entre categorias reguladas (`CREA`/`CFT` + `NR-10`) e gerais (`CNPJ/MEI` — `RN-03`). |
| **HU-007** | `FN-02` | ✅ (`Após HU-006`) | ✅ | ✅ | ✅ | ✅ (`5`) | ✅ | Materializa a mesa web `P4` com decisão granular por item e URLs assinadas de 15 min (`RNF-01`). |
| **HU-008** | `FN-02` | ✅ (`Após HU-007`) | ✅ | ✅ | ✅ | ✅ (`3`) | ✅ | Evita retrabalho ao prestador permitindo substituir apenas o item reprovado e ativar perfil por link verificado. |
| **HU-009** | `FN-03` | ✅ (`Após HU-004`) | ✅ | ✅ | ✅ | ✅ (`5`) | ✅ | Fatiada da escolha de agenda: foca no assistente de problema + até 4 fotos + rascunho automático (`RNF-09`). |
| **HU-010** | `FN-03` | ✅ (`Após HU-007, 009`) | ✅ | ✅ | ✅ | ✅ (`5`) | ✅ | Isola as regras temporais de Agendado (convite 2h / até 3 propostas) vs. Emergência (radar 5 min — `RN-08`). |
| **HU-011** | `FN-03` | ✅ (`Após HU-007, 010`) | ✅ | ✅ | ✅ | ✅ (`3`) | ✅ | Visão de leitura e alertas em tempo real filtrados por credencial ativa (`RN-03`) e titularidade (`RN-05`). |
| **HU-012** | `FN-03` | ✅ (`Após HU-003, 010`) | ✅ | ✅ | ✅ | ✅ (`2`) | ✅ | História enxuta (~1 dia) para inspeção de perfil público verificado e desistência gratuita pré-custódia (`RN-09`). |
| **HU-013** | `FN-04` | ✅ (`Após HU-011`) | ✅ | ✅ | ✅ | ✅ (`5`) | ✅ | Entrega orçamento gratuito (`RN-04`), cálculo ao vivo `88%/12%`, piso de R$ 80 (`RN-07`) e opção de retirada. |
| **HU-014** | `FN-04` | ✅ (`Após HU-013`) | ✅ | ✅ | ✅ | ✅ (`3`) | ✅ | Painel comparativo puro de até 3 propostas (`RN-06`), negociável em layout e 100% verificável. |
| **HU-015** | `FN-04` | ✅ (`Após HU-014`) | ✅ | ✅ | ✅ | ✅ (`5`) | ✅ | Isola a transação ACID de aceite atômico com chave de idempotência (`RNF-04`) e janela de 30 min (`RN-08`). |
| **HU-016** | `FN-05` | ✅ (`Após HU-001`) | ✅ | ✅ | ✅ | ✅ (`3`) | ✅ | Decompõe a antiga história de 13 SP: foca exclusivamente em saldo segregado e recarga Pix *sandbox* idempotente. |
| **HU-017** | `FN-05` | ✅ (`Após HU-015, 016`) | ✅ | ✅ | ✅ | ✅ (`5`) | ✅ | Segunda fatia financeira: débito da carteira para custódia, geração do PIN e desbloqueio de endereço (`RN-10`, `RN-12`). |
| **HU-018** | `FN-05` | ✅ (`Após HU-017`) | ✅ | ✅ | ✅ | ✅ (`5`) | ✅ | Garante visibilidade prévia da custódia a `P2` e motor contábil exato de liquidação `88%/12%` pós-PIN (`RN-13`). |
| **HU-019** | `FN-05` | ✅ (`Após HU-017`) | ✅ | ✅ | ✅ | ✅ (`3`) | ✅ | Regras matemáticas fechadas de estorno (`100%` ≥ 6h, emergência 5 min ou *no-show*; `80%/20%` < 6h — `RN-09`). |
| **HU-020** | `FN-06` | ✅ (`Após HU-017`) | ✅ | ✅ | ✅ | ✅ (`3`) | ✅ | Linha do tempo reativa em 5 estados e transição imediata de emergência aceita em ≤ 5 min (`RN-08`). |
| **HU-021** | `FN-06` | ✅ (`Após HU-020`) | ✅ | ✅ | ✅ | ✅ (`5`) | ✅ | Impõe a trava probatória das 4 fotos obrigatórias antes do PIN (`RN-11`) com rascunho offline (`RNF-09`). |
| **HU-022** | `FN-06` | ✅ (`Após HU-018, 021`) | ✅ | ✅ | ✅ | ✅ (`5`) | ✅ | Isola o teclado numérico de PIN e o contador de 5 tentativas persistido no servidor (`RN-12`, `RNF-04`). |
| **HU-023** | `FN-06` | ✅ (`Após HU-021`) | ✅ | ✅ | ✅ | ✅ (`2`) | ✅ | Fatia leve (~1 dia) que protege `P1` exibindo o PIN apenas após conferência das 4 fotos da execução. |
| **HU-024** | `FN-07` | ✅ (`Após HU-022`) | ✅ | ✅ | ✅ | ✅ (`3`) | ✅ | Captura da avaliação `Cliente → Profissional` com pílulas dinâmicas por faixa de estrelas, paralela à `HU-025`. |
| **HU-025** | `FN-07` | ✅ (`Após HU-022`) | ✅ | ✅ | ✅ | ✅ (`3`) | ✅ | Captura da avaliação `Profissional → Cliente` em 5 critérios objetivos, independente da interface de `P1`. |
| **HU-026** | `FN-07` | ✅ (`Após HU-024, 025`) | ✅ | ✅ | ✅ | ✅ (`5`) | ✅ | Isola a máquina temporal de duplo-cego (revelação simultânea mútua ou gatilho automático de 48h — `RN-14`). |
| **HU-027** | `FN-07` | ✅ (`Após HU-020`) | ✅ | ✅ | ✅ | ✅ (`5`) | ✅ | Triagem de disputa com revisão de anexos, protocolo SLA 24h e congelamento imediato da custódia (`RN-13`). |
| **HU-028** | `FN-07` | ✅ (`Após HU-022, 027`) | ✅ | ✅ | ✅ | ✅ (`8`) | ✅ | Maior história do MVP (`8 SP` ≈ 3 dias — respeitando o teto sem `13 SP`), cobrindo contraditório de 24h e os 3 vereditos vinculantes de `P4` (`RN-15`). |

---

### 3.2. Resumo Quantitativo Auditado do MVP

Todas as somas, percentuais e conjuntos abaixo foram verificados programaticamente para garantir **0 divergências** entre a Tabela Consolidada (`2.2`), o corpo detalhado (`2.3`) e os artefatos da Etapa 1:

#### A. Distribuição por Nível de Prioridade

| Prioridade | Qtd. de Histórias | Participação (%) | Soma de Story Points | Participação SP (%) | IDs das Histórias |
| :--- | :---: | :---: | :---: | :---: | :--- |
| 🔴 **CRÍTICA** | **17** | 60,7% | **82** | 71,9% | `HU-001`, `HU-002`, `HU-003`, `HU-005`, `HU-006`, `HU-007`, `HU-009`, `HU-010`, `HU-013`, `HU-015`, `HU-016`, `HU-017`, `HU-018`, `HU-021`, `HU-022`, `HU-027`, `HU-028` |
| 🟠 **ALTA** | **7** | 25,0% | **23** | 20,2% | `HU-008`, `HU-011`, `HU-014`, `HU-020`, `HU-024`, `HU-025`, `HU-026` |
| 🟡 **MÉDIA** | **3** | 10,7% | **7** | 6,1% | `HU-004`, `HU-019`, `HU-023` |
| 🟢 **BAIXA** | **1** | 3,6% | **2** | 1,8% | `HU-012` |
| **Total Auditado** | **28** | **100,0%** | **114** | **100,0%** | `HU-001` a `HU-028` |

#### B. Distribuição por Funcionalidade do MVP (`3 a 5 HUs por FN`)

| Funcionalidade do MVP | Épico | Faixa de HUs | Qtd. de HUs | 🔴 Crítica | 🟠 Alta | 🟡 Média | 🟢 Baixa | Story Points | Wireframe Vinculado |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **FN-01** — Cadastro, Autenticação OTP e Conta Multi-Modo | `EP-01` | `HU-001`..`HU-004` | **4** | 3 | 0 | 1 | 0 | **13** | [`wireframe-fn01-cadastro-autenticacao-multimodo.png`](./img/wireframe-fn01-cadastro-autenticacao-multimodo.png) |
| **FN-02** — Verificação Rigorosa de Identidade e Registro Profissional (KYC) | `EP-01` | `HU-005`..`HU-008` | **4** | 3 | 1 | 0 | 0 | **18** | [`wireframe-fn02-verificacao-kyc-credenciais.png`](./img/wireframe-fn02-verificacao-kyc-credenciais.png) |
| **FN-03** — Solicitação Estruturada de Serviço Residencial | `EP-02` | `HU-009`..`HU-012` | **4** | 2 | 1 | 0 | 1 | **15** | [`wireframe-fn03-pedido-servico-emergencia.png`](./img/wireframe-fn03-pedido-servico-emergencia.png) |
| **FN-04** — Envio de Orçamentos Gratuitos, Transparência de Comissão e Aceite Atômico | `EP-02` | `HU-013`..`HU-015` | **3** | 2 | 1 | 0 | 0 | **13** | [`wireframe-fn04-orcamentos-gratuitos-aceite.png`](./img/wireframe-fn04-orcamentos-gratuitos-aceite.png) |
| **FN-05** — Carteira Digital, Recarga via Pix e Custódia Financeira (Escrow) | `EP-03` | `HU-016`..`HU-019` | **4** | 3 | 0 | 1 | 0 | **16** | [`wireframe-fn05-carteira-pix-custodia.png`](./img/wireframe-fn05-carteira-pix-custodia.png) |
| **FN-06** — Acompanhamento da Execução, Evidências Fotográficas e Liberação por PIN | `EP-03` | `HU-020`..`HU-023` | **4** | 2 | 1 | 1 | 0 | **15** | [`wireframe-fn06-execucao-evidencias-pin.png`](./img/wireframe-fn06-execucao-evidencias-pin.png) |
| **FN-07** — Reputação Mútua em Duplo-Cego e Mediação Estruturada de Disputas | `EP-04` | `HU-024`..`HU-028` | **5** | 2 | 3 | 0 | 0 | **24** | [`wireframe-fn07-reputacao-mutua-disputas.png`](./img/wireframe-fn07-reputacao-mutua-disputas.png) |
| **Total Auditado** | — | `HU-001`..`HU-028` | **28** | **17** | **7** | **3** | **1** | **114** | **7 wireframes PNG** |

#### C. Distribuição por Persona Protagonista e por Escala Fibonacci

| Persona Protagonista | Qtd. de HUs | Soma de SP | IDs Vinculados |
| :--- | :---: | :---: | :--- |
| **P1 — Ana Lima** (Cliente Residencial) | **11** | **39** | `HU-001`, `HU-004`, `HU-009`, `HU-010`, `HU-014`, `HU-016`, `HU-017`, `HU-020`, `HU-023`, `HU-024`, `HU-027` |
| **P2 — Roberto Mendes** (Profissional Autônomo Verificado) | **9** | **39** | `HU-002`, `HU-005`, `HU-006`, `HU-011`, `HU-013`, `HU-018`, `HU-021`, `HU-022`, `HU-025` |
| **P3 — Carlos Souza** (Usuário Dual — Profissional e Cliente) | **6** | **23** | `HU-003`, `HU-008`, `HU-012`, `HU-015`, `HU-019`, `HU-026` |
| **P4 — Mariana Costa** (Analista de Operações, KYC e Mediação) | **2** | **13** | `HU-007`, `HU-028` |
| **Total Auditado** | **28** | **114** | **112 cenários BDD/Gherkin (4 cenários × 28 HUs)** |

| Tamanho Planning Poker (Fibonacci) | Qtd. de HUs | Soma de SP | IDs das Histórias |
| :--- | :---: | :---: | :--- |
| `1 SP` (~0,5 dia) | 0 | 0 | — |
| `2 SP` (~1,0 dia) | **3** | **6** | `HU-004`, `HU-012`, `HU-023` |
| `3 SP` (~1,5 dia) | **10** | **30** | `HU-001`, `HU-002`, `HU-008`, `HU-011`, `HU-014`, `HU-016`, `HU-019`, `HU-020`, `HU-024`, `HU-025` |
| `5 SP` (~2,5 dias) | **14** | **70** | `HU-003`, `HU-005`, `HU-006`, `HU-007`, `HU-009`, `HU-010`, `HU-013`, `HU-015`, `HU-017`, `HU-018`, `HU-021`, `HU-022`, `HU-026`, `HU-027` |
| `8 SP` (~3,0 dias — teto máximo) | **1** | **8** | `HU-028` |
| `13 SP` (vedado no refinamento) | **0** | **0** | Zero histórias superdimensionadas (antigas USs de 13 SP decompostas) |
| **Total Auditado** | **28** | **114** | Média de **4,07 SP** por História de Usuário |

---

### 3.3. Matriz de Rastreabilidade Ponta a Ponta (`Objetivo → Persona → FN → HU → RN/RNF → Wireframe`)

| HU | FN | Objetivo(s) | Persona | Regras de Negócio (`RN`) | Requisitos Não Funcionais (`RNF`) | Cenários BDD | Wireframe de Referência |
| :--- | :---: | :--- | :---: | :--- | :--- | :---: | :--- |
| **HU-001** | `FN-01` | `OBJ-01` | `P1` | `RN-01` | `RNF-01`, `RNF-02`, `RNF-06`, `RNF-07`, `RNF-08`, `RNF-10` | 4 | `wireframe-fn01-cadastro-autenticacao-multimodo.png` (Tela 1) |
| **HU-002** | `FN-01` | `OBJ-01` | `P2` | `RN-01` | `RNF-01`, `RNF-02`, `RNF-07`, `RNF-08` | 4 | `wireframe-fn01-cadastro-autenticacao-multimodo.png` (Tela 2) |
| **HU-003** | `FN-01` | `OBJ-01`, `OBJ-04` | `P3` | `RN-01`, `RN-05` | `RNF-02`, `RNF-03`, `RNF-07`, `RNF-10` | 4 | `wireframe-fn01-cadastro-autenticacao-multimodo.png` (Tela 2) |
| **HU-004** | `FN-01` | `OBJ-04` | `P1` | `RN-10` | `RNF-01`, `RNF-03`, `RNF-06`, `RNF-07`, `RNF-10` | 4 | `wireframe-fn01-cadastro-autenticacao-multimodo.png` (Tela 3) |
| **HU-005** | `FN-02` | `OBJ-01`, `OBJ-04` | `P2` | `RN-02` | `RNF-01`, `RNF-03`, `RNF-06`, `RNF-07`, `RNF-09` | 4 | `wireframe-fn02-verificacao-kyc-credenciais.png` (Tela 1) |
| **HU-006** | `FN-02` | `OBJ-01`, `OBJ-04` | `P2` | `RN-02`, `RN-03` | `RNF-01`, `RNF-06`, `RNF-07`, `RNF-10` | 4 | `wireframe-fn02-verificacao-kyc-credenciais.png` (Tela 2) |
| **HU-007** | `FN-02` | `OBJ-01`, `OBJ-04` | `P4` | `RN-02`, `RN-03` | `RNF-01`, `RNF-03`, `RNF-05`, `RNF-08`, `RNF-10` | 4 | `wireframe-fn02-verificacao-kyc-credenciais.png` (Tela 3) |
| **HU-008** | `FN-02` | `OBJ-01` | `P3` | `RN-02` | `RNF-01`, `RNF-05`, `RNF-06`, `RNF-07`, `RNF-08`, `RNF-09` | 4 | `wireframe-fn02-verificacao-kyc-credenciais.png` (Tela 2) |
| **HU-009** | `FN-03` | `OBJ-02`, `OBJ-04` | `P1` | `RN-03`, `RN-04`, `RN-10` | `RNF-01`, `RNF-03`, `RNF-06`, `RNF-07`, `RNF-09`, `RNF-10` | 4 | `wireframe-fn03-pedido-servico-emergencia.png` (Tela 1) |
| **HU-010** | `FN-03` | `OBJ-02`, `OBJ-04` | `P1` | `RN-02`, `RN-03`, `RN-06`, `RN-08` | `RNF-05`, `RNF-06`, `RNF-07`, `RNF-08`, `RNF-10` | 4 | `wireframe-fn03-pedido-servico-emergencia.png` (Tela 2) |
| **HU-011** | `FN-03` | `OBJ-02`, `OBJ-04` | `P2` | `RN-02`, `RN-03`, `RN-05`, `RN-08`, `RN-10` | `RNF-03`, `RNF-06`, `RNF-07`, `RNF-08` | 4 | `wireframe-fn03-pedido-servico-emergencia.png` (Tela 3) |
| **HU-012** | `FN-03` | `OBJ-02` | `P3` | `RN-05`, `RN-06`, `RN-09` | `RNF-05`, `RNF-06`, `RNF-07` | 4 | `wireframe-fn03-pedido-servico-emergencia.png` (Telas 2–3) |
| **HU-013** | `FN-04` | `OBJ-02`, `OBJ-05` | `P2` | `RN-02`, `RN-03`, `RN-04`, `RN-05`, `RN-06`, `RN-07` | `RNF-05`, `RNF-06`, `RNF-07`, `RNF-08`, `RNF-10` | 4 | `wireframe-fn04-orcamentos-gratuitos-aceite.png` (Tela 1) |
| **HU-014** | `FN-04` | `OBJ-02`, `OBJ-05` | `P1` | `RN-02`, `RN-03`, `RN-04`, `RN-06` | `RNF-06`, `RNF-07`, `RNF-08` | 4 | `wireframe-fn04-orcamentos-gratuitos-aceite.png` (Tela 2) |
| **HU-015** | `FN-04` | `OBJ-02`, `OBJ-05` | `P3` | `RN-06`, `RN-08` | `RNF-04`, `RNF-05`, `RNF-06`, `RNF-07`, `RNF-10` | 4 | `wireframe-fn04-orcamentos-gratuitos-aceite.png` (Tela 3) |
| **HU-016** | `FN-05` | `OBJ-03` | `P1` | `RN-07` | `RNF-04`, `RNF-05`, `RNF-06`, `RNF-07`, `RNF-08`, `RNF-09`, `RNF-10` | 4 | `wireframe-fn05-carteira-pix-custodia.png` (Tela 1) |
| **HU-017** | `FN-05` | `OBJ-03`, `OBJ-05` | `P1` | `RN-08`, `RN-10`, `RN-12` | `RNF-03`, `RNF-04`, `RNF-05`, `RNF-06`, `RNF-07`, `RNF-09`, `RNF-10` | 4 | `wireframe-fn05-carteira-pix-custodia.png` (Tela 2) |
| **HU-018** | `FN-05` | `OBJ-03`, `OBJ-05` | `P2` | `RN-07`, `RN-12`, `RN-13`, `RN-15` | `RNF-04`, `RNF-05`, `RNF-06`, `RNF-07`, `RNF-08`, `RNF-10` | 4 | `wireframe-fn05-carteira-pix-custodia.png` (Tela 3) |
| **HU-019** | `FN-05` | `OBJ-03`, `OBJ-05` | `P3` | `RN-08`, `RN-09` | `RNF-04`, `RNF-05`, `RNF-10` | 4 | `wireframe-fn05-carteira-pix-custodia.png` (Telas 2–3) |
| **HU-020** | `FN-06` | `OBJ-03`, `OBJ-04` | `P1` | `RN-08`, `RN-09`, `RN-10` | `RNF-03`, `RNF-05`, `RNF-06`, `RNF-07`, `RNF-08` | 4 | `wireframe-fn06-execucao-evidencias-pin.png` (Tela 1) |
| **HU-021** | `FN-06` | `OBJ-03`, `OBJ-04` | `P2` | `RN-11` | `RNF-01`, `RNF-03`, `RNF-05`, `RNF-06`, `RNF-07`, `RNF-09`, `RNF-10` | 4 | `wireframe-fn06-execucao-evidencias-pin.png` (Tela 2) |
| **HU-022** | `FN-06` | `OBJ-03` | `P2` | `RN-11`, `RN-12`, `RN-13` | `RNF-04`, `RNF-05`, `RNF-06`, `RNF-07`, `RNF-10` | 4 | `wireframe-fn06-execucao-evidencias-pin.png` (Tela 3) |
| **HU-023** | `FN-06` | `OBJ-03`, `OBJ-04` | `P1` | `RN-11`, `RN-12` | `RNF-01`, `RNF-03`, `RNF-06`, `RNF-07`, `RNF-08` | 4 | `wireframe-fn06-execucao-evidencias-pin.png` (Telas 2–3) |
| **HU-024** | `FN-07` | `OBJ-05` | `P1` | `RN-14` | `RNF-05`, `RNF-06`, `RNF-07`, `RNF-08` | 4 | `wireframe-fn07-reputacao-mutua-disputas.png` (Tela 1) |
| **HU-025** | `FN-07` | `OBJ-05` | `P2` | `RN-09`, `RN-14` | `RNF-03`, `RNF-05`, `RNF-06`, `RNF-07`, `RNF-08` | 4 | `wireframe-fn07-reputacao-mutua-disputas.png` (Tela 1) |
| **HU-026** | `FN-07` | `OBJ-05` | `P3` | `RN-14` | `RNF-05`, `RNF-06`, `RNF-07`, `RNF-10` | 4 | `wireframe-fn07-reputacao-mutua-disputas.png` (Tela 1) |
| **HU-027** | `FN-07` | `OBJ-03` | `P1` | `RN-12`, `RN-13`, `RN-15` | `RNF-01`, `RNF-03`, `RNF-04`, `RNF-05`, `RNF-06`, `RNF-07` | 4 | `wireframe-fn07-reputacao-mutua-disputas.png` (Tela 2) |
| **HU-028** | `FN-07` | `OBJ-03` | `P4` | `RN-12`, `RN-13`, `RN-15` | `RNF-01`, `RNF-03`, `RNF-04`, `RNF-05`, `RNF-07`, `RNF-08`, `RNF-10` | 4 | `wireframe-fn07-reputacao-mutua-disputas.png` (Tela 3) |

---

## 4. Navegação entre Artefatos

| Direção | Documento | Vínculo |
| :--- | :--- | :--- |
| **Índice Principal** | README Executivo do Repositório | [`../../README.md`](../../README.md) |
| **Etapa Anterior (Etapa 1)** | Visão do Produto, Personas (`P1`..`P4`) e Product Backlog Inicial (v1) | [`../01_descoberta/01_visao_do_produto.md`](../01_descoberta/01_visao_do_produto.md) · [`../01_descoberta/02_personas.md`](../01_descoberta/02_personas.md) · [`../01_descoberta/03_product_backlog.md`](../01_descoberta/03_product_backlog.md) |
| **Próxima Etapa (Etapa 3)** | Análise de Sistemas: Cartões CRC, Modelo de Domínio UML 2.5 e Diagramas de Sequência | [`../03_analise/01_analise_de_sistemas.md`](../03_analise/01_analise_de_sistemas.md) |
