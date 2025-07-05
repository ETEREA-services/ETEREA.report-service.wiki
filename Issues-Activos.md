# Issues Activos - Servicio Core

## #32: feat(docs): Implementación de nuevo pipeline de documentación con Mermaid
**Creado:** 2025-07-05T12:05:59+00:00

**Labels:** documentation, feature, ci

## Descripción

Esta issue rastrea la implementación de un nuevo pipeline de documentación automatizada que utiliza Mermaid para generar diagramas y reemplaza el sistema anterior basado en scripts de Python.

## Cambios Principales

- **Nuevo Pipeline de Documentación (`.github/workflows/generate-docs.yml`):**
  - Se ha añadido un nuevo workflow de GitHub Actions que genera una página de documentación estática.
  - El pipeline instala `mermaid-cli` para convertir archivos `.mmd` a imágenes SVG.
  - Se ha configurado para publicar la documentación en GitHub Pages.

- **Eliminación del Pipeline Antiguo:**
  - Se ha eliminado el pipeline `.github/workflows/pages.yml` y los scripts de Python asociados (`scripts/fetch_github_data.py`, `scripts/generate_docs.py`, `scripts/generate_wiki.py`).

- **Diagramas Mermaid:**
  - Se han añadido diagramas de componentes, de clases y de secuencia en formato Mermaid en el directorio `docs/diagrams/mermaid`.

- **Actualización de Dependencias y Versión:**
  - La versión del proyecto se ha actualizado a `1.2.0` en `pom.xml`, `CHANGELOG.md` y `README.md`.
  - La versión de Java se ha actualizado a 24.

## Commits Relevantes

- `eec559e`
- `fd37db1`
- `9836bf2`
- `50ec164`
- `eb615cc`


---

