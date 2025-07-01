# Issues Cerrados - Servicio Core

## #31: feat(release): release 1.1.0
**Creado:** 2025-07-01T22:31:25+00:00
**Cerrado:** 2025-07-01T22:31:54+00:00

**Milestone:** Emisión de Comprobantes Electrónicos

**Labels:** documentation, feature

## Descripción
Este Pull Request actualiza la versión del proyecto a `1.1.0` y realiza mejoras en la generación de PDFs.

## Cambios Realizados
- [x] Actualización de la versión del proyecto a `1.1.0` en `pom.xml`.
- [x] Actualización del `CHANGELOG.md` con las nuevas características de la versión `1.1.0`.
- [x] Refactorización en `FacturaPdfService.java` para ajustar la estructura de la tabla en la generación de PDFs, eliminando la columna "Código" y modificando el número de columnas de 5 a 4.

## Impacto Potencial
- [ ] La actualización de la versión es un cambio estándar.
- [ ] Los cambios en la generación de PDF afectan directamente el formato de las facturas generadas. Se recomienda una revisión visual de los PDFs.

## Verificación
1.  Asegúrate de tener la rama `30-release-110-and-pdf-generation-improvements` localmente.
2.  Compila y ejecuta la aplicación.
3.  Genera una factura en PDF y verifica que la tabla de artículos tenga 4 columnas y que la columna "Código" ya no esté presente.

## Notas Adicionales
Closes #30


---

## #30: Release 1.1.0 and PDF Generation Improvements
**Creado:** 2025-07-01T22:27:27+00:00
**Cerrado:** 2025-07-01T22:31:55+00:00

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

## #29: feat(release): implementar version 1.0.0
**Creado:** 2025-06-30T21:25:49+00:00
**Cerrado:** 2025-06-30T21:26:33+00:00

**Labels:** documentation, dependencies, feature

## Descripción
Este PR implementa la nueva versión 1.0.0, que incluye actualizaciones de dependencias, mejoras en el servicio de correo electrónico y actualizaciones de documentación. Cierra la issue #28.

## Cambios Realizados
- [x] Actualizadas las versiones de Spring Boot, Kotlin, Spring Cloud, OpenPDF y SpringDoc OpenAPI en `pom.xml`.
- [x] Añadida la dependencia `feign-hc5`.
- [x] Implementada una nueva bandera `testing` en `MakeFacturaService.java` y `bootstrap.yml` para controlar el comportamiento de envío de correos electrónicos con fines de prueba.
- [x] Actualizados `CHANGELOG.md` y `README.md` para reflejar la nueva versión y las dependencias actualizadas.

## Impacto Potencial
- [ ] Las actualizaciones de dependencias podrían introducir cambios menores, pero se han manejado.
- [ ] El servicio de correo electrónico ahora tiene un modo de prueba que puede alterar la entrega de correos.

## Verificación
1. `git checkout 28-dependency-updates-and-email-service-improvements`
2. `mvn clean install`
3. `mvn spring-boot:run`
4. Verificar que la aplicación se inicie correctamente y que la nueva versión se refleje en el README.
5. Probar la funcionalidad de envío de correos electrónicos, tanto en modo normal como en modo de prueba (si está configurado).

## Notas Adicionales
Este PR aborda las tareas descritas en la issue #28.


---

## #28: Dependency Updates and Email Service Improvements
**Creado:** 2025-06-30T19:48:14+00:00
**Cerrado:** 2025-06-30T21:26:34+00:00

**Milestone:** Emisión de Comprobantes Electrónicos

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

## #27: feat(release): implementar release 1.0.1
**Creado:** 2025-05-20T07:40:11+00:00
**Cerrado:** 2025-05-20T07:40:43+00:00

**Milestone:** Migración de reportes

**Labels:** enhancement

BREAKING CHANGE: Nueva estructura de documentación y sistema de correos

- feat(docs): implementar documentación automática con GitHub Pages

- feat(docs): agregar scripts de generación de wiki y documentación

- feat(email): mejorar sistema de correos con manejo específico de direcciones

- feat(pdf): ajustar formato de tablas en facturas

- chore(deps): actualizar Spring Boot a 3.4.5 y springdoc-openapi a 2.8.8

Closes #26

---

## #26: Mejoras en Documentación y Sistema de Correos - Release 1.0.1
**Creado:** 2025-05-20T07:35:01+00:00
**Cerrado:** 2025-05-20T07:40:45+00:00

