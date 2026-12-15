# Desperrengue — Engenharia de Requisitos, Backlog Refinado e Análise de Sistemas

> *Seu reparo residencial resolvido sem susto, sem taxa abusiva de orçamento e com pagamento protegido em custódia até o PIN de presença.*

| Metadado | Identificação Oficial |
| :--- | :--- |
| **Projeto / Produto** | **Desperrengue** — Marketplace Mobile de Serviços Residenciais Verificados |
| **Repositório Oficial** | [`https://github.com/WagnerxOliveira/desperrengue-requisitos`](https://github.com/WagnerxOliveira/desperrengue-requisitos) |
| **Disciplina** | Requisitos de Software — **Prof.** Luiz Gomes (Grupo 14 — Etapa 1: Descoberta · Etapa 2: Refinamento · Etapa 3: Análise de Sistemas) |
| **Alunos** | Wagner Oliveira, Washington Freitas, Gabriel de Araújo |
| **Autor** | Wagner Oliveira Claudiano ([@WagnerxOliveira](https://github.com/WagnerxOliveira)) |
| **Referenciais Normativos** | IEEE 29148:2018 · ISO/IEC 25010:2011 · BABOK v3 · Connextra · BDD/Gherkin · INVEST · OMG UML 2.5.1 · Cartões CRC · OOA/GRASP · Lei nº 8.078/1990 (CDC) · Lei nº 13.709/2018 (LGPD) |

---

## 1. Resumo Executivo

### 1.1. Problema Oficial Registrado na Disciplina

> *"A assimetria de confiança e a falta de segurança na contratação de serviços residenciais informais, onde clientes sofrem com cobranças abusivas por orçamentos, profissionais desqualificados e falta de garantias, enquanto prestadores autônomos enfrentam inadimplência e perda de tempo com orçamentos não convertidos. O Desperrengue resolve essas dores oferecendo verificação rigorosa de identidade e registro profissional (KYC), limite de até três orçamentos gratuitos por demanda, custódia financeira liberada exclusivamente via PIN de presença após execução comprovada por evidências fotográficas e sistema de reputação mútua."*

### 1.2. Os 4 Pilares Estruturais da Solução Desperrengue

1. **Verificação Rigorosa de Identidade e Registro Profissional — KYC (`FN-01`, `FN-02`):** conta única multi-modo (Cliente, Profissional e Dual com trava anti-autocontratação `RN-05`) aliada à auditoria prévia de documento frente/verso, selfie de confirmação facial e credencial técnica ativa (`CREA`, `CFT`, `NR-10` ou `CNPJ/MEI` — `RN-02`, `RN-03`) pela mesa operacional `P4`.
2. **Até 3 Orçamentos 100% Gratuitos e Transparência Econômica (`FN-03`, `FN-04`):** pedidos instruídos com descrição e até 4 fotos do defeito (modalidade **Agendada** ou **Emergência em radar de 5 minutos**), recebendo até **3 propostas gratuitas** (`R$ 0,00` — `RN-04`, `RN-06`) com exibição ao vivo da comissão única de **12%** apenas no sucesso (**88% líquidos** ao prestador — `RN-07`) e aceite atômico.
3. **Custódia Financeira (*Escrow*) + 4 Evidências Fotográficas + PIN de Presença (`FN-05`, `FN-06`):** retenção integral do pagamento via Pix em custódia antes da execução, liberada **exclusivamente** após o registro obrigatório de **4 evidências fotográficas** da conclusão (`RN-11`) e validação presencial do **código PIN de 6 dígitos** informado pelo cliente (com teto persistido de **5 tentativas** — `RN-12`).
4. **Reputação Mútua Cega (48h) e Mediação Vinculante de Disputas (`FN-07`):** avaliações bidirecionais mantidas em **sigilo duplo-cego** até submissão mútua ou decurso de **48 horas** (`RN-14`), somadas ao rito estruturado de mediação com custódia congelada, contraditório de 24h e decisão auditável por `P4` (`RN-15`).

---

## 2. Ciclo Completo do MVP (Fluxo Ponta a Ponta)

```mermaid
flowchart TB
    subgraph S1["Fase 1 — Identidade Multi-Modo, KYC e Pedido"]
        direction LR
        A["1. Cadastro OTP e<br/>Conta Multi-Modo<br/>(FN-01)"] --> B["2. KYC e Registro<br/>CREA / CFT / CNPJ<br/>(FN-02)"]
        B --> C["3. Pedido: Agendado ou<br/>Emergência em 5 min<br/>(FN-03)"]
    end

    subgraph S2["Fase 2 — Orçamentos Gratuitos, Custódia e Execução"]
        direction LR
        D["4. Até 3 Orçamentos<br/>Gratuitos + Aceite Atômico<br/>(FN-04)"] --> E["5. Pagamento Pix em<br/>Custódia Escrow<br/>(FN-05)"]
        E --> F["6. Execução + 4 Fotos<br/>+ PIN de Presença<br/>(FN-06)"]
    end

    subgraph S3["Fase 3 — Liquidação Pós-PIN, Mediação e Reputação"]
        direction LR
        G{"PIN Válido em<br/>até 5 Tentativas?"} -- "Sim" --> H["Liquidação 88% Prestador<br/>e 12% Plataforma<br/>(FN-05)"]
        G -- "Divergência / 5 Erros" --> I["Custódia Congelada e<br/>Mediação P4<br/>(FN-07)"]
        H --> J["7. Reputação Mútua<br/>Cega em 48h<br/>(FN-07)"]
        I --> J
    end

    S1 --> S2
    S2 --> S3
```

---

## 3. Índice Navegável dos Artefatos (Etapas 1, 2 e 3)

### 3.1. Etapa 1 — Descoberta e Engenharia de Requisitos (`docs/01_descoberta/`)

| Artefato | Localização | Escopo Técnico |
| :--- | :--- | :--- |
| **01. Visão do Produto** | [`docs/01_descoberta/01_visao_do_produto.md`](./docs/01_descoberta/01_visao_do_produto.md) | Problema oficial registrado, desdobramento analítico, visão Geoffrey Moore, matriz competitiva, `OBJ-01`..`OBJ-05`, modelo 12%/88%, restrições (CDC/LGPD/CREA/CFT) e fronteiras de escopo |
| **02. Personas** | [`docs/01_descoberta/02_personas.md`](./docs/01_descoberta/02_personas.md) | Modelagem completa e rastreada de **Ana Lima (`P1`)**, **Roberto Mendes (`P2`)**, **Carlos Souza (`P3` — Dual)** e **Mariana Costa (`P4` — Operações/KYC)** |
| **03. Product Backlog (v1)** | [`docs/01_descoberta/03_product_backlog.md`](./docs/01_descoberta/03_product_backlog.md) | 5 Épicos (`EP-01`..`EP-05`), 14 Funcionalidades (`7 MUST` no MVP + `3 SHOULD` + `2 COULD` + `2 WON'T`), Valor × Esforço, `RN-01`..`RN-15`, `RNF-01`..`RNF-10` (ISO 25010), DoR e DoD |

### 3.2. Etapa 2 — Product Backlog Refinado e Prototipação (`docs/02_refinamento/`)

| Artefato | Localização | Escopo Técnico |
| :--- | :--- | :--- |
| **01. Product Backlog Refinado** | [`docs/02_refinamento/01_product_backlog_refinado.md`](./docs/02_refinamento/01_product_backlog_refinado.md) | Tabela consolidada, **28 Histórias de Usuário (`HU-001`..`HU-028`)** em formato Connextra, **112 cenários BDD/Gherkin**, auditoria **INVEST**, resumo quantitativo (**114 SP**) e matriz bijetiva |
| **Wireframe `FN-01`** | [`docs/02_refinamento/img/wireframe-fn01-cadastro-autenticacao-multimodo.png`](./docs/02_refinamento/img/wireframe-fn01-cadastro-autenticacao-multimodo.png) | Cadastro + OTP de 6 dígitos, Alternância Multi-Modo (Trava `RN-05`) e Endereço por CEP com Sigilo Prévio (`HU-001` a `HU-004`) |
| **Wireframe `FN-02`** | [`docs/02_refinamento/img/wireframe-fn02-verificacao-kyc-credenciais.png`](./docs/02_refinamento/img/wireframe-fn02-verificacao-kyc-credenciais.png) | Documento Frente/Verso + Selfie + Termos, Registro `CREA`/`CFT`/`CNPJ` + Reenvio Cirúrgico e Mesa Web `P4` (`HU-005` a `HU-008`) |
| **Wireframe `FN-03`** | [`docs/02_refinamento/img/wireframe-fn03-pedido-servico-emergencia.png`](./docs/02_refinamento/img/wireframe-fn03-pedido-servico-emergencia.png) | Assistente de Pedido + 4 Fotos, Agendado (2h) vs. Emergência (Radar 5 min) e Painel de Oportunidades (`HU-009` a `HU-012`) |
| **Wireframe `FN-04`** | [`docs/02_refinamento/img/wireframe-fn04-orcamentos-gratuitos-aceite.png`](./docs/02_refinamento/img/wireframe-fn04-orcamentos-gratuitos-aceite.png) | Envio Gratuito com Cálculo Líquido 88%/12%, Comparativo de até 3 Propostas e Aceite Atômico (`HU-013` a `HU-015`) |
| **Wireframe `FN-05`** | [`docs/02_refinamento/img/wireframe-fn05-carteira-pix-custodia.png`](./docs/02_refinamento/img/wireframe-fn05-carteira-pix-custodia.png) | Carteira Segregada + Pix *Sandbox*, Retenção 100% em Custódia (*Escrow*) e Liquidação 88%/12% + Estornos (`HU-016` a `HU-019`) |
| **Wireframe `FN-06`** | [`docs/02_refinamento/img/wireframe-fn06-execucao-evidencias-pin.png`](./docs/02_refinamento/img/wireframe-fn06-execucao-evidencias-pin.png) | Linha do Tempo em Tempo Real, 4 Evidências Fotográficas Obrigatórias e Teclado PIN (Máx. 5 Tentativas) (`HU-020` a `HU-023`) |
| **Wireframe `FN-07`** | [`docs/02_refinamento/img/wireframe-fn07-reputacao-mutua-disputas.png`](./docs/02_refinamento/img/wireframe-fn07-reputacao-mutua-disputas.png) | Avaliação Bidirecional em Duplo-Cego (48h), Abertura de Disputa e Mesa de Mediação Vinculante `P4` (`HU-024` a `HU-028`) |

### 3.3. Etapa 3 — Análise de Sistemas e Modelagem Orientada a Objetos (`docs/03_analise/`)

| Artefato | Localização | Escopo Técnico |
| :--- | :--- | :--- |
| **01. Análise de Sistemas** | [`docs/03_analise/01_analise_de_sistemas.md`](./docs/03_analise/01_analise_de_sistemas.md) | **15 Cartões CRC** coesos, dicionário de tipos de domínio, catálogo auditado de **28 associações bidirecionais**, **2 fluxos críticos de sequência** e matriz de rastreabilidade (`Etapas 1 → 2 → 3`) |
| **Modelo de Domínio UML 2.5** | [`docs/03_analise/img/modelo-dominio.png`](./docs/03_analise/img/modelo-dominio.png) | Diagrama de Classes de Análise do MVP com **15 classes** (`88` atributos e `70` operações), **28 associações bidirecionais** (`10` composições `◆───` + `18` associações `────`) e **56 multiplicidades explícitas** (`0` órfãs) |
| **Sequência Crítica `HU-013`** | [`docs/03_analise/img/seq-hu013.png`](./docs/03_analise/img/seq-hu013.png) | Envio gratuito de orçamento com validação `KYC`/credencial (`RN-02`/`RN-03`), trava anti-autocontratação (`RN-05`), cálculo ao vivo `12%/88%` (`RN-07`) e bloco `alt` com exceções BDD |
| **Sequência Crítica `HU-022`** | [`docs/03_analise/img/seq-hu022.png`](./docs/03_analise/img/seq-hu022.png) | Validação presencial do PIN de 6 dígitos pós-4 fotos (`RN-11`), liquidação atômica `88%/12%` (`RN-13`) e bloco `alt` com falha persistida e bloqueio cautelar na 5ª tentativa (`RN-12`) |

---

## 4. Quadro de Indicadores Consolidados Auditados

| Dimensão Auditada | Total | Composição Verificada |
| :--- | :---: | :--- |
| **Objetivos Estratégicos / Personas** | **5 / 4** | `OBJ-01`..`OBJ-05` · `P1` (Cliente), `P2` (Profissional), `P3` (Dual), `P4` (Operações/KYC/Mediação) |
| **Épicos / Funcionalidades do Catálogo** | **5 / 14** | `7 MUST` (50,0% — MVP: `FN-01`..`FN-07`), `3 SHOULD` (21,4%), `2 COULD` (14,3%) e `2 WON'T` (14,3%) |
| **Regras de Negócio / RNFs (ISO 25010)** | **15 / 10** | `RN-01` a `RN-15` · `RNF-01` a `RNF-10` (100% rastreados entre as Etapas 1, 2 e 3) |
| **Histórias de Usuário do MVP (Connextra)** | **28** | `HU-001` a `HU-028` (`17` 🔴 Críticas · `7` 🟠 Altas · `3` 🟡 Médias · `1` 🟢 Baixa) |
| **Esforço Total Estimado (Fibonacci)** | **114 SP** | `3` de 2 SP (`6`) · `10` de 3 SP (`30`) · `14` de 5 SP (`70`) · `1` de 8 SP (`8`) · `0` de 13 SP |
| **Critérios de Aceitação BDD / Wireframes** | **112 / 7** | 4 cenários Gherkin por história (`Sucesso`, `Regra/Validação` e `Exceção`) + 7 protótipos PNG (`1672px`) |
| **Cartões CRC / Modelo de Domínio UML 2.5** | **15 / 28** | `15` classes mapeadas 1:1 (`88` atributos · `70` operações) e `28` associações bidirecionais com `56` multiplicidades (`0` órfãs) |
| **Diagramas de Sequência Críticos (`alt`)** | **2 / 56** | `HU-013` (`27` mensagens) e `HU-022` (`29` mensagens) validando caminho feliz e cenários BDD de exceção |

---

## 5. Arquitetura de Referência e Modo Simulado (*Sandbox* Acadêmico)

Todos os requisitos em `docs/` foram especificados de forma **independente de stack tecnológica** (`RNF-10`). Como arquitetura de referência para materialização do MVP:

- **Aplicações Cliente:** aplicativo móvel multiplataforma (**Android 10+** e **iOS 15+**) voltado a clientes, prestadores e contas duais (`P1`, `P2`, `P3`) com persistência local criptografada de rascunhos (`RNF-09`), acompanhado de painel administrativo web responsivo para a mesa de auditoria e mediação (`P4` — `RNF-08`).
- **Núcleo Transacional e Armazenamento:** serviços de domínio sob banco relacional transacional **ACID** com chaves de idempotência (`RNF-04`), notificações reativas em tempo real (`p95 ≤ 2,0 s` — `RNF-06`), trilhas de auditoria imutáveis *append-only* (`RNF-05`) e armazenamento privado de objetos com criptografia `AES-256` e URLs assinadas de curta duração (`≤ 15 min` — `RNF-01`).
- **Explicitação de Simulação no Contexto Acadêmico (*Sandbox*):**
  1. **Fluxo Financeiro Pix e Custódia (`FN-05`):** operado por motor contábil determinístico em modo *sandbox* (sem liquidação bancária real no SPI/Banco Central), simulando fielmente QR Code Pix, código copia-e-cola, retenção de 100% em custódia, repasse `88%/12%` pós-PIN e estornos automáticos (`RN-07`..`RN-09`, `RN-13`).
  2. **Verificação Externa de KYC e Registros (`FN-02`):** operada pela fila de auditoria da persona `P4` com suporte a credenciais de homologação para `CREA`, `CFT` e `CNPJ/MEI`, sem consumo pago de birôs governamentais externos.

---

## 6. Estrutura Oficial de Pastas

```text
desperrengue-requisitos/
├── README.md
├── .gitignore
└── docs/
    ├── 01_descoberta/
    │   ├── 01_visao_do_produto.md
    │   ├── 02_personas.md
    │   └── 03_product_backlog.md
    ├── 02_refinamento/
    │   ├── 01_product_backlog_refinado.md
    │   └── img/
    │       ├── wireframe-fn01-cadastro-autenticacao-multimodo.png
    │       ├── wireframe-fn02-verificacao-kyc-credenciais.png
    │       ├── wireframe-fn03-pedido-servico-emergencia.png
    │       ├── wireframe-fn04-orcamentos-gratuitos-aceite.png
    │       ├── wireframe-fn05-carteira-pix-custodia.png
    │       ├── wireframe-fn06-execucao-evidencias-pin.png
    │       └── wireframe-fn07-reputacao-mutua-disputas.png
    └── 03_analise/
        ├── 01_analise_de_sistemas.md
        └── img/
            ├── modelo-dominio.png
            ├── seq-hu013.png
            └── seq-hu022.png
```
