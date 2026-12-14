<!-- Transcrição fiel do documento "Workflow Gestão de Incidentes jBPM - Simplifica Franciele.docx" a partir de fotos. Trechos ilegíveis ou cortados nas fotos estão marcados com [ilegível na foto]. -->

INICIATIVA SIMPLIFICA | GESTÃO DE INCIDENTES

# Workflow de Gestão de Incidentes no jBPM

*Versão resumida para avaliação de viabilidade*

| OBJETIVO | Centralizar no jBPM o registro, a complementação, a análise, as tratativas e a conclusão dos incidentes, com controle de acesso, tarefas delegáveis, evidências e SLAs de resposta conforme o impacto. |
|---|---|

## 1. Visão resumida do workflow

*(Infográfico "Gestão de Incidentes", em quatro colunas.)*

### 1 — Reporte do incidente

O processo pode ser iniciado de duas formas

- **Área do banco** — Relator ou ponto focal registra o incidente no jBPM.
- **Controles Internos** — Registra o incidente diretamente no jBPM.

↓

**Preenchimento do formulário**

- Nome do incidente
- Detalhes do incidente
- Tratamento (realizado ou previsto)
- Data do evento
- Data da descoberta
- Relatado por
- Classificação (Perda ou Quase perda)
- Valor da perda (se houver)
- Evidências
- Áreas relacionadas

↓

**Geração automática do ticket**
Número sequencial no padrão AAAANNNN (ex.: 20260001)

↓

**Confirmação do registro**

- Ticket gerado
- Data e hora
- Acompanhamento pelo relator

### 2 — Complementação por Controles Internos

**Recebimento do ticket**
Fila compartilhada de Controles Internos (Franciele e Cristina).

↓

**Definição da gestão**
Franciele ou Cristina assume o incidente.

↓

**Revisão e complementação**
Validação das informações e solicitação de complementações quando necessário.

↓

**Preenchimento dos campos exclusivos de Controles Internos** *(caixa destacada em amarelo)*

- ✔ Tipo de incidente (Res. 4557/2017)
- ✔ Impacto (Altíssimo, Alto, Médio, Baixo)
- ● Gerenciador do incidente (Franciele ou Cristina)
- ✔ Reincidente (e ticket relacionado)
- ● Processo

↓

**Registro complementado**
Incidente pronto para análise e tratativas.

### 3 — Análise e tratativas

**Análise de causa raiz**

- Levantamento de informações
- Identificação de causas
- Avaliação de controles existentes
- Definição do tratamento necessário

↓

**Criação e delegação de tarefas**

- Tarefas para Controles Internos
- Tarefas para a área relatora
- Tarefas para áreas envolvidas
- Definição de responsáveis e prazos
- Acompanhamento no jBPM

↓

**Execução das tarefas**

- Registro de evolução
- Resposta e conclusões
- Anexo de evidências

↓

**Validação por Controles Internos**

- Aceitar a resposta
- Devolver para ajuste ou complementação
- Solicitar novas tratativas, quando necessário

↓

**Acompanhamento**

- Status das tarefas e prazos
- Alertas de vencimento
- Escalonamento ao gestor da área
- Histórico de interações

**SLA das tarefas (conforme o impacto do incidente)**

| Altíssimo | Alto | Médio | Baixo |
|---|---|---|---|
| 1 dia útil | 2 dias úteis | 3 dias úteis | 5 dias úteis |

### 4 — Conclusão e reporte

**Avaliação das tratativas**

- Verificação da conclusão das tarefas
- Validação das evidências
- Consolidação da causa raiz e tratamento
- Confirmação do valor da perda
- Registro dos controles criados ou revisados

↓

**Conclusão do incidente**

- Preenchimento das informações finais
- Status alterado para Finalizado
- Registro da data de encerramento

↓

**Comunicação aos participantes**

- Notificação de conclusão
- Disponibilização das informações permitidas no jBPM
- Área relatora e áreas envolvidas

↓

**Reporte à Diretoria** *(caixa destacada em amarelo)*

- Inclusão do incidente no reporte oficial
- Registro da data da apresentação
- Registro da instância (Comitê, Diretoria etc.)
- Informações reportadas no jBPM

*Visual in this file was generated with Microso[ilegível na foto]*

## 2. Descritivo do workflow

### 1. Reporte do incidente

O processo pode ser iniciado pela área em que o incidente ocorreu ou pela própria área de Controles Internos. O relator informa os dados iniciais e, após o envio, o jBPM gera automaticamente um ticket sequencial no padrão AAAANNNN.

[ilegível na foto] ...acionais registra em planilha de excel, onde são preenchidos os seguintes campos:

| Campo | Retorno |
|---|---|
| Nome do Incidente | Assunto principal relacionado ao incidente relatado |
| Ticket | Número Sequencial do ocorrido. Ex: 20250001 – 2025002 – 2025003... |
| Detalhes do incidente | Breve resumo do motivo causador do incidente |
| Tratamento | Qual será/foi o tratamento dado para o incidente |
| **Tipo de Incidente** *(destacado)* | **Campo pré-estabelecido. Qual tipo está atrelado de I à VIII conforme Res.4557/2017** *(destacado)* |
| **Impacto** *(destacado)* | **Gravidade do incidente em uma escala de 1-3. Campo Pré-estabelecido.** *(destacado)* Alto; Médio; Baixo. |
| Data do evento | Quando o incidente foi iniciado |
| Data da descoberta | Data em que houve a identificação do incidente. |
| Relatado por | Pessoa que originalmente relatou o incidente no sistema |
| **Gerenciador do Incidente** *(destacado)* | **Ponto de contato para as operações de tratamento de incidentes** *(destacado)* |
| Status do Incidente | Campo Pré-estabelecido. Aberto; Em Andamento; Finalizado. |
| Classificação | Campo Pré-estabelecido. Perda; Quase perda. |
| Valor da perda | (R$) Valor de perda em Reais, se houver. |
| Evidências | Documentações comprobatórias do incidente. |
| Área Relacionada ao incidente | Qual área no NBC está atrelada ao incidente |
| **Reincidente** *(destacado)* | **Campo para preencher a se o incidente já foi identificado em outro momento, e caso positivo, citar qual o ticket atrelado.** *(destacado)* |
| **Processo** *(destacado)* | **A qual processo o risco está atrelado** *(destacado)* |

