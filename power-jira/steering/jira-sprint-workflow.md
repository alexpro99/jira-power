# Workflow: Gestión de sprints y backlog

## Cuándo usar este workflow
- El usuario quiere ver el estado del sprint activo
- El usuario quiere mover issues al backlog o a un sprint
- El usuario quiere ver la velocidad del equipo o el progreso del sprint
- El usuario quiere planificar el próximo sprint

## Herramientas disponibles

**Con mcp-atlassian (72 herramientas totales):**
- `jira_search` con JQL de sprints: `sprint in openSprints()`
- `jira_get_issue`: detalles de issues del sprint
- `jira_transition_issue`: mover issues entre estados

**Con atlassian-rovo MCP:**
- Herramientas de sprint del servidor remoto de Atlassian

## JQL para gestión de sprints

```
# Ver todo el sprint activo
sprint in openSprints() AND project = PROJ ORDER BY status ASC

# Issues sin asignar en el sprint
sprint in openSprints() AND assignee is EMPTY AND project = PROJ

# Issues bloqueados
sprint in openSprints() AND status = Blocked

# Backlog priorizado
project = PROJ AND sprint is EMPTY AND resolution = Unresolved ORDER BY priority DESC, created ASC

# Issues completados en el sprint actual
sprint in openSprints() AND status = Done AND project = PROJ
```

## Resumen de sprint

Cuando el usuario pide un resumen del sprint, presenta:
1. Total de issues: X completados / Y en progreso / Z pendientes
2. Issues bloqueados (si los hay) con su razón
3. Issues sin asignar
4. Progreso por tipo (bugs, stories, tasks)

## Buenas prácticas de planificación

- Antes de mover issues a un sprint, verifica que tengan estimación (story points)
- Issues sin descripción o criterios de aceptación deben marcarse como incompletos
- Sugiere dividir issues con más de 8 story points en subtareas
- Mantén el sprint enfocado: máximo 2 semanas de trabajo estimado por el equipo
