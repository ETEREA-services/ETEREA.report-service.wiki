# Issues Activos - Servicio Core

## #28: Dependency Updates and Email Service Improvements
**Creado:** 2025-06-30T19:48:14+00:00

**Labels:** documentation, dependencies, feature

## Dependency Updates and Email Service Improvements

This issue summarizes recent changes in the repository, including dependency updates and enhancements to the email service.

### Changes Identified:

*   **`pom.xml`**:
    *   Updated Spring Boot parent version from `3.4.5` to `3.5.3`.
    *   Updated Kotlin version from `2.1.20` to `2.1.21`.
    *   Updated Spring Cloud version from `2024.0.1` to `2025.0.0`.
    *   Updated OpenPDF version from `2.0.3` to `2.2.3`.
    *   Added `feign-hc5` dependency.
    *   Updated SpringDoc OpenAPI version from `2.8.8` to `2.8.9`.
*   **`src/main/java/eterea/report/api/rest/service/facade/MakeFacturaService.java`**:
    *   Introduced a new `testing` boolean property.
    *   Modified email sending logic to be conditional based on the `testing` flag.
    *   Added a test email address (`daniel.quinterospinto@gmail.com`) for testing purposes when `testing` is enabled.
    *   Conditional BCC handling based on the `testing` flag.
*   **`src/main/resources/bootstrap.yml`**:
    *   Added `app.testing: false` property to control the new testing mode in the email service.
*   **`CHANGELOG.md`**:
    *   Updated to version `1.0.0` with new feature entries related to release, email handling, and documentation.
*   **`README.md`**:
    *   Updated Spring Boot and Kotlin versions in the badges.
    *   Added a new version badge (`1.0.0`).

### Relevant Commits:

*   `eb615cc` - Merge pull request #27 from ETEREA-services/26-mejoras-en-documentación-y-sistema-de-correos---release-101
*   `2b354bc` - feat(release): implementar release 1.0.1
*   `5005872` - Merge pull request #25 from ETEREA-services/24-enhance-email-system-with-specific-address-handling
*   `a5f70a7` - feat(email): enhance email address handling
*   `60ba4b8` - Merge pull request #23 from ETEREA-services/22-mejoras-en-el-sistema-de-envío-de-correos

### Labels:
*   `dependencies`
*   `feature`
*   `documentation`


---