**Milestone:** Migración de reportes

**Labels:** enhancement

# Mejoras en Documentación y Sistema de Correos - Release 1.0.1

## Descripción
Este release incluye mejoras significativas en la documentación del proyecto y el sistema de correos, junto con actualizaciones de dependencias y ajustes en el formato de facturas PDF.

## Cambios Implementados

### Documentación
- Implementado nuevo workflow de GitHub Actions para documentación automática
- Agregada integración con GitHub Pages
- Creada nueva estructura de documentación usando Jekyll
- Implementados scripts de generación automática de documentación y wiki
- Actualizada la documentación técnica y guías de configuración

### Sistema de Correos
- Mejorado el manejo específico de direcciones de correo
- Implementada validación mejorada de direcciones
- Optimizado el sistema de BCC y reply-to

### Dependencias
- Actualizado Spring Boot a versión 3.4.5
- Actualizado springdoc-openapi a versión 2.8.8

### Facturas PDF
- Ajustado el ancho de columnas en las tablas de facturas (de 12 a 20 para la primera columna)

## Archivos Modificados
- `.github/workflows/pages.yml` (nuevo)
- `CHANGELOG.md`
- `README.md`
- `pom.xml`
- `docs/_config.yml` (nuevo)
- `docs/index.md` (nuevo)
- `scripts/fetch_github_data.py` (nuevo)
- `scripts/generate_docs.py` (nuevo)
- `scripts/generate_wiki.py` (nuevo)
- `src/main/java/eterea/report/api/rest/service/facade/FacturaPdfService.java`

## Impacto
- Mejor mantenibilidad y accesibilidad de la documentación
- Mayor robustez en el sistema de correos
- Mejor experiencia de usuario con las facturas PDF
- Actualización de dependencias para mejor seguridad y rendimiento

## Pruebas Realizadas
- Verificación del workflow de documentación
- Pruebas del sistema de correos con diferentes escenarios
- Validación del formato de facturas PDF
- Pruebas de integración con las nuevas dependencias

## Notas Adicionales
- La documentación se actualiza automáticamente diariamente
- Se requiere configurar los tokens necesarios para el workflow de documentación
- Se recomienda revisar la nueva documentación en GitHub Pages

---

## #25: feat(email): enhance email address handling
**Creado:** 2025-04-06T17:38:04+00:00
**Cerrado:** 2025-04-06T17:39:20+00:00

**Milestone:** Emisión de Comprobantes Electrónicos

**Labels:** enhancement

BREAKING CHANGE: Updated email address handling and BCC configuration

- feat: add specific email address handling

- fix: resolve BCC visibility issues

- fix: improve email address validation

- fix: prevent duplicate addresses in To and BCC

- docs: update email service documentation

- docs: improve configuration examples

- docs: add email handling best practices

- ci: enhance logging for email operations

This commit includes:

- Specific handling for BCC email addresses

- Improved email address validation

- Updated documentation and examples

- Enhanced logging for email operations

Closes #20

---

## #24: Enhance Email System with Specific Address Handling
**Creado:** 2025-04-06T17:28:44+00:00
**Cerrado:** 2025-04-06T17:39:21+00:00

**Milestone:** Emisión de Comprobantes Electrónicos

**Labels:** enhancement

# feat(email): Enhance Email System with Specific Address Handling

## Description
Implementation of specific email address handling in the BCC configuration to prevent visibility issues and improve email privacy.

## Changes Implemented

### Fixes
- Resolved BCC visibility issues in email headers
- Fixed specific email address handling in BCC configuration
- Corrected email recipient handling to prevent duplicate addresses
- Improved null handling in email addresses

### Improvements
- Enhanced BCC handling in email service
- Optimized email address handling with trimming
- Updated email configuration examples
- Enhanced error messages for email failures

### Documentation
- Updated CHANGELOG with specific email handling changes
- Enhanced README with detailed email service information
- Added configuration examples for email settings
- Documented email handling best practices

## Impact
- Improved privacy in email communications
- Better handling of specific email addresses
- Enhanced configuration flexibility
- More comprehensive documentation

## Testing Required
- [ ] Verify BCC functionality with specific email addresses
- [ ] Test email address validation and sanitization
- [ ] Validate configuration changes
- [ ] Check documentation updates

