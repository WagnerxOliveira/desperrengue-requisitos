# Visão do Produto — Desperrengue

> **Projeto / Produto:** **Desperrengue** — Marketplace Mobile de Serviços Residenciais Verificados  
> **Disciplina:** Requisitos de Software — **Prof.** Luiz Gomes (Grupo 14 — Etapa 1: Descoberta · Etapa 2: Refinamento · Etapa 3: Análise de Sistemas)  
> **Alunos:** Wagner Oliveira, Washington Freitas, Gabriel de Araújo  
> **Autor:** Wagner Oliveira Claudiano ([@WagnerxOliveira](https://github.com/WagnerxOliveira))  
> **Repositório Oficial:** [`https://github.com/WagnerxOliveira/desperrengue-requisitos`](https://github.com/WagnerxOliveira/desperrengue-requisitos)  
> **Artefato:** `docs/01_descoberta/01_visao_do_produto.md`  
> **Referenciais Normativos:** IEEE 29148:2018 · BABOK v3 · ISO/IEC 25010:2011 · Lei nº 8.078/1990 (CDC) · Lei nº 13.709/2018 (LGPD) · Normas CREA / CFT / NR-10

---

## Sumário

1. [Contexto de Domínio e Justificativa Estratégica](#1-contexto-de-domínio-e-justificativa-estratégica)
2. [Declaração Oficial do Problema e Desdobramento Analítico](#2-declaração-oficial-do-problema-e-desdobramento-analítico)
3. [Declaração da Visão do Produto (Geoffrey Moore)](#3-declaração-da-visão-do-produto-geoffrey-moore)
4. [Proposta de Valor Bilateral e Matriz Competitiva](#4-proposta-de-valor-bilateral-e-matriz-competitiva)
5. [Objetivos Estratégicos de Negócio e KPIs Mensuráveis](#5-objetivos-estratégicos-de-negócio-e-kpis-mensuráveis)
6. [Modelo de Negócio, Premissas, Restrições Normativas e Fronteiras de Escopo](#6-modelo-de-negócio-premissas-restrições-normativas-e-fronteiras-de-escopo)
7. [Mapa de Stakeholders](#7-mapa-de-stakeholders)
8. [Diagrama do Fluxo de Valor Ponta a Ponta](#8-diagrama-do-fluxo-de-valor-ponta-a-ponta)
9. [Navegação entre Artefatos](#9-navegação-entre-artefatos)

---

## 1. Contexto de Domínio e Justificativa Estratégica

O mercado brasileiro de reparos e manutenção residencial — abrangendo instalações elétricas, hidráulica predial, pintura, alvenaria leve, marcenaria e montagem — movimenta milhões de atendimentos urbanos por ano, mas permanece majoritariamente ancorado na informalidade. Na prática cotidiana, moradores recorrem a indicações esparsas em grupos de mensagens instantâneas ou classificados abertos sem qualquer governança sobre quem entrará em suas residências, quanto realmente custará o serviço ou se o reparo será entregue com qualidade técnica.

Sob a ótica da Economia da Informação (seleção adversa e risco moral), essa estrutura informal penaliza simultaneamente os dois lados honestos da transação:

- **Na ponta da demanda (`Clientes Residenciais` e `Usuários Duais`):** moradores convivem com cobranças abusivas apenas para "visita de orçamento", insegurança civil ao abrir a porta de casa para desconhecidos sem identidade verificada, acidentes causados por curiosos atuando em áreas normatizadas (como rede elétrica sem registro `CREA`/`CFT` ou `NR-10`) e perda financeira ao adiantar valores para prestadores que abandonam o serviço pela metade.
- **Na ponta da oferta (`Profissionais Autônomos Verificados`):** eletricistas, encanadores, pintores e pedreiros qualificados enfrentam deslocamentos improdutivos para orçar demandas que não fecham, plataformas predatórias que vendem pacotes de moedas por *lead* frio (cobrando do trabalhador mesmo quando o cliente desiste) e inadimplência (*calote*) após horas de execução concluída.

O **Desperrengue** foi concebido para eliminar estruturalmente essa assimetria de confiança por meio de quatro mecanismos acoplados: **verificação rigorosa de identidade e credencial técnica (KYC)**, **até três orçamentos gratuitos por demanda**, **custódia financeira (*escrow*) liberada exclusivamente por PIN presencial após quatro evidências fotográficas obrigatórias da execução** e **reputação mútua bidirecional em duplo-cego** respaldada por mediação auditável de disputas.

---

## 2. Declaração Oficial do Problema e Desdobramento Analítico

### 2.1. Declaração Sintética Oficial Registrada na Disciplina

> *"A assimetria de confiança e a falta de segurança na contratação de serviços residenciais informais, onde clientes sofrem com cobranças abusivas por orçamentos, profissionais desqualificados e falta de garantias, enquanto prestadores autônomos enfrentam inadimplência e perda de tempo com orçamentos não convertidos. O Desperrengue resolve essas dores oferecendo verificação rigorosa de identidade e registro profissional (KYC), limite de até três orçamentos gratuitos por demanda, custódia financeira liberada exclusivamente via PIN de presença após execução comprovada por evidências fotográficas e sistema de reputação mútua."*

### 2.2. Desdobramento Analítico Formal

| Dimensão | Especificação Técnica do Problema |
| :--- | :--- |
| **O problema de** | Assimetria aguda de confiança, opacidade de qualificação técnica, cobranças abusivas por orçamentos e ausência de garantias financeiras e probatórias na contratação de serviços residenciais informais. |
| **Afeta** | Clientes residenciais que necessitam de reparos planejados ou emergenciais, prestadores autônomos qualificados (eletricistas, encanadores, pintores, pedreiros, marceneiros) e profissionais que atuam simultaneamente nos dois papéis (conta dual). |
| **Cujo impacto é** | Pagamento indevido por visitas de orçamento sem contratação, exposição doméstica a pessoas sem identidade ou registro técnico comprovado (`CREA`/`CFT`/`CNPJ`), serviços abandonados sem ressarcimento, perda de tempo e dinheiro do prestador com *leads* não convertidos e inadimplência após a entrega do reparo. |
| **Uma solução bem-sucedida seria** | Um marketplace mobile bilateral que valide rigorosamente identidade civil e registro profissional (KYC auditado), estruture pedidos com fotos para permitir até 3 orçamentos gratuitos comparáveis, retenha o pagamento em custódia (*escrow*) liberada exclusivamente mediante 4 evidências fotográficas da execução + código PIN presencial do cliente e consolide reputação mútua em duplo-cego (48h) com mediação imparcial de disputas. |

---

## 3. Declaração da Visão do Produto (Geoffrey Moore)

> **Para** moradores urbanos que precisam contratar reparos residenciais agendados ou emergenciais com segurança, bem como **para** prestadores autônomos qualificados que buscam demandas reais com recebimento garantido,  
> **que** sofrem com cobranças abusivas por orçamento, ausência de comprovação técnica, perda de tempo em visitas improdutivas e risco de calote ou abandono do serviço,  
> **o Desperrengue é um** marketplace mobile bilateral de serviços residenciais verificados  
> **que** conecta clientes e profissionais por meio de conta única multi-modo, auditoria rigorosa de identidade e credenciais (KYC), envio comparativo de até três orçamentos gratuitos, custódia financeira via Pix liberada exclusivamente por PIN de presença após quatro evidências fotográficas da execução e avaliação mútua em duplo-cego.  
> **Diferentemente de** grupos informais de WhatsApp sem garantias, plataformas de venda de *leads* que cobram por orçamento não fechado e empresas tradicionais de manutenção com alto sobrepreço de intermediação,  
> **nosso produto** alinha os incentivos econômicos cobrando comissão justa de 12% somente sobre o serviço concluído e protege integralmente os dois lados do reparo do primeiro contato à liquidação financeira.

---

## 4. Proposta de Valor Bilateral e Matriz Competitiva

### 4.1. Entrega de Valor por Perfil do Ecossistema

| Participante | Dor Estrutural Resolvida | Proposta de Valor do Desperrengue |
| :--- | :--- | :--- |
| **Clientes Residenciais (`P1`)** | Receio de abrir a porta para desconhecidos, cobrança abusiva por visita de orçamento e medo de pagar adiantado sem garantia. | Prestadores com KYC e registro profissional (`CREA`/`CFT`/`CNPJ`) auditados; até 3 orçamentos 100% gratuitos com preço fechado; sigilo de endereço exato antes do pagamento; dinheiro protegido em custódia até conferir as 4 fotos do reparo e informar o PIN presencial. |
| **Profissionais Autônomos (`P2`)** | Deslocamentos perdidos em orçamentos recusados, plataformas que cobram moedas por contato frio e calotes após o serviço pronto. | Pedidos já instruídos com descrição e até 4 fotos do problema; zero custo para enviar propostas; comissão transparente de 12% descontada apenas no sucesso (88% líquido); valor integral garantido em custódia antes do início da execução. |
| **Usuários Duais (`P3`)** | Burocracia de manter cadastros separados para ofertar sua especialidade e contratar outros ofícios para o próprio imóvel. | Conta multi-modo unificada (alternância instantânea entre Cliente e Profissional sem novo login), carteira integrada e trava automática anti-autocontratação para integridade da plataforma. |
| **Operações, KYC e Mediação (`P4`)** | Ausência de provas objetivas para barrar perfis fraudulentos ou arbitrar conflitos sobre execução incompleta. | Mesa centralizada de auditoria documental por item e resolução vinculante de disputas instruída por 4 evidências fotográficas obrigatórias, linha do tempo auditável e histórico persistido de tentativas de PIN. |

### 4.2. Matriz Competitiva do Mercado de Reparos Residenciais

| Dimensão Comparativa | (1) Grupos Informais de WhatsApp e Indicações | (2) Plataformas de Compra de *Leads* / Moedas | (3) Agências Tradicionais de Manutenção Predial | **Desperrengue (Proposta)** |
| :--- | :---: | :---: | :---: | :---: |
| **Verificação de Identidade + Selfie (KYC)** | Inexistente | Autodeclarada ou superficial | Interna e opaca ao morador | **Obrigatória e auditada antes de ofertar (`FN-02`)** |
| **Validação de Registro Técnico (`CREA`/`CFT`/`NR-10`)** | Não possui | Opcional sem trava por categoria | Variável | **Obrigatória para categorias normatizadas (`RN-03`)** |
| **Custo de Orçamento para Cliente e Prestador** | Visitas frequentemente cobradas | Prestador paga por *lead* sem garantia | Embutido em taxas mínimas altas | **100% gratuito (teto de até 3 propostas — `RN-04`, `RN-06`)** |
| **Modelo de Comissionamento / Sobrepreço** | Negociação informal sem recibo | Receita sobre venda de moedas | Margem de intermediação de 35% a 60% | **Comissão fixa de 12% apenas no sucesso (`88%` prestador)** |
| **Proteção Financeira em Custódia (*Escrow*)** | Inexistente (risco de calote bilateral) | Inexistente (pagamento por fora) | Faturamento engessado | **Custódia integral via Pix até validação presencial (`FN-05`)** |
| **Prova de Execução + Liberação por PIN** | Inexistente | Inexistente | Ordem de serviço em papel | **4 fotos obrigatórias + PIN presencial de 6 dígitos (`FN-06`)** |
| **Atendimento de Emergência Doméstica** | Lento e incerto | Inadequado (espera por compras de *lead*) | Horário comercial restrito | **Radar imediato com SLA de 5 minutos (`RN-08`)** |
| **Sistema de Reputação e Disputas** | Boatos sem verificação | Unilateral (sujeito a retaliação) | SAC unilateral da agência | **Reputação mútua em duplo-cego (48h) + Mediação `P4` (`FN-07`)** |

---

## 5. Objetivos Estratégicos de Negócio e KPIs Mensuráveis

Os cinco objetivos estratégicos abaixo conectam diretamente o problema oficial do **Desperrengue** às funcionalidades do catálogo (`FN-01` a `FN-12`):

| ID | Objetivo Estratégico de Negócio | Indicador-Chave de Desempenho (KPI) | Meta de 6 Meses (MVP) | Fórmula e Periodicidade de Apuração | Funcionalidades Rastreadas |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **OBJ-01** | **Garantir Confiança de Identidade e Qualificação Técnica (KYC)** | Percentual de prestadores ativos auditados e SLA mediano de análise documental pela mesa `P4` | **100%** dos prestadores ativos verificados; SLA mediano **≤ 24h úteis** | `(Dossiês KYC analisados em ≤ 24h úteis / Total de dossiês submetidos) × 100` (Semanal) | `FN-01`, `FN-02` *(MVP)* · `FN-10` *(Pós-MVP)* |
| **OBJ-02** | **Eliminar Cobranças por Orçamento e Maximizar Conversão de Demandas** | Taxa de conversão de demandas válidas em orçamentos aceitos e pagos em custódia (*Quote-to-Order Rate*) | **≥ 70%** de conversão (agendados em ≤ 4h; emergências em ≤ 5 min); **R$ 0** cobrado por orçamento | `(Demandas com custódia confirmada / Total de demandas válidas abertas) × 100` (Semanal) | `FN-03`, `FN-04` *(MVP)* · `FN-08` *(Pós-MVP)* |
| **OBJ-03** | **Zerar Inadimplência e Mitigar Conflitos via Custódia, Fotos e PIN** | Taxa de inadimplência pós-PIN e Taxa de Disputas Abertas sobre serviços custodiados | **0%** de inadimplência ao prestador; Taxa de disputas **≤ 3,5%** | `(Pedidos com chamado de disputa / Total de pedidos pagos em custódia) × 100` (Mensal) | `FN-05`, `FN-06`, `FN-07` *(MVP)* · `FN-09` *(Pós-MVP)* |
| **OBJ-04** | **Assegurar Conformidade Normativa, Segurança Técnica e Privacidade (LGPD)** | Aderência à trava de credencial técnica em categorias reguladas e incidentes de vazamento de endereço/documentos | **100%** de aderência `CREA`/`CFT` em elétrica/gás; **0** exposições indevidas pré-custódia | `(Pedidos regulados atendidos por credenciados ativos / Total de pedidos regulados) × 100` (Mensal) | `FN-01`, `FN-02`, `FN-03`, `FN-06` *(MVP)* · `FN-10` *(Pós-MVP)* |
| **OBJ-05** | **Promover Justiça Econômica e Reputação Mútua de Alta Retenção** | Taxa de conclusão de avaliação bilateral em 48h, Recompra em 90 dias e NPS combinado | **≥ 80%** de avaliações mútuas em 48h; Recompra **≥ 60%**; NPS **≥ 70** | `(Serviços concluídos com avaliação bilateral em ≤ 48h / Serviços concluídos) × 100` (Mensal) | `FN-04`, `FN-05`, `FN-07` *(MVP)* · `FN-09`, `FN-11`, `FN-12` *(Pós-MVP)* |

---

## 6. Modelo de Negócio, Premissas, Restrições Normativas e Fronteiras de Escopo

### 6.1. Modelo de Receita e Equilíbrio Econômico
1. **Comissão Justa Exclusiva no Sucesso (`12% / 88%`):** o **Desperrengue** retém comissão fixa (*take-rate*) de **12%** unicamente sobre o valor bruto de serviços efetivamente concluídos, repassando **88% líquidos** à carteira do profissional (`RN-07`), exibidos ao vivo antes do envio de cada orçamento.
2. **Orçamentos 100% Gratuitos (`R$ 0,00`):** nem o cliente paga taxa de visita/adesão para receber até **3 propostas**, nem o profissional compra pacotes de moedas para responder a convites ou oportunidades abertas (`RN-04`, `RN-06`).
3. **Compensação Contra Desistência Tardia:** cancelamentos pelo cliente a menos de **6 horas** do horário agendado (ou após deslocamento iniciado em emergência aceita) destinam **20%** do valor custodiado ao profissional como ressarcimento de deslocamento e agenda bloqueada, estornando **80%** ao cliente (`RN-09`).

### 6.2. Premissas Operacionais e de Validação Acadêmica
1. Clientes e profissionais utilizam smartphones com câmera funcional e conectividade de dados móveis (4G/5G ou Wi-Fi) para registro fotográfico do problema, acompanhamento da execução e validação presencial do PIN.
2. O cliente (ou pessoa maior de idade por ele designada no imóvel) estará presente na conclusão do reparo para inspecionar o serviço, verificar as 4 evidências fotográficas no aplicativo e informar verbalmente o PIN de presença de 6 dígitos ao prestador.
3. **Fronteira de Simulação Acadêmica (*Sandbox*):** para fins de validação integral do MVP na disciplina sem dependência de homologação bancária junto ao Banco Central ou acesso pago a birôs governamentais, as recargas/liquidações Pix em custódia (`FN-05`) operam sob **motor transacional simulado determinístico (*sandbox*)**, e a verificação documental/credencial (`FN-02`) opera sob **mesa administrativa auditável (`P4`) com suporte a dados de homologação**, preservando 100% das regras de negócio, travas de segurança e trilhas de auditoria do produto real.

### 6.3. Restrições Normativas e Regulatórias
- **Código de Defesa do Consumidor (Lei nº 8.078/1990 — Art. 6º, III e Art. 40):** obrigatoriedade de orçamento prévio claro, discriminado e gratuito antes da execução, vedando alteração unilateral do preço fechado após o aceite.
- **Lei Geral de Proteção de Dados Pessoais (Lei nº 13.709/2018 — LGPD):** coleta mínima necessária de documentos civis e selfies em repositório privado criptografado (`RNF-01`), controle de acesso estrito (`RNF-03`) e sigilo progressivo do endereço completo do morador até a confirmação da custódia (`RN-10`).
- **Regulamentação Profissional e Segurança do Trabalho (`CREA`, `CFT`, `NR-10` e `CNPJ/MEI`):** intervenções em instalações elétricas de baixa tensão e gás canalizado exigem habilitação técnica formal verificada (`RN-03`), mitigando riscos físicos e responsabilidade civil.

### 6.4. Fronteiras Explícitas de Escopo

| Classificação | Escopo Funcional | Justificativa Estratégica de Governança |
| :--- | :--- | :--- |
| **Dentro do MVP (`MUST` — `FN-01` a `FN-07`)** | Cadastro OTP e conta multi-modo com trava anti-autocontratação (`FN-01`); KYC documental, selfie, credencial profissional e auditoria `P4` (`FN-02`); pedido estruturado com fotos, agendado vs. emergência e convite/descoberta (`FN-03`); até 3 orçamentos gratuitos com comissão de 12% e aceite atômico (`FN-04`); carteira digital, Pix *sandbox* e custódia *escrow* (`FN-05`); acompanhamento, 4 fotos obrigatórias de conclusão e liberação por PIN com teto de 5 tentativas (`FN-06`); avaliação mútua cega em 48h e mediação de disputas (`FN-07`). | Fecha integralmente o ciclo transacional mínimo seguro prometido na declaração oficial do problema, sem gorduras periféricas. |
| **Evolução Pós-MVP (`SHOULD` / `COULD` — `FN-08` a `FN-12`)** | Chat em tempo real no pedido com localização (`FN-08`); saque Pix automatizado e extrato detalhado (`FN-09`); portabilidade e exclusão de conta com dossiê LGPD (`FN-10`); ranking Bayesiano, selos e direito de resposta (`FN-11`); vitrine automática LIFO e conquistas gamificadas (`FN-12`). | Agregam conveniência comunicacional, contábil e meritocrática nas Releases 1.1 e 1.2, mas não impedem a operação segura do ciclo central no lançamento. |
| **Fora do Escopo (`WON'T` — `FN-13` e `FN-14`)** | Venda de insumos, e-commerce próprio e logística de entrega de materiais de construção (`FN-13`); projetos estruturais de engenharia civil pesada, demolição estrutural e emissão integrada de ART/RRT na plataforma (`FN-14`). | Descaracterizam o modelo enxuto de intermediação de mão de obra residencial verificada e impõem passivos logísticos, tributários (ICMS) e de responsabilidade estrutural incompatíveis com o produto. |

---

## 7. Mapa de Stakeholders

| Grupo | Stakeholder | Papel e Interesse no Ecossistema | Artefatos / Funcionalidades Principais |
| :--- | :--- | :--- | :--- |
| **Usuários Primários** | **Clientes Residenciais (`P1` — Ana Lima)** | Contratar reparos confiáveis sem pagar por orçamento e com proteção integral do dinheiro até a entrega comprovada. | `FN-01`, `FN-03`, `FN-04`, `FN-05`, `FN-06`, `FN-07` |
| **Usuários Primários** | **Profissionais Autônomos (`P2` — Roberto Mendes)** | Converter demandas qualificadas sem custo de anúncio e receber pontualmente 88% líquidos sem risco de calote. | `FN-01`, `FN-02`, `FN-03`, `FN-04`, `FN-05`, `FN-06`, `FN-07` |
| **Usuários Primários** | **Usuários Duais (`P3` — Carlos Souza)** | Alternar com fluidez entre ofertar sua especialidade e contratar outros profissionais na mesma conta, com governança financeira clara. | `FN-01`, `FN-02`, `FN-03`, `FN-04`, `FN-05`, `FN-07` |
| **Governança Interna** | **Operações, KYC e Mediação (`P4` — Mariana Costa)** | Auditar dossiês de identidade/registros técnicos em ≤ 24h úteis e julgar disputas com base em evidências imutáveis. | `FN-02`, `FN-07` |
| **Acadêmico / Produto** | **Prof. Luiz Gomes & Equipe do Grupo 14** | Validar excelência metodológica em Engenharia de Requisitos, rastreabilidade ponta a ponta, aderência INVEST, testabilidade BDD e modelagem orientada a objetos (CRC/UML). | Todos os artefatos das Etapas 1, 2 e 3 |
| **Reguladores e Normas** | **ANPD (LGPD), Órgãos de Defesa do Consumidor (PROCON/CDC) e Conselhos (`CREA`/`CFT`)** | Conformidade legal em privacidade de dados, transparência de orçamentos e exercício regular de atividades técnicas normatizadas. | `RN-01`..`RN-04`, `RN-10`, `RNF-01`..`RNF-05` |

---

## 8. Diagrama do Fluxo de Valor Ponta a Ponta

```mermaid
flowchart TB
    subgraph F1["Etapa A — Identidade Verificada e Demanda Estruturada"]
        direction LR
        A1["Cadastro OTP e Conta<br/>Multi-Modo<br/>(FN-01)"] --> A2["Auditoria KYC e Registro<br/>CREA / CFT / CNPJ por P4<br/>(FN-02)"]
        A2 --> A3["Pedido com Fotos: Agendado<br/>ou Emergência em 5 min<br/>(FN-03)"]
    end

    subgraph F2["Etapa B — Orçamentos Gratuitos, Custódia e Comprovação"]
        direction LR
        B1["Até 3 Orçamentos<br/>Gratuitos + Aceite Atômico<br/>(FN-04)"] --> B2["Recarga Pix e Retenção<br/>100% em Custódia<br/>(FN-05)"]
        B2 --> B3["Execução + 4 Evidências<br/>Fotográficas Obrigatórias<br/>(FN-06)"]
    end

    subgraph F3["Etapa C — PIN de Presença, Liquidação e Reputação Mútua"]
        direction LR
        C1{"PIN de Presença<br/>Válido (máx. 5x)?"} -- "Sim" --> C2["Liquidação Imediata:<br/>88% Prestador / 12% App<br/>(FN-05)"]
        C1 -- "Divergência / 5 Erros" --> C3["Custódia Congelada e<br/>Mediação Vinculante P4<br/>(FN-07)"]
        C2 --> C4["Avaliação Mútua em<br/>Duplo-Cego 48h<br/>(FN-07)"]
        C3 --> C4
    end

    F1 --> F2
    F2 --> F3
```

---

## 9. Navegação entre Artefatos

| Direção | Documento | Vínculo |
| :--- | :--- | :--- |
| **Índice Principal** | README Executivo do Repositório | [`../../README.md`](../../README.md) |
| **Próximo Artefato (Etapa 1)** | Modelagem de Personas (`P1` a `P4`) | [`./02_personas.md`](./02_personas.md) |
| **Backlog Inicial (Etapa 1)** | Épicos, Funcionalidades, RNs, RNFs e MoSCoW | [`./03_product_backlog.md`](./03_product_backlog.md) |
| **Refinamento (Etapa 2)** | Histórias de Usuário, BDD/Gherkin, Wireframes e INVEST | [`../02_refinamento/01_product_backlog_refinado.md`](../02_refinamento/01_product_backlog_refinado.md) |
| **Análise de Sistemas (Etapa 3)** | Cartões CRC, Modelo de Domínio UML 2.5 e Diagramas de Sequência | [`../03_analise/01_analise_de_sistemas.md`](../03_analise/01_analise_de_sistemas.md) |
