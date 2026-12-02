# FIAP - Faculdade de Informática e Administração Paulista

<p align="center">
<a href="https://www.fiap.com.br/">
  <img src="../../../assets/logo-fiap.png"
       alt="FIAP - Faculdade de Informática e Administração Paulista"
       width="40%">
</a>
</p>

<br>

# Enterprise Challenge 2026 — FIAP + Motiva · Sprint 1

## Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA)

## Grupo 11

## 👨‍🎓 Integrantes:
- Enzo Yugi Kloiwa — RM 574398
- Luke Malaquias Lage — RM 574356
- Rafaela Aparecida dos Santos Atanásio — RM 574868
- Yasmin Sampaio Barbieri — RM 576282

## 👩‍🏫 Professores:

### Tutor(a)
- André Tritiack

### Coordenador(a)
- <a href="https://www.linkedin.com/in/andregodoichiovato/">André Godoi Chiovato</a>

---

## 📑 Sumário

1. [Problema e contexto](#-1-problema-e-contexto)
2. [Frente 1 — Contexto e problema](#-2-frente-1--contexto-e-problema)
3. [Frente 2 — Base técnica e organização dos dados](#-3-frente-2--base-técnica-e-organização-dos-dados)
4. [Dados e indicadores: índice de saúde](#-4-dados-e-indicadores-índice-de-saúde-is)
5. [Frente 3 — Arquitetura e inteligência de decisão](#-5-frente-3--arquitetura-e-inteligência-de-decisão)
6. [Painel operacional](#-6-painel-operacional)
7. [Papel da análise computacional e da IA](#-7-papel-da-análise-computacional-e-da-inteligência-artificial)
8. [Plano para a Sprint 2](#-8-plano-para-a-sprint-2)
9. [Fontes](#-9-fontes)

---

## 🧭 1. Problema e contexto

Este documento reúne a pesquisa do grupo para a **Sprint 1** do Enterprise Challenge da FIAP em parceria com a **Motiva**, empresa brasileira de infraestrutura de mobilidade responsável pela operação de rodovias e outros sistemas de transporte.

As rodovias dependem de equipamentos tecnológicos para a segurança dos usuários e a fluidez do tráfego: câmeras (CFTV), painéis de mensagens variáveis (PMV), analisadores de tráfego (SAT), estações meteorológicas (SCA) e telefones de emergência (Callbox). Esses equipamentos geram registros de funcionamento, alarmes e históricos de manutenção espalhados em sistemas e planilhas diferentes. Isso dificulta saber **qual equipamento está piorando** e **qual deve ser atendido primeiro**.

**Pergunta central do Challenge:** como transformar dados de condição de ativos rodoviários em decisões de manutenção preditiva, rastreáveis e orientadas por risco?

O foco desta Sprint é pesquisa e documentação: entender o problema da manutenção dos equipamentos, investigar os dados necessários para monitorá-los e decidir o momento da manutenção, e definir a arquitetura de decisão do CMA.

| Frente | Opção de aprofundamento escolhida |
|---|---|
| 1 — Contexto e problema | **C** — Análise de cenários operacionais |
| 2 — Base técnica e organização dos dados | **B** — Algoritmo de classificação (fluxograma), com a estruturação dos dados da Opção A |
| 3 — Arquitetura e inteligência de decisão | **A** — Regras de diagnóstico e priorização, com a tendência (Opção B) e a arquitetura (Opção C) como complemento |

---

## 🛣️ 2. Frente 1 — Contexto e problema

### 2.1 Equipamentos, falhas e impactos

#### Sistemas ITS — monitoramento e informação

| Equipamento | Função | Falhas comuns | Impacto da indisponibilidade |
|---|---|---|---|
| **CFTV** (câmeras) | Monitoramento em tempo real das vias com câmeras PTZ, o que agiliza o despacho de socorro e garante a segurança viária. | Rompimento de cabos, quebra de câmeras, desconexão. | Prejudica o envio de socorro em emergências e diminui a segurança dos motoristas em caso de furtos. As imagens podem ser a única prova em casos de batidas. |
| **PMV** (painéis de mensagens) | Grandes telões de LED que exibem em tempo real alertas e dados críticos, como neblina à frente, trânsito pesado ou tempestade se aproximando. | LEDs queimados, rompimento de fios, quebra de telas, perda de comunicação com o Centro de Controle. | Sem as telas, o motorista não decide com base no trânsito à frente: aumentam o congestionamento e a incidência de acidentes, porque o motorista informado pode decidir parar em meio a neblina pesada ou a uma tempestade. |
| **Callbox** | Totens de emergência com comunicação direta e geolocalização para o Centro de Controle, que independem de sinal de celular, internet ou bluetooth. | Quebra dos totens, falha da linha de comunicação. | Demora no socorro em casos de acidente. |
| **SAT** (analisador de tráfego) | Sensores e radares que coletam dados da via (volume, velocidade e classificação dos veículos) para análises, como as que alimentam as mensagens dos PMV. | Quebra de sensores e de radares. | Sem a coleta, não há dados para análise nem para os PMV, o que gera os mesmos problemas apontados para os painéis. |
| **SCA** (sistema ambiental) | Estações meteorológicas automatizadas que enviam alertas ao Centro de Controle sobre mudanças bruscas nas redondezas. | Sensor descalibrado ou travado (leitura congelada), falha de alimentação, perda de comunicação. | Alertas de neblina, chuva forte ou vento não chegam ao Centro de Controle nem aos PMV, e o motorista entra no trecho sem aviso. |

#### Sistemas de arrecadação

| Equipamento | Função | Falhas comuns | Impacto |
|---|---|---|---|
| **Pedágio tradicional** (praças) | Barreiras físicas e cabines, mesclando operação manual com pistas automatizadas (AVI) por leitura de TAG. É seguro, mas exige reduzir a velocidade para até 40 km/h e pode gerar gargalos em feriados. | Quebra das barreiras, das cabines, das pistas AVI, dos computadores dos atendentes ou das câmeras de segurança. | Sem esses sistemas, não é possível fazer o atendimento do pedágio nem registrar os carros que passaram. Com a quebra das barreiras, há ainda um problema de segurança. |
| **Pórticos free flow** (sem parada) | A grande evolução do pedágio tradicional: pórticos com antenas e câmeras identificam a TAG e a placa dos veículos em velocidade, sem praças nem cancelas, o que traz fluidez e reduz emissões ([ANTT](https://www.gov.br/antt/pt-br/free-flow/o-que-e-o-free-flow)). | Falha na leitura de TAG ou de placa, antenas e câmeras desalinhadas, queda de comunicação. | Passagens não identificadas geram perda de receita, cobranças indevidas e contestação dos usuários. |

#### Pesagem em movimento

O **HS-WIM** (*High-Speed Weigh-In-Motion*) é um sistema com sensores de quartzo embutidos no asfalto, que pesa os caminhões de carga na velocidade normal de cruzeiro, sem parar. Isso mantém o fluxo contínuo e elimina as filas da pesagem. Só os veículos marcados com sobrepeso são avisados, por painéis digitais, para entrar no posto. Os caminhões dentro da lei não perdem tempo, o que diminui o valor do frete e otimiza a malha rodoviária.

Os problemas desse sistema podem ser a quebra dos sensores de quartzo ou o rompimento da própria rodovia. Nesses casos, os caminhões precisam parar para continuar a rota, o que aumenta o custo e o tempo do frete e o estresse do motorista.

### 2.2 Tipos de manutenção

A norma brasileira **NBR 5462** classifica a manutenção em corretiva, preventiva e preditiva ([Produttivo](https://www.produttivo.com.br/blog/tipos-de-manutencao-quais-suas-diferencas)).

| Tipo | Quando é feita | Características |
|---|---|---|
| **Corretiva** | Depois que o problema aconteceu e, muito provavelmente, parou o equipamento. | É a mais cara: leva mais tempo e causa prejuízo, porque não se sabe quando será necessária. O objetivo é devolver o funcionamento o quanto antes, reparando ou substituindo uma peça, de forma rápida e eficaz. |
| **Preventiva** | Em cronogramas fixos, como de 6 em 6 meses ou todo mês. | Evita quebras, mas pode intervir em equipamentos que ainda estavam bons. |
| **Preditiva** | De acordo com o monitoramento de uso, para impedir que o equipamento pare de trabalhar. | Intervém no momento certo, antes da falha. |

A preventiva e a preditiva servem para minimizar paradas não planejadas, aumentar a vida útil dos equipamentos, garantir a segurança e otimizar custos, porque uma intervenção programada pode ser feita, por exemplo, num fim de semana em que o equipamento é pouco usado. **Acompanhar continuamente a condição dos ativos** é o que permite sair do modelo corretivo e do calendário fixo para o modelo preditivo: é exatamente o papel do CMA.

### 2.3 Aprofundamento — Análise de cenários operacionais (Opção C)

Os três cenários abaixo representam um **PMV** em condição normal, de atenção e crítica. Os dados são fictícios, estimados por um dos membros do grupo que já trabalhou com sistemas desse tipo.

| Condição | Dados associados | Riscos | Ação de manutenção recomendada |
|---|---|---|---|
| **Normal** | comunicação 100% do tempo; até 0,5% dos LEDs queimados ou mortos; temperatura interna apenas monitorada, sem limite de criticidade; nenhuma ocorrência em 30 dias | baixo risco de falha total ou de acidente | deixar funcionando, monitorar e manter a rotina preventiva |
| **Atenção** | comunicação cai para 97% do tempo; até 6% dos LEDs com defeito; até 2 ocorrências em 30 dias | perda parcial de mensagens legíveis e possível falha total em breve | inspecionar ou programar manutenção antes que o estado evolua |
| **Crítica** | comunicação cai para 60% do tempo; até 25% dos LEDs com problema; tensão instável; 5 ou mais ocorrências em 30 dias. Também é crítico o PMV offline para o Centro de Controle, classificado como inoperante pela ARTESP ([ET-SUROD-GEFOR-S-EQP-PMV](https://dadosabertos.artesp.sp.gov.br/dataset/f9f9c624-5466-44a4-afac-79c9fe13032b/resource/568bd409-e7aa-4092-83d8-03acd7c8bb90/download/et-surod-gefor-s-eqp-pmv.pdf), item 5.1.3) | painel completamente ilegível ou fora do ar, com risco direto à segurança viária | atendimento imediato da equipe de manutenção corretiva, porque a falha total pode acontecer a qualquer momento |

Esses limites são os mesmos usados no fluxograma de classificação da Frente 2.

---

## 🗂️ 3. Frente 2 — Base técnica e organização dos dados

### 3.1 Composição do cadastro e do histórico

| Grupo | Campos |
|---|---|
| Identificação | id_ativo, tipo, fabricante/modelo, data de instalação |
| Localização | rodovia, km, sentido, latitude, longitude |
| Condição operacional | status (operando, atenção, parado), comunicação (%), taxa de leituras válidas, temperatura, última medição |
| Ocorrências | data, tipo de falha, duração, ação tomada, responsável |
| Manutenção | data da última manutenção, tipo, próxima programada |
| Criticidade | nível de 1 (baixa) a 5 (muito alta), ou 0 (inexistente), conforme o impacto na segurança e na operação |

Os campos de identificação e localização seguem a lógica do cadastro de equipamentos da ARTESP, que pede tipo, marca e modelo, data de implantação, rodovia, quilômetro e sentido ([ET-SUROD-GEFOR-C-CAD-EQP-01/06](https://dadosabertos.artesp.sp.gov.br/dataset/f9f9c624-5466-44a4-afac-79c9fe13032b/resource/32c364ef-ac39-42ee-a9a3-3a7ce06b3ae8/download/et-surod-gefor-c-cad-eqp-01-06.pdf)). O grupo acrescentou coordenadas, condição operacional e criticidade, que são o que o CMA precisa para diagnosticar e priorizar.

**Registro simulado — cadastro:**

```csv
id_ativo,tipo,rodovia,km,sentido,lat,lon,status,criticidade,ult_manutencao,ocorrencias_30d
PMV-001,PMV,Rodovia A,112,Norte,-23.4501,-46.5210,operando,4,2026-10-22,0
PMV-007,PMV,Rodovia A,148,Sul,-23.2890,-46.4102,atencao,4,2026-07-04,2
PMV-012,PMV,Rodovia B,35,Leste,-22.9850,-47.0330,parado,5,2026-05-14,5
CBX-104,Callbox,Rodovia B,52,Oeste,-22.9120,-47.1105,operando,5,2026-09-18,0
CFTV-210,CFTV,Rodovia A,131,Norte,-23.3705,-46.4770,atencao,3,2026-06-30,1
```

**Registro simulado — ocorrências:**

```csv
id_ocorrencia,id_ativo,data,tipo_falha,duracao_h,acao
OC-0381,PMV-007,2026-11-12,LEDs queimados,6,troca de módulo
OC-0402,PMV-007,2026-11-25,queda de comunicação,3,reinício do roteador
OC-0377,PMV-012,2026-11-05,rompimento de fios,18,reparo corretivo
OC-0411,PMV-012,2026-11-08,LEDs queimados,4,troca de módulo
OC-0412,PMV-012,2026-11-14,queda de comunicação,2,reinício do roteador
OC-0413,PMV-012,2026-11-21,rompimento de fios,6,reparo corretivo
OC-0414,PMV-012,2026-11-28,queda de comunicação,1,reinício do roteador
OC-0410,CFTV-210,2026-11-20,desconexão,2,religação de cabo
```

### 3.2 Organização das estruturas e consultas

Para garantir eficiência na manipulação dos registros, a base principal fica numa **tabela hash (dicionário)**, com o `id_ativo` como chave primária de consulta. Os históricos de eventos ficam em **coleções ordenadas por data de registro**, o que permite filtrar por tipo de equipamento, rodovia ou estado de operação.

| Necessidade | Estrutura ou algoritmo | Custo |
|---|---|---|
| Consultar um ativo pelo código | busca direta no dicionário | O(1) em média |
| Encontrar ativos de um trecho (rodovia + km) | **busca binária** numa lista ordenada por rodovia e quilometragem | O(log n) |
| Selecionar ativos por condição ("todos em atenção") | **busca sequencial** (iteração linear) com condicional | O(n) |
| Montar a fila de atendimento | **ordenação** pela pontuação de prioridade P (seção 5.1), com a criticidade como desempate | O(n log n) |
| Registrar uma nova leitura ou ocorrência | inserção contínua no fim do histórico, que já chega em ordem de data, e recálculo do status | O(1) para inserir |

A rotina de atualização preserva a **rastreabilidade completa** das ocorrências passadas: nada é sobrescrito, cada leitura nova entra no histórico.

### 3.3 Análise, identificação e indicadores de manutenção

Uma **repetição** percorre todos os ativos do cadastro. Em cada passagem:

1. **Estruturas condicionais** aplicam as regras do fluxograma (seção 3.4) e classificam o ativo como normal, atenção ou crítica.
2. Uma **função** calcula o índice de saúde (IS, seção 4), a nota que ordena a fila de atendimento.
3. O resultado é registrado.

O mesmo conjunto de dados sempre gera a mesma classificação. **Isso torna a análise repetível e rastreável, em vez de depender de planilhas avulsas.**

**Exemplo de algoritmo em Python:**

```python
def classificar(ativo):                      # condicionais: regras do fluxograma
    if ativo is None or not ativo.get("dados_completos"):
        return "sem dados"
    critico = (ativo["comunicacao"] <= 60 or ativo["falhas_pct"] >= 25
               or ativo["tensao_instavel"] or ativo["ocorrencias_30d"] >= 5
               or ativo["offline_cco"])
    if critico:
        return "crítica"
    elif (ativo["comunicacao"] < 100 or ativo["falhas_pct"] > 0.5
          or ativo["ocorrencias_30d"] >= 1):
        return "atenção"
    else:
        return "normal"

def calcular_is(ativo):                      # função: índice de saúde (seção 4)
    s_com = ativo["comunicacao"]
    s_def = max(0, 100 - 4 * ativo["falhas_pct"])
    s_temp = 100 if ativo["temperatura"] <= 40 else max(0, 100 - (ativo["temperatura"] - 40) * 100 / 30)
    s_oc = max(0, 100 - 20 * ativo["ocorrencias_30d"])
    return 0.35 * s_com + 0.25 * s_def + 0.15 * s_temp + 0.25 * s_oc

resultados = []
for ativo in cadastro.values():              # repetição sobre o dicionário
    resultados.append((ativo["id_ativo"], classificar(ativo), round(calcular_is(ativo))))
```

### 3.4 Aprofundamento — Algoritmo de classificação (Opção B)

![Fluxograma de classificação do estado dos equipamentos](docs/img/fluxograma_classificacao.png)

*Figura 1: processamento dos dados de um equipamento e classificação em normal, atenção ou crítica. Limiares conforme o cenário do PMV; critério de inoperância conforme a ET-SUROD-GEFOR-S-EQP-PMV da ARTESP.*

#### Variáveis utilizadas

| Variável | Descrição | Origem |
|---|---|---|
| Comunicação (%) | percentual do tempo em que o equipamento se comunica com o Centro de Controle | condição operacional |
| Componentes com falha (%) | LEDs queimados ou mortos no PMV; quadros perdidos no CFTV; leituras inválidas no SAT | condição operacional |
| Tensão | estado da tensão do equipamento (estável ou instável) | leituras do equipamento |
| Ocorrências em 30 dias | número de ocorrências registradas nos últimos 30 dias | histórico de ocorrências |
| Situação no Centro de Controle | se o equipamento está online ou offline | condição operacional |
| Temperatura interna | monitorada e registrada, sem limite de criticidade; entra só no índice de saúde | condição operacional |

#### Regras de decisão

A classificação segue uma ordem de prioridade: primeiro se verifica o critério crítico; se nenhum for atendido, o de atenção; se nenhum dos dois for atendido, o equipamento é normal.

1. **Sem dados:** se os dados do equipamento estiverem incompletos, o status é "sem dados", e o registro deve ser validado com a origem.
2. **Crítica:** basta atender a um dos critérios abaixo:
    - comunicação igual ou inferior a 60%;
    - componentes com falha iguais ou superiores a 25%;
    - tensão instável;
    - 5 ou mais ocorrências nos últimos 30 dias;
    - equipamento offline para o Centro de Controle, classificado como inoperante pela ARTESP (item 5.1.3).
3. **Atenção:** basta atender a um dos critérios abaixo, sem atender a nenhum crítico:
    - comunicação inferior a 100%;
    - componentes com falha acima de 0,5%;
    - 1 ou mais ocorrências nos últimos 30 dias.
4. **Normal:** nenhum critério crítico ou de atenção é atendido.

**Ação recomendada por classificação:** crítica → priorizar atendimento; atenção → inspecionar ou programar manutenção, conforme a criticidade operacional (Frente 3); normal → monitorar.

#### Resultados esperados

Aplicando as regras do fluxograma às leituras dos ativos simulados (seção 4.1), a classificação de cada um é:

| Ativo | Comunicação | Falhas | Tensão | Ocorrências 30 d | Critério que decide | Classificação | Ação (Frente 3) |
|---|---|---|---|---|---|---|---|
| PMV-001 | 100% | 0,5% | estável | 0 | nenhum | **Normal** | Monitorar |
| PMV-007 | 95% | 8% | estável | 2 | comunicação < 100%, falhas > 0,5%, ≥ 1 ocorrência | **Atenção** | Programar manutenção |
| PMV-012 | 66% | 25% | instável | 5 | falhas ≥ 25%, tensão instável, ≥ 5 ocorrências | **Crítica** | Priorizar atendimento |
| CBX-104 | 100% | 0% | estável | 0 | nenhum | **Normal** | Monitorar |
| CFTV-210 | 80% | 10% | estável | 1 | comunicação < 100%, falhas > 0,5%, ≥ 1 ocorrência | **Atenção** | Inspecionar |

---

## 📊 4. Dados e indicadores: índice de saúde (IS)

O fluxograma diz **em que estado** o equipamento está. Mas, dentro de um mesmo estado, é preciso saber **qual está pior** para ordenar a fila. Para isso serve o **índice de saúde (IS)**: uma nota de **0 a 100**, em que quanto maior, mais saudável. Ele combina quatro medidas da condição operacional, cada uma convertida numa nota de 0 a 100:

```
IS = 0,35 · S_com + 0,25 · S_def + 0,15 · S_temp + 0,25 · S_oc
```

| Nota | Variável medida | Conversão para 0–100 | Peso | Por que esse peso |
|---|---|---|---|---|
| **S_com** | comunicação (% do tempo conectado ao Centro de Controle) | o próprio percentual | 35% | equipamento desconectado é tratado como inoperante pela ARTESP |
| **S_def** | componentes com falha (%) | 100 − 4 × falhas; mínimo 0 (25% de falhas zera a nota, o mesmo limite crítico do fluxograma) | 25% | mede a perda de função visível ao usuário |
| **S_temp** | temperatura interna (°C) | 100 até 40 °C; cai linearmente até 0 em 70 °C | 15% | aquecimento é um sinal antecipado de falha, mas sozinho não muda a classificação |
| **S_oc** | ocorrências nos últimos 30 dias | 100 − 20 × ocorrências; mínimo 0 (5 ocorrências zeram a nota, o mesmo limite crítico do fluxograma) | 25% | falhas repetidas indicam degradação |

O IS também tem faixas de leitura, alinhadas ao fluxograma: **IS ≥ 80** costuma corresponder a normal, **50 a 79** a atenção e **abaixo de 50** a crítica. Quando as duas leituras divergirem, **vale o fluxograma**. Por exemplo, um equipamento offline para o Centro de Controle é crítico mesmo que o IS ainda esteja alto.

### 4.1 Aplicação nos ativos simulados

| Ativo | Comunicação | Falhas | Temperatura | Ocorrências 30 d | S_com | S_def | S_temp | S_oc | **IS** |
|---|---|---|---|---|---|---|---|---|---|
| PMV-001 | 100% | 0,5% | 39 °C | 0 | 100 | 98 | 100 | 100 | **99,5** |
| PMV-007 | 95% | 8% | 56 °C | 2 | 95 | 68 | 46,7 | 60 | **72,2** |
| PMV-012 | 66% | 25% | 64 °C | 5 | 66 | 0 | 20 | 0 | **26,1** |
| CBX-104 | 100% | 0% | 52 °C | 0 | 100 | 100 | 60 | 100 | **94,0** |
| CFTV-210 | 80% | 10% | 60 °C | 1 | 80 | 60 | 33,3 | 80 | **68,0** |

Exemplo de cálculo para o PMV-007: S_def = 100 − 4 × 8 = 68; S_temp = 100 − (56 − 40) × 100 ÷ 30 = 46,7; S_oc = 100 − 20 × 2 = 60. Assim, IS = 0,35 × 95 + 0,25 × 68 + 0,15 × 46,7 + 0,25 × 60 = **72,2**.

Nos cinco ativos, as faixas do IS coincidem com a classificação do fluxograma (seção 3.4).

### 4.2 Outros indicadores acompanhados

| Indicador | Cálculo | Uso |
|---|---|---|
| Ativos por condição | contagem de normais, em atenção, críticos e sem dados | visão geral da malha |
| IS médio por rodovia e por tipo | média dos IS do grupo | comparar trechos e famílias de equipamento |
| Dias até IS 50 | regressão linear do IS no tempo (seção 5.2) | antecipar a falha |
| Ocorrências em 30 dias | contagem no histórico | reincidência |
| Tempo médio de reparo | média da duração das ocorrências (`duracao_h`) | eficiência das equipes |

---

## 🧠 5. Frente 3 — Arquitetura e inteligência de decisão

### 5.1 Regras de diagnóstico e priorização (Opção A)

A ação recomendada sai do cruzamento entre a **condição** do equipamento (pelo fluxograma da Frente 2), a sua **criticidade operacional** e o **risco de falha** (a tendência da seção 5.2).

**Criticidade:** baixa (1–2), média (3) e alta (4–5), conforme o impacto na segurança e na operação. Callbox e PMV em trechos de risco ficam em alta; câmeras de apoio, em média.

| Condição (fluxograma) | Criticidade baixa | Criticidade média | Criticidade alta |
|---|---|---|---|
| Normal | Monitorar | Monitorar | Monitorar |
| Atenção | Monitorar | Inspecionar | Programar manutenção |
| Crítica | Programar manutenção | Programar manutenção | Priorizar atendimento |

**Regra de risco:** se a tendência indicar que o índice cai abaixo de 50 em **menos de 30 dias**, a ação sobe um nível (monitorar → inspecionar → programar manutenção → priorizar atendimento).

**Ordem da fila:** pontuação de prioridade **P = (100 − IS) × criticidade**, da maior para a menor.

| Ativo | IS | Criticidade | Ação pela tabela | Pontuação P | Ação final |
|---|---|---|---|---|---|
| PMV-012 | 26 | 5 | Priorizar atendimento | 370 | Priorizar atendimento (1º da fila) |
| PMV-007 | 72 | 4 | Programar manutenção | 112 | Programar manutenção; a tendência prevê IS 50 em cerca de 44 dias, então não há escalonamento |
| CFTV-210 | 68 | 3 | Inspecionar | 96 | Inspecionar |
| CBX-104 | 94 | 5 | Monitorar | 30 | Monitorar |
| PMV-001 | 99,5 | 4 | Monitorar | 2 | Monitorar |

### 5.2 Tendência e previsão com regressão linear simples (complemento, Opção B)

Para medir o **risco de falha**, o CMA ajusta uma **regressão linear simples** do IS ao longo do tempo para cada ativo:

```
IS(t) = a · t + b        t = dias desde a primeira leitura
```

- **a** (inclinação) é a velocidade de degradação, em pontos de IS por dia. Quando é negativa, o equipamento está piorando.
- **b** (intercepto) é o IS estimado no início do período.
- **Dias até IS 50** = (50 − b) ÷ a − t_atual.

O cadastro simulado da Frente 2 traz só a leitura atual. Para demonstrar o método, o grupo simulou uma **série semanal** para o PMV-007, coerente com as duas ocorrências registradas em novembro:

| Data | 13/10 | 20/10 | 27/10 | 03/11 | 10/11 | 17/11 | 24/11 | 01/12 |
|---|---|---|---|---|---|---|---|---|
| t (dias) | 0 | 7 | 14 | 21 | 28 | 35 | 42 | 49 |
| IS | 96,4 | 92,8 | 89,3 | 85,9 | 82,0 | 78,9 | 75,0 | 72,2 |

Pelo método dos mínimos quadrados: **IS(t) = 96,3 − 0,50 · t**, com **R² = 0,999**. O equipamento perde cerca de meio ponto de IS por dia. A reta chega a 50 em t ≈ 92,7, ou seja, **cerca de 44 dias depois da última leitura** (meados de janeiro de 2027).

![Tendência do índice de saúde do PMV-007](docs/img/tendencia_pmv007.png)

Como faltam mais de 30 dias, a regra de risco **não** sobe o nível, e a ação do PMV-007 continua "programar manutenção". Se a inclinação dobrasse para −1 ponto por dia, a previsão cairia para cerca de 22 dias, e a ação subiria para "priorizar atendimento".

O R² mostra quanto confiar na previsão: perto de 1, a degradação é estável e a reta é confiável; baixo, as leituras oscilam muito, e a previsão serve só como alerta, não como data.

### 5.3 Arquitetura da solução (complemento, Opção C)

![Arquitetura do CMA](docs/img/arquitetura_cma.png)

| Camada | Responsabilidade | Entradas → saídas |
|---|---|---|
| **1. Aquisição de dados** | receber as leituras dos equipamentos (CFTV, PMV, SAT, SCA, Callbox) e os registros das ordens de serviço | telemetria e ocorrências → leituras brutas |
| **2. Ingestão e organização** | validar as leituras (campos obrigatórios, faixas válidas, duplicatas), atualizar o cadastro (dicionário por `id_ativo`) e guardar o histórico em ordem de data | leituras brutas → base organizada |
| **3. Diagnóstico** | classificar pelo fluxograma, calcular o IS e ajustar a tendência por regressão | base organizada → classificação, IS e dias até IS 50 |
| **4. Decisão e priorização** | aplicar a matriz condição × criticidade, a regra de risco e a pontuação P | diagnóstico → ação recomendada e fila de atendimento |
| **5. Apresentação** | mostrar a fila, as tendências, a comparação de IS e o mapa aos gestores | fila e indicadores → painel |

A ação executada pela equipe (reparo, troca, inspeção) volta para o histórico como ocorrência, e a próxima rodada de leituras mostra se o equipamento se recuperou. Esse ciclo deixa toda decisão **rastreável**: para cada recomendação, o CMA guarda a classificação, o IS, a tendência, a criticidade e a regra que a gerou.

---

## 🖥️ 6. Painel operacional

O painel é o ponto de contato dos gestores com o CMA. A proposta é ter cinco áreas:

| Área do painel | O que mostra | Visualização | Pergunta que responde |
|---|---|---|---|
| **Resumo** | total de ativos e quantos estão normais, em atenção, críticos e sem dados | cartões com números e cores por condição | "Como está a malha agora?" |
| **Fila de prioridades** | ativos ordenados por P, com ação recomendada e motivo (critério do fluxograma, IS, tendência, criticidade) | tabela ordenável | "O que a equipe atende primeiro, e por quê?" |
| **Tendências** | IS ao longo do tempo de um ativo, com a reta ajustada e a previsão de chegada a 50 | gráfico de linha, como o da seção 5.2 | "Este equipamento está piorando? Quando vai falhar?" |
| **Comparação de IS** | IS médio por tipo de equipamento e por rodovia ou trecho | gráfico de barras | "Que tipo de equipamento ou trecho preocupa mais?" |
| **Mapa dos ativos** | localização por rodovia, km e coordenadas, com a cor indicando a condição | mapa com marcadores coloridos | "Onde estão os problemas? Dá para agrupar atendimentos no mesmo trecho?" |

Filtros comuns a todas as áreas: tipo de equipamento, rodovia, condição e criticidade. Ao clicar num ativo, o gestor abre a ficha com o cadastro, o histórico de ocorrências e as manutenções.

---

## 🤖 7. Papel da análise computacional e da Inteligência Artificial

**Análise computacional (Sprints 1 e 2)**
- **Organizar** dados dispersos num cadastro único com histórico, usando estruturas de dados adequadas (seção 3.2).
- **Classificar** com regras explícitas (o fluxograma), que qualquer gestor consegue conferir.
- **Ordenar** com uma nota contínua (o IS) e uma pontuação que combina condição e criticidade.
- **Prever** a tendência com regressão linear simples, que mostra quanto tempo resta até a condição crítica.

**Inteligência Artificial (evolução nas próximas sprints)**
- **Classificação do risco de falha:** com histórico suficiente, um modelo de **regressão logística** pode estimar a probabilidade de um ativo falhar nos próximos 30 dias, a partir do IS, da tendência, da idade e das ocorrências.
- **Detecção de anomalias:** identificar leituras fora do padrão do próprio equipamento, como um aquecimento atípico para aquela hora do dia, antes que elas mudem a classificação.
- **Recalibração dos pesos do IS e dos limites do fluxograma:** usar as falhas reais registradas para ajustar os pesos da fórmula e os limiares, que hoje são uma proposta do grupo.

**Limites e responsabilidade:** o CMA **recomenda**, e a decisão final é do gestor. Toda recomendação mostra o motivo, para que possa ser conferida e contestada. Com dados simulados, os números deste documento servem para validar a lógica, não para operar uma rodovia real.

---

## 🚀 8. Plano para a Sprint 2

**Objetivo:** um protótipo funcional em Python que carrega os dados, classifica pelo fluxograma, calcula o IS e a tendência, aplica as regras e mostra a fila de prioridades e os gráficos principais.

| Ordem | Entrega | O que inclui | Tecnologias |
|---|---|---|---|
| 1 | Base de dados simulada | cadastro de 15 a 20 ativos e histórico de leituras e ocorrências de 8 a 12 semanas, em CSV, com cenários normais, em degradação e críticos | Python, CSV |
| 2 | Carga e validação | leitura dos CSV, tratamento de "sem dados", cadastro em dicionário e histórico ordenado | Python (`csv`, dicionários, listas) |
| 3 | Classificação | funções `classificar` (fluxograma) e `calcular_is` | Python |
| 4 | Tendência | regressão linear por ativo (mínimos quadrados), R² e dias até IS 50 | Python (implementação própria, conferida com NumPy) |
| 5 | Decisão e fila | matriz condição × criticidade, regra de risco, pontuação P e ordenação | Python |
| 6 | Painel | menu no terminal com fila e ficha do ativo; gráficos de tendência e comparação de IS | Python, Matplotlib |
| 7 | Mapa e testes | mapa simples dos ativos por coordenada; testes dos cálculos com os exemplos deste documento | Matplotlib; `unittest` |
| 8 | Documentação | README da Sprint 2, prints e explicação das decisões | Markdown, GitHub |

**Critérios de pronto:** os exemplos deste README devem ser reproduzidos pelo código: as classificações da seção 3.4, os IS 99,5 / 72,2 / 26,1 / 94 / 68, as pontuações P 370 / 112 / 96 / 30 e os cerca de 44 dias do PMV-007.

---

## 📚 9. Fontes

- ANTT — Agência Nacional de Transportes Terrestres. [O que é o Free Flow](https://www.gov.br/antt/pt-br/free-flow/o-que-e-o-free-flow). Acesso em: 1 dez. 2026.
- ARTESP — Agência de Transporte do Estado de São Paulo. [ET-SUROD-GEFOR-S-EQP-PMV: Metodologia de Fiscalização dos Painéis de Mensagem Variável](https://dadosabertos.artesp.sp.gov.br/dataset/f9f9c624-5466-44a4-afac-79c9fe13032b/resource/568bd409-e7aa-4092-83d8-03acd7c8bb90/download/et-surod-gefor-s-eqp-pmv.pdf). Rev. 00, 2026. Acesso em: 1 dez. 2026.
- ARTESP. [ET-SUROD-GEFOR-C-CAD-EQP-01/06: Metodologia de Cadastro de Painel de Mensagem Variável](https://dadosabertos.artesp.sp.gov.br/dataset/f9f9c624-5466-44a4-afac-79c9fe13032b/resource/32c364ef-ac39-42ee-a9a3-3a7ce06b3ae8/download/et-surod-gefor-c-cad-eqp-01-06.pdf). Acesso em: 1 dez. 2026.
- Motiva. [Motiva Sorocabana implanta novos painéis de mensagens variáveis em rodovias do interior paulista](https://rodovias.motiva.com.br/sorocabana/noticias/2026/abril/motiva-sorocabana-implanta-novos-paineis-de-mensagens-variaveis-/). 29 abr. 2026. Acesso em: 1 dez. 2026.
- Produttivo. [Manutenção: conceito, tipos e importância](https://www.produttivo.com.br/blog/tipos-de-manutencao-quais-suas-diferencas) (tipos de manutenção segundo a NBR 5462). Acesso em: 1 dez. 2026.
- FIAP + Motiva. Apresentação oficial do Challenge 2026.2.
- Experiência profissional de um integrante do grupo com sistemas de monitoramento rodoviário (estimativas dos cenários da Frente 1).

### Uso de Inteligência Artificial

O grupo usou IA (Claude, da Anthropic) para organizar a pesquisa neste README, propor a fórmula do índice de saúde, calcular a regressão de exemplo, desenhar o diagrama da arquitetura e localizar fontes. As fontes foram abertas e conferidas, e os cálculos foram refeitos. A pesquisa dos equipamentos, os cenários, o fluxograma de classificação e as regras de priorização são do grupo, que revisou e aprovou as propostas da IA.

---

## 📋 Licença

<img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/cc.svg?ref=chooser-v1"><img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/by.svg?ref=chooser-v1"><p xmlns:cc="http://creativecommons.org/ns#" xmlns:dct="http://purl.org/dc/terms/"><a property="dct:title" rel="cc:attributionURL" href="https://github.com/fiap-tutoria/FIAP-PORTFOLIO-AI">TEMPLATE - FIAP PORTFÓLIO AI</a> por <a rel="cc:attributionURL dct:creator" property="cc:attributionName" href="https://fiap.com.br">FIAP</a> está licenciado sobre <a href="http://creativecommons.org/licenses/by/4.0/?ref=chooser-v1" target="_blank" rel="license noopener noreferrer" style="display:inline-block;">Attribution 4.0 International</a>.</p>