## Notes
- Changes require review of email configurations in all environments
- Documentation updates should be reviewed by the team
- Consider adding more specific email handling cases if needed

/label enhancement, documentation, bug-fix

---

## #23: feat(email): enhance email system and documentation
**Creado:** 2025-04-02T20:17:49+00:00
**Cerrado:** 2025-04-02T20:18:19+00:00

**Milestone:** Emisión de Comprobantes Electrónicos

**Labels:** enhancement

BREAKING CHANGE: Updated email BCC handling and configuration

- feat: add configurable reply-to address

- feat: implement robust email validation

- fix: resolve BCC visibility issues

- fix: improve null handling in email addresses

- fix: enhance error messages for email failures

- docs: add comprehensive email service documentation

- docs: update CHANGELOG with email improvements

- docs: add email configuration examples

- security: add email address validation and sanitization

- perf: optimize email address handling with trimming

- ci: add detailed logging for email operations

This commit includes:

- Improved BCC handling with individual address management

- Enhanced email validation and error handling

- Configurable reply-to address

- Comprehensive documentation updates

- Security improvements for email handling

- Better logging and error reporting

Closes #20

---

## #22: Mejoras en el Sistema de Envío de Correos
**Creado:** 2025-04-02T20:13:21+00:00
**Cerrado:** 2025-04-02T20:18:20+00:00

**Milestone:** Emisión de Comprobantes Electrónicos

**Labels:** enhancement

# feat(email): Mejoras en el Sistema de Envío de Correos

## Descripción
Se han implementado mejoras significativas en el sistema de envío de correos para resolver problemas de visibilidad de BCC y mejorar la gestión de destinatarios.

## Cambios Implementados

### Correcciones
- Resuelto el problema de visibilidad de BCC en los encabezados de correo
- Corregido el manejo de destinatarios para prevenir duplicados
- Mejorado el manejo de direcciones de correo nulas
- Implementada validación y sanitización de direcciones de correo

### Mejoras
- Optimizado el manejo de direcciones de correo con trimming
- Implementado logging detallado para operaciones de correo
- Mejorados los mensajes de error para facilitar el diagnóstico
- Actualizada la documentación del servicio de correo

### Nuevas Características
- Configuración flexible de dirección reply-to
- Validación robusta de direcciones de correo
- Documentación completa del servicio de correo
- Logging detallado para operaciones de correo

## Impacto
- Los correos enviados con BCC ahora mantienen la privacidad de los destinatarios ocultos
- Mejor manejo de errores y validación de correos
- Mayor transparencia en el proceso de envío de correos
- Documentación más clara y completa

## Pruebas Necesarias
- [ ] Verificar que los correos con BCC no muestren los destinatarios ocultos en los encabezados
- [ ] Comprobar que no se dupliquen destinatarios en el campo To
- [ ] Validar el manejo de direcciones de correo nulas
- [ ] Probar la configuración de reply-to
- [ ] Verificar los logs de operaciones de correo

## Notas Adicionales
- Los cambios requieren actualización de la documentación
- Se recomienda revisar la configuración de correo en los diferentes entornos
- Los logs mejorados facilitarán el diagnóstico de problemas

