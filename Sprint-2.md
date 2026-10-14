# Sprint 2 – MVP V2

**Proyecto:** Hotel Lindomar – sistema de gestión de reservas y operación hotelera
**Repositorio:** [AlysonHenao/HOTELE_PI2_LINDOMAR](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR)
**Versión evaluada:** [`main` – commit f88be96](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/tree/f88be968e19c117b477337edee507d394b94fc8f)

## Contenido

1. [Objetivo del Sprint](#1-objetivo-del-sprint)
2. [Desarrollo del MVP V2](#2-desarrollo-del-mvp-v2)
3. [Actualización de documentos anteriores](#3-actualización-de-documentos-anteriores)
4. [Backlog y cierre del Sprint](#4-backlog-y-cierre-del-sprint)
5. [Ceremonias y evidencias](#5-ceremonias-y-evidencias)
6. [Caso de negocio – Versión 2](#6-caso-de-negocio--versión-2)
7. [Casos de prueba diseñados y ejecutados](#7-casos-de-prueba-diseñados-y-ejecutados)
8. [Pruebas automáticas de software](#8-pruebas-automáticas-de-software)
9. [Protocolo de pruebas de usabilidad](#9-protocolo-de-pruebas-de-usabilidad)
10. [Sustentación](#10-sustentación)
11. [Deuda y pendientes del Sprint](#11-deuda-y-pendientes-del-sprint)
12. [Anexo: escenarios de regresión del Bug #59](#12-anexo-escenarios-de-regresión-del-bug-59)

---

## 1. Objetivo del Sprint

> **Sprint Goal:** mejorar la gestión de reservas, los permisos y la operación del personal del Hotel Lindomar, con reglas de negocio verificadas mediante pruebas automáticas y un protocolo de usabilidad listo para ejecutarse en el Sprint 3.

| Entregable | Dónde está |
|---|---|
| Producto de software con la funcionalidad del Sprint | [Sección 2](#2-desarrollo-del-mvp-v2) |
| Actualización de documentos anteriores | [Sección 3](#3-actualización-de-documentos-anteriores) |
| Backlog actualizado y cierre del Sprint | [Sección 4](#4-backlog-y-cierre-del-sprint) |
| Evidencias de ceremonias | [Sección 5](#5-ceremonias-y-evidencias) |
| Caso de negocio V2 | [Sección 6](#6-caso-de-negocio--versión-2) |
| Casos de prueba | [Sección 7](#7-casos-de-prueba-diseñados-y-ejecutados) |
| Pruebas automáticas | [Sección 8](#8-pruebas-automáticas-de-software) |
| Protocolo de usabilidad | [Sección 9](#9-protocolo-de-pruebas-de-usabilidad) |
| Sustentación | [Sección 10](#10-sustentación) |

---

## 2. Desarrollo del MVP V2

### 2.1. Funcionalidad del Sprint

| Historia | Funcionalidad implementada | Issue | Estado |
|---|---|---|---|
| HU-06 | Detalle de habitación antes de reservar: características, comodidades, foto configurable, disponibilidad y total según fechas | [#6](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/6) | Cerrado |
| HU-11 | Cancelación según política, historial, liberación de fechas y registro de reembolso | [#11](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/11) | Cerrado |
| HU-24 | Asignación de roles, verificación de permisos y revocación de sesiones tras un cambio real de rol | [#24](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/24) | Cerrado |
| HU-25 | Asignación de tareas a empleados con validación de datos | [#25](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/25) | Cerrado |
| HU-26 | Consulta por el empleado de sus propias tareas asignadas | [#26](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/26) | Cerrado |
| HU-27 | Inicio de tareas pendientes y protección de las transiciones de estado | [#27](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/27) | Cerrado |
| HU-28 | Finalización de tareas propias en progreso, con fecha de cierre y foto opcional | [#28](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/28) | Cerrado |
| HU-34 | Indicadores de estado de habitaciones y porcentaje de ocupación (incluye inventario vacío) | [#34](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/34) | Cerrado |
| Bug #59 | Rechazo del retiro de servicio de una habitación con reservas activas | [#59](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/59) | Cerrado |

Además, el sistema conserva la creación automática de tareas de preparación de habitación al reservar y de tareas de limpieza cuando una habitación queda vacía. Este comportamiento no hace parte de las historias comprometidas en este Sprint.

### 2.2. Reglas de negocio implementadas

- **Cancelación:** se permite hasta las 13:00 del día de llegada (dos horas antes del check-in de las 15:00), zona horaria `America/Bogota`. Es una regla de prototipo pendiente de aprobación del cliente.
- **Reembolso:** es un registro financiero interno por el valor original de la reserva. No hay integración con pasarela de pagos.
- **Roles:** un cambio real de rol revoca las sesiones anteriores del usuario. Un administrador no puede cambiar su propio rol.
- **Habitaciones (Bug #59):** si una reserva `CONFIRMED` o `CHECKED_IN` tiene check-out posterior a hoy, la habitación no puede pasar a `MAINTENANCE` ni `OUT_OF_SERVICE`, ni por PATCH ni por PUT (HTTP 409).
- **Tareas:** el flujo es `PENDING → IN_PROGRESS → DONE`. El rol y la propiedad de la tarea se validan en el servidor.

### 2.3. Integración y ejecución

El código del Sprint se integró en `main` mediante [PR #74](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/pull/74) y [PR #75](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/pull/75).

Para levantar el sistema, desde la raíz del repositorio y con Docker instalado:

    docker compose up --build -d --wait
    docker compose ps

- Frontend: `http://localhost:3000`
- API: `http://localhost:8080`

Los prerrequisitos y las cuentas de demostración están en el README del repositorio.

### 2.4. Evidencia visual del MVP

#### MVP-E01 – HU-06: detalle de habitación
Muestra el mensaje que aparece cuando la habitación no tiene foto configurada.

<p align="center"><img src="https://raw.githubusercontent.com/AlysonHenao/HOTELE_PI2_LINDOMAR/f88be968e19c117b477337edee507d394b94fc8f/output/playwright/hu06-detalle.png" alt="MVP-E01 - HU-06 - Detalle de habitación" width="900"></p>

#### MVP-E02 – HU-11: reserva cancelada conservada en el historial
Muestra el estado visible de la reserva; el registro financiero se verifica en las pruebas de backend.

<p align="center"><img src="https://raw.githubusercontent.com/AlysonHenao/HOTELE_PI2_LINDOMAR/f88be968e19c117b477337edee507d394b94fc8f/output/playwright/hu11-cancelada.png" alt="MVP-E02 - HU-11 - Reserva cancelada" width="900"></p>

#### MVP-E03 – HU-24: roles y permisos
La autorización se verifica en el servidor mediante pruebas de integración; la captura solo muestra la interfaz.

<p align="center"><img src="https://raw.githubusercontent.com/AlysonHenao/HOTELE_PI2_LINDOMAR/f88be968e19c117b477337edee507d394b94fc8f/output/playwright/hu24-roles.png" alt="MVP-E03 - HU-24 - Roles y permisos" width="900"></p>

---

## 3. Actualización de documentos anteriores

| Documento | Actualización | Criterio de finalización |
|---|---|---|
| Sprint 0: alcance y limitaciones | Actualizar las limitaciones sobre contraseñas, autorización y reservas, indicando a partir de qué versión se resolvieron | Conservar el contexto histórico y distinguir el avance por versión |
| Sprint 1: CP-19 | Mantener el resultado fallido original y enlazar la re-ejecución del Sprint 2 | No sobrescribir el hallazgo histórico |
| Documentación de HU-06 | Corregir la asociación errónea entre #59 y las fotografías | #59 corresponde a HU-18 / CA-02 / CP-19 |
| Estrategia de pruebas automáticas en la Wiki | Ajustar lo referente a JaCoCo, rendimiento y bloqueo de merge | Dejar solo configuración y resultados verificables |
| Caso de negocio V1 | Usarlo como línea base de la V2 | No presentar cifras de mercado históricas como datos actualizados sin verificar su fuente |

---

## 4. Backlog y cierre del Sprint

### 4.1. Estado de los ítems

Al momento de la revisión, 12 issues tenían la etiqueta Sprint 2: **10 cerrados y 2 abiertos**.

| Ítem técnico | Estado en GitHub | Situación |
|---|---|---|
| TT-03 / #70 | Abierto | Existe CI para PRs hacia `main`; falta configurar JaCoCo en `pom.xml` y verificar el *required check* |
| TT-04 / #71 | Cerrado | Ejecución local aprobada: Checkstyle, Spotless, ESLint y Prettier |
| TT-05 / #72 | Abierto | Rediseño completo, adaptación móvil y accesibilidad requieren su propia aceptación |
| Ocho historias del Sprint y #59 | Cerrados | Cierre del issue; la aceptación del cliente se registra aparte |
| Suite QA adicional de 64 escenarios | Preparada localmente | Pendiente de integrar a `main` |

### 4.2. Acciones para el cierre formal

1. Resolver o replanificar #70 y #72, con justificación.
2. Integrar a `main` las pruebas locales que se entregarán.
3. Actualizar el tablero del proyecto (estado e iteración).
4. Registrar la aceptación del cliente.
5. Cerrar formalmente el Sprint.

---

## 5. Ceremonias y evidencias

Los reportes de avance están en la página [Weekly](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/wiki/Weekly).

| Ceremonia | Fecha | Asistentes | Evidencia (acta / grabación / foto) | Estado |
|---|---|---|---|---|
| Sprint Planning | _por completar_ | _por completar_ | _enlace pendiente_ | Pendiente |
| Seguimiento / Weekly | Ver [Weekly](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/wiki/Weekly) | _por completar_ | Enlazar la evidencia de cada reunión | Parcial |
| Sprint Review (cliente) | _por completar_ | _por completar_ | _enlace pendiente_ | Pendiente |
| Retrospectiva | _por completar_ | _por completar_ | _enlace pendiente_ | Pendiente |

### Plantilla de acta

| Campo | Contenido |
|---|---|
| Ceremonia | |
| Fecha | |
| Asistentes | |
| Evidencia | |
| Decisiones | |
| Acciones | |
| Responsable | |
| Fecha de seguimiento | |

---

## 6. Caso de negocio – Versión 2

Esta versión actualiza de forma cualitativa el [caso de negocio del Sprint 1](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/wiki/Sprint-1) con base en el producto construido. Está pendiente de validación por el equipo y el cliente.

### 6.1. Problema y beneficiarios

Lindomar busca centralizar las reservas, la disponibilidad y las tareas internas, que antes se coordinaban en herramientas separadas.

- **Huéspedes:** consultan habitaciones, reservan y gestionan sus reservas.
- **Administradores:** gestionan información operativa, permisos, asignaciones y ocupación.
- **Empleados:** identifican su trabajo asignado y reportan avance y finalización.

El segmento de hoteles independientes de 20 a 40 habitaciones se mantiene como supuesto del proyecto.

### 6.2. Evolución de la propuesta de valor

| Mejora del MVP V2 | Necesidad | Beneficio esperado (aún no medido con usuarios reales) |
|---|---|---|
| Detalle de habitación y disponibilidad por fechas | Decidir la reserva con información completa | Menor incertidumbre al elegir habitación |
| Cancelación con historial y reglas | Gestionar cambios de planes | Reservas más claras y trazables |
| Roles y revocación de sesiones | Definir responsabilidades | Menor exposición a operaciones no autorizadas |
| Tareas asignadas y estados de avance | Coordinar la operación diaria | Mejor seguimiento de responsabilidades |
| Ocupación por estado de habitación | Entender el inventario | Mejor apoyo a decisiones operativas |
| Protección del Bug #59 | Evitar una reserva confirmada en una habitación retirada del servicio | Mayor coherencia entre reservas y operación |

### 6.3. Viabilidad, riesgos y validaciones pendientes

**Solución actual:** aplicación web, API en Spring Boot, PostgreSQL en despliegue y H2 en las pruebas automáticas locales.

| Aspecto | Información por reunir |
|---|---|
| Costos | Desarrollo, infraestructura, mantenimiento, capacitación y soporte, con fuentes y periodo |
| Beneficios | Tiempos y errores de referencia y una medición posterior |
| Modelo comercial | Definir si es solución interna, producto con licencia o servicio, y su financiación |
| Validación con el cliente | Registrar la retroalimentación y las decisiones de la Review |
| Riesgos | Adopción, integridad de datos, operación en producción, copias de seguridad y control de acceso |
| Decisión | Continuar, ajustar o cambiar el alcance según la evidencia |

Esta versión no incluye estimaciones de ingresos, precios, ROI ni estadísticas nuevas; esos datos se agregarán cuando existan fuentes.

---

## 7. Casos de prueba diseñados y ejecutados

**Ejecución registrada:** 14 de octubre de 2026, sobre la versión base indicada más la extensión local del Bug #59.

Los códigos `CP-S2-W-*` organizan los casos de este Sprint y se vinculan a las pruebas automatizadas que los ejecutan. Los pasos y aserciones completos están en el código fuente de las pruebas.

| Caso | Historia / regla | Pasos y resultado esperado | Resultado y prueba que lo ejecuta |
|---|---|---|---|
| CP-S2-W-01 | HU-06, detalle | Consultar una habitación con fechas válidas; obtener características, noches, total y disponibilidad | **Aprobado:** `roomDetailsContainCurrentInformationAndPeriodPrice` |
| CP-S2-W-02 | HU-06, alterno | Consultar con fechas inválidas o habitación inexistente; rechazo 400/404 | **Aprobado:** `missingRoomAndInvalidDatesHaveExplicitErrors` |
| CP-S2-W-03 | HU-11, cancelación | Cancelar dentro del plazo; conservar historial, liberar fechas y registrar un reembolso por el valor original | **Aprobado:** `cancellationReleasesDatesPreservesHistoryAndRefundsOriginalAmountOnce` |
| CP-S2-W-04 | HU-11, alterno | Intentar cancelar una estadía iniciada o completada; rechazo sin reembolso | **Aprobado:** `startedAndCompletedStaysCannotBeCancelledEvenByAdmin` |
| CP-S2-W-05 | HU-24, roles | Cambiar un rol como administrador y verificar la revocación de sesiones anteriores | **Aprobado:** `adminCanAssignRolesAndAllOldSessionsAreRevoked` |
| CP-S2-W-06 | HU-24, alterno | Intentar cambiar el propio rol o usar roles inválidos; rechazo | **Aprobado:** `roleValidationProtectsSelfAndRejectsUnknownRolesOrUsers` |
| CP-S2-W-07 | HU-25 | Asignar una tarea válida a un empleado; queda `PENDING` | **Aprobado:** `adminAssignsOnlyValidTasksToEmployees` |
| CP-S2-W-08 | HU-25, alterno | Asignar a un rol o empleado inválido, o enviar datos inválidos; rechazo | **Aprobado:** `taskAssignmentRejectsWrongRoleUnknownEmployeeAndInvalidFields` |
| CP-S2-W-09 | HU-26 | Consultar tareas propias; incluir las propias, excluir las ajenas y negar acceso a huéspedes | **Aprobado:** `employeeViewsOnlyOwnAssignedTasks` (varios escenarios en un método) |
| CP-S2-W-10 | HU-27 | Iniciar tarea propia; impedir saltos o reversas de estado y cambios en tareas ajenas | **Aprobado:** `employeeCanStartOwnPendingTaskButCannotSkipOrReverseTheWorkflow` (varios escenarios en un método) |
| CP-S2-W-11 | HU-28 | Finalizar tarea propia en progreso; impedir finalizar tareas pendientes, ajenas o ya finalizadas | **Aprobado:** `employeeCompletesOnlyAnOwnInProgressTaskAndCannotCompleteItTwice` (varios escenarios en un método) |
| CP-S2-W-12 | HU-34 | Consultar los cinco estados de habitación y la ocupación calculada | **Aprobado:** `dashboardReportsEveryRoomStateAndTheOccupancyRate` |
| CP-S2-W-13 | HU-34, alterno | Consultar el tablero sin habitaciones; ocupación cero | **Aprobado:** `dashboardUsesZeroOccupancyWhenThereAreNoRooms` |
| CP-19 | HU-18 / CA-02 / #59 | Intentar retirar del servicio una habitación con reserva activa y luego consultar la reserva | **Aprobado localmente:** ver QA-E01 a QA-E03 |

Ubicación de las pruebas: los métodos de detalle, cancelación y roles están en `Sprint2IntegrationTest`; los de tareas y tablero, en `StaffSprint2IntegrationTest`.

### 7.1. Antecedente del Bug #59

En el Sprint 1, el caso CP-19 detectó una inconsistencia: un administrador podía marcar una habitación como no disponible mientras la reserva del huésped seguía confirmada. El resultado fallido original se conserva en la página del Sprint 1.

La versión base de este Sprint ya incluía la corrección. En el Sprint 2 la verificamos y agregamos 64 escenarios locales de regresión.

**HU-18 / CA-02:** dada una habitación con una reserva activa, el intento de dejarla no disponible debe evitar un estado inconsistente o manejar claramente la reserva afectada. La solución implementada rechaza el cambio de la habitación.

### 7.2. Evidencia actual de CP-19

#### QA-E01 – Intento de mantenimiento rechazado
**Precondiciones:** habitación QA59 disponible con una reserva confirmada del 20 al 22 de octubre de 2026.
**Acción:** el administrador intenta pasar la habitación a Mantenimiento.
**Resultado:** HTTP 409; QA59 sigue Disponible.

<p align="center"><img src="https://github.com/user-attachments/assets/f509f9d2-688e-4072-9dab-964eb62aeb7f" alt="QA-E01 - CP-19 - Mantenimiento rechazado" width="900"></p>

#### QA-E02 – Intento de fuera de servicio rechazado
**Acción:** el administrador intenta pasar la misma habitación a Fuera de servicio.
**Resultado:** HTTP 409; se conserva el estado anterior. El mismo estado final visible en ambas capturas corresponde a dos intentos rechazados distintos.

<p align="center"><img src="https://github.com/user-attachments/assets/21618172-f9a2-4fef-9bc3-9b1c6cb2725c" alt="QA-E02 - CP-19 - Fuera de servicio rechazado" width="900"></p>

#### QA-E03 – Reserva del huésped conservada
**Acción:** tras los dos intentos rechazados, el huésped abre Mis reservas.
**Resultado:** la reserva sigue confirmada y es coherente con una habitación que no salió del servicio.

<p align="center"><img src="https://github.com/user-attachments/assets/4b0d7c17-939a-46f5-9bdb-d854e6e5008e" alt="QA-E03 - CP-19 - Reserva conservada" width="900"></p>

Mensaje mostrado por la interfaz:

> La habitación tiene reservas activas. Reubica o cancela las reservas antes de retirarla del servicio.

### 7.3. Resumen de ejecución de CP-19

| Verificación | Respuesta HTTP | Estado final de la habitación | Estado final de la reserva | Resultado |
|---|---|---|---|---|
| Intento de MAINTENANCE | 409 | AVAILABLE | CONFIRMED | **Aprobado** |
| Intento de OUT_OF_SERVICE | 409 | AVAILABLE | CONFIRMED | **Aprobado** |
| Consulta de Mis reservas | Consulta exitosa | AVAILABLE (verificado por API) | CONFIRMED | **Aprobado** |

Los datos de prueba se prepararon por API en una base de datos local aislada, y el flujo de interfaz se ejecutó con Playwright.

---

## 8. Pruebas automáticas de software

### 8.1. Estrategia

| Funcionalidad | Tipo de prueba | Justificación |
|---|---|---|
| HU-06: detalle y disponibilidad | Integración parametrizada | Verifica API, datos de la habitación, cálculos y estados operativos |
| HU-11: cancelación y plazo | Integración y unitarias | Verifica persistencia y reembolso, y los límites de tiempo con un reloj fijo |
| HU-24: roles y sesiones | Integración | Verifica permisos reales del servidor y revocación de sesiones |
| HU-25 a HU-28: flujo de tareas | Integración | Verifica asignación, propiedad y transiciones sobre datos persistidos |
| HU-34: ocupación | Integración | Compara estados y cálculo, incluido el inventario vacío |
| HU-18 / #59 | Integración, parametrización y concurrencia | Verifica ambos endpoints, estados, periodos, aislamiento y conflictos simultáneos |
| Flujo de interfaz de CP-19 | E2E con Playwright | Verifica el mensaje visible y la consulta posterior del huésped |

La autorización se valida en el servidor mediante llamadas a `requireUser`. No se usan pruebas de rendimiento en este Sprint.

### 8.2. Camino feliz y flujo alterno por funcionalidad

HU-06, HU-11, HU-24, HU-25 y HU-34 tienen métodos separados para el camino feliz y para el flujo alterno.

HU-26, HU-27 y HU-28 verifican ambos tipos de escenario dentro de un único método por historia. **Pendiente:** separarlos en pruebas independientes (una de camino feliz y otra de flujo alterno por historia), ejecutarlos y documentarlos.

### 8.3. Resultados de la ejecución local

| Suite | Invocaciones | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| Sprint1IntegrationTest | 37 | 0 | 0 | 0 |
| Sprint2IntegrationTest | 33 | 0 | 0 | 0 |
| StaffSprint2IntegrationTest | 7 | 0 | 0 | 0 |
| CancellationPolicyTest | 4 | 0 | 0 | 0 |
| HotelStoriesIntegrationTest | 2 | 0 | 0 | 0 |
| Bug59RegressionTest (extensión local) | 64 | 0 | 0 | 0 |
| **Total local** | **147** | **0** | **0** | **0** |

Las 147 invocaciones son **83** de las suites que ya están en `main` más **64** escenarios nuevos del Bug #59 que aún solo existen en local. No son pruebas manuales ni una ejecución de CI con la extensión integrada.

### 8.4. Cobertura de regresión del Bug #59

| Grupo | Escenarios | Resultado |
|---|---:|---|
| Reservas activas: 2 endpoints, 2 estados destino, 2 estados de reserva y 3 periodos | 24 | 24 aprobados |
| Condiciones sin conflicto: 2 endpoints, 2 estados destino y 7 condiciones | 28 | 28 aprobados |
| Reserva activa de otra habitación | 4 | 4 aprobados |
| Una reserva activa entre reservas inactivas | 4 | 4 aprobados |
| Creación de reserva concurrente con cambio de estado | 4 | 4 aprobados |
| **Total** | **64** | **64 aprobados** |

Las siete condiciones sin conflicto son:

1. Sin reservas.
2. Reserva futura cancelada.
3. Reserva futura completada.
4. Reserva confirmada en el pasado.
5. Reserva confirmada con check-out hoy.
6. Reserva en check-in con fechas pasadas.
7. Reserva en check-in con check-out hoy.

Las pruebas usan un reloj fijo (10 de junio de 2030); esa fecha es sintética. Un check-out en la fecha actual no bloquea el cambio, porque la regla compara `check-out > hoy`.

### 8.5. Evidencia de ejecución y límites

Los archivos XML de Surefire, los logs de Maven y los logs del frontend forman el paquete de evidencia.

| Evidencia | Contenido |
|---|---|
| QA-E01 / QA-E02 / QA-E03 | Capturas de CP-19 |
| CP19-navegador.json | Respuestas HTTP y estados finales de habitación y reserva |
| TEST-co.lindomar.Bug59RegressionTest.xml | Resultados de los 64 escenarios nuevos |
| Otros TEST-*.xml | Resultados de las 83 invocaciones existentes |
| backend-verify.log | Ejecución de Maven, pruebas, Spotless y Checkstyle |
| frontend-lint.log | ESLint y Prettier |
| frontend-build.log | Build del frontend |

Verificaciones locales aprobadas: `mvn verify`, Spotless, Checkstyle, `npm run lint` y `npm run build`.

**Límites conocidos:**

- H2 en modo PostgreSQL no equivale a ejecutar sobre PostgreSQL real.
- Aún no se mide el porcentaje de cobertura.
- Los cuatro escenarios concurrentes no son una prueba de estrés.

### 8.6. CI, calidad y extras

El [workflow versionado](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/blob/f88be968e19c117b477337edee507d394b94fc8f/.github/workflows/ci.yml) ejecuta backend, frontend y build de imágenes Docker en los PRs hacia `main`. En la [ejecución revisada](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/actions/runs/38580167558) los tres jobs terminaron exitosamente.

| Extra | Estado |
|---|---|
| Análisis estático | Configurado; ejecución local aprobada |
| Pruebas en cada PR | Configuradas para PRs hacia `main` |
| Bloqueo de merge si fallan las pruebas | **Pendiente de verificar:** revisar branch protection / rulesets y permisos |
| JaCoCo | **Pendiente:** el workflow sube un artefacto, pero `pom.xml` no configura el plugin |
| Cobertura | **Pendiente:** sin porcentaje ni umbral definidos |

### 8.7. Cómo reproducir las pruebas

Desde `backend`, con Java 21 y Maven:

    mvn --batch-mode --no-transfer-progress verify

Para ejecutar la suite local del Bug #59 (después de agregar `Bug59RegressionTest.java` en `backend/src/test/java/co/lindomar/`):

    mvn --batch-mode --no-transfer-progress -Dtest=Bug59RegressionTest test

Desde `frontend`:

    npm ci
    npm run lint
    npm run build

---

## 9. Protocolo de pruebas de usabilidad

En este Sprint planeamos las pruebas; se ejecutarán en el Sprint 3. Aún no hay participantes reclutados ni resultados.

### 9.1. Objetivo

Evaluar si huéspedes, empleados y administradores:

- Entienden la navegación.
- Completan sus tareas principales.
- Interpretan los estados de reservas, habitaciones y tareas.
- Entienden los mensajes de validación y de conflicto.

### 9.2. Formato y participantes

**Formato:** sesiones moderadas, presenciales o remotas, con la misma versión de la aplicación y datos de prueba equivalentes. **Duración:** 20 a 30 minutos por sesión.

| Perfil | Participantes |
|---|---:|
| Huéspedes | 5 |
| Empleados | 5 |
| Administradores | 5 |
| **Total** | **15** |

Los participantes deben tener experiencia representativa de su rol. La muestra es exploratoria, no estadísticamente representativa.

**Por definir:** reclutamiento, fechas de sesión, moderador, observador, lugar o plataforma, y condiciones de grabación.

### 9.3. Tareas, hipótesis, preguntas y criterios

Los umbrales son metas que nos proponemos para el Sprint 3.

| ID / Perfil | Hipótesis | Tarea del participante | Pregunta de investigación | Criterio de evaluación |
|---|---|---|---|---|
| U01 / huésped | El detalle previo ayuda a decidir y completar una reserva | Encuentra una habitación para las fechas y necesidades dadas, revisa lo que ofrece y resérvala | ¿Se entienden características, disponibilidad y total antes de confirmar? | 5 de 5 completan sin ayuda; hasta 3 minutos |
| U02 / huésped | Una política visible ayuda a entender si se puede cancelar | Tus planes cambiaron: revisa tu próxima reserva y determina si puedes cancelarla; hazlo si es posible | ¿Se entienden el plazo y el estado final? | Al menos 4 de 5 completan y explican el resultado; hasta 2 minutos |
| U03 / empleado | Una lista de tareas propias facilita encontrarlas y actualizarlas | Encuentra la actividad que debes realizar, reporta que la iniciaste y registra su finalización | ¿Se distinguen los estados pendiente, en progreso y finalizada? | Al menos 4 de 5 completan sin ayuda; encuentran la tarea en máximo 3 clics (sin contar el inicio de sesión) |
| U04 / administrador | El formulario de tareas permite asignar responsabilidades sin confusión | Asigna una inspección a un empleado para una fecha dada | ¿Se entienden responsable, fecha límite y resultado de la asignación? | Al menos 4 de 5 guardan la tarea con datos correctos; hasta 3 minutos |
| U05 / administrador | Los indicadores distinguen ocupación de bloqueos operativos | Describe cuántas habitaciones están ocupadas y cuáles no se pueden ofrecer | ¿Se distinguen los estados ocupada, reservada y fuera de servicio? | Al menos 4 de 5 interpretan correctamente; hasta 1 minuto |
| U06 / administrador | El mensaje del #59 explica el bloqueo sin inducir una acción incorrecta | Necesitas retirar del servicio una habitación con reserva activa: intenta el cambio y explica qué pasó | ¿Se entienden el motivo del rechazo y qué debe revisarse? | Al menos 4 de 5 explican el conflicto; ningún cambio inconsistente |

Con cinco huéspedes, un 90 % en U01 exige 5 éxitos de 5; 4 de 5 no se redondea a 90 %. Cuando sea posible, el orden de las tareas dentro de cada perfil se alternará para reducir el efecto de aprendizaje.

### 9.4. Guion de la sesión

1. Explicar el propósito: se evalúa el sistema, no a la persona.
2. Obtener autorización informada para participar y, por separado, para grabar.
3. Usar cuentas y datos sintéticos.
4. Preguntar por la experiencia previa con reservas o con las tareas del rol.
5. Leer cada escenario sin nombrar botones ni guiar la solución.
6. Iniciar el cronómetro.
7. Registrar acciones, errores y dudas.
8. Anotar cualquier ayuda y clasificar el resultado como asistido.
9. Tras cada tarea preguntar:
   - «¿Qué esperaba que pasara?»
   - «¿Qué le generó duda?»
   - «¿Cómo interpreta este resultado?»
10. Recoger la facilidad percibida en escala de 1 a 5 y una sugerencia de mejora.
11. Cerrar, agradecer y registrar observaciones sin datos personales innecesarios.

La escala de facilidad de 1 a 5 es propia; no corresponde a la escala SUS.

### 9.5. Métricas

    Tasa de éxito sin ayuda = tareas completadas correctamente sin ayuda / intentos válidos × 100

También se registrarán:

- Tiempo por tarea.
- Clics de navegación definidos.
- Errores.
- Ayudas recibidas.
- Comprensión de estados.
- Facilidad percibida.

Cada intento se clasifica como *no completado*, *completado con ayuda* o *completado sin ayuda*. No se excluirán fallos para mejorar la tasa de éxito.

### 9.6. Plantilla de recolección de datos

| Participante (anónimo) | Perfil | Tarea | Resultado | Tiempo | Clics | Errores / Ayuda | Comprensión | Facilidad 1–5 | Observaciones |
|---|---|---|---|---|---|---|---|---|---|
| _Se completa en el Sprint 3_ | | | | | | | | | |

### 9.7. Análisis previsto

1. Analizar resultados por perfil y tarea.
2. Compararlos con los criterios propuestos.
3. Clasificar cada hipótesis como confirmada, no confirmada o no concluyente.
4. Priorizar hallazgos por impacto y frecuencia.
5. Proponer cambios ligados a lo observado.
6. Registrar las limitaciones de la muestra y de las condiciones de las sesiones.

---

## 10. Sustentación

### 10.1. Para el cliente (Sprint Review)

1. Objetivo del Sprint.
2. Problema operativo que se aborda.
3. Demo del flujo del huésped.
4. Demo del flujo del empleado.
5. Demo del flujo del administrador.
6. Avances y beneficios esperados.
7. Trabajo pendiente y limitaciones (#70, #72 y validaciones abiertas).
8. Retroalimentación del cliente y decisiones de aceptación.

### 10.2. Para el profesor

| Área | Contenido |
|---|---|
| Desarrollo | Demo de las ocho historias y del comportamiento corregido del #59 |
| Caso de negocio | Cambios frente a la V1, beneficios propuestos, supuestos y validaciones pendientes |
| Usabilidad | Tareas, hipótesis, preguntas, métricas y plan de ejecución del Sprint 3 |
| Pruebas automáticas | Ejecución de la suite, casos felices y alternos, resultados y límites; distinguir lo que está en `main` de la extensión local |

### 10.3. Registro de la sustentación

| Ítem | Estado |
|---|---|
| Fecha | _por completar_ |
| Asistentes | _por completar_ |
| Enlace a las diapositivas | _por completar_ |
| Grabación | _por completar_ |
| Preguntas del cliente y del profesor | _por completar_ |
| Acuerdos y acciones de seguimiento | _por completar_ |

---

## 11. Deuda y pendientes del Sprint

- [ ] Confirmar objetivo, fechas y compromiso con el acta de Planning.
- [ ] Revisar y aprobar la actualización del caso de negocio con información real.
- [ ] Adjuntar evidencias específicas de ceremonias y de la sustentación.
- [ ] Separar en pruebas independientes el camino feliz y el alterno de HU-26, HU-27 y HU-28, y ejecutarlos.
- [ ] Integrar la extensión QA local (Bug59RegressionTest) a `main`.
- [ ] Completar o replanificar TT-03 (#70) y TT-05 (#72).
- [ ] Configurar JaCoCo, medir cobertura y verificar los checks requeridos para merge.
- [ ] Publicar los archivos de evidencia técnica con enlaces accesibles.
- [ ] Actualizar el tablero, registrar la aceptación del cliente y cerrar formalmente el Sprint.

---

## 12. Anexo: escenarios de regresión del Bug #59

Los escenarios pertenecen a la extensión local `Bug59RegressionTest`.

**Convenciones**

- **M:** MAINTENANCE. **FS:** OUT_OF_SERVICE.
- **d±n:** días relativos al 10 de junio de 2030.
- **409:** cambio de estado de la habitación rechazado por conflicto.
- **200:** cambio aceptado y persistido.
- **200/409:** exactamente una de las dos operaciones concurrentes tiene éxito y la otra se rechaza.

En los 24 casos con reserva activa se verifica: HTTP 409, datos de la habitación sin cambios, estado de la reserva sin cambios y visibilidad de la reserva para su huésped. En los cambios aceptados se verifica HTTP 200 y el estado destino persistido. En los casos concurrentes se verifica que la reserva y el cambio de estado incompatible no puedan tener éxito a la vez.

<details>
<summary>Ver los 64 escenarios ejecutados</summary>

| Caso | Método | Destino | Estado de la reserva y periodo / condición | HTTP esperado y verificado | Resultado |
|---|---|---|---|---|---|
| CP-S2-59-001 | PATCH | M | CONFIRMED; d+5 a d+7 | 409 | **Aprobado** |
| CP-S2-59-002 | PATCH | M | CONFIRMED; d-1 a d+1 | 409 | **Aprobado** |
| CP-S2-59-003 | PATCH | M | CONFIRMED; d+0 a d+2 | 409 | **Aprobado** |
| CP-S2-59-004 | PATCH | M | CHECKED_IN; d+5 a d+7 | 409 | **Aprobado** |
| CP-S2-59-005 | PATCH | M | CHECKED_IN; d-1 a d+1 | 409 | **Aprobado** |
| CP-S2-59-006 | PATCH | M | CHECKED_IN; d+0 a d+2 | 409 | **Aprobado** |
| CP-S2-59-007 | PATCH | FS | CONFIRMED; d+5 a d+7 | 409 | **Aprobado** |
| CP-S2-59-008 | PATCH | FS | CONFIRMED; d-1 a d+1 | 409 | **Aprobado** |
| CP-S2-59-009 | PATCH | FS | CONFIRMED; d+0 a d+2 | 409 | **Aprobado** |
| CP-S2-59-010 | PATCH | FS | CHECKED_IN; d+5 a d+7 | 409 | **Aprobado** |
| CP-S2-59-011 | PATCH | FS | CHECKED_IN; d-1 a d+1 | 409 | **Aprobado** |
| CP-S2-59-012 | PATCH | FS | CHECKED_IN; d+0 a d+2 | 409 | **Aprobado** |
| CP-S2-59-013 | PUT | M | CONFIRMED; d+5 a d+7 | 409 | **Aprobado** |
| CP-S2-59-014 | PUT | M | CONFIRMED; d-1 a d+1 | 409 | **Aprobado** |
| CP-S2-59-015 | PUT | M | CONFIRMED; d+0 a d+2 | 409 | **Aprobado** |
| CP-S2-59-016 | PUT | M | CHECKED_IN; d+5 a d+7 | 409 | **Aprobado** |
| CP-S2-59-017 | PUT | M | CHECKED_IN; d-1 a d+1 | 409 | **Aprobado** |
| CP-S2-59-018 | PUT | M | CHECKED_IN; d+0 a d+2 | 409 | **Aprobado** |
| CP-S2-59-019 | PUT | FS | CONFIRMED; d+5 a d+7 | 409 | **Aprobado** |
| CP-S2-59-020 | PUT | FS | CONFIRMED; d-1 a d+1 | 409 | **Aprobado** |
| CP-S2-59-021 | PUT | FS | CONFIRMED; d+0 a d+2 | 409 | **Aprobado** |
| CP-S2-59-022 | PUT | FS | CHECKED_IN; d+5 a d+7 | 409 | **Aprobado** |
| CP-S2-59-023 | PUT | FS | CHECKED_IN; d-1 a d+1 | 409 | **Aprobado** |
| CP-S2-59-024 | PUT | FS | CHECKED_IN; d+0 a d+2 | 409 | **Aprobado** |
| CP-S2-59-025 | PATCH | M | Sin reservas | 200 | **Aprobado** |
| CP-S2-59-026 | PATCH | M | CANCELLED; d+5 a d+7 | 200 | **Aprobado** |
| CP-S2-59-027 | PATCH | M | COMPLETED; d+5 a d+7 | 200 | **Aprobado** |
| CP-S2-59-028 | PATCH | M | CONFIRMED; d-4 a d-2 | 200 | **Aprobado** |
| CP-S2-59-029 | PATCH | M | CONFIRMED; d-2 a d+0 | 200 | **Aprobado** |
| CP-S2-59-030 | PATCH | M | CHECKED_IN; d-4 a d-2 | 200 | **Aprobado** |
| CP-S2-59-031 | PATCH | M | CHECKED_IN; d-2 a d+0 | 200 | **Aprobado** |
| CP-S2-59-032 | PATCH | FS | Sin reservas | 200 | **Aprobado** |
| CP-S2-59-033 | PATCH | FS | CANCELLED; d+5 a d+7 | 200 | **Aprobado** |
| CP-S2-59-034 | PATCH | FS | COMPLETED; d+5 a d+7 | 200 | **Aprobado** |
| CP-S2-59-035 | PATCH | FS | CONFIRMED; d-4 a d-2 | 200 | **Aprobado** |
| CP-S2-59-036 | PATCH | FS | CONFIRMED; d-2 a d+0 | 200 | **Aprobado** |
| CP-S2-59-037 | PATCH | FS | CHECKED_IN; d-4 a d-2 | 200 | **Aprobado** |
| CP-S2-59-038 | PATCH | FS | CHECKED_IN; d-2 a d+0 | 200 | **Aprobado** |
| CP-S2-59-039 | PUT | M | Sin reservas | 200 | **Aprobado** |
| CP-S2-59-040 | PUT | M | CANCELLED; d+5 a d+7 | 200 | **Aprobado** |
| CP-S2-59-041 | PUT | M | COMPLETED; d+5 a d+7 | 200 | **Aprobado** |
| CP-S2-59-042 | PUT | M | CONFIRMED; d-4 a d-2 | 200 | **Aprobado** |
| CP-S2-59-043 | PUT | M | CONFIRMED; d-2 a d+0 | 200 | **Aprobado** |
| CP-S2-59-044 | PUT | M | CHECKED_IN; d-4 a d-2 | 200 | **Aprobado** |
| CP-S2-59-045 | PUT | M | CHECKED_IN; d-2 a d+0 | 200 | **Aprobado** |
| CP-S2-59-046 | PUT | FS | Sin reservas | 200 | **Aprobado** |
| CP-S2-59-047 | PUT | FS | CANCELLED; d+5 a d+7 | 200 | **Aprobado** |
| CP-S2-59-048 | PUT | FS | COMPLETED; d+5 a d+7 | 200 | **Aprobado** |
| CP-S2-59-049 | PUT | FS | CONFIRMED; d-4 a d-2 | 200 | **Aprobado** |
| CP-S2-59-050 | PUT | FS | CONFIRMED; d-2 a d+0 | 200 | **Aprobado** |
| CP-S2-59-051 | PUT | FS | CHECKED_IN; d-4 a d-2 | 200 | **Aprobado** |
| CP-S2-59-052 | PUT | FS | CHECKED_IN; d-2 a d+0 | 200 | **Aprobado** |
| CP-S2-59-053 | PATCH | M | Reserva CONFIRMED de otra habitación; futura | 200 | **Aprobado** |
| CP-S2-59-054 | PATCH | FS | Reserva CONFIRMED de otra habitación; futura | 200 | **Aprobado** |
| CP-S2-59-055 | PUT | M | Reserva CONFIRMED de otra habitación; futura | 200 | **Aprobado** |
| CP-S2-59-056 | PUT | FS | Reserva CONFIRMED de otra habitación; futura | 200 | **Aprobado** |
| CP-S2-59-057 | PATCH | M | CANCELLED + COMPLETED + CONFIRMED; una sola reserva activa futura | 409 | **Aprobado** |
| CP-S2-59-058 | PATCH | FS | CANCELLED + COMPLETED + CONFIRMED; una sola reserva activa futura | 409 | **Aprobado** |
| CP-S2-59-059 | PUT | M | CANCELLED + COMPLETED + CONFIRMED; una sola reserva activa futura | 409 | **Aprobado** |
| CP-S2-59-060 | PUT | FS | CANCELLED + COMPLETED + CONFIRMED; una sola reserva activa futura | 409 | **Aprobado** |
| CP-S2-59-061 | PATCH | M | Creación concurrente de una reserva futura | 200/409 | **Aprobado** |
| CP-S2-59-062 | PATCH | FS | Creación concurrente de una reserva futura | 200/409 | **Aprobado** |
| CP-S2-59-063 | PUT | M | Creación concurrente de una reserva futura | 200/409 | **Aprobado** |
| CP-S2-59-064 | PUT | FS | Creación concurrente de una reserva futura | 200/409 | **Aprobado** |

</details>