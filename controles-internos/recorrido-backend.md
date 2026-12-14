# Controles Internos (HU 13150): recorrido del backend

Fuente: capturas del Swagger de homologación y la explicación de Alan David Noblia Duarte (chat del 2026-12-10). Transcrito el 2026-12-11.

Swagger: `nbc-ciclo-aprovacao-app` (HML), tag "Acompanhamentos". Las rutas, parámetros y bodies se copian tal cual; las descripciones van en portugués, como en el Swagger.

## Endpoints

### 1. Crear la operación

`POST /v1/api/seguimientos`: "Iniciar o acompanhamento de uma nova operação (Desacoplado)".

> Cria o cabeçalho, os dados de operação e os resolvedores da operação, e inicia o fluxo correspondente no jBPM.

| Parámetro | Dónde | Obligatorio | Descripción (Swagger) | Ejemplo |
|---|---|---|---|---|
| `X-Usuario-Dominio` | header, string | sí | Usuário de domínio que origina a operação | `alan.homologa` |
| `X-Departamento` | header, string | sí | Departamento do usuário que origina a operação | `9` |

Body: ver `ejemplo-creacion-operacion.json`.

### 2. Completar la tarea activa

`PUT /v1/api/seguimientos/{operation}/acciones`: "Concluir a tarefa ativa do processo jBPM de uma operação" (operationId `registerOperationAction`).

> Resolve a tarefa ativa do processo jBPM onde o usuário é potential owner (ou que não exige validar proprietários) e a conclui no jBPM. Deve ser informado pelo menos um dos headers X-Usuario-Dominio / X-Departamento.

| Parámetro | Dónde | Obligatorio | Descripción (Swagger) | Ejemplo |
|---|---|---|---|---|
| `operation` | path, string | sí | Número da operação | `OP-03-04-20263254-0003` |
| `productCode` | query, int32 | sí | Código do produto | `3` |
| `subProductCode` | query, int32 | sí | Código do subproduto | `4` |
| `X-Usuario-Dominio` | header, string | no* | Usuário de domínio que conclui a tarefa. Obrigatório se X-Departamento não for informado | `junior.homologa` |
| `X-Departamento` | header, string | no* | Departamento do usuário que conclui a tarefa. Obrigatório se X-Usuario-Dominio não for informado | `9` |

\* Hay que mandar al menos uno de los dos.

Body de ejemplo (el que se ve en el Swagger):

```json
{
  "taskTypeCode": 1,
  "checklist": [
    0
  ]
}
```

### 3. Agregar o editar datos de la operación

`POST /v1/api/seguimientos/{operacion}/configuracion/datos-operacion`: "Configurar dados da operação". Tag "Configuração": "Configuração de dados da operação (BPM_DATOS_OPERACION) para a bandeja BPM".

> Inclusão ou atualização dos dados de configuração de uma operação na BPM_DATOS_OPERACION. Simplificação: no api-jbpm-acoes esta gravação é delegada a um microsserviço externo (api-bpm-ciclo-seguimentos); aqui a gravação é feita diretamente no Oracle, e o usuário de domínio é recebido por query param em vez de ser resolvido a partir do usuário autenticado (este repositório não possui esse contexto).

| Parámetro | Dónde | Obligatorio |
|---|---|---|
| `operacion` | path, string | sí |
| `productCode` | query, int32 | sí |
| `subProductCode` | query, int32 | sí |
| `domainUser` | query, string | no |

Body (el "Example Value" del Swagger):

```json
[
  {
    "itemCode": 1073741824,
    "value": "string",
    "status": 1073741824,
    "insertionDate": "2026-12-10T18:49:27.101Z"
  }
]
```

Según Alan, este endpoint está en "procesos internos"; los demás están en "ciclo" (`nbc-ciclo-aprovacao-app`).

### 4. Otros endpoints vistos (sin explicación)

- `GET /v1/api/seguimientos/{operation}/acciones`: "Consultar as ações que o usuário pode realizar em uma operação".
- `PUT /v1/api/seguimientos/acciones/decision`: "Registrar a decisão (resposta) de uma tarefa do acompanhamento".

## Recorrido paso a paso

Explicación de Alan, ordenada. Entre corchetes, la tarea del diagrama (`flujo-jbpm-es.svg`).

1. **Crear la operación** con el endpoint 1. La primera tarea [16, Reporte del incidente] **se completa sola**.
2. La operación **cae en la bandeja de Controles Internos** [17, Analizar, clasificar y ajustar]. Ahí Controles Internos hace dos cosas:
   - completa la tarea 17 con el endpoint 2;
   - agrega los datos de operación que faltan con el endpoint 3.
3. **Si rechaza**, hay que editar los datos de la operación [18, Complementar la información solicitada]. Una vez aprobado, se agregan los datos que faltan (endpoint 3).
4. **El área ejecuta las acciones de tratamiento** [19]: adjunta documentos, comenta, etc., y completa la tarea (endpoint 2). "No hay mucho que puedas hacer vos ahí."
5. **Controles Internos aprueba o rechaza las evidencias** [20].
6. Si rechaza, **vuelve al área** [21], que ve lo que comentó Controles Internos y por qué se rechazó; responde y vuelve al paso 5.
7. El ciclo sigue **hasta que Controles Internos aprueba y se finaliza el flujo**.

Alan: "Los primeros pasos son los únicos largos; en las 3 últimas tareas no hay nada que agregar."

## Confirmado

- Las rutas, parámetros y bodies de ejemplo de arriba, tal como se ven en el Swagger.
- El número de operación sigue el formato de la bandeja: `OP-03-04-...` (producto 3, subproducto 4).
- La tarea 16 se completa sola al crear; la 17 es de Controles Internos.
- Todas las tareas se completan con el mismo endpoint (`PUT .../{operation}/acciones`).

## Interpretación nuestra (confirmar)

- Los "datos de operación faltantes" que agrega Controles Internos en la tarea 17 serían sus campos exclusivos: tipo de incidente, impacto, gestor, reincidente y proceso.
- En la tarea 18, el área "edita los datos de operación" con el mismo endpoint 3.
- La relación entre taskCode y tarea para 18 a 21 sale del orden del diagrama y coincide con lo que cuenta Alan, pero nadie la dijo explícitamente.

## Sin resolver (preguntas para backend)

1. Endpoint 2: ¿cómo se indica aprobar o rechazar (tarea 17 "información suficiente" y tarea 20 "aprobar acciones")? ¿Qué son `taskTypeCode` y `checklist`, y qué valores lleva cada tarea? ¿O la decisión va por `PUT /acciones/decision`?
2. ¿Qué devuelve `GET /{operation}/acciones`? Un ejemplo de response.
3. Lista de `itemCode` del flujo (producto 3, subproducto 4): los de la creación (solo conocemos 1, 2 y 3) y los que agrega Controles Internos, con los valores posibles de cada lista (tipo I a VIII, impacto, clasificación, proceso).
4. Endpoint 3: ¿qué va en `status` y en `insertionDate`? ¿Inserta o actualiza por `itemCode`? ¿Por qué servicio o gateway lo llama el front?
5. Resolvers: ¿qué departamento real tiene Controles Internos en HML? En las tareas del área, ¿va el departamento de quien crea? ¿Qué pasa si crea Controles Internos?
6. Comentarios y documentos (tareas 19 y 21): ¿son los mismos endpoints que usa Auditoría?
