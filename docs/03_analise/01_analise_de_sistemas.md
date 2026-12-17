# ETAPA 3: ANÁLISE DE SISTEMAS — DESPERRENGUE

> **Projeto / Produto:** **Desperrengue** — Marketplace Mobile de Serviços Residenciais Verificados  
> **Disciplina:** Requisitos de Software — **Prof.** Luiz Gomes (Grupo 14 — Etapa 1: Descoberta · Etapa 2: Refinamento · Etapa 3: Análise de Sistemas)  
> **Alunos:** Wagner Oliveira, Washington Freitas, Gabriel de Araújo  
> **Autor:** Wagner Oliveira Claudiano ([@WagnerxOliveira](https://github.com/WagnerxOliveira))  
> **Repositório Oficial:** [`https://github.com/WagnerxOliveira/desperrengue-requisitos`](https://github.com/WagnerxOliveira/desperrengue-requisitos)  
> **Artefato:** `docs/03_analise/01_analise_de_sistemas.md`  
> **Referenciais Normativos:** OMG UML 2.5.1 · Cartões CRC (Beck & Cunningham) · OOA & Padrões GRASP (Craig Larman) · IEEE 29148:2018 · ISO/IEC 25010:2011 · BDD/Gherkin

---

## Sumário e Alinhamento com os Artefatos Anteriores

1. [Cartões CRC — Análise de Responsabilidades (`15 Classes do MVP`)](#1-cartões-crc-análise-de-responsabilidades)
2. [Modelo de Domínio — Diagrama de Classes de Análise UML 2.5 (`28 Associações Bidirecionais`)](#2-modelo-de-domínio-diagrama-de-classes-de-análise)
3. [Diagramas de Sequência — Fluxos Críticos do MVP (`HU-013` e `HU-022`)](#3-diagrama-de-sequência-fluxo-crítico-do-mvp)
4. [Matriz de Rastreabilidade Ponta a Ponta e Auditoria Bijetiva (`Etapas 1 → 2 → 3`)](#4-matriz-de-rastreabilidade-ponta-a-ponta-e-auditoria-bijetiva-etapas-1--2--3)
5. [Navegação entre Artefatos](#5-navegação-entre-artefatos)

Consulte os artefatos das etapas anteriores que fundamentam diretamente esta modelagem orientada a objetos:

| Etapa | Artefato | Localização | Papel na Análise Orientada a Objetos (Etapa 3) |
| :---: | :--- | :--- | :--- |
| **Etapa 1** | **Visão do Produto** | [`../01_descoberta/01_visao_do_produto.md`](../01_descoberta/01_visao_do_produto.md) | Delimita os 4 pilares do negócio, o modelo `12%/88%` e as fronteiras do MVP (`FN-01` a `FN-07`) |
| **Etapa 1** | **Personas (`P1` a `P4`)** | [`../01_descoberta/02_personas.md`](../01_descoberta/02_personas.md) | Fundamenta os atores externos (Cliente `P1`, Profissional `P2`, Dual `P3`) e a governança `P4` |
| **Etapa 1** | **Product Backlog (v1)** | [`../01_descoberta/03_product_backlog.md`](../01_descoberta/03_product_backlog.md) | Especifica as regras determinísticas `RN-01`..`RN-15` e os requisitos `RNF-01`..`RNF-10` (ISO 25010) |
| **Etapa 2** | **Product Backlog Refinado** | [`../02_refinamento/01_product_backlog_refinado.md`](../02_refinamento/01_product_backlog_refinado.md) | Fornece as **28 Histórias de Usuário (`HU-001`..`HU-028`)** e os **112 cenários BDD/Gherkin** traduzidos abaixo |

---

## 1. CARTÕES CRC (ANÁLISE DE RESPONSABILIDADES)

> **Foco:** Descobrir e validar as classes do domínio de forma rápida antes de desenhar a UML, extraindo os **substantivos essenciais** das 28 Histórias de Usuário do MVP (`HU-001` a `HU-028`) e distribuindo responsabilidades segundo alta coesão e baixo acoplamento (*Single Responsibility* e padrões **GRASP** *Information Expert*, *Creator* e *Pure Fabrication*).

### Decisões Estruturais de Modelagem de Domínio (Prevenção de *God Classes* e Rigidez)

1. **Composição em vez de Herança Rígida na Conta Multi-Modo (`RN-05`, `HU-003`):** como um mesmo titular civil único (`CPF` — `RN-01`) pode operar ora como Cliente, ora como Profissional na mesma sessão autenticada (persona dual `P3` — Carlos Souza), modelar `Cliente` e `Profissional` como subclasses estáticas de `Usuario` impediria a alternância dinâmica de papéis sem herança múltipla ou duplicação cadastral. A solução orientada a objetos rigorosa compõe `Usuario` (`1`) com um `PerfilProfissional` opcional (`0..1`), preservando unicidade civil e habilitando a trava transacional anti-autocontratação (`RN-05`).
2. **Decomposição Coesa do Ciclo Transacional e Probatório (`EP-03` e `EP-04`):** em vez de sobrecarregar `SolicitacaoServico` com lógica contábil, senhas presenciais e julgamento de litígios, as responsabilidades foram particionadas em classes especialistas: `Orcamento` (`RN-04`, `RN-06`, `RN-07`), `CarteiraDigital` e `CustodiaEscrow` (`RN-07`..`RN-09`, `RN-13`), `EvidenciaExecucao` (`RN-11`), `PinPresenca` (`RN-12`), `Disputa` (`RN-15`) e `Avaliacao` (`RN-14`), apoiadas por `AnalistaOperacoes` (`P4`) e pelo serviço transversal de domínio `ServicoNotificacao` (`RNF-06`).

---

### Cartões CRC do Projeto

#### Cartão CRC: `Usuario`

> **Origem no Backlog:** `FN-01`, `FN-03`, `FN-04`, `FN-05`, `FN-07` · `HU-001`..`HU-004`, `HU-009`, `HU-012`, `HU-013`, `HU-016`, `HU-024`..`HU-026` · `RN-01`, `RN-05`, `RN-14` · `RNF-01`, `RNF-02`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :----------------------------------------- | :------------ |
| **Sabe:** nome completo, CPF único, data de nascimento, e-mail, celular, hash criptográfico da senha, status da conta, modo ativo (`CLIENTE` ou `PROFISSIONAL`), desafio OTP de 6 dígitos, contador de falhas de login e nota média como cliente | `Endereco` |
| **Faz:** valida dígitos verificadores módulo-11 do CPF e maioridade civil mínima de 18 anos (`RN-01`) | `PerfilProfissional` |
| **Faz:** confirma código OTP dentro da janela de 10 minutos (`HU-001`, `RNF-02`) | `CarteiraDigital` |
| **Faz:** autentica credenciais aplicando bloqueio temporário de 15 minutos na 5ª falha consecutiva (`HU-002`, `RNF-02`) | `SolicitacaoServico` |
| **Faz:** alterna instantaneamente o modo ativo da conta única e atualiza sua reputação consolidada como contratante (`HU-003`, `HU-026`, `RN-05`) | `Avaliacao` |
| | `ServicoNotificacao` |

---

#### Cartão CRC: `Endereco`

> **Origem no Backlog:** `FN-01`, `FN-03`, `FN-05`, `FN-06` · `HU-004`, `HU-009`, `HU-011`, `HU-017`, `HU-020` · `RN-10` · `RNF-03`, `RNF-06`, `RNF-07`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :----------------------------------------- | :------------ |
| **Sabe:** CEP, logradouro, número predial, complemento residencial, bairro e cidade/UF do imóvel | `Usuario` |
| **Faz:** realiza autopreenchimento assistido por CEP com fallback manual e valida obrigatoriedade de número predial (`HU-004`) | `SolicitacaoServico` |
| **Faz:** fornece visão mascarada pré-custódia contendo apenas bairro e cidade/UF durante descoberta e orçamento (`RN-10`, `RNF-03`) | |
| **Faz:** revela logradouro exato, número e complemento exclusivamente ao profissional contratado após confirmação da custódia (`HU-017`, `RN-10`) | |

---

#### Cartão CRC: `PerfilProfissional`

> **Origem no Backlog:** `FN-01`..`FN-07` · `HU-003`, `HU-005`..`HU-008`, `HU-010`..`HU-014`, `HU-018`..`HU-020`, `HU-024`..`HU-026` · `RN-01`..`RN-03`, `RN-05`, `RN-09`, `RN-14`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :----------------------------------------- | :------------ |
| **Sabe:** CNPJ/MEI opcional vinculado, raio geográfico de atendimento (km), disponibilidade para radar de emergência, status do selo verificado, nota média como prestador e contador de ocorrências de *no-show* | `Usuario` |
| **Faz:** valida dígitos verificadores módulo-11 do CNPJ/MEI sob mesma titularidade (`HU-006`, `RN-01`) | `DossieKYC` |
| **Faz:** verifica elegibilidade para atuar ou orçar em determinada categoria confrontando aprovação KYC e credencial técnica exigida (`RN-02`, `RN-03`) | `CategoriaServico` |
| **Faz:** informa titularidade CPF/CNPJ para bloqueio transacional contra autocontratação (`HU-003`, `HU-013`, `RN-05`) | `SolicitacaoServico` |
| **Faz:** ativa selo público pós-auditoria, atualiza nota reputacional após revelação duplo-cego e registra ocorrência grave em ausência injustificada (*no-show* `> 30 min` — `HU-007`, `HU-019`, `HU-026`, `RN-09`) | `Orcamento` |

---

#### Cartão CRC: `DossieKYC`

> **Origem no Backlog:** `FN-02`, `FN-03`, `FN-04` · `HU-005`..`HU-008`, `HU-011`, `HU-013`, `HU-014` · `RN-02`, `RN-03` · `RNF-01`, `RNF-03`, `RNF-05`, `RNF-06`, `RNF-09`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :----------------------------------------- | :------------ |
| **Sabe:** status geral da verificação (`NAO_ENVIADO`, `EM_ANALISE`, `REPROVADO_PARCIAL`, `APROVADO`), referências criptografadas (`AES-256`) da frente/verso do documento e da selfie facial, timestamp UTC do aceite integral dos termos, tipo/número de registro técnico (`CREA`, `CFT`, `NR-10`, `CNPJ/MEI`) e parecer individualizado por item | `PerfilProfissional` |
| **Faz:** valida formato/tamanho (`≤ 5 MB`) dos anexos e exige leitura integral dos Termos de Prestação antes da submissão (`HU-005`, `RN-02`, `RNF-06`) | `AnalistaOperacoes` |
| **Faz:** vincula comprovantes de credencial técnica obrigatória para categorias normatizadas (`HU-006`, `RN-03`) | `ServicoNotificacao` |
| **Faz:** registra aprovação total ou reprovação granular por item com justificativa obrigatória, preservando itens já validados (`HU-007`) | |
| **Faz:** processa substituição cirúrgica apenas do documento reprovado e atesta conformidade documental/técnica (`HU-008`, `HU-013`, `HU-014`) | |

---

#### Cartão CRC: `AnalistaOperacoes`

> **Origem no Backlog:** `FN-02`, `FN-07` · `HU-007`, `HU-028` (Persona `P4` — Mariana Costa) · `RN-02`, `RN-03`, `RN-15` · `RNF-01`, `RNF-03`, `RNF-05`, `RNF-08`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :----------------------------------------- | :------------ |
| **Sabe:** matrícula operacional, nome completo, CPF e e-mail corporativo autenticado na mesa administrativa web | `DossieKYC` |
| **Faz:** audita dossiês de KYC via URLs temporárias assinadas (`≤ 15 min`), aprovando credenciais idôneas ou reprovando itens específicos com motivo fundamentado (`HU-007`, `RN-02`, `RNF-01`, `RNF-05`) | `Disputa` |
| **Faz:** instrui e julga chamados de disputa após o contraditório de 24h, proferindo decisão vinculante fundamentada (liberação integral `88%/12%`, estorno `100%` ao cliente ou partilha proporcional) com trilha imutável (`HU-028`, `RN-15`) | |

---

#### Cartão CRC: `CategoriaServico`

> **Origem no Backlog:** `FN-02`, `FN-03`, `FN-04` · `HU-006`, `HU-009`, `HU-010`, `HU-011`, `HU-013` · `RN-03`, `RN-07`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :----------------------------------------- | :------------ |
| **Sabe:** nome da especialidade residencial (ex.: Instalações Elétricas, Gás Canalizado, Pintura, Hidráulica), indicador de regulamentação por conselho, credencial técnica obrigatória (`CREA`/`CFT` + `NR-10` ou isenta) e piso mínimo operacional (`R$ 80,00`) | `PerfilProfissional` |
| **Faz:** informa a credencial técnica normativa exigida para filtrar visibilidade de demandas e bloquear atuação irregular (`RN-03`) | `SolicitacaoServico` |
| **Faz:** valida o cumprimento do valor bruto mínimo operacional de `R$ 80,00` em orçamentos e chamados emergenciais (`RN-07`) | |

---

#### Cartão CRC: `SolicitacaoServico`

> **Origem no Backlog:** `FN-01`, `FN-03`..`FN-07` · `HU-003`, `HU-009`..`HU-015`, `HU-017`..`HU-028` · `RN-03`..`RN-15` · `RNF-01`, `RNF-04`..`RNF-06`, `RNF-09`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :----------------------------------------- | :------------ |
| **Sabe:** código único do pedido, modalidade (`AGENDADO_ABERTO`, `AGENDADO_CONVITE_2H` ou `EMERGENCIA_5MIN`), descrição detalhada do defeito (`≥ 20` caracteres), até 4 fotos criptografadas do problema, data/hora agendada, prazo de expiração (`2h` convite / `5 min` radar) e estado atual na linha do tempo | `Usuario` |
| **Faz:** valida completude descritiva e limite de 4 fotos na abertura e publica demandas agendadas ou emergenciais (`HU-009`, `HU-010`, `RN-08`) | `Endereco` |
| **Faz:** bloqueia autocontratação confrontando CPF/CNPJ do `Usuario` solicitante e do `PerfilProfissional` (`HU-003`, `HU-013`, `RN-05`) | `CategoriaServico` |
| **Faz:** controla o teto de até 3 orçamentos gratuitos ativos por pedido (máx. 1 ativo por prestador) e coordena a submissão com valor e escopo (`HU-013`, `RN-06`) | `PerfilProfissional` |
| **Faz:** executa o aceite atômico de um orçamento encerrando concorrentes e abrindo janela de 30 min para custódia, ou move emergências aceitas em `≤ 5 min` direto para `EM_ANDAMENTO` (`HU-015`, `HU-020`, `RN-06`, `RN-08`, `RNF-04`) | `Orcamento` |
| **Faz:** coordena a validação presencial do PIN condicionada às 4 evidências fotográficas, processa cancelamentos (`≥ 6h`, `< 6h` ou *no-show*), instrui mediações `P4` e avança a linha do tempo auditável (`HU-018`..`HU-022`, `HU-028`, `RN-09`, `RN-11`, `RN-12`) | `CustodiaEscrow` |
| | `EvidenciaExecucao` |
| | `PinPresenca` |
| | `Disputa` |
| | `Avaliacao` |
| | `ServicoNotificacao` |

---

#### Cartão CRC: `Orcamento`

> **Origem no Backlog:** `FN-04` · `HU-013`, `HU-014`, `HU-015` · `RN-04`, `RN-06`, `RN-07`, `RN-08` · `RNF-04`, `RNF-05`, `RNF-06`, `RNF-10`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :----------------------------------------- | :------------ |
| **Sabe:** valor bruto fechado (`≥ R$ 80,00`), comissão da plataforma (`12%`), repasse líquido do profissional (`88%`), custo de envio (`R$ 0,00`), escopo técnico/prazo, status da proposta e timestamp de expiração da reserva de pagamento (`30 min`) | `SolicitacaoServico` |
| **Faz:** calcula ao vivo com precisão centesimal a retenção de `12%` apenas no sucesso e o valor líquido de `88%` antes do envio (`HU-013`, `RN-07`, `RNF-10`) | `PerfilProfissional` |
| **Faz:** registra proposta 100% gratuita vinculando prestador, valor bruto e escopo/prazo sem cobrança de *lead* ou visita prévia (`HU-013`, `RN-04`) | |
| **Faz:** permite retirada voluntária da proposta antes do aceite (reabrindo vaga na solicitação) e transiciona atomicamente para aceita com reserva de 30 minutos ou encerrada por escolha de concorrente (`HU-014`, `HU-015`, `RN-06`, `RN-08`) | |

---

#### Cartão CRC: `CarteiraDigital`

> **Origem no Backlog:** `FN-03`, `FN-05`, `FN-06`, `FN-07` · `HU-010`, `HU-016`..`HU-019`, `HU-022`, `HU-028` · `RN-07`..`RN-09`, `RN-13` · `RNF-04`, `RNF-05`, `RNF-07`, `RNF-09`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :----------------------------------------- | :------------ |
| **Sabe:** saldo disponível livre para uso, saldo segregado retido em custódia e conjunto de identificadores de cobranças Pix já liquidados | `Usuario` |
| **Faz:** gera cobrança de recarga Pix em modo *sandbox* (QR Code e copia-e-cola para valores `> R$ 0,00`) e confirma o crédito de forma idempotente descartando notificações duplicadas (`HU-016`, `RNF-04`, `RNF-09`) | `CustodiaEscrow` |
| **Faz:** debita atomicamente o valor contratado ou reservado para emergência rumo à custódia (recusando débito parcial e informando o valor exato faltante quando insuficiente — `HU-010`, `HU-017`, `RNF-07`) | |
| **Faz:** recebe créditos líquidos de `88%` pós-PIN, compensações de `20%` por desistência tardia ou estornos de `100%` / `80%` / mediação (`HU-018`, `HU-019`, `HU-022`, `HU-028`) | |

---

#### Cartão CRC: `CustodiaEscrow`

> **Origem no Backlog:** `FN-03`, `FN-05`, `FN-06`, `FN-07` · `HU-010`, `HU-017`..`HU-019`, `HU-022`, `HU-027`, `HU-028` · `RN-07`..`RN-09`, `RN-12`, `RN-13`, `RN-15` · `RNF-04`, `RNF-05`, `RNF-10`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :----------------------------------------- | :------------ |
| **Sabe:** valor bruto integral retido (`100%`), parcela líquida do prestador (`88%`), comissão de sucesso da plataforma (`12%`), status da custódia (`RETIDA`, `CONGELADA_CAUTELAR`, `LIQUIDADA`, `ESTORNADA`, `PARTILHADA`), chave de idempotência e timestamp UTC de retenção | `SolicitacaoServico` |
| **Faz:** retém `100%` do valor pago ou reservado em emergência mantendo-o bloqueado para movimentação unilateral até validação presencial do PIN (`HU-010`, `HU-017`, `RN-08`, `RN-12`, `RNF-04`) | `CarteiraDigital` |
| **Faz:** executa liquidação atômica imediata (`88%` na carteira do profissional e `12%` para a plataforma) após confirmação de PIN válido sem disputa aberta (`HU-018`, `HU-022`, `RN-07`, `RN-13`) | `PinPresenca` |
| **Faz:** aplica regras automáticas de estorno integral (`100%` se antecedência `≥ 6h`, expiração de emergência em `5 min` ou *no-show* `> 30 min`) ou compensação (`80%` cliente / `20%` prestador se `< 6h` — `HU-019`, `RN-08`, `RN-09`) | `Disputa` |
| **Faz:** congela cautelarmente os fundos em caso de disputa ou 5º erro de PIN e executa o rateio centesimal exato determinado pela mediação `P4` (`HU-027`, `HU-028`, `RN-15`, `RNF-10`) | |

---

#### Cartão CRC: `EvidenciaExecucao`

> **Origem no Backlog:** `FN-06`, `FN-07` · `HU-021`, `HU-022`, `HU-023`, `HU-028` · `RN-11` · `RNF-01`, `RNF-03`, `RNF-06`, `RNF-09`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :----------------------------------------- | :------------ |
| **Sabe:** posição ordinal obrigatória (`1` a `4`), descrição da etapa comprovada (visão geral, detalhe técnico, limpeza e teste funcional), URI privada criptografada (`AES-256`), tamanho em bytes e data/hora UTC da captura | `SolicitacaoServico` |
| **Faz:** valida integridade do arquivo de imagem (`JPG`/`PNG` válido com até `5 MB` — `HU-021`, `RNF-06`) | |
| **Faz:** comprova persistência íntegra para satisfazer a trava bloqueante de 4 evidências antes do PIN (`HU-021`, `HU-022`, `RN-11`) | |
| **Faz:** emite URL temporária assinada (`≤ 15 min`) restrita exclusivamente ao cliente solicitante, ao profissional executor e à analista `P4` (`HU-023`, `HU-028`, `RNF-01`, `RNF-03`) | |

---

#### Cartão CRC: `PinPresenca`

> **Origem no Backlog:** `FN-05`, `FN-06`, `FN-07` · `HU-017`, `HU-018`, `HU-021`..`HU-023`, `HU-027`, `HU-028` · `RN-11`..`RN-13`, `RN-15` · `RNF-03`..`RNF-05`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :----------------------------------------- | :------------ |
| **Sabe:** código numérico exclusivo de 6 dígitos (armazenado cifrado), estado de desbloqueio do teclado (`false` até `4/4` evidências), contador de tentativas realizadas persistido no servidor, limite estrito de `5` tentativas e flag de bloqueio cautelar | `SolicitacaoServico` |
| **Faz:** gera código aleatório exclusivo de 6 dígitos no ato da confirmação da custódia (`HU-017`, `RN-12`) | `CustodiaEscrow` |
| **Faz:** desbloqueia o teclado do prestador e a visualização ao cliente somente quando as 4 `EvidenciaExecucao` válidas estão persistidas (`HU-021`, `HU-023`, `RN-11`) | `Disputa` |
| **Faz:** impede leitura do código pela sessão do profissional (`RNF-03`) e valida cada tentativa presencial persistindo o incremento no servidor contra burla por reinstalação (`HU-022`, `HU-023`, `RNF-04`) | |
| **Faz:** aciona a liquidação da `CustodiaEscrow` quando válido em até 5 tentativas ou, na 5ª falha, bloqueia definitivamente o teclado, congela a custódia e abre `Disputa` automática fornecendo trilha de tentativas à mesa `P4` (`HU-018`, `HU-022`, `HU-028`, `RN-12`, `RN-13`) | |

---

#### Cartão CRC: `Disputa`

> **Origem no Backlog:** `FN-06`, `FN-07` · `HU-022`, `HU-027`, `HU-028` · `RN-12`, `RN-13`, `RN-15` · `RNF-01`, `RNF-03`, `RNF-04`, `RNF-05`, `RNF-06`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :----------------------------------------- | :------------ |
| **Sabe:** protocolo único do chamado, origem (`RELATO_PARTE` ou `BLOQUEIO_5_ERROS_PIN`), motivo e relato detalhado, anexos probatórios criptografados (`AES-256`), manifestação de contraditório, prazo final de defesa (`+24h` UTC), status do ticket e parecer/desfecho vinculante | `SolicitacaoServico` |
| **Faz:** abre chamado por relato da parte (validando ausência de quitação por PIN e janela de até 24h — `RN-13`) congelando imediatamente a `CustodiaEscrow` (`HU-027`) | `CustodiaEscrow` |
| **Faz:** abre chamado automático vinculado aos logs de tentativas quando `PinPresenca` atinge a 5ª falha consecutiva (`HU-022`, `HU-027`, `RN-12`) | `PinPresenca` |
| **Faz:** recebe a defesa no prazo de 24h de contraditório e bloqueia julgamento precoce antes da manifestação ou decurso desse prazo (`HU-028` Cenário 4, `RN-15`) | `AnalistaOperacoes` |
| **Faz:** aplica atomicamente o veredito vinculante e o parecer fundamentado da analista `P4`, comandando o rateio/estorno/liberação na custódia e notificando as partes (`HU-028`, `RN-15`, `RNF-04`) | `ServicoNotificacao` |

---

#### Cartão CRC: `Avaliacao`

> **Origem no Backlog:** `FN-07` · `HU-024`, `HU-025`, `HU-026` · `RN-09`, `RN-14` · `RNF-03`, `RNF-05`, `RNF-06`, `RNF-10`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :----------------------------------------- | :------------ |
| **Sabe:** direção da avaliação (`CLIENTE_PARA_PROFISSIONAL` ou `PROFISSIONAL_PARA_CLIENTE`), nota inteira (`1` a `5` estrelas), etiquetas dinâmicas ou 5 critérios objetivos de convivência, comentário, status de sigilo (`OCULTA_DUPLO_CEGO` ou `REVELADA_IMUTAVEL`), data de envio e gatilho de revelação (`+48h`) | `SolicitacaoServico` |
| **Faz:** registra avaliação somente em pedidos efetivamente concluídos e dentro da janela máxima de 7 dias corridos, mantendo-a oculta em duplo-cego (`HU-024`, `HU-025`, `RN-09`, `RN-14`) | `Usuario` |
| **Faz:** verifica se ambas as partes já avaliaram ou se transcorreram 48 horas desde a conclusão do serviço (`HU-026`, `RN-14`) | `ServicoNotificacao` |
| **Faz:** revela simultaneamente as avaliações tornando-as definitivas/imutáveis e disparando recálculo reputacional e alerta aos envolvidos (`HU-025`, `HU-026`, `RN-14`) | |

---

#### Cartão CRC: `ServicoNotificacao`

> **Origem no Backlog:** `FN-01`..`FN-04`, `FN-06`, `FN-07` · `HU-001`, `HU-007`, `HU-008`, `HU-010`, `HU-011`, `HU-013`, `HU-020`, `HU-022`, `HU-023`, `HU-026`..`HU-028` · `RNF-02`, `RNF-06`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :----------------------------------------- | :------------ |
| **Sabe:** canais de entrega habilitados (notificação *push* em tempo real, e-mail transacional e SMS/OTP) e meta temporal de entrega (`p95 ≤ 2,0 s` — `RNF-06`) | `Usuario` |
| **Faz:** envia código OTP de 6 dígitos com controle de expiração de 10 minutos e intervalo mínimo de 60 segundos para reenvio (`HU-001`, `RNF-02`) | `DossieKYC` |
| **Faz:** comunica aprovação de `DossieKYC` (com link de ativação) ou reprovação parcial orientando o reenvio cirúrgico (`HU-007`, `HU-008`) | `SolicitacaoServico` |
| **Faz:** dispara alertas em tempo real (`≤ 2,0 s`) de radar de emergência (`5 min`), convite direto (`2h`), novos orçamentos gratuitos, 4 evidências anexadas e conclusão pós-PIN (`HU-010`, `HU-011`, `HU-013`, `HU-020`, `HU-022`, `HU-023`, `RNF-06`) | `Disputa` |
| **Faz:** intima partes para contraditório de 24h, comunica decisões de mediação `P4` e avisa a revelação simultânea de avaliações em duplo-cego (`HU-026`..`HU-028`, `RN-14`, `RN-15`) | `Avaliacao` |

---

> **Validação rápida do CRC:**
>
> - [x] **Cada classe possui um papel único e bem definido (não está sobrecarregada)?** Sim — as **15 classes** separam rigorosamente identidade civil (`Usuario`), localização com sigilo (`Endereco`), atuação técnica (`PerfilProfissional`), credenciamento (`DossieKYC`), governança (`AnalistaOperacoes`), regras por especialidade (`CategoriaServico`), ciclo do pedido (`SolicitacaoServico`), precificação gratuita (`Orcamento`), saldo (`CarteiraDigital`), garantia *escrow* (`CustodiaEscrow`), prova visual (`EvidenciaExecucao`), validação presencial (`PinPresenca`), litígio (`Disputa`), reputação cega (`Avaliacao`) e mensageria (`ServicoNotificacao`).
> - [x] **Todo colaborador listado realmente existe como um Cartão CRC (ou é um sistema externo)?** Sim — **100%** dos colaboradores citados nos 15 cartões correspondem exatamente aos nomes canônicos dos próprios 15 Cartões CRC, com simetria matemática verificada (**28 pares bidirecionais = 56 referências cruzadas**, zero colaboradores fantasma).
> - [x] **Todas as entidades citadas nas `HU` do MVP foram contempladas?** Sim — todas as **28 Histórias de Usuário (`HU-001` a `HU-028`)**, as **7 Funcionalidades `MUST` (`FN-01` a `FN-07`)** e as **15 Regras de Negócio (`RN-01` a `RN-15`)** possuem cobertura integral e bijeção simétrica rastreada na Seção 4.

---

## 2. MODELO DE DOMÍNIO (DIAGRAMA DE CLASSES DE ANÁLISE)

> **Foco:** Consolidar visualmente os Cartões CRC acima em um diagrama UML 2.5 do problema de negócio, sem detalhes prematuros de framework, ORM, controladores REST, setas prematuras de navegabilidade unidirecional ou chaves estrangeiras de banco de dados (`RNF-10`).  
> **Localização da imagem:** `./docs/03_analise/img/modelo-dominio.png`

![Modelo de Domínio - MVP](./img/modelo-dominio.png)

### 2.1. Dicionário de Tipos de Valor e Enumerações de Domínio

Para preservar a precisão semântica dos atributos e assinaturas das classes de análise sem acoplamento tecnológico:

| Tipo / Enumeração | Valores Canônicos de Negócio | Regra(s) Associada(s) |
| :--- | :--- | :--- |
| **`StatusConta`** | `PENDENTE_OTP`, `ATIVA`, `BLOQUEADA_TEMP_15MIN` | `RN-01`, `RNF-02` |
| **`ModoConta`** | `CLIENTE`, `PROFISSIONAL` | `RN-05` (`HU-003`) |
| **`StatusKYC`** | `NAO_ENVIADO`, `EM_ANALISE`, `REPROVADO_PARCIAL`, `APROVADO` | `RN-02` (`HU-005`..`HU-008`) |
| **`TipoCredencial`** | `CFT_CREA_NR10`, `CREA_CFT_GAS`, `CNPJ_MEI`, `ISENTO` | `RN-03` (`HU-006`) |
| **`ModalidadePedido`** | `AGENDADO_ABERTO`, `AGENDADO_CONVITE_2H`, `EMERGENCIA_5MIN` | `RN-06`, `RN-08` (`HU-010`) |
| **`StatusPedido`** | `RASCUNHO`, `AGUARDANDO_ORCAMENTOS`, `ACEITO`, `PAGO_EM_CUSTODIA`, `EM_ANDAMENTO`, `CONCLUIDO`, `EM_DISPUTA`, `CANCELADO` | `RN-06`..`RN-13` (`HU-020`) |
| **`StatusOrcamento`** | `ATIVO`, `RETIRADO`, `ACEITO_RESERVADO_30MIN`, `ENCERRADO_CONCORRENTE`, `EXPIRADO` | `RN-06`, `RN-08` (`HU-013`..`HU-015`) |
| **`StatusCustodia`** | `RETIDA`, `CONGELADA_CAUTELAR`, `LIQUIDADA`, `ESTORNADA`, `PARTILHADA` | `RN-07`..`RN-09`, `RN-13`, `RN-15` |
| **`OrigemDisputa`** | `RELATO_PARTE`, `BLOQUEIO_5_ERROS_PIN` | `RN-12`, `RN-13` (`HU-022`, `HU-027`) |
| **`StatusDisputa`** | `AGUARDANDO_CONTRADITORIO`, `EM_ANALISE_P4`, `RESOLVIDA` | `RN-15` (`HU-027`, `HU-028`) |
| **`DesfechoDisputa`** | `LIBERACAO_INTEGRAL_88_12`, `ESTORNO_INTEGRAL_100`, `PARTILHA_PROPORCIONAL` | `RN-15` (`HU-028`) |
| **`DirecaoAvaliacao`** | `CLIENTE_PARA_PROFISSIONAL`, `PROFISSIONAL_PARA_CLIENTE` | `RN-14` (`HU-024`, `HU-025`) |
| **`StatusSigilo`** | `OCULTA_DUPLO_CEGO`, `REVELADA_IMUTAVEL` | `RN-14` (`HU-026`) |

### 2.2. Especificação Auditada das 28 Associações Bidirecionais e Multiplicidades nas Duas Pontas

Em estrita conformidade com a modelagem conceitual de análise em **OMG UML 2.5.1** (§11.5.4) e **OOA/GRASP (Craig Larman)**, as **28 colaborações simétricas** dos Cartões CRC são representadas por **10 composições fortes (`◆───`)** e **18 associações bidirecionais de análise (`────`)**, acompanhadas do indicador UML de direção de leitura do verbo (`►`/`◄`/`▼`) e de arcos de transposição (*line jumps*) nos cruzamentos ortogonais:

| # | Classe Ponta A | Mult. A | Tipo UML | Verbo / Semântica de Negócio (Direção `A → B`) | Mult. B | Classe Ponta B |
| :-: | :--- | :---: | :---: | :--- | :---: | :--- |
| 01 | `Usuario` | `1` | Composição (`◆───`) | possui imóveis cadastrados (`HU-001` sem endereço; `HU-004` `0..*`) | `0..*` | `Endereco` |
| 02 | `Usuario` | `1` | Composição (`◆───`) | habilita conta multi-modo (`RN-05`) | `0..1` | `PerfilProfissional` |
| 03 | `Usuario` | `1` | Composição (`◆───`) | titulariza carteira segregada | `1` | `CarteiraDigital` |
| 04 | `Usuario` | `1` | Associação (`────`) | abre demanda como cliente (e informa CPF para `RN-05`) | `0..*` | `SolicitacaoServico` |
| 05 | `Usuario` | `1` | Associação (`────`) | emite avaliação pós-serviço e recebe recálculo de média | `0..*` | `Avaliacao` |
| 06 | `ServicoNotificacao` | `1` | Associação (`────`) | envia código OTP e alertas de acesso | `0..*` | `Usuario` |
| 07 | `PerfilProfissional` | `1` | Composição (`◆───`) | submete dossiê documental/técnico | `1` | `DossieKYC` |
| 08 | `PerfilProfissional` | `0..*` | Associação (`────`) | atua em categorias habilitadas (`RN-03`) | `1..*` | `CategoriaServico` |
| 09 | `PerfilProfissional` | `0..1` | Associação (`────`) | executa reparo contratado | `0..*` | `SolicitacaoServico` |
| 10 | `PerfilProfissional` | `1` | Associação (`────`) | envia proposta gratuita (`R$ 0,00`) | `0..*` | `Orcamento` |
| 11 | `AnalistaOperacoes` | `0..1` | Associação (`────`) | audita checklist documental (`P4`) | `0..*` | `DossieKYC` |
| 12 | `AnalistaOperacoes` | `0..1` | Associação (`────`) | julga litígio de forma vinculante (`RN-15`) | `0..*` | `Disputa` |
| 13 | `DossieKYC` | `0..*` | Associação (`────`) | notifica parecer de aprovação/reprovação | `1` | `ServicoNotificacao` |
| 14 | `SolicitacaoServico` | `0..*` | Associação (`────`) | ocorre em endereço com sigilo prévio (`RN-10`) | `1` | `Endereco` |
| 15 | `SolicitacaoServico` | `0..*` | Associação (`────`) | classifica-se em especialidade | `1` | `CategoriaServico` |
| 16 | `SolicitacaoServico` | `1` | Composição (`◆───`) | recebe propostas (`{máx. 3 ativos - RN-06}`) | `0..*` | `Orcamento` |
| 17 | `SolicitacaoServico` | `1` | Composição (`◆───`) | protege-se financeiramente por | `0..1` | `CustodiaEscrow` |
| 18 | `SolicitacaoServico` | `1` | Composição (`◆───`) | comprova conclusão por 4 fotos (`RN-11`) | `0..4` | `EvidenciaExecucao` |
| 19 | `SolicitacaoServico` | `1` | Composição (`◆───`) | valida entrega presencial com | `0..1` | `PinPresenca` |
| 20 | `SolicitacaoServico` | `1` | Composição (`◆───`) | origina chamado de mediação | `0..1` | `Disputa` |
| 21 | `SolicitacaoServico` | `1` | Composição (`◆───`) | consolida avaliações bilaterais (`RN-14`) | `0..2` | `Avaliacao` |
| 22 | `SolicitacaoServico` | `0..*` | Associação (`────`) | alerta eventos de radar, convite e status | `1` | `ServicoNotificacao` |
| 23 | `CarteiraDigital` | `1..2` | Associação (`────`) | movimenta débito cliente e crédito prestador | `0..*` | `CustodiaEscrow` |
| 24 | `PinPresenca` | `1` | Associação (`────`) | libera liquidação mediante validação (`RN-12`) | `1` | `CustodiaEscrow` |
| 25 | `PinPresenca` | `0..1` | Associação (`────`) | aciona abertura cautelar na 5ª falha e fornece logs | `0..1` | `Disputa` |
| 26 | `Disputa` | `0..1` | Associação (`────`) | congela e arbitra destinação de | `1` | `CustodiaEscrow` |
| 27 | `Disputa` | `0..*` | Associação (`────`) | intima partes para contraditório e veredito | `1` | `ServicoNotificacao` |
| 28 | `Avaliacao` | `0..*` | Associação (`────`) | comunica revelação simultânea duplo-cego | `1` | `ServicoNotificacao` |

> **Validação rápida:**
>
> - [x] **Todas as classes e colaborações dos Cartões CRC aparecem no diagrama com os mesmos nomes?** Sim — bijeção exata verificada programaticamente: as **15 classes** (`88` atributos e `70` operações) e as **28 colaborações bidirecionais** dos Cartões CRC aparecem no diagrama `modelo-dominio.png` com grafia idêntica (`PascalCase` sem divergências).
> - [x] **Não há classes desconectadas (órfãs)?** Sim — o grafo de domínio possui **1 único componente conexo** cobrindo todas as 15 classes (**0 classes órfãs**).
> - [x] **Todas as associações possuem multiplicidade definida nas duas pontas?** Sim — todas as **28 associações** exibem multiplicidade explícita nas duas extremidades (**56 indicadores de multiplicidade**: `1`, `0..1`, `1..2`, `0..2`, `0..4`, `0..*` e `1..*`).

---

## 3. DIAGRAMA DE SEQUÊNCIA (FLUXO CRÍTICO DO MVP)

Para comprovar na prática que as responsabilidades e colaborações modeladas nos Cartões CRC e no Modelo de Domínio sustentam integralmente os quatro pilares do **Desperrengue**, foram modelados os **2 fluxos `🔴 CRÍTICA` centrais do núcleo do MVP**:

1. **Fluxo Crítico 1 (`HU-013` — `FN-04`):** governa a **entrada qualificada na transação** (verificação de KYC e credencial técnica `RN-02`/`RN-03`, bloqueio anti-autocontratação `RN-05`, gratuidade total `RN-04`, teto de até 3 propostas `RN-06` e transparência ao vivo `12%/88%` com piso de `R$ 80,00` `RN-07`).
2. **Fluxo Crítico 2 (`HU-022` — `FN-06` / `FN-05` / `FN-07`):** governa o **fechamento probatório e financeiro da transação** (trava obrigatória das 4 evidências fotográficas `RN-11`, validação presencial do PIN de 6 dígitos com contador de 5 tentativas persistido no servidor `RN-12`/`RNF-04`, liquidação atômica `88%/12%` `RN-13` e bloqueio cautelar com abertura automática de disputa para `P4` na 5ª falha `RN-15`).

---

### 3.1. Fluxo Crítico 1 — Envio Gratuito de Orçamento com Validação KYC/Credencial e Cálculo ao Vivo (12% / 88%)

> **Foco:** Demonstrar a troca de mensagens entre o ator (`Roberto Mendes — P2`), a interface móvel (`:TelaOrcamentoMobile`) e as classes do domínio no envio gratuito de proposta comercial, testando na prática o caminho feliz e os cenários de exceção normativa e comercial do Gherkin da Etapa 2.  
> **História modelada:** `HU-013` — Envio gratuito de orçamento com cálculo ao vivo da comissão de 12% (`🔴 CRÍTICA` · `FN-04` · `5 SP`)  
> **Localização da imagem:** `./docs/03_analise/img/seq-hu013.png`

![Diagrama de Sequência - HU-013](./img/seq-hu013.png)

#### Rastreabilidade das Mensagens (`27 Mensagens`), Cenários BDD (`alt`) e RNFs em `HU-013`

| Passo(s) | Colaboração (`Origem → Destino`) | Operação / Mensagem | Cenário BDD (Etapa 2) e Conformidade `RN` / `RNF` |
| :---: | :--- | :--- | :--- |
| **1 – 2.1** | `:TelaOrcamentoMobile → :Orcamento` | `calcularRepasseLiquidoAoVivo(250,00)` | **Cenário 1 [Sucesso]:** calcula instantaneamente (`p95 ≤ 800 ms` — `RNF-06`) comissão de `12%` (`R$ 30,00`), líquido de `88%` (`R$ 220,00`) e custo `R$ 0,00` (`RN-04`, `RN-07`, `RNF-10`). |
| **3 – 5.2** | `Roberto Mendes → :TelaOrcamentoMobile → :SolicitacaoServico` (autochamada e `→ :PerfilProfissional`) | `submeterOrcamentoGratuito(perfilProfissional, 250,00, escopo)`, `verificarConflitoAutocontratacao(perfilProfissional)`, `obterTitularidadeCpfCnpj()` | Propaga `escopo` sob `TLS 1.3` (`RNF-01`) e confronta CPF/CNPJ do prestador com o CPF do `Usuario` solicitante para impedir autocontratação (`RN-05`). |
| **6 – 6.5** | `:PerfilProfissional → :CategoriaServico` e `:DossieKYC` | `estaElegivelParaCategoria()`, `obterCredencialExigida()`, `validarAprovacaoECredencial()` | Verifica se a categoria exige conselho (`CFT/CREA + NR-10` em Elétrica) e se o `DossieKYC` encontra-se `APROVADO` com a credencial ativa (`RN-02`, `RN-03`). |
| **7 – 8** | `:SolicitacaoServico → :CategoriaServico` e autochamada | `validarValorMinimo(250,00)`, `validarVagaOrcamentoDisponivel(perfilProfissional)` | Em ativação independente em `:CategoriaServico`, confirma valor bruto `≥ R$ 80,00` (`RN-07`), menos de `3` orçamentos ativos no pedido e `0` orçamento ativo prévio do prestador (`RN-06`). |
| **9 – 11.1** | **Bloco `alt` [Caminho Feliz]** `:SolicitacaoServico → :Orcamento` e `:ServicoNotificacao` | `registrarPropostaGratuita(perfilProfissional, 250,00, escopo)`, `notificarNovoOrcamentoGratuito(solicitanteAnaLima, pedido)` | **Cenário 1 [Sucesso]:** persiste proposta gratuita com `escopo` e log UTC imutável (`RNF-05`), atualiza vagas para `2/3` (`RN-06`) e notifica `Ana Lima (P1)` em `≤ 2,0 s` (`RNF-06`). |
| **12a – 12a.1** | **Bloco `alt` [else — Exceção 1]** `:SolicitacaoServico → :TelaOrcamentoMobile` | `ErroElegibilidadeOuConflito(...)` | **Cenário 4 [Exceção `RN-02`/`RN-03`/`RN-05`]:** recusa no servidor proposta de conta sem KYC/credencial ativa ou com mesmo CPF/CNPJ do solicitante, gravando trilha auditada (`RNF-05`). |
| **12b – 12b.1** | **Bloco `alt` [else — Exceção 2]** `:SolicitacaoServico → :TelaOrcamentoMobile` | `ErroRegraComercial(...)` | **Cenários 2 e 3 [Regra `RN-06` / Validação `RN-07`]:** bloqueia 2º orçamento do mesmo prestador, proposta acima do teto de 3 ou valor `< R$ 80,00` (habilitando `retirarProposta()`). |

> **Validação rápida (`HU-013`):**
>
> - [x] **Os nomes das classes e mensagens batem com os Cartões CRC e o Modelo de Domínio?** Sim — todas as 6 classes de domínio participantes (`SolicitacaoServico`, `PerfilProfissional`, `CategoriaServico`, `DossieKYC`, `Orcamento`, `ServicoNotificacao`), bem como os nomes e a aridade exata de parâmetros de todas as operações invocadas, existem literalmente em `modelo-dominio.png`, respeitando 100% as arestas de colaboração do CRC (Lei de Demeter) e os limites de ativação da UML 2.5.
> - [x] **O bloco `alt` (alternativo) reflete um cenário de exceção documentado no Gherkin da Etapa 2?** Sim — o fragmento combinado `alt` modela explicitamente o **Cenário 4 [Exceção `RN-02`/`RN-03`/`RN-05`]** e os **Cenários 2 e 3 [`RN-06`/`RN-07`]** especificados na `HU-013` da Etapa 2.
> - [x] **As interações respeitam os RNFs definidos na Etapa 1?** Sim — tráfego sob `TLS 1.3` (`RNF-01`), auditoria imutável UTC de criação e rejeição (`RNF-05`), cálculo síncrono em `p95 ≤ 800 ms` e notificação reativa em `p95 ≤ 2,0 s` (`RNF-06`), com regras isoladas na camada de domínio (`RNF-10`).

---

### 3.2. Fluxo Crítico 2 — Validação Presencial por PIN de 6 Dígitos, Liquidação Atômica (88% / 12%) e Bloqueio Cautelar (5 Tentativas)

> **Foco:** Demonstrar a troca de mensagens entre o ator (`Roberto Mendes — P2`), a interface do teclado numérico (`:TelaPinPresencaMobile`) e as classes do domínio na conclusão presencial do reparo, validando a pré-condição das 4 evidências fotográficas, a liquidação ACID da custódia e os cenários de erro de PIN até o bloqueio cautelar na 5ª tentativa.  
> **História modelada:** `HU-022` — Validação presencial por PIN de 6 dígitos com limite persistido de 5 tentativas (`🔴 CRÍTICA` · `FN-06` · `5 SP`)  
> **Localização da imagem:** `./docs/03_analise/img/seq-hu022.png`

![Diagrama de Sequência - HU-022](./img/seq-hu022.png)

#### Rastreabilidade das Mensagens (`29 Mensagens`), Cenários BDD (`alt`) e RNFs em `HU-022`

| Passo(s) | Colaboração (`Origem → Destino`) | Operação / Mensagem | Cenário BDD (Etapa 2) e Conformidade `RN` / `RNF` |
| :---: | :--- | :--- | :--- |
| **1 – 3.1** | `:SolicitacaoServico → :EvidenciaExecucao` | `processarValidacaoPin(...)`, `estaPersistidaEIntegra()` | Confirma sob `TLS 1.3` (`RNF-01`) e transação `ACID` com chave de idempotência (`RNF-04`) que as **4 evidências fotográficas obrigatórias** (`AES-256`) estão íntegras antes de admitir validação do PIN (`RN-11`). |
| **4** | `:SolicitacaoServico → :PinPresenca` | `validarTentativaPresencial(pinInformado, chaveIdemp)` | Confronta o PIN informado e persiste imediatamente o contador de tentativas no servidor, impedindo burla por fechamento ou reinstalação do app (`RN-12`, `RNF-04`, `RNF-05`). |
| **5 – 9.1** | **Bloco `alt` [Caminho Feliz]** `:PinPresenca → :CustodiaEscrow → :CarteiraDigital` e `:SolicitacaoServico → :ServicoNotificacao` | `liquidarSucessoPosPin(...)`, `creditarSaldoDisponivel(R$ 220,00)`, `ResultadoPin(...)`, `avancarEstadoLinhaDoTempo(CONCLUIDO)`, `notificarConclusaoELiberacao(...)` | **Cenário 1 [Sucesso]:** PIN válido (`482915`) na 1ª tentativa liquida atomicamente os `R$ 250,00` da custódia (`88%` = `R$ 220,00` na carteira de Roberto; `12%` = `R$ 30,00` plataforma — `RN-07`, `RN-13`, `RNF-04`, `RNF-10`), encerra a ativação de `:PinPresenca` no retorno `6`, conclui o pedido abrindo a janela de 48h de avaliação cega (`RN-14`) e notifica ambos em `≤ 2,0 s` (`RNF-06`). |
| **10a – 10a.2** | **Bloco `alt` [else — Exceção 1ª..4ª Falha]** `:PinPresenca → :SolicitacaoServico → :TelaPinPresencaMobile` | `ResultadoPin(validado=false, restantes=4)` | **Cenários 2 e 4 [Regra `RN-12` / Exceção `RNF-04`]:** PIN incorreto (`482910`) decrementa contador persistido no servidor (`4 tentativas restantes`), mantém custódia retida e resiste à reabertura em outro aparelho. |
| **10b – 10b.10** | **Bloco `alt` [else — Exceção Crítica 5ª Falha]** `:PinPresenca → :CustodiaEscrow`, `:PinPresenca → :Disputa → :ServicoNotificacao` e `:SolicitacaoServico` (autochamada) | `bloquearTecladoCautelarmente()`, `congelarCautelarmente()`, `abrirAutomaticamentePorBloqueioPin(...)`, `notificarAberturaMediacaoP4(...)`, `avancarEstadoLinhaDoTempo(EM_DISPUTA)` | **Cenário 3 [Exceção Crítica `RN-12` / `RN-13`]:** na 5ª tentativa inválida (`111222`), bloqueia definitivamente o teclado numérico, congela os `R$ 250,00` em custódia, abre `Disputa` automática (`DSP-2026-0419`) que notifica a fila `P4` (`RN-15`, `RNF-05`) e move o pedido para `EM_DISPUTA`. |

> **Validação rápida (`HU-022`):**
>
> - [x] **Os nomes das classes e mensagens batem com os Cartões CRC e o Modelo de Domínio?** Sim — todas as 7 classes de domínio participantes (`SolicitacaoServico`, `EvidenciaExecucao`, `PinPresenca`, `CustodiaEscrow`, `CarteiraDigital`, `Disputa`, `ServicoNotificacao`), suas assinaturas de métodos e seus ciclos discretos de barra de ativação batem 100% com os Cartões CRC, a UML 2.5.1 e `modelo-dominio.png`.
> - [x] **O bloco `alt` (alternativo) reflete um cenário de exceção documentado no Gherkin da Etapa 2?** Sim — contempla tanto a falha parcial com persistência no servidor (**Cenários 2 e 4**) quanto o bloqueio cautelar na 5ª tentativa inválida com abertura automática de mediação (**Cenário 3** da `HU-022`).
> - [x] **As interações respeitam os RNFs definidos na Etapa 1?** Sim — confidencialidade `TLS 1.3` e `AES-256` (`RNF-01`), ocultação do PIN à sessão profissional (`RNF-03`), atomicidade `ACID` e idempotência na liquidação e no incremento de tentativas (`RNF-04`), não-repúdio em log *append-only* (`RNF-05`), alertas em `p95 ≤ 2,0 s` (`RNF-06`) e exatidão centesimal isolada no domínio (`RNF-10`).

---

## 4. MATRIZ DE RASTREABILIDADE PONTA A PONTA E AUDITORIA BIJETIVA (ETAPAS 1 → 2 → 3)

### 4.1. Mapeamento Integral das 28 Histórias de Usuário do MVP para Subgrafos Conexos de Classes de Domínio

Cada linha abaixo mapeia uma História de Usuário (`HU-001` a `HU-028`) para um **subgrafo induzido conexo** do Modelo de Domínio, mantendo simetria bijetiva 1:1 com os cabeçalhos `Origem no Backlog` dos 15 Cartões CRC:

| HU | FN | Prioridade | Título Sintético da História (Etapa 2) | Regras (`RN`) | Classes de Domínio / Cartões CRC Responsáveis (Etapa 3) |
| :--- | :---: | :---: | :--- | :--- | :--- |
| **HU-001** | `FN-01` | 🔴 CRÍTICA | Cadastro individual validado por código OTP de 6 dígitos | `RN-01` | `Usuario`, `ServicoNotificacao` |
| **HU-002** | `FN-01` | 🔴 CRÍTICA | Autenticação segura com sessão e bloqueio após 5 falhas | `RN-01` | `Usuario` |
| **HU-003** | `FN-01` | 🔴 CRÍTICA | Alternância multi-modo com trava anti-autocontratação | `RN-01`, `RN-05` | `Usuario`, `PerfilProfissional`, `SolicitacaoServico` |
| **HU-004** | `FN-01` | 🟡 MÉDIA | Endereço residencial por CEP com sigilo pré-custódia | `RN-10` | `Usuario`, `Endereco` |
| **HU-005** | `FN-02` | 🔴 CRÍTICA | Submissão de documento frente/verso, selfie e termos | `RN-02` | `PerfilProfissional`, `DossieKYC` |
| **HU-006** | `FN-02` | 🔴 CRÍTICA | Comprovação de credencial técnica (`CREA`/`CFT`/`NR-10`) ou MEI | `RN-02`, `RN-03` | `PerfilProfissional`, `DossieKYC`, `CategoriaServico` |
| **HU-007** | `FN-02` | 🔴 CRÍTICA | Mesa `P4` de auditoria granular de dossiês KYC por item | `RN-02`, `RN-03` | `AnalistaOperacoes`, `DossieKYC`, `PerfilProfissional`, `ServicoNotificacao` |
| **HU-008** | `FN-02` | 🟠 ALTA | Status KYC em tempo real e reenvio cirúrgico de reprovado | `RN-02` | `PerfilProfissional`, `DossieKYC`, `ServicoNotificacao` |
| **HU-009** | `FN-03` | 🔴 CRÍTICA | Criação assistida de pedido com até 4 fotos e rascunho | `RN-03`, `RN-04`, `RN-10` | `Usuario`, `SolicitacaoServico`, `CategoriaServico`, `Endereco` |
| **HU-010** | `FN-03` | 🔴 CRÍTICA | Escolha entre Agendado (`2h`/aberto) e Emergência (`5 min`) | `RN-02`, `RN-03`, `RN-06`, `RN-08` | `SolicitacaoServico`, `CategoriaServico`, `PerfilProfissional`, `CarteiraDigital`, `CustodiaEscrow`, `ServicoNotificacao` |
| **HU-011** | `FN-03` | 🟠 ALTA | Busca de oportunidades elegíveis e alertas em tempo real | `RN-02`, `RN-03`, `RN-05`, `RN-08`, `RN-10` | `PerfilProfissional`, `DossieKYC`, `CategoriaServico`, `SolicitacaoServico`, `Endereco`, `ServicoNotificacao` |
| **HU-012** | `FN-03` | 🟢 BAIXA | Inspeção de perfil verificado e cancelamento pré-custódia | `RN-05`, `RN-06`, `RN-09` | `Usuario`, `PerfilProfissional`, `SolicitacaoServico` |
| **HU-013** | `FN-04` | 🔴 CRÍTICA | Envio gratuito de orçamento com cálculo ao vivo `12%/88%` | `RN-02`..`RN-07` | `SolicitacaoServico`, `Usuario`, `PerfilProfissional`, `CategoriaServico`, `DossieKYC`, `Orcamento`, `ServicoNotificacao` *(Diagrama `seq-hu013.png`)* |
| **HU-014** | `FN-04` | 🟠 ALTA | Comparação lado a lado de até 3 orçamentos gratuitos | `RN-02`, `RN-03`, `RN-04`, `RN-06` | `SolicitacaoServico`, `Orcamento`, `PerfilProfissional`, `DossieKYC` |
| **HU-015** | `FN-04` | 🔴 CRÍTICA | Aceite atômico encerrando concorrentes e reserva de 30 min | `RN-06`, `RN-08` | `SolicitacaoServico`, `Orcamento` |
| **HU-016** | `FN-05` | 🔴 CRÍTICA | Saldo segregado e recarga via Pix *sandbox* idempotente | `RN-07` | `Usuario`, `CarteiraDigital` |
| **HU-017** | `FN-05` | 🔴 CRÍTICA | Pagamento com retenção `100%` em custódia, PIN e endereço | `RN-08`, `RN-10`, `RN-12` | `CarteiraDigital`, `CustodiaEscrow`, `SolicitacaoServico`, `PinPresenca`, `Endereco` |
| **HU-018** | `FN-05` | 🔴 CRÍTICA | Garantia prévia em custódia e liquidação automática `88%/12%` | `RN-07`, `RN-12`, `RN-13`, `RN-15` | `SolicitacaoServico`, `PerfilProfissional`, `PinPresenca`, `CustodiaEscrow`, `CarteiraDigital` |
| **HU-019** | `FN-05` | 🟡 MÉDIA | Estornos automáticos (`≥ 6h`, `< 6h` `80%/20%`, `5 min`, *no-show*) | `RN-08`, `RN-09` | `SolicitacaoServico`, `CustodiaEscrow`, `CarteiraDigital`, `PerfilProfissional` |
| **HU-020** | `FN-06` | 🟠 ALTA | Linha do tempo em 5 marcos e salto imediato na emergência | `RN-08`, `RN-09`, `RN-10` | `SolicitacaoServico`, `PerfilProfissional`, `Endereco`, `ServicoNotificacao` |
| **HU-021** | `FN-06` | 🔴 CRÍTICA | Registro bloqueante de 4 evidências fotográficas da conclusão | `RN-11` | `SolicitacaoServico`, `EvidenciaExecucao`, `PinPresenca` |
| **HU-022** | `FN-06` | 🔴 CRÍTICA | Validação presencial por PIN (6 dígitos, máx. 5 tentativas) | `RN-11`, `RN-12`, `RN-13` | `SolicitacaoServico`, `EvidenciaExecucao`, `PinPresenca`, `CustodiaEscrow`, `CarteiraDigital`, `Disputa`, `ServicoNotificacao` *(Diagrama `seq-hu022.png`)* |
| **HU-023** | `FN-06` | 🟡 MÉDIA | Conferência prévia das 4 fotos antes da exibição do PIN a `P1` | `RN-11`, `RN-12` | `SolicitacaoServico`, `EvidenciaExecucao`, `PinPresenca`, `ServicoNotificacao` |
| **HU-024** | `FN-07` | 🟠 ALTA | Avaliação `Cliente → Profissional` com etiquetas dinâmicas | `RN-14` | `Avaliacao`, `SolicitacaoServico`, `Usuario`, `PerfilProfissional` |
| **HU-025** | `FN-07` | 🟠 ALTA | Avaliação `Profissional → Cliente` em 5 critérios objetivos | `RN-09`, `RN-14` | `Avaliacao`, `SolicitacaoServico`, `PerfilProfissional`, `Usuario` |
| **HU-026** | `FN-07` | 🟠 ALTA | Motor de sigilo duplo-cego e revelação mútua ou em 48h | `RN-14` | `Avaliacao`, `SolicitacaoServico`, `Usuario`, `PerfilProfissional`, `ServicoNotificacao` |
| **HU-027** | `FN-07` | 🔴 CRÍTICA | Abertura estruturada de disputa com congelamento da custódia | `RN-12`, `RN-13`, `RN-15` | `Disputa`, `SolicitacaoServico`, `CustodiaEscrow`, `PinPresenca`, `ServicoNotificacao` |
| **HU-028** | `FN-07` | 🔴 CRÍTICA | Mediação vinculante `P4` com contraditório de 24h e rateio | `RN-12`, `RN-13`, `RN-15` | `AnalistaOperacoes`, `Disputa`, `SolicitacaoServico`, `CustodiaEscrow`, `CarteiraDigital`, `EvidenciaExecucao`, `PinPresenca`, `ServicoNotificacao` |

### 4.2. Resumo Quantitativo Auditado da Etapa 3

| Indicador Estrutural de Análise Orientada a Objetos | Total Verificado | Evidência de Conformidade |
| :--- | :---: | :--- |
| **Cartões CRC Modelados** | **15** | `14` entidades de domínio (`«entity»`) + `1` serviço transversal de domínio (`«domain service»`) |
| **Atributos e Operações de Negócio Mapeados** | **88 / 70** | `88` atributos tipados de domínio (sem chaves estrangeiras de BD) e `70` operações coesas |
| **Associações UML Bidirecionais e Multiplicidades** | **28 / 56** | `10` composições fortes (`◆───`) + `18` associações bidirecionais (`────`), com **56 multiplicidades explícitas** (`0` pontas vazias, `0` órfãs) |
| **Diagramas de Sequência Críticos (`🔴 CRÍTICA`)** | **2 / 56** | `HU-013` (`27` mensagens + `alt` de 3 ramos) e `HU-022` (`29` mensagens + `alt` de 3 ramos), totalizando **56 mensagens** |
| **Cobertura e Conectividade do Backlog Refinado** | **100%** | `28/28` Histórias de Usuário com subgrafos conexos, `7/7` Funcionalidades `MUST` e `15/15` Regras de Negócio contempladas |

---

## 5. Navegação entre Artefatos

| Direção | Documento | Vínculo |
| :--- | :--- | :--- |
| **Índice Principal** | README Executivo do Repositório | [`../../README.md`](../../README.md) |
| **Etapa 1 — Descoberta** | Visão do Produto, Personas (`P1`..`P4`) e Product Backlog Inicial (v1) | [`../01_descoberta/01_visao_do_produto.md`](../01_descoberta/01_visao_do_produto.md) · [`../01_descoberta/02_personas.md`](../01_descoberta/02_personas.md) · [`../01_descoberta/03_product_backlog.md`](../01_descoberta/03_product_backlog.md) |
| **Etapa 2 — Refinamento** | Product Backlog Refinado, 112 Cenários BDD/Gherkin, 7 Wireframes e INVEST | [`../02_refinamento/01_product_backlog_refinado.md`](../02_refinamento/01_product_backlog_refinado.md) |
