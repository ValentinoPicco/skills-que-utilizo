---
name: autocommit-workflow
description: Automatiza el proceso de creación de commits. Cuando el usuario dice "autocommit", el agente analiza los cambios, propone commits siguiendo el estándar de Conventional Commits, y espera aprobación para ejecutarlos.
---

# Autocommit Workflow

Este skill dota al agente de un flujo de trabajo interactivo para automatizar la creación de commits en Git. Está diseñado para funcionar en cualquier repositorio y workspace.

## Cuándo usar este skill

- Cuando el usuario escribe el comando o palabra clave **"autocommit"**.
- Cuando el usuario pide "hazme los commits", "crea commits para esto", etc.

## Flujo de Trabajo Obligatorio (Instrucciones para el Agente)

Cuando se active este skill, debes seguir estrictamente los siguientes pasos:

### 1. Análisis de los cambios
Ejecuta comandos de Git para ver el estado actual del repositorio:
- `git status` para ver qué archivos están modificados, añadidos o eliminados.
- `git diff` (y `git diff --cached`) si necesitas ver el contenido exacto de los cambios para entender el contexto.

### 2. Propuesta de Commits
Basado en los cambios, elabora un plan de commits lógicos.
- Agrupa los archivos por funcionalidad o propósito (ej. todos los cambios de UI juntos, cambios de base de datos juntos).
- Escribe los mensajes utilizando el estándar **Conventional Commits** (`feat:`, `fix:`, `chore:`, `refactor:`, etc.).
- Los mensajes deben estar en **Español** (a menos que el usuario indique lo contrario).

### 3. Presentación al Usuario
Muéstrale al usuario tu propuesta en formato Markdown.
Ejemplo:
**Commit 1**
- Archivos: `src/auth.ts`, `src/user.ts`
- Mensaje: `feat: implementar autenticación de usuarios`

**Detente aquí y pregunta explícitamente:** "¿Estás de acuerdo con estos commits? Si aceptas, los ejecutaré."

### 4. Ejecución (Solo tras aprobación)
Si el usuario acepta o dice "ok / dale / sí", ejecuta los comandos en la terminal usando tu herramienta de comandos.
- Haz los `git add <archivos>` específicos para cada commit.
- Haz el `git commit -m "<mensaje>"` correspondiente.
- Si fallan los comandos, informa al usuario y detente.

Nunca ejecutes los commits sin que el usuario haya dado el OK final en el paso 3.
