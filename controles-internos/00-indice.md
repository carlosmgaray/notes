# Controles Internos (HU 13150): material de referencia

Flujo nuevo de la bandeja (`nbc-front-bandeja-aprovacoes-mfe`). El backend ya está listo: se puede crear la operación, cambiar estados y hacer el recorrido completo. En el documento de negocio el flujo se llama "Gestão de Incidentes".

Transcrito desde fotos el 2026-12-11. Si algo de acá contradice el código o las respuestas reales del backend, manda el código o el backend.

## Archivos

| Archivo | Qué es |
|---|---|
| `ejemplo-creacion-operacion.json` | Body de ejemplo para crear una operación del flujo, igual al original. Los códigos de departamento no son reales; lo que sirve son los `taskCode`. |
| `flujo-jbpm-es.svg` | Diagrama BPMN (Business Process Model and Notation, notación de procesos) de jBPM redibujado en español, con el texto original en cursiva y el `taskCode` hipotético de cada tarea. |
| `flujo-jbpm-pt.svg` | El mismo diagrama con los textos exactos del original (incluidos sus errores de tipeo). |
| `workflow-gestion-incidentes-es.md` | Documento de negocio traducido al español. |
| `workflow-gestao-incidentes-pt.md` | Documento de negocio en portugués, transcripción fiel del Word original. |
| `recorrido-backend.md` | Endpoints del Swagger y recorrido completo explicado por backend (Alan), con las preguntas abiertas. |

## Decisiones (Carlos, 2026-12-11)

- **Alcance mínimo:** pantallas funcionales con lo mínimo indispensable, para tener algo que mostrar.
- **Impacto:** 4 niveles (Altíssimo, Alto, Médio, Baixo), como un campo más, parecido a los de Auditoría.
- **Ticket:** se usa la numeración actual de la bandeja (`OP-{producto}-{subproducto}-...`). No se cambia nada.
- **Fuera de alcance por ahora:** cálculo de SLA, alertas de vencimiento, escalamiento y tareas múltiples por incidente. Si los piden, se ven en su momento.

## Confirmado por las fotos

- El body de creación tiene `branch`, `product`, `subProduct`, `client`, `operationData` (`itemCode` + `value`) y `resolvers` (`taskCode` + `department` + `order`). En el ejemplo: `product: 3`, `subProduct: 4`.
- Hay 6 `taskCode` (16 a 21), todos con `order: 1`.
- El BPMN tiene 6 tareas de usuario, 2 gateways (puntos de decisión) y 2 carriles: "Área responsable" (4 tareas) y "Controles Internos" (2 tareas).

## Hipótesis (sin confirmar)

**`taskCode` por tarea.** Si se toman las tareas en el orden del diagrama, los departamentos del JSON coinciden con los carriles: el departamento "9" aparece 4 veces (las tareas del Área responsable) y el "18" aparece 2 veces (las de Controles Internos). Backend confirmó la 16 (se completa sola al crear) y la 17 (Controles Internos). De la 18 a la 21, la relación coincide con lo que contó Alan, pero nadie la confirmó explícitamente.

| taskCode | depto. en el ejemplo | Tarea (original) | Carril |
|---|---|---|---|
| 16 | 9 | Reporte do incidente | Área responsable |
| 17 | 18 | Analisar, classificar e ajustar se necessário | Controles Internos |
| 18 | 9 | Complementar informações solicitadas | Área responsable |
| 19 | 9 | Executar tratativas e anexar evidências | Área responsable |
| 20 | 18 | Validar resposta e evidências | Controles Internos |
| 21 | 9 | Revisar tratativas | Área responsable |

**Otras hipótesis:**
- Los `itemCode` del ejemplo: 1 parece ser el nombre del incidente, 3 los detalles y 2 una fecha (no se sabe si la del evento o la del descubrimiento).
- Las ramas Sí/No de los gateways están inferidas: el SVG original no las rotula, aunque el recorrido que contó backend (rechazar vuelve al área) coincide.

`product: 3` / `subProduct: 4` ya está confirmado: el número de operación de la prueba es `OP-03-04-...`. Lo que queda abierto está en `recorrido-backend.md`, "Sin resolver".

## Inconsistencias del documento de negocio

Impacto, ticket y alcance ya están resueltos (ver "Decisiones"). Quedan:

- Los valores de "Tipo de incidente" (I a VIII, Res. 4557/2017) y de "Processo" no figuran en el documento.
- La tabla del registro inicial no incluye "Status do Incidente"; la primera tabla sí (Aberto, Em Andamento, Finalizado).

## Glosario

- **tratativas** (pt): acciones de tratamiento o remediación del incidente.
- **Gerenciador/gerenciadora do incidente**: persona de Controles Internos que gestiona el incidente (Franciele o Cristina).
- **relator / área relatora**: quien reporta el incidente, y su área.
- **Res. 4557/2017**: resolución del Banco Central de Brasil sobre gestión de riesgos; de ahí salen los tipos de incidente I a VIII.
