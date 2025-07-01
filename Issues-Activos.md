# Issues Activos - Servicio Core

## #30: Release 1.1.0 and PDF Generation Improvements
**Creado:** 2025-07-01T22:27:27+00:00

**Milestone:** Migración de reportes

**Labels:** documentation, feature

Se ha realizado una actualización de la versión del proyecto a `1.1.0`.

**Detalles de los cambios:**

*   **Actualización de Versión:**
    *   El archivo `pom.xml` ha sido actualizado de la versión `0.0.1-SNAPSHOT` a `1.1.0`.
    *   El archivo `CHANGELOG.md` ha sido actualizado para incluir la versión `1.1.0` con las siguientes características:
        *   `feat(release): implementar version 1.0.0`
        *   `feat(release): implementar release 1.0.1`
        *   `feat(email): enhance email address handling`
        *   `feat(email): enhance email system and documentation`
        *   `feat(docs): enhance project documentation and dependencies`

*   **Ajustes en la Generación de PDF:**
    *   Se han realizado modificaciones en `src/main/java/eterea/report/api/rest/service/facade/FacturaPdfService.java`.
    *   Se ha ajustado la estructura de la tabla de 5 a 4 columnas y se ha eliminado la columna "Código" en la generación de facturas en PDF.

**Commits Relevantes:**

*   `9836bf2 - Daniel Quinteros, 25 hours ago : Merge pull request #29 from ETEREA-services/28-dependency-updates-and-email-service-improvements`
*   `50ec164 - dqmdz, 27 hours ago : feat(release): implementar version 1.0.0`
*   `eb615cc - Daniel Quinteros, 6 weeks ago : Merge pull request #27 from ETEREA-services/26-mejoras-en-documentación-y-sistema-de-correos---release-101`
*   `2b354bc - dqmdz, 6 weeks ago : feat(release): implementar release 1.0.1`
*   `5005872 - Daniel Quinteros, 3 months ago : Merge pull request #25 from ETEREA-services/24-enhance-email-system-with-specific-address-handling`


---