## Referencias
- [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)
- [RFC 5322 - Internet Message Format](https://tools.ietf.org/html/rfc5322)

/label enhancement, documentation, bug-fix

---

## #21: feat(email): enhance email system and documentation
**Creado:** 2025-04-02T17:24:15+00:00
**Cerrado:** 2025-04-02T17:24:44+00:00

**Milestone:** Emisión de Comprobantes Electrónicos

**Labels:** enhancement

BREAKING CHANGE: Updated email BCC handling and configuration

- feat: add configurable reply-to address

- feat: implement robust email validation

- fix: resolve BCC visibility issues

- fix: improve null handling in email addresses

- fix: enhance error messages for email failures

- docs: add comprehensive email service documentation

- docs: update CHANGELOG with email improvements

- docs: add email configuration examples

- security: add email address validation and sanitization

- perf: optimize email address handling with trimming

- ci: add detailed logging for email operations

This commit includes:

- Improved BCC handling with individual address management

- Enhanced email validation and error handling

- Configurable reply-to address

- Comprehensive documentation updates

- Security improvements for email handling

- Better logging and error reporting

Closes #20

---

## #20: Mejoras en el Sistema de Envío de Correos y Documentación
**Creado:** 2025-04-02T17:17:55+00:00
**Cerrado:** 2025-04-02T17:24:46+00:00

**Milestone:** Emisión de Comprobantes Electrónicos

**Labels:** enhancement

# Issue: Mejoras en el Sistema de Envío de Correos y Documentación

## Descripción
Se han implementado mejoras significativas en el sistema de envío de correos y la documentación del proyecto, enfocándose en la seguridad, validación y manejo de errores.

## Cambios Implementados

### Sistema de Correos
- **Corrección de BCC**: Resuelto el problema de visibilidad de direcciones en copia oculta
- **Validación Mejorada**: 
  - Implementada validación robusta de direcciones de correo
  - Agregado sanitizado de direcciones (trim)
  - Mejorado el manejo de valores nulos
- **Configuración Flexible**:
  - Agregada configuración de reply-to address
  - Mejorado el manejo de BCC con gestión individual de direcciones
- **Logging Detallado**:
  - Agregado logging para operaciones de correo
  - Mejorada la trazabilidad de envíos
  - Mensajes de error más descriptivos

### Documentación
- **CHANGELOG**: 
  - Implementado formato Keep a Changelog
  - Documentados todos los cambios recientes
  - Categorización clara de modificaciones
- **README**:
  - Agregada sección específica de Email Service
  - Incluidos ejemplos de configuración
  - Documentadas nuevas propiedades

## Impacto
- Mayor seguridad en el envío de correos
- Mejor experiencia de usuario con mensajes de error claros
- Documentación más completa y mantenible
- Mejor trazabilidad de operaciones

## Pruebas Necesarias
- [ ] Verificar el envío de correos con múltiples destinatarios
- [ ] Validar que las direcciones BCC no sean visibles para los destinatarios principales
- [ ] Probar el manejo de direcciones de correo inválidas
- [ ] Verificar los logs de operaciones de correo
- [ ] Comprobar la configuración de reply-to address
- [ ] Validar el formato del CHANGELOG
- [ ] Revisar la claridad de la documentación

## Notas Adicionales
- Los cambios en el manejo de BCC son críticos para la privacidad de los destinatarios
- La nueva documentación facilita el mantenimiento y la colaboración
- Se mantiene compatibilidad con la configuración existente

## Labels
- enhancement
- security
- documentation
- email
- validation

---

## #19: feat(docs): enhance project documentation and dependencies
**Creado:** 2025-04-02T16:32:07+00:00
**Cerrado:** 2025-04-02T16:32:43+00:00

**Milestone:** Emisión de Comprobantes Electrónicos

**Labels:** enhancement

BREAKING CHANGE: Updated Spring Boot to 3.4.4 and Spring Cloud to 2024.0.1

- docs: add comprehensive README with badges and setup instructions

- docs: add CHANGELOG following Keep a Changelog format

- chore: update dependencies to latest stable versions

- feat: add validation and caching support

- fix: improve null handling in PDF generation

- ci: optimize Maven build command

- perf: optimize variable declarations in PDF service

This commit includes:

- Documentation improvements with detailed setup instructions

- Dependency updates for better security and performance

- Code quality improvements in PDF generation

- CI/CD pipeline optimization

- Added validation and caching capabilities

Closes #18

---

## #18: Actualización de Documentación y Mejoras en el Servicio de Reportes
**Creado:** 2025-04-02T16:29:02+00:00
**Cerrado:** 2025-04-02T16:32:44+00:00

**Milestone:** Emisión de Comprobantes Electrónicos

**Labels:** enhancement

# Issue: Actualización de Documentación y Mejoras en el Servicio de Reportes

## Descripción
Se han realizado varias mejoras y actualizaciones en el servicio de reportes, incluyendo actualización de documentación, mejoras en el código y actualización de dependencias.

## Cambios Principales

### Documentación
- Se ha creado un nuevo CHANGELOG.md siguiendo el formato Keep a Changelog
- Se ha mejorado significativamente el README.md con documentación completa
- Se han agregado badges informativos para Java, Spring Boot y Kotlin

### Dependencias
- Actualizado Spring Boot de 3.4.0 a 3.4.4
- Actualizado Kotlin de 2.1.0 a 2.1.20
- Actualizado Spring Cloud de 2024.0.0 a 2024.0.1
- Actualizado SpringDoc OpenAPI de 2.7.0 a 2.8.6
- Agregado spring-boot-starter-validation
- Agregado Caffeine para caché

### Mejoras en el Código
- Agregadas validaciones de nulidad en FacturaPdfService
- Mejorado el manejo de valores nulos en cálculos
- Optimizada la declaración de variables en la generación de PDF
- Corregido el valor por defecto de discrimina a true
- Agregada validación para reservaId

### CI/CD
- Optimizado el comando de build en maven.yml para usar `-B verify` en lugar de `clean verify install`

## Impacto
- Mejora en la documentación del proyecto
- Mayor estabilidad en la generación de PDFs
- Mejor manejo de casos nulos
- Actualización de dependencias para mejor seguridad y rendimiento

## Pruebas Necesarias
- [ ] Verificar la generación de PDFs con diferentes tipos de datos
- [ ] Probar el manejo de casos nulos
- [ ] Validar la integración con el servicio de caché
- [ ] Verificar la documentación de API con la nueva versión de SpringDoc

## Notas Adicionales
- Los cambios en la documentación mejoran significativamente la experiencia de los desarrolladores
- Las actualizaciones de dependencias mantienen el proyecto al día con las últimas versiones estables
- Las mejoras en el código aumentan la robustez del servicio

## Labels
- documentation
- enhancement
- dependencies
- security

---

## #17: Upgrading versions
**Creado:** 2024-12-05T21:24:52+00:00
**Cerrado:** 2024-12-05T21:25:00+00:00

Sin descripción

---

## #16: Upgrading versions
**Creado:** 2024-12-02T15:07:50+00:00
**Cerrado:** 2024-12-02T15:07:58+00:00

Sin descripción

---

## #15: Upgrading versions
**Creado:** 2024-11-15T08:48:13+00:00
**Cerrado:** 2024-11-15T08:48:20+00:00

Sin descripción

---

## #14: Upgrading versions
**Creado:** 2024-10-13T20:25:08+00:00
**Cerrado:** 2024-10-13T20:25:15+00:00

Sin descripción

---

## #13: Factura Improved
**Creado:** 2024-09-29T21:38:14+00:00
**Cerrado:** 2024-09-29T21:38:23+00:00

Sin descripción

---

## #12: Upgrading versiones
**Creado:** 2024-09-22T10:45:53+00:00
**Cerrado:** 2024-09-22T10:46:01+00:00

Sin descripción

---

## #11: Port changed
**Creado:** 2024-09-11T22:43:25+00:00
**Cerrado:** 2024-09-11T22:43:33+00:00

Sin descripción

---

## #10: Thining Dockerfile
**Creado:** 2024-09-08T17:58:46+00:00
**Cerrado:** 2024-09-08T17:58:53+00:00

Sin descripción

---

## #9: Impresion FE fixed
**Creado:** 2024-09-03T19:53:38+00:00
**Cerrado:** 2024-09-03T19:53:45+00:00

Sin descripción

---

## #8: Upgrade versions
**Creado:** 2024-09-01T00:03:40+00:00
**Cerrado:** 2024-09-01T00:03:49+00:00

Sin descripción

---

## #7: Bootstrap credentials erased
**Creado:** 2024-08-19T13:35:36+00:00
**Cerrado:** 2024-08-19T13:35:44+00:00

Sin descripción

---

## #6: Github Actions improved
**Creado:** 2024-08-13T08:49:28+00:00
**Cerrado:** 2024-08-13T08:49:35+00:00

Sin descripción

---

## #5: Update README.md
**Creado:** 2024-08-13T08:49:12+00:00
**Cerrado:** 2024-08-13T08:49:19+00:00

Sin descripción

---

## #4: Adding factura report
**Creado:** 2024-07-09T11:12:44+00:00
**Cerrado:** 2024-07-09T11:12:51+00:00

Sin descripción

---

## #3: Fixing user & pass mail exposed
**Creado:** 2024-07-07T09:41:25+00:00
**Cerrado:** 2024-07-07T09:41:33+00:00

Sin descripción

---

## #2: Github Actions and Eureka client added
**Creado:** 2024-07-06T20:50:41+00:00
**Cerrado:** 2024-07-06T20:50:46+00:00

Sin descripción

---

## #1: Create maven.yml
**Creado:** 2024-07-06T19:43:02+00:00
**Cerrado:** 2024-07-06T19:43:10+00:00

Sin descripción

---

