# Product Backlog Inicial (v1) — Desperrengue

> **Projeto / Produto:** **Desperrengue** — Marketplace Mobile de Serviços Residenciais Verificados  
> **Disciplina:** Requisitos de Software — **Prof.** Luiz Gomes (Grupo 14 — Etapa 1: Descoberta · Etapa 2: Refinamento · Etapa 3: Análise de Sistemas)  
> **Alunos:** Wagner Oliveira, Washington Freitas, Gabriel de Araújo  
> **Autor:** Wagner Oliveira Claudiano ([@WagnerxOliveira](https://github.com/WagnerxOliveira))  
> **Repositório Oficial:** [`https://github.com/WagnerxOliveira/desperrengue-requisitos`](https://github.com/WagnerxOliveira/desperrengue-requisitos)  
> **Artefato:** `docs/01_descoberta/03_product_backlog.md`  
> **Referenciais Normativos:** IEEE 29148:2018 · ISO/IEC 25010:2011 · BABOK v3 · MoSCoW · Matriz Valor × Esforço

---

## Sumário

1. [Governança de Escopo e Metodologia de Priorização](#1-governança-de-escopo-e-metodologia-de-priorização)
2. [Arquitetura de Épicos do Domínio (`EP-01` a `EP-05`)](#2-arquitetura-de-épicos-do-domínio-ep-01-a-ep-05)
3. [Catálogo de Funcionalidades e Matriz MoSCoW + Valor × Esforço (`FN-01` a `FN-14`)](#3-catálogo-de-funcionalidades-e-matriz-moscow--valor--esforço-fn-01-a-fn-14)
4. [Catálogo de Regras de Negócio (`RN-01` a `RN-15`)](#4-catálogo-de-regras-de-negócio-rn-01-a-rn-15)
5. [Catálogo de Requisitos Não Funcionais — ISO/IEC 25010 (`RNF-01` a `RNF-10`)](#5-catálogo-de-requisitos-não-funcionais--isoiec-25010-rnf-01-a-rnf-10)
6. [Definition of Ready (DoR) e Definition of Done (DoD)](#6-definition-of-ready-dor-e-definition-of-done-dod)
7. [Matriz de Rastreabilidade Ponta a Ponta (Etapa 1)](#7-matriz-de-rastreabilidade-ponta-a-ponta-etapa-1)
8. [Resumo Quantitativo Auditado da Etapa 1](#8-resumo-quantitativo-auditado-da-etapa-1)
9. [Navegação entre Artefatos](#9-navegação-entre-artefatos)

---

## 1. Governança de Escopo e Metodologia de Priorização

Para assegurar disciplina de engenharia e evitar a inflação de requisitos críticos (*"tudo é MUST"*), a estruturação do Product Backlog do **Desperrengue** combina dois modelos complementares de decisão:

1. **Classificação MoSCoW Estrita:**
   - **`MUST` (Must Have — Escopo do MVP):** funcionalidades indispensáveis para materializar os quatro pilares prometidos na declaração oficial do problema (KYC rigoroso, até 3 orçamentos gratuitos, custódia liberada por 4 fotos + PIN de presença e reputação mútua com mediação). Limitadas rigorosamente a **7 funcionalidades (`FN-01` a `FN-07`)**, correspondentes a **50,0%** do catálogo total.
   - **`SHOULD` (Should Have — Pós-MVP Release 1.1):** capacidades relevantes de comunicação contextual, automação de saque e autoatendimento LGPD que ampliam retenção e eficiência operacional após a validação do núcleo transacional (**3 funcionalidades = 21,4%**).
   - **`COULD` (Could Have — Pós-MVP Release 1.2):** recursos evolutivos de ordenação estatística, portfólio automático e gamificação que dependem de massa histórica prévia de serviços concluídos (**2 funcionalidades = 14,3%**).
   - **`WON'T` (Won't Have This Time — Fora do Escopo):** exclusões deliberadas que desviam a plataforma para operação logística de varejo físico ou responsabilidade de engenharia civil estrutural (**2 funcionalidades = 14,3%**).
2. **Matriz Valor de Negócio × Esforço Relativo (escala inteira de `1` a `5`):**
   - **Valor (`V`):** impacto direto nos objetivos estratégicos `OBJ-01` a `OBJ-05` (`1 = marginal` a `5 = vital para confiança e receita`).
   - **Esforço (`E`):** complexidade de domínio, regras transacionais e conformidade (`1 = baixo` a `5 = altíssimo`).
   - **Índice de Priorização (`IP = V / E`):** razão objetiva que sustenta a ordenação de entrega e o corte enxuto do MVP.

---

## 2. Arquitetura de Épicos do Domínio (`EP-01` a `EP-05`)

| ID | Épico de Domínio | Propósito Estrutural no Ecossistema | Funcionalidades Vinculadas |
| :--- | :--- | :--- | :--- |
| **EP-01** | **Identidade, Conta Multi-Modo e Credenciamento Verificado (KYC)** | Garantir identificação civil unívoca, alternância segura entre Cliente e Profissional sem autocontratação, auditoria documental/técnica e governança LGPD. | `FN-01`, `FN-02`, `FN-10` |
| **EP-02** | **Descoberta, Solicitação de Serviço e Orçamentos Gratuitos** | Conectar demandas residenciais agendadas ou emergenciais a prestadores elegíveis com até 3 orçamentos gratuitos, transparência de comissão e aceite atômico. | `FN-03`, `FN-04`, `FN-08` |
| **EP-03** | **Carteira Digital, Custódia Financeira (*Escrow*) e Execução por PIN** | Proteger integralmente o pagamento via Pix em custódia, exigir 4 evidências fotográficas da execução e condicionar a liquidação ao PIN de presença. | `FN-05`, `FN-06`, `FN-09` |
| **EP-04** | **Reputação Mútua Bidirecional, Mérito e Mediação de Disputas** | Consolidar avaliações justas em duplo-cego (48h), arbitrar conflitos com base em provas imutáveis e evoluir mecanismos meritocráticos de destaque. | `FN-07`, `FN-11`, `FN-12` |
| **EP-05** | **Fronteiras Logísticas e de Engenharia Fora do Escopo** | Delimitar formalmente operações físicas de comércio de materiais e projetos estruturais pesados excluídos do escopo do produto. | `FN-13`, `FN-14` |

---

## 3. Catálogo de Funcionalidades e Matriz MoSCoW + Valor × Esforço (`FN-01` a `FN-14`)

### 3.1. Funcionalidades do MVP (`MUST` — `FN-01` a `FN-07`)

| ID | Épico | Funcionalidade | Descrição Funcional Agnóstica | Personas | Valor (1–5) | Esforço (1–5) | Índice `V/E` | MoSCoW | Justificativa Técnica do Recorte |
| :--- | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **FN-01** | `EP-01` | **Cadastro, Autenticação OTP e Conta Multi-Modo** | Registro único por CPF/CNPJ validado por OTP de 6 dígitos, sessão segura, alternância entre modos Cliente e Profissional (conta dual) com trava anti-autocontratação e endereço com sigilo prévio. | `P1`, `P2`, `P3` | 5 | 2 | **2,50** | **`MUST`** | Base obrigatória de identidade autenticada, operação dual sem duplicidade e proteção de endereço antes da contratação. |
| **FN-02** | `EP-01` | **Verificação Rigorosa de Identidade e Registro Profissional (KYC)** | Envio de documento frente/verso, selfie de confirmação facial, registro técnico (`CREA`, `CFT`, `NR-10`) ou `CNPJ/MEI`, aceite integral dos termos, auditoria por item (`P4`) e reenvio cirúrgico. | `P2`, `P3`, `P4` | 5 | 3 | **1,67** | **`MUST`** | Primeiro pilar da declaração oficial do problema: impede que perfis anônimos ou desqualificados ofertem serviços residenciais. |
| **FN-03** | `EP-02` | **Solicitação Estruturada de Serviço Residencial** | Abertura assistida com descrição e até 4 fotos, escolha entre Agendado (convite direto de 2h ou aberto) e Emergência (radar de 5 min), filtro por credencial e descoberta de perfis verificados. | `P1`, `P2`, `P3` | 5 | 3 | **1,67** | **`MUST`** | Estrutura o problema com fotos para eliminar visitas pagas de orçamento e atende tanto reparos planejados quanto urgências. |
| **FN-04** | `EP-02` | **Envio de Orçamentos Gratuitos, Transparência de Comissão e Aceite Atômico** | Submissão gratuita de proposta com cálculo ao vivo de comissão (12%) e líquido (88%), comparação de até 3 orçamentos pelo cliente e aceite atômico com encerramento automático dos demais. | `P1`, `P2`, `P3` | 5 | 2 | **2,50** | **`MUST`** | Segundo pilar oficial: elimina cobranças abusivas por orçamento, protege a margem do prestador e evita dupla contratação. |
| **FN-05** | `EP-03` | **Carteira Digital, Recarga via Pix e Custódia Financeira (*Escrow*)** | Saldo segregado (disponível vs. custódia), recarga via Pix (*sandbox*), retenção integral em custódia no pagamento, liquidação automática `88%/12%` pós-PIN e regras automáticas de estorno. | `P1`, `P2`, `P3` | 5 | 3 | **1,67** | **`MUST`** | Terceiro pilar oficial (parte financeira): erradica o risco de adiantamento sem entrega para o cliente e de calote para o prestador. |
| **FN-06** | `EP-03` | **Acompanhamento da Execução, Evidências Fotográficas e Liberação por PIN** | Linha do tempo em tempo real do pedido, exigência bloqueante de 4 evidências fotográficas da conclusão e validação presencial por PIN numérico de 6 dígitos com limite persistido de 5 tentativas. | `P1`, `P2` | 5 | 3 | **1,67** | **`MUST`** | Terceiro pilar oficial (parte probatória): garante que a custódia só seja liberada presencialmente após comprovação fotográfica real. |
| **FN-07** | `EP-04` | **Reputação Mútua em Duplo-Cego e Mediação Estruturada de Disputas** | Avaliação bidirecional oculta até submissão mútua ou 48h, abertura de chamado de disputa com congelamento da custódia e julgamento vinculante por `P4` com contraditório de 24h. | `P1`, `P2`, `P3`, `P4` | 5 | 4 | **1,25** | **`MUST`** | Quarto pilar oficial: assegura reputação sincera sem retaliação e trata exceções reais (serviço defeituoso ou bloqueio de PIN). |

### 3.2. Evolução Pós-MVP e Exclusões Explícitas (`FN-08` a `FN-14`)

| ID | Épico | Funcionalidade | Descrição Funcional Agnóstica | Personas | Valor (1–5) | Esforço (1–5) | Índice `V/E` | MoSCoW | Justificativa Técnica do Recorte |
| :--- | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **FN-08** | `EP-02` | **Chat em Tempo Real no Pedido com Compartilhamento de Localização** | Mensageria assíncrona e em tempo real vinculada ao pedido ativo com histórico persistido e envio opcional de mapa estático de localização para facilitar a chegada. | `P1`, `P2`, `P3` | 4 | 3 | **1,33** | **`SHOULD`** | No MVP, o pedido instruído com até 4 fotos, o endereço desbloqueado pós-custódia e a linha do tempo já viabilizam o ciclo completo. |
| **FN-09** | `EP-03` | **Saque Automatizado via Chave Pix Verificada e Extrato Detalhado** | Cadastro mascarado de chave Pix com declaração de titularidade para transferência externa de ganhos líquidos e extrato cronológico categorizado de movimentações. | `P1`, `P2`, `P3` | 4 | 3 | **1,33** | **`SHOULD`** | Complementa a carteira digital na Release 1.1 após validação da custódia e liquidação interna `88%/12%` em modo *sandbox* no MVP. |
| **FN-10** | `EP-01` | **Portabilidade e Exclusão de Conta com Dossiê LGPD** | Fluxo de encerramento definitivo de conta (bloqueado se houver saldo ou pedido ativo) com geração prévia de dossiê histórico exportável ao titular e expurgo irreversível. | `P1`, `P2`, `P3` | 4 | 3 | **1,33** | **`SHOULD`** | No MVP, solicitações formais do titular podem ser atendidas via canal administrativo assistido respeitando o prazo legal da LGPD. |
| **FN-11** | `EP-04` | **Ranking Reputacional Bayesiano, Selos de Desempenho e Direito de Resposta** | Ordenação ponderada por Média Bayesiana e recência, atribuição automática de selos de excelência e réplica pública única do profissional às avaliações recebidas. | `P1`, `P2`, `P3` | 3 | 3 | **1,00** | **`COULD`** | Depende de volume estatístico acumulado de avaliações pós-lançamento para diferenciar notas com significância real. |
| **FN-12** | `EP-04` | **Vitrine Profissional Automática (LIFO) e Sistema de Conquistas** | Exibição automática dos últimos trabalhos bem avaliados (LIFO), fixação de *cases* 5 estrelas e trilha gamificada de medalhas por marcos de atendimento. | `P1`, `P2`, `P3` | 3 | 4 | **0,75** | **`COULD`** | Camada de engajamento e marketing pessoal desejável para a Release 1.2, sem impacto bloqueante na segurança transacional inicial. |
| **FN-13** | `EP-05` | **E-commerce e Entrega Logística Própria de Materiais de Construção** | Catálogo varejista próprio de peças elétricas/hidráulicas, tintas e cimento com faturamento de mercadoria e frota de entrega rápida no imóvel. | — | 2 | 5 | **0,40** | **`WON'T`** | **Fora do escopo:** exige estoque, tributação mercantil (ICMS/NF-e) e malha logística alheios ao marketplace de serviços. |
| **FN-14** | `EP-05` | **Projetos Estruturais de Engenharia Civil Pesada com Emissão de ART/RRT na Plataforma** | Contratação de cálculo estrutural, demolição de alvenaria portante, fundações e emissão nativa homologada de ART/RRT junto aos conselhos. | — | 2 | 5 | **0,40** | **`WON'T`** | **Fora do escopo:** o produto foca exclusivamente em reparos e manutenção residencial leve/média, sem obras estruturais pesadas. |

---

## 4. Catálogo de Regras de Negócio (`RN-01` a `RN-15`)

Todas as regras de negócio abaixo são atômicas, determinísticas, independentes de tecnologia de interface e rastreadas diretamente aos cenários BDD/Gherkin da Etapa 2:

| ID | Título da Regra | Especificação Determinística e Verificável | Funcionalidades Impactadas |
| :--- | :--- | :--- | :--- |
| **RN-01** | **Unicidade Cadastral (CPF/CNPJ) e Maioridade Civil** | Todo usuário cadastrado deve informar CPF válido (dígitos verificadores módulo-11) e único na base, possuindo idade mínima de **18 anos completos** na data do registro; perfis profissionais formalizados podem vincular adicionalmente um CNPJ/MEI válido (módulo-11) e único sob a mesma titularidade. | `FN-01` |
| **RN-02** | **Obrigatoriedade de KYC Completo e Aprovado para Ofertar Serviços** | Nenhum usuário no modo Profissional pode receber convites diretos, visualizar oportunidades abertas ou enviar orçamentos enquanto seu dossiê de verificação — composto por documento oficial frente e verso legíveis, selfie de confirmação facial e aceite integral com leitura até o fim dos Termos de Prestação de Serviços — não estiver com status **`APROVADO`** pela analista `P4`. | `FN-02`, `FN-03`, `FN-04` |
| **RN-03** | **Exigência de Credencial Técnica Verificada em Categorias Normatizadas** | Categorias de manutenção geral não regulamentadas (pintura, alvenaria leve, marcenaria, montagem e pequenos reparos hidráulicos prediais) exigem obrigatoriamente o KYC civil aprovado (`RN-02`), sendo opcional o vínculo de `CNPJ/MEI` ativo e dispensado conselho técnico; já categorias normatizadas de risco técnico — como **Instalações Elétricas** (`CREA` ou `CFT` ativo + certificado `NR-10` vigente) e **Gás Canalizado** (`CREA`/`CFT` ou habilitação equivalente) — exigem cumulativamente ao KYC civil (`RN-02`) a respectiva credencial técnica auditada e ativa para receber convites, figurar na listagem e enviar orçamentos. | `FN-02`, `FN-03`, `FN-04` |
| **RN-04** | **Vedação Absoluta de Cobrança por Orçamento ou Taxa de Visita Prévia** | É vedada qualquer cobrança financeira ao cliente pelo recebimento de propostas ou ao profissional pelo acesso a pedidos/*leads*; todo orçamento na plataforma é **100% gratuito**, não sendo admitida cobrança de visita prévia fora da proposta fechada. | `FN-03`, `FN-04` |
| **RN-05** | **Conta Multi-Modo e Vedação de Autocontratação** | O usuário autenticado pode alternar entre os modos **Cliente** e **Profissional** na mesma conta sem novo login, porém o sistema bloqueia na interface e na camada transacional o convite direto, o envio de orçamento e o aceite em pedidos cujo solicitante possua o mesmo CPF ou CNPJ vinculado (exibindo o aviso `"Você — Visão do Cliente"`). | `FN-01`, `FN-03`, `FN-04` |
| **RN-06** | **Teto de Até 3 Orçamentos Gratuitos Ativos e Aceite Atômico** | Cada solicitação aberta admite no máximo **3 orçamentos gratuitos ativos** simultâneos, limitado a **1 orçamento ativo por profissional** por pedido (permitida a retirada da proposta pelo prestador antes do aceite, reabrindo a vaga). Ao aceitar um orçamento, o sistema rejeita e encerra **atomicamente** todos os demais orçamentos concorrentes daquela demanda. | `FN-03`, `FN-04` |
| **RN-07** | **Comissão Fixa de Sucesso (12%), Repasse Líquido (88%) e Valor Mínimo** | A plataforma aplica comissão fixa de **12%** exclusivamente sobre serviços efetivamente concluídos, creditando **88% líquidos** ao profissional (exibidos em tempo real na tela de criação do orçamento). Nenhum orçamento ou chamado emergencial pode ter valor bruto inferior a **R$ 80,00**. | `FN-04`, `FN-05` |
| **RN-08** | **Prazos de Convite Direto (2h), Emergência (Radar de 5 min) e Reserva de Pagamento (30 min)** | (a) No pedido agendado com **convite direto**, o prestador convidado tem **2 horas** para responder com orçamento antes da expiração; (b) Aceito um orçamento agendado, o cliente tem **30 minutos** para confirmar o pagamento em custódia pela carteira digital, sob pena de expiração automática sem ônus; (c) Na modalidade **Emergência**, o saldo é reservado em custódia no acionamento e disparado via radar com contagem regressiva estrita de **5 minutos** — o aceite imediato move o pedido para `EM ANDAMENTO`, enquanto a recusa ou expiração dos 5 minutos cancela o chamado e estorna **100%** imediatamente à carteira disponível do cliente. | `FN-03`, `FN-04`, `FN-05`, `FN-06` |
| **RN-09** | **Política Escalonada de Cancelamento e *No-Show*** | (a) Cancelamento pelo cliente antes da custódia ou com antecedência **≥ 6 horas** do horário agendado estorna **100%** à carteira disponível do cliente; (b) Cancelamento pelo cliente com **< 6 horas** do horário agendado (ou após deslocamento iniciado em emergência aceita) retém compensação de **20%** revertida integralmente ao profissional e estorna **80%** ao cliente; (c) Ausência injustificada (*no-show*) do profissional após **30 minutos** de tolerância do horário agendado estorna **100%** ao cliente e registra ocorrência negativa no histórico do prestador. | `FN-03`, `FN-05`, `FN-06`, `FN-07` |
| **RN-10** | **Sigilo Progressivo de Endereço Exato Antes da Custódia** | Nas etapas de descoberta, convite e orçamento, os prestadores visualizam apenas bairro, cidade, distância aproximada em quilômetros, descrição e fotos do reparo; o logradouro completo, número predial e complemento do imóvel são revelados exclusivamente ao profissional contratado **após a confirmação do pagamento em custódia (*escrow*)**. | `FN-01`, `FN-03`, `FN-05`, `FN-06` |
| **RN-11** | **Obrigatoriedade das 4 Evidências Fotográficas da Execução Antes do PIN** | Para habilitar o encerramento do serviço, o profissional deve capturar ou anexar **exatamente 4 evidências fotográficas obrigatórias** comprovando a execução concluída. Enquanto as 4 fotografias válidas não estiverem persistidas no pedido, o teclado numérico de inserção do PIN de presença permanece **bloqueado**. | `FN-06` |
| **RN-12** | **Validação Presencial por PIN Numérico e Limite Persistido de 5 Tentativas** | A retenção em custódia gera um **PIN numérico aleatório de 6 dígitos** exclusivo do pedido, exibido apenas ao cliente após o registro das 4 evidências fotográficas (`RN-11`). O profissional dispõe do teto estrito e persistido no servidor de **5 tentativas** de validação (mesmo após falha de rede ou fechamento do app). Na **5ª tentativa inválida**, o teclado é bloqueado cautelarmente, a custódia permanece congelada e um chamado de mediação é aberto automaticamente para `P4`. | `FN-05`, `FN-06`, `FN-07` |
| **RN-13** | **Liquidação Imediata via PIN Válido vs. Janela de 24h para Disputa** | Validado o PIN dentro das 5 tentativas sem disputa aberta, o sistema encerra o pedido e liquida imediatamente a custódia (**88%** na carteira disponível do profissional e **12%** de comissão da plataforma). Em pedidos **não quitados por PIN válido** (execução contestada, abandono ou bloqueio cautelar na 5ª falha), qualquer parte pode abrir disputa durante a execução ou em até **24 horas** após o horário previsto de término, mantendo **100%** da custódia congelada até decisão final. | `FN-05`, `FN-06`, `FN-07` |
| **RN-14** | **Avaliação Bidirecional em Duplo-Cego (Revelação Mútua ou 48h)** | Concluído o pedido, cliente e profissional podem avaliar um ao outro (1 a 5 estrelas, etiquetas contextuais e comentário) em até **7 dias corridos**. Ambas as avaliações permanecem ocultas em **sigilo duplo-cego** até que **as duas partes submetam suas avaliações** ou transcorram **48 horas** da conclusão (o que ocorrer primeiro), tornando-se públicas e imutáveis após a revelação. | `FN-07` |
| **RN-15** | **Rito Vinculante de Mediação de Disputas com Contraditório (`P4`)** | Aberta uma disputa, a custódia é congelada com emissão de protocolo (SLA inicial de 24h) e abertura de prazo de **24 horas** para manifestação e provas da contraparte. A analista `P4` decide em até **48 horas úteis** com base nas 4 evidências fotográficas, linha do tempo e logs de tentativas de PIN, executando um dos três desfechos vinculantes: **liberação integral (88%/12%)**, **estorno integral (100% cliente)** ou **partilha proporcional ao percentual comprovadamente executado**. | `FN-05`, `FN-07` |

---

## 5. Catálogo de Requisitos Não Funcionais — ISO/IEC 25010 (`RNF-01` a `RNF-10`)

Todos os requisitos não funcionais foram especificados de maneira **agnóstica de framework ou fornecedor**, com métricas objetivas de verificação:

| ID | Característica ISO/IEC 25010 | Subcaracterística | Especificação Técnica Verificável | Escopo de Aplicação no MVP |
| :--- | :--- | :--- | :--- | :--- |
| **RNF-01** | **Segurança** | Confidencialidade | Comunicação cliente-servidor exclusivamente sob **TLS 1.3**; senhas armazenadas com *hashing* adaptativo (**Argon2id** ou **bcrypt** com custo ≥ 12); documentos de KYC e fotos dos pedidos criptografados em repouso (**AES-256**) em repositório privado, acessíveis apenas por URLs temporárias assinadas com expiração **≤ 15 minutos**. | `FN-01`, `FN-02`, `FN-03`, `FN-06`, `FN-07` |
| **RNF-02** | **Segurança** | Autenticidade | Códigos OTP de **6 dígitos numéricos** com expiração em **10 minutos**, intervalo mínimo de **60 segundos** para reenvio (invalidando o anterior) e bloqueio temporário de **15 minutos** após **5 falhas consecutivas** de autenticação; sessão persistida em cofre seguro nativo do dispositivo. | `FN-01` |
| **RNF-03** | **Segurança (Privacidade / LGPD)** | Proteção de Dados e Controle de Acesso | Isolamento rigoroso de acesso por papel e vínculo contratual (Lei nº 13.709/2018): dossiês de KYC restritos ao titular e à mesa `P4`; endereço completo e complemento do cliente ocultos em nível de API antes da confirmação da custódia (`RN-10`). | `FN-01`, `FN-02`, `FN-03`, `FN-05`, `FN-06`, `FN-07` |
| **RNF-04** | **Confiabilidade e Segurança** | Integridade Transacional e Idempotência | Aceite de orçamento, recarga Pix, retenção em custódia, incremento de tentativas e validação de PIN, liquidação `88%/12%`, estornos e veredito de disputa executados sob **transações ACID atômicas** com **chave de idempotência** no servidor (**0%** de duplicidade financeira ou reinício indevido de tentativas de PIN). | `FN-04`, `FN-05`, `FN-06`, `FN-07` |
| **RNF-05** | **Segurança** | Não-Repúdio e Auditabilidade | Registro imutável (*append-only*) para toda transição crítica de estado (decisão de KYC, abertura/cancelamento de demanda, orçamento/aceite, custódia/liquidação, upload das 4 fotos, cada tentativa de PIN e decisão de disputa) com `actor_id`, timestamp UTC sincronizado via NTP, origem, estado anterior e posterior. | `FN-02`, `FN-03`, `FN-04`, `FN-05`, `FN-06`, `FN-07` |
| **RNF-06** | **Eficiência de Desempenho** | Comportamento Temporal | Consultas de listagem, comparação de orçamentos, carteira e linha do tempo com resposta em **`p95` ≤ 800 ms** até **500 usuários concorrentes**; entrega de eventos em tempo real e radar de emergência em **`p95` ≤ 2,0 s**; upload individual de imagem/documento (máx. **5 MB** em JPG, PNG ou PDF) em **`p95` ≤ 3,0 s** em rede 4G estável. | `FN-01`, `FN-02`, `FN-03`, `FN-04`, `FN-05`, `FN-06`, `FN-07` |
| **RNF-07** | **Usabilidade** | Acessibilidade e Proteção contra Erro | Conformidade **WCAG 2.1 Nível AA**, incluindo razão de contraste **≥ 4,5:1**, áreas de toque mínimas de **`44 × 44 dp`**, diferenciação visual explícita do modo ativo (**Cliente** vs. **Profissional**), máscaras automáticas (`R$`, CPF, CNPJ, CEP) e mensagens de erro claras em `pt-BR`. | `FN-01`, `FN-02`, `FN-03`, `FN-04`, `FN-05`, `FN-06`, `FN-07` |
| **RNF-08** | **Compatibilidade e Portabilidade** | Coexistência Multiplataforma | Operação consistente do aplicativo móvel em **Android 10+** e **iOS 15+** (`P1`, `P2`, `P3`) e compatibilidade responsiva da mesa administrativa (`P4`) nos navegadores **Chrome, Edge, Firefox e Safari** (duas versões estáveis mais recentes). | `FN-01`, `FN-02`, `FN-03`, `FN-04`, `FN-05`, `FN-06`, `FN-07` |
| **RNF-09** | **Confiabilidade** | Disponibilidade e Recuperabilidade | Disponibilidade mensal **≥ 99,5%** nos fluxos transacionais; persistência local criptografada de rascunho no dispositivo para submissão de KYC (`FN-02`), criação de pedido (`FN-03`) e captura das 4 evidências fotográficas (`FN-06`), preservando progresso em quedas temporárias de sinal móvel. | `FN-02`, `FN-03`, `FN-05`, `FN-06` |
| **RNF-10** | **Manutenibilidade** | Modularidade e Testabilidade | Regras de negócio (`RN-01` a `RN-15`) isoladas em camada de domínio independente de interface gráfica e de adaptadores externos (Pix, notificações e CEP), com cobertura mínima de **80% em testes automatizados** sobre regras financeiras, elegibilidade técnica, radar de emergência e máquina de estados de PIN/disputa. | `FN-01`, `FN-02`, `FN-03`, `FN-04`, `FN-05`, `FN-06`, `FN-07` |

---

## 6. Definition of Ready (DoR) e Definition of Done (DoD)

Ambos os acordos de qualidade foram estabelecidos de forma **100% agnóstica de stack ou ferramenta proprietária**, guiando o refinamento da Etapa 2 e futuras sprints de implementação:

### 6.1. Definition of Ready (DoR — Critérios de Entrada na Sprint)
Uma História de Usuário está pronta para desenvolvimento somente quando:
- [ ] Está redigida no padrão **Connextra** (`Como [persona nominal], eu quero [ação], para que [benefício]`), vinculada a uma persona real (`P1` a `P4`).
- [ ] Possui rastreabilidade explícita para Objetivos (`OBJ`), Funcionalidade (`FN`), Regras de Negócio (`RN`) e Requisitos Não Funcionais (`RNF`).
- [ ] Contém critérios de aceitação determinísticos em **BDD/Gherkin** cobrindo fluxo principal de sucesso, validações de regras de negócio e tratamento de exceções.
- [ ] Está validada nos seis critérios **INVEST**, estimada em **Planning Poker (Fibonacci ≤ 8 SP)** e livre de dependências cíclicas ou bloqueios externos.
- [ ] Dispõe de protótipo de interface de baixa fidelidade (*wireframe*) validado e alinhado aos rótulos dos cenários de teste.

### 6.2. Definition of Done (DoD — Critérios de Conclusão e Aceite)
Uma História de Usuário é considerada concluída somente quando:
- [ ] Código-fonte implementado conforme arquitetura desacoplada (`RNF-10`), revisado por pares (*Code Review*) e aprovado na análise estática automatizada da linguagem adotada sem alertas críticos.
- [ ] **100%** dos cenários de aceitação BDD/Gherkin executados e aprovados (fluxos felizes, regras de negócio e exceções).
- [ ] Testes automatizados unitários e de integração aprovados, mantendo cobertura mínima de **80%** na camada de regras de domínio (`RNF-10`).
- [ ] Verificações de segurança, controle de acesso (`RNF-01`..`RNF-03`), idempotência transacional (`RNF-04`), auditoria imutável (`RNF-05`) e acessibilidade **WCAG 2.1 AA** (`RNF-07`) comprovadas.
- [ ] Funcionalidade homologada nas plataformas-alvo previstas (`RNF-08`) sem regressão nas funcionalidades existentes e com documentação atualizada.

---

## 7. Matriz de Rastreabilidade Ponta a Ponta (Etapa 1)

A tabela abaixo consolida a relação bijetiva exata entre as **7 Funcionalidades do MVP (`FN-01` a `FN-07`)**, Objetivos de Negócio, Personas, Regras de Negócio, Requisitos Não Funcionais e o desdobramento na Etapa 2:

| FN | Épico | Objetivos (`OBJ`) | Personas | Regras de Negócio (`RN`) | Requisitos Não Funcionais (`RNF`) | Desdobramento na Etapa 2 |
| :--- | :---: | :--- | :---: | :--- | :--- | :--- |
| **FN-01** | `EP-01` | `OBJ-01`, `OBJ-04` | `P1`, `P2`, `P3` | `RN-01`, `RN-05`, `RN-10` | `RNF-01`, `RNF-02`, `RNF-03`, `RNF-06`, `RNF-07`, `RNF-08`, `RNF-10` | `HU-001` a `HU-004` (`4 HUs` · `13 SP`) |
| **FN-02** | `EP-01` | `OBJ-01`, `OBJ-04` | `P2`, `P3`, `P4` | `RN-02`, `RN-03` | `RNF-01`, `RNF-03`, `RNF-05`, `RNF-06`, `RNF-07`, `RNF-08`, `RNF-09`, `RNF-10` | `HU-005` a `HU-008` (`4 HUs` · `18 SP`) |
| **FN-03** | `EP-02` | `OBJ-02`, `OBJ-04` | `P1`, `P2`, `P3` | `RN-02`, `RN-03`, `RN-04`, `RN-05`, `RN-06`, `RN-08`, `RN-09`, `RN-10` | `RNF-01`, `RNF-03`, `RNF-05`, `RNF-06`, `RNF-07`, `RNF-08`, `RNF-09`, `RNF-10` | `HU-009` a `HU-012` (`4 HUs` · `15 SP`) |
| **FN-04** | `EP-02` | `OBJ-02`, `OBJ-05` | `P1`, `P2`, `P3` | `RN-02`, `RN-03`, `RN-04`, `RN-05`, `RN-06`, `RN-07`, `RN-08` | `RNF-04`, `RNF-05`, `RNF-06`, `RNF-07`, `RNF-08`, `RNF-10` | `HU-013` a `HU-015` (`3 HUs` · `13 SP`) |
| **FN-05** | `EP-03` | `OBJ-03`, `OBJ-05` | `P1`, `P2`, `P3` | `RN-07`, `RN-08`, `RN-09`, `RN-10`, `RN-12`, `RN-13`, `RN-15` | `RNF-03`, `RNF-04`, `RNF-05`, `RNF-06`, `RNF-07`, `RNF-08`, `RNF-09`, `RNF-10` | `HU-016` a `HU-019` (`4 HUs` · `16 SP`) |
| **FN-06** | `EP-03` | `OBJ-03`, `OBJ-04` | `P1`, `P2` | `RN-08`, `RN-09`, `RN-10`, `RN-11`, `RN-12`, `RN-13` | `RNF-01`, `RNF-03`, `RNF-04`, `RNF-05`, `RNF-06`, `RNF-07`, `RNF-08`, `RNF-09`, `RNF-10` | `HU-020` a `HU-023` (`4 HUs` · `15 SP`) |
| **FN-07** | `EP-04` | `OBJ-03`, `OBJ-05` | `P1`, `P2`, `P3`, `P4` | `RN-09`, `RN-12`, `RN-13`, `RN-14`, `RN-15` | `RNF-01`, `RNF-03`, `RNF-04`, `RNF-05`, `RNF-06`, `RNF-07`, `RNF-08`, `RNF-10` | `HU-024` a `HU-028` (`5 HUs` · `24 SP`) |

---

## 8. Resumo Quantitativo Auditado da Etapa 1

| Classificação MoSCoW | Qtd. de Funcionalidades | Participação (%) | IDs no Catálogo | Destino no Roadmap |
| :--- | :---: | :---: | :--- | :--- |
| **`MUST` (Must Have)** | **7** | **50,0%** | `FN-01` a `FN-07` | **Escopo do MVP** — refinado em **28 HUs (`114 SP`)** na Etapa 2 |
| **`SHOULD` (Should Have)** | **3** | **21,4%** | `FN-08` a `FN-10` | Pós-MVP — Release 1.1 (Comunicação, Saque Pix e Dossiê LGPD) |
| **`COULD` (Could Have)** | **2** | **14,3%** | `FN-11`, `FN-12` | Pós-MVP — Release 1.2 (Ranking Bayesiano, Vitrine LIFO e Conquistas) |
| **`WON'T` (Won't Have)** | **2** | **14,3%** | `FN-13`, `FN-14` | Exclusão explícita de escopo (Varejo físico de materiais e Obras pesadas) |
| **Total Auditado** | **14** | **100,0%** | `FN-01` a `FN-14` | **5 Épicos · 15 Regras de Negócio · 10 RNFs (ISO/IEC 25010)** |

---

## 9. Navegação entre Artefatos

| Direção | Documento | Vínculo |
| :--- | :--- | :--- |
| **Índice Principal** | README Executivo do Repositório | [`../../README.md`](../../README.md) |
| **Artefato 01 (Etapa 1)** | Visão do Produto | [`./01_visao_do_produto.md`](./01_visao_do_produto.md) |
| **Artefato 02 (Etapa 1)** | Modelagem de Personas (`P1` a `P4`) | [`./02_personas.md`](./02_personas.md) |
| **Próxima Etapa (Etapa 2)** | Product Backlog Refinado, BDD/Gherkin, Wireframes e INVEST | [`../02_refinamento/01_product_backlog_refinado.md`](../02_refinamento/01_product_backlog_refinado.md) |
| **Análise de Sistemas (Etapa 3)** | Cartões CRC, Modelo de Domínio UML 2.5 e Diagramas de Sequência | [`../03_analise/01_analise_de_sistemas.md`](../03_analise/01_analise_de_sistemas.md) |
