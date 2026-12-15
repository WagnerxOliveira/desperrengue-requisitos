# Modelagem de Personas — Desperrengue

> **Projeto / Produto:** **Desperrengue** — Marketplace Mobile de Serviços Residenciais Verificados  
> **Disciplina:** Requisitos de Software — **Prof.** Luiz Gomes (Grupo 14 — Etapa 1: Descoberta · Etapa 2: Refinamento · Etapa 3: Análise de Sistemas)  
> **Alunos:** Wagner Oliveira, Washington Freitas, Gabriel de Araújo  
> **Autor:** Wagner Oliveira Claudiano ([@WagnerxOliveira](https://github.com/WagnerxOliveira))  
> **Repositório Oficial:** [`https://github.com/WagnerxOliveira/desperrengue-requisitos`](https://github.com/WagnerxOliveira/desperrengue-requisitos)  
> **Artefato:** `docs/01_descoberta/02_personas.md`  
> **Referenciais Normativos:** IEEE 29148:2018 · BABOK v3 · Design Centrado no Usuário · Rastreabilidade para Funcionalidades e Histórias de Usuário

---

## Sumário

1. [Metodologia de Modelagem e Cobertura do Ecossistema](#1-metodologia-de-modelagem-e-cobertura-do-ecossistema)
2. [P1 — Ana Lima (Cliente Residencial)](#2-p1--ana-lima-cliente-residencial)
3. [P2 — Roberto Mendes (Profissional Autônomo Verificado)](#3-p2--roberto-mendes-profissional-autônomo-verificado)
4. [P3 — Carlos Souza (Usuário Dual — Profissional e Cliente)](#4-p3--carlos-souza-usuário-dual--profissional-e-cliente)
5. [P4 — Mariana Costa (Analista de Operações, KYC e Mediação)](#5-p4--mariana-costa-analista-de-operações-kyc-e-mediação)
6. [Matriz Comparativa e Rastreabilidade Consolidada das Personas](#6-matriz-comparativa-e-rastreabilidade-consolidada-das-personas)
7. [Navegação entre Artefatos](#7-navegação-entre-artefatos)

---

## 1. Metodologia de Modelagem e Cobertura do Ecossistema

Em um marketplace bilateral transacional de serviços residenciais, modelar apenas o cliente final e o prestador gera pontos cegos críticos de arquitetura de requisitos — como a alternância de papéis em conta única (comum entre trabalhadores autônomos que também são moradores contratantes) e a operação humana de auditoria documental e mediação de conflitos. Por essa razão, a engenharia de requisitos do **Desperrengue** estabelece **quatro personas complementares e 100% rastreadas**:

| ID | Persona | Papel no Domínio | Dimensão Governada no MVP |
| :--- | :--- | :--- | :--- |
| **`P1`** | **Ana Lima** | Cliente Residencial | Demanda agendada e emergencial, comparação de até 3 orçamentos gratuitos, custódia segura e validação presencial por PIN. |
| **`P2`** | **Roberto Mendes** | Profissional Autônomo Verificado | Credenciamento técnico (`CREA`/`CFT`/`NR-10`), envio gratuito de propostas com transparência de 12%, execução com 4 fotos e liquidação sem calote. |
| **`P3`** | **Carlos Souza** | Usuário Dual (Profissional + Cliente) | Conta multi-modo unificada, trava anti-autocontratação (`RN-05`), reenvio cirúrgico de KYC, aceite atômico, estornos e reputação cega. |
| **`P4`** | **Mariana Costa** | Analista de Operações, KYC e Mediação | Governança interna de *Trust & Safety*, auditoria de documentos/registros profissionais e arbitragem vinculante de disputas. |

---

## 2. P1 — Ana Lima (Cliente Residencial)

> *"Quero contratar alguém de confiança para entrar no meu apartamento sem sofrer cobrança abusiva só pelo orçamento e sem medo de pagar adiantado por um serviço malfeito."*

### 2.1. Ficha Demográfica e Perfil

| Atributo | Especificação |
| :--- | :--- |
| **Nome Completo** | Ana Carolina Lima |
| **Idade / Estado Civil** | 34 anos · Solteira (mora sozinha em apartamento próprio de 2 quartos) |
| **Ocupação e Renda** | Analista Plena de Recursos Humanos (regime híbrido) · Renda mensal de R$ 7.200,00 |
| **Localização** | Vila Mariana, São Paulo — SP (`CEP 04101-300`) |
| **Dados de Homologação BDD** | CPF `348.912.508-87` · `ana.lima@email.com` · `(11) 98742-3109` |
| **Dispositivo Principal** | Smartphone Android 14 (conectividade 5G e Wi-Fi residencial; uso intenso de Pix) |

### 2.2. Contexto Real de Uso
Ana trabalha em jornada intensa e não possui ferramentas nem conhecimento técnico para resolver problemas domésticos como disjuntor desarmando no quadro elétrico, vazamento sob a pia da cozinha ou infiltração no banheiro. No último semestre, contratou um contato indicado em grupo de mensagens que cobrou R$ 120,00 apenas para "olhar o defeito", apresentou um orçamento verbal inflacionado e nunca mais respondeu após receber metade do valor adiantado via Pix direto. Desde então, Ana sente forte insegurança ao fornecer o número do seu apartamento a desconhecidos antes de fechar negócio.

### 2.3. Objetivos, Dores, Hábitos e Critérios de Confiança

- **Objetivos Primários:**
  - Encontrar rapidamente profissionais verificados tanto para reparos agendados quanto para emergências domésticas inadiáveis (radar de 5 minutos).
  - Receber e comparar até **3 orçamentos gratuitos** com preço final fechado antes de assumir qualquer compromisso financeiro.
  - Manter o complemento do seu apartamento oculto até a contratação efetiva e reter o pagamento em custódia até ver o reparo pronto.
  - Inspecionar evidências fotográficas da conclusão antes de informar o PIN presencial que libera o dinheiro ao prestador.
- **Dores e Frustrações:**
  - Cobranças surpresa de "taxa de deslocamento/orçamento" sem qualquer serviço executado.
  - Impossibilidade de verificar no WhatsApp se um eletricista realmente possui registro técnico ativo (`CREA`/`CFT` e `NR-10`).
  - Prestadores que confirmam horário verbalmente, não aparecem (*no-show*) e deixam o morador esperando o dia inteiro.
  - Receio de avaliar negativamente um atendimento ruim e sofrer retaliação da outra parte conhecendo seu endereço.
- **Hábitos Digitais:**
  - Realiza 100% dos pagamentos cotidianos via Pix, exige clareza de status em tempo real (estilo apps de mobilidade e entrega) e lê avaliações recentes antes de qualquer compra.
- **Critérios Inegociáveis de Confiança:**
  - Selo visível de identidade e registro profissional verificados pela plataforma, custódia financeira (*escrow*) e avaliação cega.

### 2.4. Rastreabilidade Direta (`P1`)
- **Funcionalidades do MVP Protagonizadas:** `FN-01`, `FN-03`, `FN-04`, `FN-05`, `FN-06`, `FN-07` *(Pós-MVP: `FN-08`, `FN-09`, `FN-10`, `FN-11`, `FN-12`)*.
- **Histórias de Usuário Protagonizadas (`11 HUs` · `39 SP`):** `HU-001`, `HU-004`, `HU-009`, `HU-010`, `HU-014`, `HU-016`, `HU-017`, `HU-020`, `HU-023`, `HU-024`, `HU-027`.

---

## 3. P2 — Roberto Mendes (Profissional Autônomo Verificado)

> *"Tenho registro técnico ativo e 15 anos de profissão. Quero que o cliente confie no que eu comprovo, sem eu perder manhãs inteiras dando orçamento de graça pela cidade ou tomando calote depois do serviço pronto."*

### 3.1. Ficha Demográfica e Perfil

| Atributo | Especificação |
| :--- | :--- |
| **Nome Completo** | Roberto Carlos Mendes |
| **Idade / Experiência** | 42 anos · Casado · 15 anos de atuação em instalações e manutenção elétrica residencial |
| **Qualificação Formal** | Técnico em Eletrotécnica com registro ativo (`CFT-SP 04819273-5` / acervo `CREA-SP`), `NR-10` vigente e MEI |
| **Localização e Raio** | Mooca, São Paulo — SP (atende raio de até 15 km na capital) |
| **Dados de Homologação BDD** | CPF `274.615.838-83` · CNPJ MEI `41.827.365/0001-71` · `roberto.mendes@email.com` · `(11) 99418-6520` |
| **Dispositivo Principal** | Smartphone Android 13 (uso em campo com rede móvel 4G, sujeito a oscilações em subsolos e áreas técnicas) |

### 3.2. Contexto Real de Uso
Roberto executa desde trocas de disjuntores, quadros de distribuição bifásicos e aterramento até atendimentos emergenciais de curto-circuito. Apesar da alta competência técnica, sofre com a instabilidade da prospecção informal: chega a gastar duas horas no trânsito paulistano e combustível próprio para avaliar um reparo que o morador recusa. Já testou aplicativos de compra de *leads*, nos quais precisava pagar antecipadamente por pacotes de moedas apenas para desbloquear o telefone do cliente — descobrindo que vários outros curiosos sem formação já haviam oferecido preços inexequíveis. Além disso, já enfrentou clientes que alegaram "falta de limite no Pix" após o conserto finalizado.

### 3.3. Objetivos, Dores, Hábitos e Critérios de Confiança

- **Objetivos Primários:**
  - Receber pedidos de serviço já instruídos com descrição clara e fotos reais do defeito para orçar à distância sem custo de anúncio.
  - Destacar seu registro técnico verificado (`CFT`/`CREA` + `NR-10`) e não concorrer em elétrica com pessoas sem habilitação (`RN-03`).
  - Visualizar exatamente quanto receberá líquido (**88%**, descontada a comissão única de **12%**) antes de enviar o orçamento.
  - Deslocar-se apenas quando **100% do valor acordado já estiver retido em custódia** na plataforma, com liberação imediata via PIN na conclusão.
- **Dores e Frustrações:**
  - Perda recorrente de tempo produtivo e combustível em visitas presenciais de orçamento não convertidas.
  - Plataformas que cobram por *lead* frio independentemente do fechamento do serviço.
  - Inadimplência ou tentativas de pechincha forçada após a execução técnica já concluída.
  - Perda de fotos de comprovação quando o sinal de celular oscila dentro de casas térreas ou garagens (`RNF-09`).
- **Hábitos Digitais:**
  - Prefere interfaces diretas com botões amplos (`44 × 44 dp`), notificações sonoras claras para emergências e cálculo financeiro transparente na tela.
- **Critérios Inegociáveis de Confiança:**
  - Confirmação visível de custódia garantida antes da saída, regra clara de 4 fotos probatórias e avaliação também sobre o comportamento do cliente.

### 3.4. Rastreabilidade Direta (`P2`)
- **Funcionalidades do MVP Protagonizadas:** `FN-01`, `FN-02`, `FN-03`, `FN-04`, `FN-05`, `FN-06`, `FN-07` *(Pós-MVP: `FN-08`, `FN-09`, `FN-10`, `FN-11`, `FN-12`)*.
- **Histórias de Usuário Protagonizadas (`9 HUs` · `39 SP`):** `HU-002`, `HU-005`, `HU-006`, `HU-011`, `HU-013`, `HU-018`, `HU-021`, `HU-022`, `HU-025`.

---

## 4. P3 — Carlos Souza (Usuário Dual — Profissional e Cliente)

> *"Durante a semana sou pintor chamado para renovar apartamentos; no fim de semana sou o morador precisando de um encanador sério em casa. Quero resolver os dois lados em uma conta só, sem burocracia e sem confusão."*

### 4.1. Ficha Demográfica e Perfil

| Atributo | Especificação |
| :--- | :--- |
| **Nome Completo** | Carlos Eduardo Souza |
| **Idade / Perfil Duplo** | 28 anos · Pintor residencial autônomo formalizado (MEI) e proprietário de apartamento recém-adquirido |
| **Localização** | Cambuí, Campinas — SP (`CEP 13025-150`) |
| **Dados de Homologação BDD** | CPF `419.527.368-46` · CNPJ MEI `38.614.920/0001-72` · `carlos.souza@email.com` · `(19) 99235-7841` |
| **Dispositivo Principal** | Smartphone iOS 17 (alta familiaridade com carteiras digitais, QR Code Pix e alternância de perfis) |

### 4.2. Contexto Real de Uso
Carlos atua profissionalmente com pintura fina, emassamento e tratamento de trincas superficiais, mas não executa reparos hidráulicos nem elétricos. Em seu próprio apartamento em Campinas, frequentemente precisa contratar encanadores ou eletricistas verificados. Em plataformas convencionais, era obrigado a manter dois aplicativos distintos ou deslogar e logar com dois e-mails diferentes porque o sistema bloqueava o mesmo CPF em ambos os papéis. Também já passou pela frustração de ter um cadastro profissional travado por semanas sem saber qual foto do documento precisava ser reenviada.

### 4.3. Objetivos, Dores, Hábitos e Critérios de Confiança

- **Objetivos Primários:**
  - Alternar instantaneamente entre os modos **Cliente** e **Profissional** em uma única conta autenticada, preservando o último modo utilizado (`FN-01`).
  - Acompanhar de forma transparente o status da sua verificação KYC e reenviar apenas o item reprovado sem perder o restante do cadastro (`FN-02`).
  - Aceitar propostas de outros prestadores com garantia de exclusividade (aceite atômico) e regras claras de cancelamento/estorno (`FN-04`, `FN-05`).
  - Contar com avaliações ocultas em duplo-cego (48h) tanto quando trabalha como pintor quanto quando contrata como morador (`FN-07`).
- **Dores e Frustrações:**
  - Ter de criar dois cadastros separados (com e-mails e telefones duplicados) para ofertar pintura e contratar hidráulica/elétrica.
  - Reprovações genéricas de documentos em cadastros digitais que obrigam a preencher tudo do zero sem indicar o motivo exato.
  - Falta de clareza sobre reembolsos quando um imprevisto obriga a cancelar um pedido agendado ou quando uma emergência expira sem atendimento.
  - Risco de confusão visual entre o painel de ganhos como prestador e o saldo de contratação como cliente, ou brechas de autoatendimento que minam a credibilidade do ranking.
- **Hábitos Digitais:**
  - Usuário intenso de bancos digitais e *superapps*; valoriza feedback visual imediato de qual modo está ativo e histórico unificado.
- **Critérios Inegociáveis de Confiança:**
  - Segregação visual cristalina entre modo Cliente e modo Profissional, trava rigorosa anti-autocontratação (`RN-05`) e regras automáticas de estorno (`RN-09`).

### 4.4. Rastreabilidade Direta (`P3`)
- **Funcionalidades do MVP Protagonizadas:** `FN-01`, `FN-02`, `FN-03`, `FN-04`, `FN-05`, `FN-07` *(atua operacionalmente também em `FN-06` conforme o papel assumido; Pós-MVP: `FN-08`, `FN-09`, `FN-10`, `FN-11`, `FN-12`)*.
- **Histórias de Usuário Protagonizadas (`6 HUs` · `23 SP`):** `HU-003`, `HU-008`, `HU-012`, `HU-015`, `HU-019`, `HU-026`.

---

## 5. P4 — Mariana Costa (Analista de Operações, KYC e Mediação)

> *"Confiança não nasce de autodeclaração: nasce de documento legível conferido com selfie, registro profissional válido e decisão de disputa baseada em fotos reais da execução e logs auditáveis de PIN."*

### 5.1. Ficha Demográfica e Perfil

| Atributo | Especificação |
| :--- | :--- |
| **Nome Completo** | Mariana Figueiredo Costa |
| **Idade / Formação** | 31 anos · Bacharel em Direito e Especialista em Prevenção a Fraudes (*Trust & Safety*) e Resolução Online de Disputas (ODR) |
| **Cargo na Plataforma** | Analista Sênior de Operações, Credenciamento KYC e Mediação de Disputas do **Desperrengue** |
| **Localização** | São Paulo — SP (operação interna em estação de trabalho segura) |
| **Dados de Homologação BDD** | CPF `392.841.678-25` · `mariana.costa@desperrengue.com.br` |
| **Dispositivo Principal** | Estação Web Desktop (monitores duplos Full HD, navegadores Chrome/Edge atualizados, navegação ágil por teclado) |

### 5.2. Contexto Real de Uso
Mariana lidera a barreira de entrada e a última instância administrativa de conflitos do **Desperrengue**. Diariamente, analisa a fila de novos cadastros profissionais verificando se o documento de identidade (frente e verso) é autêntico e legível, se a selfie corresponde ao titular e se os registros informados para categorias reguladas (`CREA`, `CFT`, `NR-10`) ou `CNPJ/MEI` são válidos. Em paralelo, atua quando um reparo entra em litígio — seja porque o cliente relatou defeito na entrega e recusou informar o PIN, seja porque o profissional atingiu o bloqueio cautelar de 5 tentativas inválidas de PIN (`RN-12`).

### 5.3. Objetivos, Dores, Hábitos e Critérios de Confiança

- **Objetivos Primários:**
  - Auditar dossiês de KYC em até **24h úteis** (`OBJ-01`), aprovando perfis aptos ou reprovando apenas o item irregular com motivo padronizado e orientativo.
  - Acessar documentos sensíveis exclusivamente por URLs temporárias assinadas (`≤ 15 min` — `RNF-01`), sem downloads locais desprotegidos.
  - Instruir e julgar disputas com contraditório formal de **24 horas**, confrontando o pedido original, o orçamento aceito, as **4 evidências fotográficas da execução** e o log imutável de tentativas de PIN (`RN-15`).
  - Executar atomicamente sobre a custódia congelada o veredito cabível: **liberação integral (`88%/12%`)**, **estorno integral (`100%` cliente)** ou **partilha proporcional**.
- **Dores e Frustrações:**
  - Sistemas sem trilha de auditoria que impedem saber se o profissional realmente enviou as 4 fotos ou quantas vezes tentou adivinhar o PIN.
  - Fluxos de aprovação "tudo ou nada" que obrigam a rejeitar um dossiê inteiro apenas porque o verso da CNH saiu desfocado.
  - Risco de movimentação financeira concorrente enquanto uma disputa ainda está sob análise técnica.
- **Hábitos Digitais:**
  - Opera filas priorizadas por SLA, visualizadores lado a lado (*documento × selfie* e *fotos do problema × 4 fotos da conclusão*) e exige registro de justificativa formal em toda decisão.
- **Critérios Inegociáveis de Confiança:**
  - Congelamento atômico e idempotente da custódia (`RNF-04`) e logs *append-only* invioláveis (`RNF-05`).

### 5.4. Rastreabilidade Direta (`P4`)
- **Funcionalidades do MVP Protagonizadas:** `FN-02`, `FN-07`.
- **Histórias de Usuário Protagonizadas (`2 HUs` · `13 SP`):** `HU-007`, `HU-028`.

---

## 6. Matriz Comparativa e Rastreabilidade Consolidada das Personas

| Persona | Papel Central | Dispositivo Foco | Funcionalidades do MVP (`FN-01`..`FN-07`) | Qtd. de HUs | Soma de SP | IDs das Histórias Protagonizadas (Etapa 2) |
| :--- | :--- | :--- | :--- | :---: | :---: | :--- |
| **P1 — Ana Lima** | Cliente Residencial | Mobile Android | `FN-01`, `FN-03`, `FN-04`, `FN-05`, `FN-06`, `FN-07` | **11** | **39** | `HU-001`, `HU-004`, `HU-009`, `HU-010`, `HU-014`, `HU-016`, `HU-017`, `HU-020`, `HU-023`, `HU-024`, `HU-027` |
| **P2 — Roberto Mendes** | Profissional Verificado | Mobile Android | `FN-01`, `FN-02`, `FN-03`, `FN-04`, `FN-05`, `FN-06`, `FN-07` | **9** | **39** | `HU-002`, `HU-005`, `HU-006`, `HU-011`, `HU-013`, `HU-018`, `HU-021`, `HU-022`, `HU-025` |
| **P3 — Carlos Souza** | Usuário Dual (Cliente + Prof.) | Mobile iOS | `FN-01`, `FN-02`, `FN-03`, `FN-04`, `FN-05`, `FN-07` | **6** | **23** | `HU-003`, `HU-008`, `HU-012`, `HU-015`, `HU-019`, `HU-026` |
| **P4 — Mariana Costa** | Operações, KYC e Mediação | Web Desktop | `FN-02`, `FN-07` | **2** | **13** | `HU-007`, `HU-028` |
| **Total Consolidado** | **4 Perfis Complementares** | **Mobile + Web** | **100% das 7 Funcionalidades do MVP cobertas** | **28** | **114** | **`HU-001` a `HU-028` (zero histórias órfãs)** |

---

## 7. Navegação entre Artefatos

| Direção | Documento | Vínculo |
| :--- | :--- | :--- |
| **Índice Principal** | README Executivo do Repositório | [`../../README.md`](../../README.md) |
| **Artefato Anterior (Etapa 1)** | Visão do Produto | [`./01_visao_do_produto.md`](./01_visao_do_produto.md) |
| **Próximo Artefato (Etapa 1)** | Product Backlog Inicial (v1) | [`./03_product_backlog.md`](./03_product_backlog.md) |
| **Refinamento (Etapa 2)** | Product Backlog Refinado, BDD/Gherkin, Wireframes e INVEST | [`../02_refinamento/01_product_backlog_refinado.md`](../02_refinamento/01_product_backlog_refinado.md) |
| **Análise de Sistemas (Etapa 3)** | Cartões CRC, Modelo de Domínio UML 2.5 e Diagramas de Sequência | [`../03_analise/01_analise_de_sistemas.md`](../03_analise/01_analise_de_sistemas.md) |
