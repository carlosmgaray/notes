<!-- Traducción al español de "Workflow Gestão de Incidentes jBPM - Simplifica Franciele.docx" (original en portugués: workflow-gestao-incidentes-pt.md). Se respeta la estructura del original. Los nombres de campo llevan el término original en portugués entre paréntesis para cruzarlos con la UI (pt-BR) y el backend. Partes ilegibles o cortadas en las fotos: [ilegible en la foto]. -->

INICIATIVA SIMPLIFICA | GESTIÓN DE INCIDENTES

# Workflow de Gestión de Incidentes en jBPM

*Versión resumida para evaluación de viabilidad*

| OBJETIVO | Centralizar en jBPM el registro, la complementación, el análisis, las acciones de tratamiento (*tratativas*) y la conclusión de los incidentes, con control de acceso, tareas delegables, evidencias y SLA (Service Level Agreement, acuerdo de nivel de servicio: plazo de respuesta) según el impacto. |
|---|---|

## 1. Visión resumida del workflow

*(Infografía "Gestão de Incidentes", en cuatro columnas.)*

### 1 — Reporte del incidente (*Reporte do incidente*)

El proceso puede iniciarse de dos formas

- **Área del banco** — El relator o punto focal registra el incidente en jBPM.
- **Controles Internos** — Registra el incidente directamente en jBPM.

↓

**Llenado del formulario**

- Nombre del incidente
- Detalles del incidente
- Tratamiento (realizado o previsto)
- Fecha del evento
- Fecha del descubrimiento
- Reportado por
- Clasificación (Pérdida o Casi pérdida)
- Valor de la pérdida (si hubiera)
- Evidencias
- Áreas relacionadas

↓

**Generación automática del ticket**
Número secuencial con el formato AAAANNNN (ej.: 20260001)

↓

**Confirmación del registro**

- Ticket generado
- Fecha y hora
- Seguimiento por parte del relator

### 2 — Complementación por Controles Internos

**Recepción del ticket**
Cola compartida de Controles Internos (Franciele y Cristina).

↓

**Definición de la gestión**
Franciele o Cristina asume el incidente.

↓

**Revisión y complementación**
Validación de la información y pedido de complementaciones cuando haga falta.

↓

**Llenado de los campos exclusivos de Controles Internos** *(recuadro resaltado en amarillo)*

- ✔ Tipo de incidente (Res. 4557/2017)
- ✔ Impacto (Altísimo, Alto, Medio, Bajo)
- ● Gestor del incidente (*Gerenciador do incidente*) (Franciele o Cristina)
- ✔ Reincidente (y ticket relacionado)
- ● Proceso

↓

**Registro complementado**
Incidente listo para análisis y acciones de tratamiento.

### 3 — Análisis y acciones de tratamiento (*Análise e tratativas*)

**Análisis de causa raíz**

- Relevamiento de información
- Identificación de causas
- Evaluación de controles existentes
- Definición del tratamiento necesario

↓

**Creación y delegación de tareas**

- Tareas para Controles Internos
- Tareas para el área relatora
- Tareas para las áreas involucradas
- Definición de responsables y plazos
- Seguimiento en jBPM

↓

**Ejecución de las tareas**

- Registro de la evolución
- Respuesta y conclusiones
- Adjunto de evidencias

↓

**Validación por Controles Internos**

- Aceptar la respuesta
- Devolver para ajuste o complementación
- Pedir nuevas acciones de tratamiento, cuando haga falta

↓

**Seguimiento**

- Estado de las tareas y plazos
- Alertas de vencimiento
- Escalamiento al gestor del área
- Historial de interacciones

**SLA de las tareas (según el impacto del incidente)**

| Altísimo | Alto | Medio | Bajo |
|---|---|---|---|
| 1 día hábil | 2 días hábiles | 3 días hábiles | 5 días hábiles |

### 4 — Conclusión y reporte

**Evaluación de las acciones de tratamiento**

- Verificación de la conclusión de las tareas
- Validación de las evidencias
- Consolidación de la causa raíz y del tratamiento
- Confirmación del valor de la pérdida
- Registro de los controles creados o revisados

↓

**Conclusión del incidente**

- Llenado de la información final
- Estado cambiado a Finalizado
- Registro de la fecha de cierre