[ilegível na foto: uma linha de texto logo abaixo da tabela]

### 2. Complementação por Controles Internos

O ticket é direcionado à fila compartilhada de Controles Internos. Franciele ou Cristina assume a gestão, revisa o registro e preenche os campos exclusivos: Tipo de incidente, Impacto, Gerenciador do incidente, Reincidente e Processo.

### 3. Análise e tratativas

É iniciada a análise de causa raiz. Em cada incidente, estima-se o envolvimento de aproximadamente três áreas, considerando a área relatora e as demais áreas participantes das análises e tratativas. A gerenciadora cria tarefas para Controles Internos, área relatora e demais áreas envolvidas. Os responsáveis registram evoluções, respostas e evidências no próprio ticket. Controles Internos pode validar, devolver para ajuste ou criar novas tarefas.

### 4. Conclusão e reporte à Diretoria

Após a conclusão e validação das tarefas, Controles Internos consolida a causa raiz, o tratamento, as evidências e o valor final da perda. Somente Controles Internos poderá alterar o status para Finalizado. Após o encerramento, o incidente será incluído no reporte à Diretoria, mantendo no jBPM o registro da apresentação e das informações reportadas.

## 3. Dados do registro inicial

| Campo | Responsável inicial | Observação |
|---|---|---|
| Nome do incidente | Área ou Controles Internos | Assunto principal do incidente. |
| Ticket | Sistema | Gerado automaticamente e de forma sequencial. |
| Detalhes do incidente | Área ou Controles Internos | Resumo do fato e das circunstâncias. |
| Tratamento | Área ou Controles Internos | Tratamento realizado, iniciado ou previsto. |
| Data do evento / descoberta | Área ou Controles Internos | Datas do fato e de sua identificação. |
| Relatado por | Sistema ou Controles Internos | Usuário que reportou ou pessoa que originalmente comunicou. |
| Classificação | Área ou Controles Internos | Perda ou quase perda. |
| Valor da perda | Área ou Controles Internos | Valor em reais, quando houver. |
| Evidências | Área ou Controles Internos | Documentos comprobatórios. |
| Áreas relacionadas | Área ou Controles Internos | Permite múltipla seleção. |
| **Tipo de incidente** *(destacado)* | Controles Internos | Campo exclusivo. |
| **Impacto** *(destacado)* | Controles Internos | Altíssimo, Alto, Médio ou Baixo. Campo exclusivo. |
| **Gerenciador** *(destacado)* | Controles Internos | Franciele ou Cristina. Campo exclusivo. |
| **Reincidente** *(destacado)* | Controles Internos | Permite vínculo ao ticket anterior. Campo exclusivo. |
| **Processo** *(destacado)* | Controles Internos | Processo relacionado. Campo exclusivo. |

## 4. Regras de SLA das tarefas destinadas às áreas

O impacto definido por Controles Internos determina o prazo padrão de resposta de cada tarefa enviada às áreas. O SLA é calculado por tarefa e não representa, necessariamente, o prazo total para a solução definitiva do incidente.

| Impacto | SLA de resposta |
|---|---|
| Altíssimo | 1 dia útil |
| Alto | 2 dias úteis |
| Médio | 3 dias úteis |
| Baixo | 5 dias úteis |

- O SLA inicia quando a tarefa é disponibilizada ao responsável no jBPM.
- O prazo considera dias úteis e o calendário corporativo parametrizado.
- A contagem é interrompida quando a área registra a resposta e encaminha a tarefa para validação.
- A resposta no prazo não implica aceitação automática. Controles Internos poderá validar ou devolver a tarefa.
- Quando houver devolução, inicia-se novo ciclo de SLA, preservando o histórico do ciclo anterior.
- Tarefas vencidas permanecem abertas, são sinalizadas no sistema e exigem justificativa de atraso.
- Planos de ação de maior duração terão SLA de resposta separado do prazo final de implantação.

## 5. Requisitos funcionais essenciais

- Duas formas de abertura: pela área ou por Controles Internos.
- Ticket sequencial automático e não editável.
- Fila compartilhada de Controles Internos, com atribuição a Franciele ou Cristina e possibilidade de transferência.
- Bloqueio dos campos exclusivos de Controles Internos para edição pelas demais áreas.
- Controle de acesso ao ticket para Controles Internos, área relatora e pessoas incluídas nas tratativas.
- Criação de múltiplas tarefas por incidente, direcionadas a usuários ou áreas.
- Registro de evolução, resposta, evidências, prazo, status e histórico de cada tarefa.
- Cálculo automático de SLA conforme o impacto do incidente.
- Alertas de vencimento, sinalização de atraso e escalonamento ao gestor da área.
- Devolução e reabertura de tarefas sem perda do histórico.
- Validação das respostas e evidências por Controles Internos.
- Bloqueio da finalização enquanto existirem tarefas obrigatórias pendentes ou não validadas.
- Consulta e extração de informações por status, impacto, área, processo, gerenciadora e cumprimento do SLA.

<!-- Fim do conteúdo visível nas fotos. Não se sabe se o documento continua depois da seção 5. -->
