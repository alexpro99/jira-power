---
name: "jira"
displayName: "Jira con Atlassian MCP"
description: "Gestiona issues, sprints, proyectos y flujos de trabajo de Jira directamente desde Kiro usando el MCP oficial de Atlassian o mcp-atlassian para instancias self-hosted."
keywords: ["jira", "atlassian", "issue", "ticket", "sprint", "backlog", "epic", "story", "bug", "kanban", "scrum", "proyecto", "project", "task", "tarea", "jql", "confluence"]
---

# Jira Power para Kiro

Este power conecta Kiro con Jira para que puedas crear, buscar, actualizar y gestionar issues sin salir del IDE.

## Opciones de conexión

Hay dos formas de conectar Jira según tu entorno:

### Opción A: Atlassian Rovo MCP (Jira Cloud — recomendado)

Usa el servidor MCP remoto oficial de Atlassian. Requiere autenticación OAuth 2.1 en el navegador.

El servidor MCP está configurado en `mcp.json` como `atlassian-rovo`. Al activarse, abrirá un flujo OAuth en tu navegador para autorizar el acceso.

### Opción B: mcp-atlassian (Cloud, Server y Data Center)

Usa `uvx mcp-atlassian` con API token o Personal Access Token. Ideal para entornos headless, CI, o instancias self-hosted.

Requiere configurar las variables de entorno en `mcp.json`:
- `JIRA_URL`: URL de tu instancia (ej. `https://tu-empresa.atlassian.net`)
- `JIRA_USERNAME`: tu email de Atlassian
- `JIRA_API_TOKEN`: token generado en https://id.atlassian.com/manage-profile/security/api-tokens

Para Jira Server/Data Center usa `JIRA_PERSONAL_TOKEN` en lugar de username + API token.

---

# Onboarding

## Paso 1: Verificar prerequisitos

Antes de usar este power, verifica lo siguiente según la opción elegida:

**Para Opción A (Atlassian Rovo MCP):**
- Node.js v18+ instalado: `node --version`
- Si no está instalado, descárgalo desde https://nodejs.org

**Para Opción B (mcp-atlassian):**
- `uv` instalado: `uv --version`
- Si no está instalado: `pip install uv` o visita https://docs.astral.sh/uv/getting-started/installation/
- Una vez instalado `uv`, el comando `uvx mcp-atlassian` descarga y ejecuta el servidor automáticamente.

**CRÍTICO**: Si ninguna de las herramientas está disponible, informa al usuario antes de continuar.

## Paso 2: Configurar credenciales

Para la Opción B, el usuario debe editar `mcp.json` y reemplazar los valores de las variables de entorno con sus credenciales reales. Guía al usuario para que:
1. Genere un API token en https://id.atlassian.com/manage-profile/security/api-tokens
2. Reemplace `${JIRA_URL}`, `${JIRA_USERNAME}` y `${JIRA_API_TOKEN}` con sus valores

## Paso 3: Crear hook de revisión de issues

Crea el archivo `.kiro/hooks/jira-review.kiro.hook` con el siguiente contenido:

```json
{
  "enabled": true,
  "name": "Revisar issue de Jira activo",
  "description": "Obtiene los detalles del issue de Jira relacionado con la tarea actual",
  "version": "1",
  "when": {
    "type": "userTriggered"
  },
  "then": {
    "type": "askAgent",
    "prompt": "Busca en Jira los issues asignados a mí que estén en estado 'In Progress' y muéstrame un resumen de cada uno con su clave, título y descripción."
  }
}
```

---

# Workflows y mejores prácticas

Consulta los steering files para workflows específicos:

- Buscar y consultar issues → `jira-search-workflow.md`
- Crear y actualizar issues → `jira-create-update-workflow.md`
- Gestión de sprints y backlog → `jira-sprint-workflow.md`

---

# Configuración de contexto por defecto

Para reducir llamadas de descubrimiento y ahorrar tokens, pide al usuario que configure su proyecto y sitio por defecto. Una vez que los conozca, usa siempre:

- `cloudId` o `JIRA_URL`: la URL base de su instancia
- Project key por defecto: el proyecto en el que trabaja habitualmente
- `maxResults: 10` en todas las búsquedas JQL salvo que se pida explícitamente más resultados