↓

**Comunicación a los participantes**

- Notificación de conclusión
- Disponibilización en jBPM de la información permitida
- Área relatora y áreas involucradas

↓

**Reporte al Directorio** *(recuadro resaltado en amarillo)*

- Inclusión del incidente en el reporte oficial
- Registro de la fecha de la presentación
- Registro de la instancia (Comité, Directorio, etc.)
- Información reportada en jBPM

*Visual in this file was generated with Microso[ilegible en la foto]*

## 2. Descripción del workflow

### 1. Reporte del incidente

El proceso puede iniciarlo el área donde ocurrió el incidente o la propia área de Controles Internos. El relator carga los datos iniciales y, después del envío, jBPM genera automáticamente un ticket secuencial con el formato AAAANNNN.

[ilegible en la foto] ...acionais registra en una planilla de Excel, donde se completan los siguientes campos:

| Campo | Descripción (*Retorno*) |
|---|---|
| Nombre del incidente (*Nome do Incidente*) | Asunto principal relacionado con el incidente reportado |
| Ticket | Número secuencial del hecho. Ej: 20250001 – 2025002 – 2025003... |
| Detalles del incidente (*Detalhes do incidente*) | Resumen breve del motivo que causó el incidente |
| Tratamiento (*Tratamento*) | Cuál será/fue el tratamiento dado al incidente |
| **Tipo de incidente** (*Tipo de Incidente*) *(resaltado)* | **Campo predefinido. A qué tipo está vinculado, de I a VIII, según la Res. 4557/2017** *(resaltado)* |
| **Impacto** *(resaltado)* | **Gravedad del incidente en una escala de 1 a 3. Campo predefinido.** *(resaltado)* Alto; Medio; Bajo. |
| Fecha del evento (*Data do evento*) | Cuándo se inició el incidente |
| Fecha del descubrimiento (*Data da descoberta*) | Fecha en que se identificó el incidente. |
| Reportado por (*Relatado por*) | Persona que reportó originalmente el incidente en el sistema |
| **Gestor del incidente** (*Gerenciador do Incidente*) *(resaltado)* | **Punto de contacto para las operaciones de tratamiento de incidentes** *(resaltado)* |
| Estado del incidente (*Status do Incidente*) | Campo predefinido. Abierto; En curso; Finalizado. (*Aberto; Em Andamento; Finalizado*) |
| Clasificación (*Classificação*) | Campo predefinido. Pérdida; Casi pérdida. (*Perda; Quase perda*) |
| Valor de la pérdida (*Valor da perda*) | (R$) Valor de la pérdida en reales, si hubiera. |
| Evidencias (*Evidências*) | Documentación que respalda el incidente. |
| Área relacionada con el incidente (*Área Relacionada ao incidente*) | Qué área de NBC está vinculada al incidente |
| **Reincidente** *(resaltado)* | **Campo para indicar si el incidente ya se identificó en otro momento y, en caso afirmativo, citar el ticket vinculado.** *(resaltado)* |
| **Proceso** (*Processo*) *(resaltado)* | **A qué proceso está vinculado el riesgo** *(resaltado)* |

[ilegible en la foto: una línea de texto justo debajo de la tabla]

### 2. Complementación por Controles Internos

El ticket se dirige a la cola compartida de Controles Internos. Franciele o Cristina asume la gestión, revisa el registro y completa los campos exclusivos: Tipo de incidente, Impacto, Gestor del incidente, Reincidente y Proceso.

### 3. Análisis y acciones de tratamiento

Se inicia el análisis de causa raíz. En cada incidente se estima la participación de unas tres áreas, contando el área relatora y las demás áreas que participan de los análisis y de las acciones de tratamiento. La gestora crea tareas para Controles Internos, para el área relatora y para las demás áreas involucradas. Los responsables registran evoluciones, respuestas y evidencias en el propio ticket. Controles Internos puede validar, devolver para ajuste o crear nuevas tareas.

### 4. Conclusión y reporte al Directorio

Después de la conclusión y validación de las tareas, Controles Internos consolida la causa raíz, el tratamiento, las evidencias y el valor final de la pérdida. Solo Controles Internos puede cambiar el estado a Finalizado. Después del cierre, el incidente se incluye en el reporte al Directorio, y en jBPM queda el registro de la presentación y de la información reportada.

