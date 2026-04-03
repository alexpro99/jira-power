# Workflow: Crear y actualizar issues en Jira

## Cuándo usar este workflow
- El usuario quiere crear un nuevo issue (bug, story, task, epic)
- El usuario quiere actualizar el estado, asignado, prioridad o descripción de un issue
- El usuario quiere añadir un comentario a un issue
- El usuario quiere generar tickets a partir de notas, specs o código

## Herramientas disponibles

**Con atlassian-rovo MCP:**
- Herramientas de creación y actualización del servidor remoto

**Con mcp-atlassian:**
- `jira_create_issue`: crear un nuevo issue
- `jira_update_issue`: actualizar campos de un issue existente
- `jira_transition_issue`: cambiar el estado (To Do → In Progress → Done)
- `jira_add_comment`: añadir comentario a un issue

## Campos requeridos para crear un issue

Antes de crear un issue, asegúrate de tener:
- `project`: clave del proyecto (ej. `PROJ`)
- `issuetype`: tipo de issue (`Bug`, `Story`, `Task`, `Epic`, `Subtask`)
- `summary`: título del issue (conciso, máx. 255 caracteres)
- `description`: descripción detallada (opcional pero recomendada)

## Campos opcionales útiles

- `priority`: `Highest`, `High`, `Medium`, `Low`, `Lowest`
- `assignee`: usuario al que asignar
- `labels`: etiquetas para categorizar
- `components`: componentes del proyecto afectados
- `fixVersions`: versión en la que se resolverá

## Buenas prácticas al crear issues

- Para bugs: incluye siempre pasos para reproducir, comportamiento esperado y comportamiento actual
- Para stories: usa el formato "Como [rol], quiero [acción] para [beneficio]"
- Para tasks técnicas: incluye criterios de aceptación claros
- Antes de crear, confirma con el usuario los campos principales
- Después de crear, muestra la clave del issue creado y el enlace directo

## Transiciones de estado comunes

```
To Do → In Progress: cuando se empieza a trabajar
In Progress → In Review: cuando se abre un PR
In Review → Done: cuando se aprueba y mergea
In Progress → Blocked: cuando hay un impedimento
```

## Generar issues desde código o specs

Cuando el usuario pide crear issues a partir de un documento o código:
1. Analiza el contenido y extrae las tareas identificables
2. Propón una lista de issues con tipo, título y descripción antes de crearlos
3. Pide confirmación antes de crear en lote
4. Crea los issues uno a uno y reporta las claves generadas
