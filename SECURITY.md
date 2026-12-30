# Política de seguridad

## Alcance

Este repositorio contiene un controlador y su UI. El workflow `build.yml` publica la imagen `ghcr.io/slashsre/slashsre-devops-controller` desde la rama `main`: una vulnerabilidad en el código, en las dependencias o en el pipeline puede afectar a quien use esas imágenes.

## Versiones soportadas

Solo se mantiene la rama `main`.

## Cómo reportar una vulnerabilidad

**No abra un issue público.** Use el reporte privado de GitHub:

1. Pestaña **Security** → **Report a vulnerability**
   (https://github.com/slashsre/slashsre-devops-controller/security/advisories/new)
2. Incluya: descripción, archivo afectado, pasos para reproducir e impacto.

Se responderá en un plazo de 7 días hábiles.

## Si encuentra un secreto real en el repositorio

Repórtelo por el canal privado anterior. Aunque se elimine del archivo, sigue en el historial de Git: el secreto debe **rotarse** y después limpiarse del historial.

## Controles activos

| Control | Qué protege |
|---|---|
| Secret scanning + push protection | Bloquea pushes que contienen credenciales conocidas |
| Dependabot (alerts, security updates y version updates) | Mantiene las dependencias al día |
| CodeQL | Análisis estático del código |
| Ruleset `protect-main` | PR obligatorio, sin force-push ni borrado de `main`, historial lineal |
| Aprobación de workflows de forks | Los PRs de contribuidores externos no ejecutan Actions sin revisión |