## 3. Datos del registro inicial

| Campo | Responsable inicial | Observación |
|---|---|---|
| Nombre del incidente (*Nome do incidente*) | Área o Controles Internos | Asunto principal del incidente. |
| Ticket | Sistema | Se genera automáticamente y de forma secuencial. |
| Detalles del incidente (*Detalhes do incidente*) | Área o Controles Internos | Resumen del hecho y de las circunstancias. |
| Tratamiento (*Tratamento*) | Área o Controles Internos | Tratamiento realizado, iniciado o previsto. |
| Fecha del evento / descubrimiento (*Data do evento / descoberta*) | Área o Controles Internos | Fechas del hecho y de su identificación. |
| Reportado por (*Relatado por*) | Sistema o Controles Internos | Usuario que reportó o persona que comunicó originalmente. |
| Clasificación (*Classificação*) | Área o Controles Internos | Pérdida o casi pérdida. |
| Valor de la pérdida (*Valor da perda*) | Área o Controles Internos | Valor en reales, cuando haya. |
| Evidencias (*Evidências*) | Área o Controles Internos | Documentos de respaldo. |
| Áreas relacionadas (*Áreas relacionadas*) | Área o Controles Internos | Permite selección múltiple. |
| **Tipo de incidente** *(resaltado)* | Controles Internos | Campo exclusivo. |
| **Impacto** *(resaltado)* | Controles Internos | Altísimo, Alto, Medio o Bajo. Campo exclusivo. |
| **Gestor** (*Gerenciador*) *(resaltado)* | Controles Internos | Franciele o Cristina. Campo exclusivo. |
| **Reincidente** *(resaltado)* | Controles Internos | Permite vincular con el ticket anterior. Campo exclusivo. |
| **Proceso** (*Processo*) *(resaltado)* | Controles Internos | Proceso relacionado. Campo exclusivo. |

## 4. Reglas de SLA de las tareas enviadas a las áreas

El impacto que define Controles Internos determina el plazo estándar de respuesta de cada tarea enviada a las áreas. El SLA se calcula por tarea y no representa, necesariamente, el plazo total para la solución definitiva del incidente.

| Impacto | SLA de respuesta |
|---|---|
| Altísimo | 1 día hábil |
| Alto | 2 días hábiles |
| Medio | 3 días hábiles |
| Bajo | 5 días hábiles |

- El SLA empieza cuando la tarea queda disponible para el responsable en jBPM.
- El plazo considera días hábiles y el calendario corporativo parametrizado.
- El conteo se detiene cuando el área registra la respuesta y envía la tarea a validación.
- Responder dentro del plazo no implica aceptación automática. Controles Internos puede validar o devolver la tarea.
- Cuando hay devolución, empieza un nuevo ciclo de SLA y se conserva el historial del ciclo anterior.
- Las tareas vencidas siguen abiertas, se señalan en el sistema y exigen una justificación del atraso.
- Los planes de acción de mayor duración tendrán un SLA de respuesta separado del plazo final de implementación.

## 5. Requisitos funcionales esenciales

- Dos formas de apertura: por el área o por Controles Internos.
- Ticket secuencial automático y no editable.
- Cola compartida de Controles Internos, con asignación a Franciele o Cristina y posibilidad de transferencia.
- Bloqueo de los campos exclusivos de Controles Internos para que las demás áreas no los editen.
- Control de acceso al ticket para Controles Internos, el área relatora y las personas incluidas en las acciones de tratamiento.
- Creación de múltiples tareas por incidente, dirigidas a usuarios o áreas.
- Registro de evolución, respuesta, evidencias, plazo, estado e historial de cada tarea.
- Cálculo automático del SLA según el impacto del incidente.
- Alertas de vencimiento, señalización de atraso y escalamiento al gestor del área.
- Devolución y reapertura de tareas sin perder el historial.
- Validación de las respuestas y evidencias por Controles Internos.
- Bloqueo de la finalización mientras haya tareas obligatorias pendientes o sin validar.
- Consulta y extracción de información por estado, impacto, área, proceso, gestora y cumplimiento del SLA.

<!-- Fin del contenido visible en las fotos. No se sabe si el documento sigue después de la sección 5. -->
