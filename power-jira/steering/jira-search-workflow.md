# Workflow: Buscar y consultar issues en Jira

## Cuándo usar este workflow
- El usuario quiere buscar issues por estado, asignado, proyecto o texto libre
- El usuario pregunta por sus tareas pendientes o en progreso
- El usuario quiere ver los detalles de un issue específico (ej. "PROJ-123")

## Herramientas disponibles

**Con atlassian-rovo MCP:**
- Usa las herramientas de búsqueda Jira del servidor remoto
- Siempre usa `maxResults: 10` salvo que se pida más

**Con mcp-atlassian:**
- `jira_search`: búsqueda con JQL
- `jira_get_issue`: obtener detalles de un issue por clave

## Patrones de JQL más útiles

```
# Issues asignados al usuario actual en progreso
assignee = currentUser() AND status = "In Progress" ORDER BY updated DESC

# Issues de un proyecto específico sin resolver
project = PROJ AND resolution = Unresolved ORDER BY priority DESC

# Bugs de alta prioridad
issuetype = Bug AND priority in (High, Highest) AND status != Done

# Issues de un sprint activo
sprint in openSprints() AND project = PROJ

# Issues creados esta semana
created >= -7d AND project = PROJ ORDER BY created DESC
```

## Buenas prácticas

- Siempre limita resultados con `maxResults: 10` por defecto
- Cuando el usuario mencione un issue por clave (ej. "PROJ-123"), usa `jira_get_issue` directamente en lugar de buscar
- Si el usuario no especifica proyecto, pregunta cuál es su proyecto por defecto antes de buscar
- Muestra los resultados en formato tabla: clave | tipo | estado | título | asignado
- Para issues con descripción larga, muestra solo las primeras 3-4 líneas y ofrece ver más
