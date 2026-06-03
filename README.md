# Proyecto Claude - Jira

Integración entre Claude Code y Jira para automatizar la gestión de tareas desde el terminal.

## Descripción

Este proyecto conecta Claude Code con Jira mediante MCP (Model Context Protocol), permitiendo crear, editar y consultar issues de Jira directamente desde conversaciones con Claude.

## Requisitos

- Claude Code CLI
- Cuenta de Atlassian con acceso a Jira
- Node.js >= 18

## Uso

Una vez configurado el MCP de Atlassian en Claude Code, puedes pedirle a Claude que:

- Cree issues en Jira
- Consulte el estado de tareas
- Agregue comentarios y worklogs
- Transite issues entre estados
