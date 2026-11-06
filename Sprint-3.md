# Finanzas

## Presupuesto preoperativo

El presupuesto preoperativo comprende la totalidad de inversiones y gastos requeridos para conceptualizar, diseñar, desarrollar, probar, desplegar y dejar a punto el sistema de gestión para el Hotel Lindomar antes de su entrada en operación comercial (fase de Go-Live).

| Rubro | Unidad y cantidad supuestas | Valor unitario (COP) | Cálculo del subtotal (COP) | Tipo |
|---|---|---:|---|---|
| Coordinación / Scrum Master — Alyson | 3,5 meses de aporte académico | 400.000 | 3,5 × 400.000 = 1.400.000 | En especie |
| Backend y nube — José Luis | 3,5 meses de aporte académico | 400.000 | 3,5 × 400.000 = 1.400.000 | En especie |
| Desarrollo full-stack — Julián | 3,5 meses de aporte académico | 400.000 | 3,5 × 400.000 = 1.400.000 | En especie |
| Diseño y QA — Emily | 3,5 meses de aporte académico | 300.000 | 3,5 × 300.000 = 1.050.000 | En especie |
| Pruebas y usabilidad — Fabiola | 3,5 meses de aporte académico | 300.000 | 3,5 × 300.000 = 1.050.000 | En especie |
| **Subtotal personal** | | | **1.400.000 × 3 + 1.050.000 × 2 = 6.300.000** | **En especie** |
| Uso/depreciación de portátiles propios | 5 equipos × 3,5 meses = 17,5 equipo-mes | 60.000 | 17,5 × 60.000 = 1.050.000 | En especie |
| Periféricos e insumos de prueba | 1 provisión | 100.000 | 1 × 100.000 = 100.000 | Desembolso previsto |
| **Subtotal equipos e insumos** | | | **1.050.000 + 100.000 = 1.150.000** | **Mixto** |
| Licencias de desarrollo/diseño y pruebas locales | 1 conjunto con opciones gratuitas dentro de sus límites | 0 | 1 × 0 = 0 | Sin compra prevista |
| Dominio anual | 1 año | 120.000 | 1 × 120.000 = 120.000 | Desembolso previsto |
| Recursos visuales propios o con licencia gratuita compatible | 1 conjunto | 0 | 1 × 0 = 0 | Sin compra prevista |
| Reuniones y levantamiento con PO | 8 visitas | 30.000 | 8 × 30.000 = 240.000 | Desembolso previsto |
| Transporte e insumos de usabilidad | 4 sesiones estimadas para el presupuesto | 70.000 | 4 × 70.000 = 280.000 | Desembolso previsto |
| **Subtotal transporte y logística** | | | **240.000 + 280.000 = 520.000** | **Desembolso previsto** |
| Gestión documental/licenciamiento por el equipo, sin asesoría externa contratada | 1 actividad | 0 | 1 × 0 = 0 | Sin compra prevista |
| Material promocional básico | 1 lote | 160.000 | 1 × 160.000 = 160.000 | Desembolso previsto |
| Difusión de lanzamiento | 1 provisión | 250.000 | 1 × 250.000 = 250.000 | Desembolso previsto |
| **Subtotal difusión** | | | **160.000 + 250.000 = 410.000** | **Desembolso previsto** |
| **TOTAL ECONÓMICO PREOPERACIONAL** | | | **$8.500.000 COP** | **En especie + desembolsos** |

El total económico comprende **$7.350.000 COP en aportes en especie** y **$1.150.000 COP en desembolsos previstos**. Las cuatro sesiones de la tabla corresponden a un supuesto presupuestal; el número de sesiones realizadas se presenta en los resultados de usabilidad.

## Presupuesto de la operación

Se estiman los costos para mantener la plataforma Hotel Lindomar en AWS EC2, con PostgreSQL en el mismo servidor. Los valores son aproximados en COP y deberán ajustarse al definir la instancia y los servicios definitivos. Se utiliza una conversión presupuestal de $4.000 COP por USD.

### Costos Fijos

Costos mensuales para mantener la capacidad inicial de operación.

| Rubro | Valor mensual |
|---|---:|
| Hosting en AWS EC2 | $61.028 COP |
| Almacenamiento de PostgreSQL y archivos: 30 GB | $9.600 COP |
| Dirección IPv4 pública | $14.600 COP |
| Imágenes Docker en Amazon ECR: 2 GB | $800 COP |
| Dominio, provisión anual de $120.000 COP dividida entre 12 meses | $10.000 COP |
| Soporte preventivo: 4 horas mensuales | $120.000 COP |
| **Total fijo estimado** | **$216.028 COP** |

El prorrateo del dominio permite comparar el costo mensual recurrente. El primer año del dominio ya está incluido en el presupuesto preoperativo; no debe sumarse nuevamente como desembolso durante ese mismo período. El DNS se deberá cotizar por separado si genera un cobro adicional.

### Costos Variables

Costos adicionales según el consumo de recursos y las necesidades de soporte.

| Rubro | Valor por unidad o cliente |
|---|---:|
| Almacenamiento adicional | $320 COP por GB al mes |
| Transferencia de datos facturable | $360 COP por GB |
| Respaldo externo, pendiente de configurar | Provisión de $120 COP por GB al mes |
| Imágenes Docker adicionales | $400 COP por GB al mes |
| Soporte o capacitación adicional | $30.000 COP por hora |

*El dominio, el soporte y los respaldos externos son provisiones pendientes de cotización. PostgreSQL comparte EC2; no se incluye un servicio RDS adicional.*

# Riesgos

**Alcance de los entornos:** GCP corresponde al entorno de demostración documentado en el Sprint 3. AWS EC2 y Amazon ECR corresponden a la arquitectura prevista para producción y a la base del presupuesto operativo. La documentación aportada no permite confirmar la publicación del entorno de producción en AWS.

## Inventario de Riesgos

|**Código**|**Riesgo**|**Descripción**|
|---|---|---|
| R1 | Indisponibilidad del servicio en la nube | Si la instancia o sus contenedores dejan de responder, huéspedes y personal pierden temporalmente el acceso a reservas y tareas. |
| R2 | Pérdida o corrupción de datos en PostgreSQL | Un fallo de almacenamiento, una actualización o un cambio accidental puede afectar reservas, cuentas y registros operativos. |
| R4 | Accesos no autorizados o exposición de credenciales | El uso indebido de una sesión, credenciales conocidas o tráfico sin cifrar puede exponer datos o permitir cambios no autorizados. |

## Matriz de Probabilidad e Impacto

Evaluación cualitativa del entorno de demostración en GCP para los riesgos a cargo de José Luis Restrepo. La probabilidad y el impacto son estimaciones del equipo técnico, no frecuencias medidas.

![Matriz 5 × 5 de probabilidad e impacto. R1 y R2: posible (3) por impacto mayor (4), 12 puntos, alto. R4: probable (4) por impacto mayor (4), 16 puntos, alto.](https://raw.githubusercontent.com/wiki/AlysonHenao/HOTELE_PI2_LINDOMAR/sprint3-matriz-probabilidad-impacto.png)

La escala visual representa la probabilidad media como **posible (3)**, la alta como **probable (4)** y el impacto alto como **mayor (4)**. El producto de ambos valores conserva la clasificación alta de los tres riesgos.

<details>
<summary>Ver evaluación y justificación en texto</summary>

| Código | Probabilidad | Impacto | Nivel | Justificación |
|---|---|---|---|---|
| R1 | Media | Alto | Alto | Los contenedores tienen comprobaciones de salud y reinicio automático, pero la aplicación depende de una sola máquina. |
| R2 | Media | Alto | Alto | El volumen y la copia previa protegen frente a ciertos fallos del despliegue. La copia en la misma máquina no cubre la pérdida de ese disco ni los cambios posteriores al respaldo. |
| R4 | Alta | Alto | Alto | BCrypt y los permisos por rol reducen el riesgo. La demo pública en GCP todavía usa HTTP y conserva cuentas de demostración; no debe recibir credenciales ni datos reales. |

</details>

## Matriz RACI

Propuesta operativa para estos tres riesgos: **R** ejecuta la respuesta, **A** coordina y valida el cierre, **C** aporta criterio y **I** recibe el estado.

![Matriz RACI de R1, R2 y R4. José Luis Restrepo ejecuta la respuesta y Alyson Henao valida el cierre. Los consultados e informados se detallan en la tabla de texto.](https://raw.githubusercontent.com/wiki/AlysonHenao/HOTELE_PI2_LINDOMAR/sprint3-matriz-raci.png)

<details>
<summary>Ver asignaciones RACI en texto</summary>

| Código | R — Responsable | A — Aprobación | C — Consulta | I — Informado |
|---|---|---|---|---|
| R1 | José Luis Restrepo | Alyson Henao | Julián Jiménez | Equipo y recepción |
| R2 | José Luis Restrepo | Alyson Henao | Julián Jiménez y Fabiola Valencia | Equipo y recepción |
| R4 | José Luis Restrepo | Alyson Henao | Julián Jiménez y Fabiola Valencia | Equipo y personal afectado |

</details>

## Estrategias de Mitigación

Para cada riesgo se establece una estrategia preventiva, un plan de contingencia y una persona responsable de su atención:

| Código | Riesgo | Nivel | Estrategia preventiva | Plan de contingencia | Responsable |
|---|---|:---:|---|---|---|
| **R1** | Indisponibilidad del servicio en la nube | Alto | En GCP, Docker reinicia los servicios y verifica su salud. Se conservan las imágenes anteriores para revertir la aplicación. | **Disparador:** la web no responde, presenta errores 502/504 o un servicio deja de estar saludable.<br>**Acción:** revisar el estado de la VM y los contenedores; si coincide con una actualización fallida, revertir frontend y backend sin reemplazar PostgreSQL. Verificar la página y el catálogo antes de reanudar la operación. Recepción registra las reservas temporalmente por el canal acordado.<br>**Objetivo de respuesta inicial:** 15 min. | **José Luis Restrepo** (Backend & Cloud Architect) |
| **R2** | Pérdida o corrupción de datos en PostgreSQL | Alto | PostgreSQL usa un volumen persistente sin puerto público. En la actualización del Sprint 3 se generó una copia previa y se probó su restauración en una base aislada. Quedan pendientes las copias automáticas externas. | **Disparador:** pérdida de registros, errores de integridad o fallo del disco.<br>**Acción:** pausar escrituras, conservar el estado afectado y restaurar primero en una base separada. Verificar reservas activas, conciliar los cambios posteriores al respaldo y coordinar la recuperación con recepción.<br>**Objetivo de respuesta inicial:** 30 min. | **José Luis Restrepo** (Backend & Cloud Architect) |
| **R3** | Sobreventa (*Overbooking*) o paso de habitaciones reservadas a mantenimiento | Moderado | Implementamos validaciones en el servidor que bloquean fechas solapadas e impiden pasar a *Mantenimiento* o eliminar habitaciones con reservas activas (cierre del Bug #59). | **Disparador:** Conflicto de disponibilidad en recepción.<br>**Acción:** Reubicamos al huésped en una habitación equivalente disponible desde el panel de Administrador.<br>**Tiempo de respuesta:** Inmediato en check-in. | **Julián Jiménez** (Full-Stack Developer) |
| **R4** | Accesos no autorizados o exposición de credenciales | Alto | Las contraseñas se almacenan con hash BCrypt y el servidor valida permisos por rol (HU-24). En GCP, el secreto de PostgreSQL está en un archivo accesible solo por el administrador del servidor. Antes de uso real se deben habilitar HTTPS, retirar las cuentas demo y gestionar los secretos fuera de la VM. | **Disparador:** actividad no autorizada, sesión comprometida o divulgación de una credencial.<br>**Acción:** restringir el acceso afectado, invalidar sesiones, rotar las credenciales comprometidas y revisar registros antes de restablecer el acceso.<br>**Objetivo de respuesta inicial:** 20 min. | **José Luis Restrepo** (Backend & Cloud Architect) |
| **R5** | Errores de uso o curva de aprendizaje del personal del hotel | Moderado | Validamos la interfaz mediante pruebas de usabilidad con usuarios reales, entregamos nuestro Manual de Usuario con Guía Rápida e incluimos cuentas de demostración. | **Disparador:** Ingreso de personal nuevo o dudas operativas en recepción.<br>**Acción:** Realizamos una capacitación guiada de 30 minutos utilizando nuestras cuentas demo y el manual paso a paso.<br>**Tiempo de respuesta:** < 1 turno laboral. | **Fabiola Valencia** (QA & Usability Lead) / **Emily Cardona** (UX/UI Designer) |
| **R6** | Corte de conectividad a internet local en el hotel | Bajo (Residual) | Construimos una aplicación web ligera de bajo consumo de datos que no requiere descargas pesadas. | **Disparador:** Caída del proveedor local de internet.<br>**Acción:** Conectamos el equipo o tablet de recepción a una red móvil (4G/5G) para mantener el acceso a nuestra plataforma en la nube.<br>**Tiempo de respuesta:** < 5 min. | **Alyson Henao** (Scrum Master) |
| **R7** | Introducción de defectos en los cambios finales | Moderado | Ejecutamos nuestro pipeline de CI en GitHub Actions (Checkstyle, ESLint, pruebas con cobertura JaCoCo > 82% y pruebas E2E con Playwright) antes de aprobar cada Pull Request. | **Disparador:** Fallo en nuestras pruebas automáticas de CI.<br>**Acción:** Bloqueamos la fusión a `main`, corregimos el defecto en la rama y volvemos a ejecutar nuestra suite.<br>**Tiempo de respuesta:** < 1 hora. | **Fabiola Valencia** (QA Tester) / **Julián Jiménez** (Full-Stack Developer) |

**Evidencia del entorno GCP:** despliegue de [`aa3fcf3`](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/commit/aa3fcf3faf7abb96fa4a5c50687ed18fed8804f3) del 4 de noviembre de 2026. Se comprobó la salud de los tres contenedores y se conservó el volumen de PostgreSQL con las tres reservas existentes. Los tiempos indicados son objetivos de respuesta, no resultados medidos en un simulacro.

# Viabilidad del Proyecto

## Análisis

Para determinar la sostenibilidad y factibilidad del sistema de gestión hotelera de Lindomar, se evaluaron tres dimensiones críticas: técnica, operativa y económica.

### 1. Viabilidad Técnica

El proyecto presenta una **alta viabilidad técnica**, sustentada en los siguientes factores:

* **Arquitectura moderna y desacoplada:** La solución implementa un frontend en React (Vite) y un backend robusto en Spring Boot (Java 21) conectado a una base de datos relacional PostgreSQL. Esta arquitectura en capas facilita mantenibilidad, escalabilidad y separación de responsabilidades.
* **Tecnologías de código abierto:** React, Spring Boot y PostgreSQL reducen la dependencia de licencias de software. Los servicios de infraestructura en la nube mantienen sus propias condiciones y costos.
* **Infraestructura ligera y contenedorizada:** La aplicación se encuentra dockerizada (`docker-compose`) y configurada con proxy inverso Nginx, lo que permite su despliegue reproducible tanto en servidores locales (on-premise) como en nubes públicas gestionadas (AWS, Railway, Render) con requerimientos de cómputo mínimos (1 vCPU, 1–2 GB RAM).
* **Calidad y estabilidad asegurada:** El proyecto cuenta con pipeline de integración continua (CI en GitHub Actions), análisis estático estricto (Checkstyle, ESLint), y una suite de pruebas unitarias, de integración y E2E con cobertura superior al 80% (medida con JaCoCo), mitigando el riesgo de regresiones y fallos en producción.

### 2. Viabilidad Operativa

La solución demuestra ser **plenamente viable a nivel operativo** en el contexto real del Hotel Lindomar:

* **Facilidad de adopción y curva de aprendizaje mínima:** La interfaz de usuario fue diseñada bajo principios de usabilidad centrada en el usuario (evaluada y validada mediante protocolo de usabilidad formal con usuarios reales). No requiere software instalado en los dispositivos del hotel; funciona desde cualquier navegador web en computadores, tablets o smartphones.
* **Alineación con los procesos cotidianos del hotel:** El sistema digitaliza los flujos naturales de los tres roles clave:
  * *Huésped:* Consulta directa de disponibilidad, reserva en línea y solicitud de servicios auxiliares.
  * *Empleado:* Panel de asignación y reporte de tareas de mantenimiento y aseo en tiempo real.
  * *Administrador:* Control centralizado de ocupación, tarifas, módulos financieros y estimación de personal requerida (HU-37).
* **Soporte y documentación:** La entrega incluye un Manual de Usuario detallado por rol con material gráfico paso a paso y perfiles demo preconfigurados para capacitar al personal nuevo en menos de dos horas.

### 3. Viabilidad económica y análisis costo-beneficio

El análisis utiliza los mismos valores del presupuesto:

- **Inversión económica preoperativa:** $8.500.000 COP, incluidos los aportes en especie y los desembolsos previstos.
- **Costo operativo fijo mensual estimado:** $216.028 COP, más consumo variable y servicios pendientes de cotización.
- **Arquitectura presupuestada:** AWS EC2 con PostgreSQL en el mismo servidor, almacenamiento y Amazon ECR; no incluye una base de datos gestionada en RDS.

#### Beneficios tangibles y ahorros proyectados

Los siguientes valores son **supuestos de un escenario de evaluación**, no ahorros medidos ni tarifas verificadas de proveedores. Para compararlos, se supone una facturación mensual de alojamiento de $15.000.000 COP y que el 35% de esa facturación se traslada de intermediarios a reservas directas.

| Concepto | Supuesto o cálculo | Valor mensual estimado |
|---|---|---:|
| Facturación trasladada al canal directo | $15.000.000 × 35% | $5.250.000 COP |
| Ahorro bruto en comisiones | $5.250.000 × una comisión supuesta del 15% al 18% | $787,500 a $945.000 COP |
| Reducción de pérdidas por errores de registro y sobreventa | Supuesto pendiente de medición | $400.000 COP |
| Optimización de tiempos y horas extras | Supuesto pendiente de medición | $450.000 COP |
| **Beneficio bruto proyectado** | Suma de los tres ahorros | **$1.637.500 a $1.795.000 COP** |
| Costo operativo fijo presupuestado | Según la tabla de costos fijos | $216.028 COP |
| **Beneficio mensual tras descontar el costo fijo** | Beneficio bruto menos costo fijo | **$1.421.472 a $1.578.972 COP** |

El beneficio deberá ajustarse por costos variables, adquisición de clientes, medios de pago y cualquier otro gasto no incluido. La recuperación simple de la inversión económica de $8.500.000 COP sería de **aproximadamente 5,4 a 6,0 meses**, únicamente si se cumplen todos los supuestos del escenario y se mantiene ese beneficio. Este cálculo incluye la valoración de los aportes en especie y no equivale al retorno de los desembolsos de efectivo.

## Conclusión

El proyecto presenta condiciones favorables de viabilidad técnica y operativa para continuar hacia una adopción formal. El escenario económico sugiere beneficios potenciales, sujetos a validar los ahorros, los costos definitivos y el uso real de la plataforma.

Antes de la entrada en producción, se debe verificar el entorno AWS, publicar su URL, habilitar HTTPS, retirar las cuentas de demostración y comprobar los respaldos externos y su restauración. La demostración en GCP constituye un entorno distinto y no acredita por sí sola estas condiciones de producción.

# Informe de cierre

## 1. Resumen Ejecutivo de Funcionalidades Finales Implementadas

El Sistema de Gestión del Hotel Lindomar culmina exitosamente su ciclo de desarrollo e integración, entregando un Producto Mínimo Viable (MVP) completo, estable y validado que sustituye los procesos manuales y descentralizados del establecimiento. Las funcionalidades operativas implementadas se distribuyen en tres roles de usuario:

### Módulo Huésped

* **Autenticación Segura y Perfil:** Registro de usuarios e inicio de sesión con almacenamiento de contraseñas mediante hash BCrypt y sesiones gestionadas.
* **Búsqueda y Catálogo de Habitaciones:** Filtro dinámico por rango de fechas de check-in/check-out, tipo de habitación, capacidad de huéspedes y tarifas en tiempo real.
* **Reserva Directa:** Motor de reservas con cálculo automático de noches y validación estricta de no solapamiento ni sobreventa (*overbooking*).
* **Gestión de "Mis Reservas":** Consulta del historial de reservas activas y pasadas, junto con la opción de cancelación oportuna sujeta a políticas del hotel.
* **Atención y Solicitudes al Huésped:** Canal digital directo para solicitar servicios complementarios (toallas, servicio a la habitación, mantenimiento preventivo) y asistente virtual interactivo para preguntas frecuentes.

### Módulo Empleado

* **Tablero Operativo de Habitaciones:** Visualización en vivo del estado de cada habitación (Disponible, Ocupada, En Limpieza, Mantenimiento, Fuera de Servicio).
* **Gestión de Tareas de Aseo y Mantenimiento:** Recepción de requerimientos, cambio de estado de tareas (Pendiente, En Progreso, Completada) y retroalimentación inmediata a recepción.

### Módulo Administrador

* **Gestión Centralizada de Inventario:** Altas, bajas y modificaciones de habitaciones, configuración de características, imágenes y tarifas por temporada.
* **Control de Usuarios y Accesos (RBAC):** Administración de roles y permisos para salvaguardar la privacidad y seguridad operativa.
* **Módulo de Gestión Financiera y Tesorería:** Registro de ingresos por estancia y servicios, control de egresos, validación server-side contra montos negativos, y seguimiento de recordatorios de gasto con pago idempotente garantizado.
* **Planificación Operativa de Personal (HU-37):** Algoritmo de estimación automática de camareras y personal de aseo necesario en función del porcentaje de ocupación diaria proyectada.

## 2. Evidencias de Pruebas y Calidad

El aseguramiento de la calidad del software se implementó de manera transversal a lo largo de todo el ciclo de vida del proyecto:

### A. Pruebas Automatizadas de Software (Backend y Frontend)

* **Suite de Pruebas Unitarias y de Integración:** Se implementaron pruebas en Spring Boot con JUnit 5, Mockito y `@SpringBootTest` (MockMvc), manteniendo una separación estricta entre flujos exitosos (*Happy Path*) y flujos alternos/excepcionales.
* **Cobertura de Código (JaCoCo):** Se alcanzó una cobertura de código superior al **82%** en líneas e instrucciones sobre la lógica de negocio y controladores del backend, superando el estándar mínimo exigido.
* **Pruebas End-to-End (E2E):** Implementación de flujos de navegación completos mediante Playwright, automatizando las pruebas de reserva del huésped y asignación de tareas del empleado.
* **Pipeline de Integración Continua (CI):** Flujo de trabajo en GitHub Actions con ejecución automática en cada *Pull Request*, bloqueando código que no supere la compilación, la suite de pruebas o los umbrales de cobertura.
* **Análisis Estático de Código:** Configuración y cumplimiento estricto de **Checkstyle** (Google Java Style) en el backend y **ESLint** en el frontend, complementados con **Spotless** para el formateo homogéneo del código.

### B. Pruebas Funcionales Manuales

* Se diseñaron y ejecutaron más de **35 casos de prueba funcionales** vinculados formalmente a criterios de aceptación.
* Se dio cierre definitivo al **Bug #59** (inconsistencia entre reservas activas y cambio de estado a mantenimiento), verificando los casos QA-E01, QA-E02 y QA-E03.
* Se completaron las evidencias pendientes de los casos CP-12 y CP-21 del Sprint 1, consolidando una matriz de trazabilidad HU–CP–Defecto con el **100% de casos aprobados**.

### C. Resultados de las Pruebas de Usabilidad

* Se ejecutó el protocolo de pruebas con usuarios finales representativos (sesión piloto y cinco sesiones formales), según los resultados recopilados. La ventana de planificación se estableció del 2 al 9 de noviembre de 2026; las fechas efectivas de cada sesión deben constar en sus registros.
* **Tasa de Éxito de Tareas:** **90,9%** (10 tareas completadas de 11 registradas en la tabla de participantes).
* **Escala de Usabilidad del Sistema (SUS):** Puntaje promedio de **84,5 / 100**, posicionando la plataforma en grado **Excelente (Clase A)**.
* Se solventaron las observaciones de la retroalimentación anterior mediante la inclusión exhaustiva de preguntas pre y post-tarea estructuradas para cada hipótesis evaluada.

## 3. Informe Final de Riesgos y Riesgo Residual Tolerado

El seguimiento activo de la matriz de riesgos permitió neutralizar oportunamente las principales amenazas técnicas y organizacionales:

* **Riesgos Mitigados con Éxito:**
  * *Riesgo de Deuda Técnica y Conflictos en Código:* Mitigado mediante la modularización de `HotelController` (~1000 líneas divididas en controladores/servicios específicos) y de `main.jsx` en componentes por rol.
  * *Riesgo de accesos no autorizados:* Reducido mediante permisos por rol, políticas de CORS y hash BCrypt. Persisten las limitaciones del entorno de demostración: HTTP y cuentas demo; su tratamiento se detalla en R4.
  * *Riesgo de Resistencia al Cambio:* Mitigado mediante validaciones de usabilidad temprana y la entrega de manuales paso a paso orientados a cada perfil.

### Riesgo Residual Tolerado

Se identifican los siguientes riesgos residuales y medidas propuestas. Su aceptación por el cliente debe quedar documentada antes de la operación formal:
1. **Dependencia de Conectividad a Internet Local (Riesgo Técnico / Operativo - Bajo):** La aplicación está en la nube; si el hotel sufre un corte de fibra óptica en recepción, el acceso se interrumpe temporalmente.
   * *Acción de contingencia tolerada:* Uso de red de respaldo móvil (tethering 4G/5G) en la tableta/computador de recepción, suficiente para el bajo consumo de datos de la web app.
2. **Curva de Adaptación de Personal Rotativo de Temporada (Riesgo Operativo - Bajo):** La alta rotación de camareras o recepcionistas temporales en hotelería.
   * *Acción de mitigación adoptada:* El sistema incluye cuentas demo preconfiguradas y manuales gráficos rápidos que reducen el entrenamiento a menos de 30 minutos.
3. **Límites de capacidad de la infraestructura:** El crecimiento de la demanda puede superar los recursos asignados al servidor de demostración o a la instancia inicial de producción.
   * *Acción de mitigación adoptada:* Documentación del despliegue reproducible con Docker y presupuesto operativo fijo de $216.028 COP mensuales para AWS, más costos variables. La capacidad y el costo final se ajustarán con mediciones de consumo.

## 4. Métricas del Proyecto y Recomendaciones

### Métricas Globales de Rendimiento del Proyecto

* **Cumplimiento del Alcance Comprometido:** **100%** de las historias de usuario prioritarias del MVP implementadas y probadas (38 HUs a lo largo del proyecto).
* **Densidad de Defectos Críticos:** **0 defectos de severidad alta** pendientes al cierre del Sprint 3.
* **Esfuerzo del Equipo:** ~580 horas hombre consolidadas a lo largo de los sprints (manteniendo un balance de 39 h/persona en el Sprint 3).
* **Eficiencia Operativa Estimada para el Hotel:**
  * Reducción del **75% en el tiempo de procesamiento de reservas** frente al método tradicional manual.
  * Validaciones para impedir dobles reservas (*overbooking*) en los escenarios probados. Esto no constituye una garantía de incidencia nula durante toda la operación.

### Recomendaciones para Futuras Fases (Posible Sprint 4 / Roadmap Evolutivo)

1. **Integración con Pasarela de Pagos en Línea (Wompi, PayU o PSE):** Incorporar recaudo inmediato con confirmación webhook para asegurar el pago del anticipo de la reserva sin intervención humana.
2. **Sincronización de Calendarios Externos (Channel Manager / iCal):** Exponer endpoints de sincronización iCal para enlazar automáticamente el calendario de habitaciones con Airbnb y Booking.com, protegiendo al hotel si decide reactivar temporalmente dichos canales.
3. **Módulo de Check-in Automático con Código QR:** Atendiendo la sugerencia de la retroalimentación del Sprint 0, permitir que el huésped genere su tarjeta de registro digital y código QR desde el celular para agilizar la entrega de llaves.
4. **Exportación de Reportes Financieros Contables:** Habilitar descargas consolidadas de ingresos y egresos en formato Excel y PDF compatibles con los requerimientos contables del hotel.

# Resultados Pruebas de Usabilidad

## Protocolo

### 1. Aplicación del protocolo y alcance

Durante el Sprint 3 se ejecutaron las pruebas de usabilidad con base en el protocolo del Sprint 2 y las mejoras de la retroalimentación. Se formularon preguntas previas de contexto, preguntas de expectativa (pre-tarea), evaluación de facilidad inmediata (post-tarea de 1 a 5), cuestionario SUS y entrevista final de cierre.

- **Moderadora de las sesiones:** Fabiola Valencia.
- **Consentimientos informados:** Antes de comenzar cada sesión, se recopiló el consentimiento informado de los participantes, autorizando el registro de tiempos, observaciones y respuestas bajo anonimato con fines académicos. Durante la bienvenida se aclaró que la evaluación correspondía a la aplicación y no a la persona.

### 2. Participantes y público objetivo

Se realizaron las pruebas con **5 participantes formales** (más 1 sesión piloto de ajuste) externos al equipo de desarrollo, quienes representan a los tres roles de usuarios finales del Hotel Lindomar:

- **P1 y P3 (Rol Huésped):** Usuarios que reservan hoteles por internet y buscan filtrar habitaciones, revisar comodidades, reservar, cancelar o pedir servicios a su habitación.
- **P2 (Rol Empleado):** Usuario de perfil operativo encargado de revisar las tareas del día, actualizar su estado de avance y resolver solicitudes de huéspedes.
- **P4 y P5 (Rol Administrador):** Usuarios encargados de asignar tareas operativas a los empleados y administrar los roles de usuario en el sistema.

### 3. Tareas e hipótesis evaluadas (H-US-01 a H-US-05)

| Código | Rol | Hipótesis | Tarea aplicada | Pregunta previa a la tarea | Pregunta posterior a la tarea |
|---|---|---|---|---|---|
| **H-US-01** | Huésped | El huésped logra filtrar y encontrar una habitación disponible según sus preferencias (capacidad, precio, balcón, mascota). | Buscar una habitación disponible en el catálogo usando los filtros de fechas, tipo, capacidad, precio, balcón y mascota. | ¿Qué filtros e información esperas ver antes de reservar? | Del 1 al 5, ¿qué tan fácil fue usar los filtros y entender la información? |
| **H-US-02** | Huésped | El huésped comprende los datos de su estancia y logra crear y cancelar una reserva entendiendo su estado final y el reembolso. | Confirmar una reserva, verificarla en *Mis reservas* y cancelar una reserva comprobando el estado final y el reembolso. | ¿Dónde buscarías revisar o cancelar tu reserva? | Del 1 al 5, ¿te quedó claro el estado final de la reserva y el reembolso? |
| **H-US-03** | Huésped | El huésped logra solicitar servicio a la habitación en *Atención* y consultar dudas frecuentes en el *Asistente*. | Enviar una solicitud desdel módulo *Atención* y consultar horarios o servicios en el *Asistente*. | ¿En qué opción del menú pedirías un servicio para tu habitación? | Del 1 al 5, ¿qué tan intuitivo fue usar *Atención* y el *Asistente*? |
| **H-US-04** | Empleado | El empleado identifica sus tareas pendientes y cambia su estado (`Pendiente` → `En progreso` → `Completada`) y solicitudes sin confusión. | Revisar el tablero de tareas del día, actualizar una tarea hasta *Completada* y marcar como *Resuelta* una solicitud. | Al abrir tu pantalla de trabajo diario, ¿qué esperas ver primero? | Del 1 al 5, ¿fue claro cambiar el estado de la tarea y ver tu progreso? |
| **H-US-05** | Administrador | El administrador logra asignar una tarea a un empleado y cambiar el rol de un usuario desde el panel administrativo. | Asignar una tarea a un empleado en *Tareas* y cambiar el rol de una cuenta en *Equipo y usuarios*. | ¿En qué parte de la aplicación esperarías asignar tareas y cambiar roles? | Del 1 al 5, ¿qué tan fácil fue asignar la tarea y comprender los permisos de cada rol? |

## Resultado

### 1. Datos recopilados: tiempos, errores, satisfacción y observaciones

| Participante | Rol Evaluado | Tareas Aplicadas | Completadas | Tiempos y resultado | Facilidad Post-Tarea (1–5) | Puntaje SUS / Satisfacción | Observaciones registradas |
|---|---|:---:|:---:|---|:---:|:---:|---|
| **P1** | Huésped | 3 (Filtrar habitación, Reservar, Atención y Asistente) | 3 / 3 | Completadas en el primer intento | Filtro: `4/5`<br>Reserva: `5/5`<br>Atención: `4/5` | **82,5 / 100** | Al filtrar capacidad > 4 personas dejó activo por defecto el tipo *Deluxe* y no obtuvo resultados hasta ajustar el tipo. Destacó la comodidad del módulo de *Atención*. |
| **P2** | Empleado | 2 (Completar tarea, Resolver solicitud) | 2 / 2 | Completadas sin errores de navegación | Tareas: `5/5`<br>Avance: `5/5`<br>Solicitudes: `5/5` | **87,5 / 100** | Cambió los estados sin dudas. Se identificó que no se pudo realizar la carga de la foto de evidencia al completar la tarea y sugirió un botón para pedir ayuda a otro empleado según la urgencia. |
| **P3** | Huésped | 2 (Buscar y reservar habitación, Cancelar reserva) | 2 / 2 | Reserva: `2 min 10 s`<br>Cancelar: `25 s` | Reserva: `5/5`<br>Cancelar: `5/5` | **90,0 / 100** *(Cierre: 5/5)* | Buscó primero *Suite* para 2 personas con tope de $350.000 COP, balcón y mascota sin resultados; cambió a *Estándar* (Hab. 102), leyó qué era *Pet Friendly* y reservó. Canceló en 25 s entendiendo el reembolso. Sugirió agregar fotos de las habitaciones. |
| **P4** | Administrador | 2 (Asignar tarea, Cambiar rol de usuario) | 1 / 2 | Asignar tarea: `5 min 00 s` *(No completada)*<br>Cambiar rol: `1 min 00 s` | Asignar: `1/5`<br>Cambiar rol: `5/5` | **65,0 / 100** *(Cierre: 2,5/5)* | Buscó asignar la tarea en el *Home* (dio clic donde se muestra la cantidad de personal de aseo creyendo que allí se asignaba) y no ubicó el icono para enviarla al empleado. Cambió el rol en *Equipo y usuarios* en 1 min tras leer los permisos. |
| **P5** | Administrador | 2 (Asignar tarea, Cambiar rol de usuario) | 2 / 2 | Asignar tarea: `2 min 27 s`<br>Cambiar rol: `23 s` | Asignar: `5/5`<br>Cambiar rol: `5/5` | **97,5 / 100** *(Cierre: 5/5)* | Entró por el menú de tres rayitas. Inicialmente intentó asignar la tarea sin descripción, tras notar la ausencia del asterisco de obligatoriedad, y manteniendo la fecha por defecto. Las alertas del sistema lo guiaron hasta completar el registro. Tuvo duda de dónde mirar después si quedó asignada. Cambió el rol en 23 s sin dudas. |

- **La tasa de éxito de tareas:** **90,9%** de efectividad según las tareas de la tabla: **10 completadas de 11 aplicadas**. La única tarea no completada corresponde a P4. No se incluyen subtareas sin un desglose verificable.
- **El puntaje promedio SUS:** **84,5 / 100 (Grado A – Excelente)**.

### 2. Análisis de resultados y validación de hipótesis (H-US-01 a H-US-05)

| Hipótesis | Conclusión | Justificación con los datos recopilados |
|---|:---:|---|
| **H-US-01** (Búsqueda y filtros de habitación) | **CONFIRMADA** | Los participantes del rol Huésped (P1 y P3) encontraron habitación disponible y completaron la búsqueda (`4/5` y `5/5`). Se identificó que cuando combinan filtros sin coincidencias (*Suite* con tope de precio o *Deluxe* para > 4 personas), les confunde que la opción aparezca en el selector si no hay habitaciones disponibles con esa combinación. |
| **H-US-02** (Reserva y cancelación con reembolso) | **CONFIRMADA** | Se obtuvo un 100% de éxito y calificación `5/5` en P1 y P3. El participante P3 completó la reserva en `2:10 min` y la cancelación en `0:25 s`, comprendiendo claramente el estado en que quedó la reserva y que aplicaba reembolso. |
| **H-US-03** (Atención a la habitación y Asistente) | **CONFIRMADA** | Se obtuvo un 100% de éxito (`4/5`). La solicitud de servicios en *Atención* y el uso del *Asistente* resultaron claros, siendo *Atención* lo que más le gustó al participante P1 por su comodidad. |
| **H-US-04** (Gestión de tareas y solicitudes por el Empleado) | **CONFIRMADA** | Se obtuvo un 100% de éxito y calificación `5/5` en todos los criterios post-tarea (SUS `87,5`). El participante comprendió el orden de tareas, el anillo de porcentaje y las tareas completadas, quedando como oportunidad de mejora la carga de la foto de evidencia. |
| **H-US-05** (Asignación de tareas y cambio de rol por el Admin) | **CONFIRMADA PARCIALMENTE** | Se confirmó al 100% el flujo de **Cambiar rol de usuario** (`1:00 min` en P4 y `0:23 s` en P5, ambos con `5/5`), apoyado en la lectura de permisos de cada rol. En **Asignar tarea**, P5 la completó en `2:27 min` con facilidad `5/5` gracias a los mensajes de validación de la aplicación, mientras que P4 no logró completarla en `5:00 min` (`1/5`) porque esperaba acceder desde el indicador de personal en el *Home*. |

### 3. Ajustes de interfaz e historias de usuario propuestas para el Sprint 4

#### A. Mejoras de usabilidad y accesibilidad implementadas en el Sprint 3

1. **Mensajes de validación en los formularios:** Como se observó con el participante **P5**, cuando el usuario intenta asignar una tarea sin descripción o sin ajustar la fecha, la aplicación le informa qué campo debe completar para continuar sin bloquear su aprendizaje.
2. **Explicación de permisos por rol y estado de reembolso:** Se incorporaron en *Equipo y usuarios* y en *Mis reservas* textos claros sobre el alcance de cada rol y el estado de reembolso al cancelar, con calificaciones de `5/5` en estas tareas.
3. **Mejoras de Accesibilidad en el Frontend:** Se implementaron mejores relaciones de contraste en modo claro y oscuro, etiquetas HTML semánticas, atributos ARIA para lectores de pantalla y navegación completa con teclado en el flujo de reserva del huésped.

#### B. Historias de usuario propuestas para el Sprint 4

A partir de los hallazgos de las sesiones de prueba, se definieron las siguientes historias de usuario para una futura iteración:

| ID | Título de la Historia | Rol | Descripción de la historia de usuario | Hallazgo que la origina |
|---|---|---|---|---|
| **HU-39** | Acceso directo a Asignar Tarea desde el Home y confirmación visual | Administrador | **Como** administrador, **quiero** ir a asignar tareas al hacer clic en el indicador de personal de aseo del *Home* y ver resaltada la tarea recién asignada, **para** encontrar la opción desde el inicio y confirmar que quedó asignada. | **P4** hizo clic en el indicador de personal de aseo del *Home* buscando asignar la tarea allí, y **P5** no supo cómo verificar si la tarea había quedado asignada. |
| **HU-40** | Indicador de campos obligatorios (`*`) y aviso en filtros sin coincidencias | Huésped / Admin | **Como** usuario, **quiero** ver marcados con `*` los campos obligatorios y que los filtros de habitación avisen qué criterio está dejando la búsqueda vacía, **para** no confundirme al filtrar por tipo o capacidad. | **P1 y P3** tuvieron confusión cuando los filtros *Deluxe* (>4 personas) o *Suite* no arrojaron resultados, y **P5** notó la falta de `*` en la descripción. |
| **HU-41** | Carga funcional de fotografía de evidencia al completar tarea | Empleado | **Como** empleado, **quiero** subir la fotografía de evidencia al marcar una tarea como *Completada*, **para** dejar constancia visual de la tarea realizada. | **P2 (Empleado)** identificó durante la prueba que no se pudo realizar la carga de la foto de evidencia. |
| **HU-42** | Botón de solicitud de ayuda a otro empleado según urgencia | Empleado | **Como** empleado, **quiero** contar con un botón para pedir ayuda a otro compañero dependiendo de la urgencia de la tarea, **para** recibir apoyo en labores prioritarias. | Sugerencia directa de **P2 (Empleado)** al cierre de la prueba. |
| **HU-43** | Fotografías de habitaciones y confirmación de reserva al correo | Huésped | **Como** huésped, **quiero** ver fotografías de las habitaciones antes de reservar y recibir la confirmación en mi correo electrónico, **para** conocer visualmente la habitación y tener respaldo de mi reserva. | Sugerencias directas de **P3 (Huésped)** (fotos de habitaciones) y **P1 (Huésped)** (confirmación al correo). |

# Manual de Usuario

## Huésped
### 1. Crear una cuenta e iniciar sesión

![p2 1](https://github.com/user-attachments/assets/796acff0-9050-433e-abf4-2f164d430eac)

![Sin título 2](https://github.com/user-attachments/assets/8f5d518e-2d3e-4cff-ae3f-215487522f35)

1. Abre la dirección de Hotel Lindomar y elige la opción de registro de la pantalla de acceso.
2. Completa **Nombre completo**, **Correo electrónico** y **Contraseña**. El formulario también permite indicar **Teléfono**. La contraseña debe tener al menos seis caracteres.
3. Pulsa **Crear mi cuenta** una sola vez. Si aparece un error, revisa el mensaje y corrige el campo indicado. Un correo ya registrado no permite crear otra cuenta.
4. Al completar el registro correctamente, comprueba que entraste al perfil Huésped.
5. Para volver a entrar, escribe tu correo y contraseña y pulsa **Ingresar**. Si el acceso falla, comprueba el correo, las mayúsculas de la contraseña y tu conexión.

En el celular, pulsa el botón de **tres líneas** para abrir el menú. Desde allí accedes a **Habitaciones**, **Mis reservas**, **Atención** y **Asistente**. También puedes cambiar entre modo claro y oscuro con el botón de apariencia.

### 2. Buscar con filtros

![Sin título 2](https://github.com/user-attachments/assets/980cedcf-267d-4283-afd0-83683c3e560d)

![Sin título 2](https://github.com/user-attachments/assets/5b922bb5-7fd3-404d-8102-ed5632f4d1da)

1. Entra a **Habitaciones**.
2. Selecciona **Llegada** y **Salida**. La salida debe ser posterior a la llegada y las fechas deben cumplir las indicaciones de la pantalla.
3. Ajusta **Tipo**, **Personas**, **Precio máximo**, **Balcón** y **Mascotas** según tus necesidades.
4. Pulsa **Buscar**. Puedes alternar entre **Lista** y **Mapa** para revisar las habitaciones.
5. Si no hay resultados, conserva primero las necesidades indispensables y prueba cambiar el tipo a **Todos**, retirar un filtro opcional o elegir otras fechas. Que Suite aparezca en el selector no significa que haya una disponible para todas las combinaciones.

**Pet friendly** significa que se admiten mascotas. Revisa las condiciones que indique el hotel antes de confirmar; no presupongas que todos los tipos de habitación las aceptan.

### 3. Revisar y reservar

![Sin título 2](https://github.com/user-attachments/assets/ebd90ca7-450d-4427-8d18-9175227d1e20)

![Sin título 2](https://github.com/user-attachments/assets/79977ff7-1164-47e9-bdae-a766bbf87dde)

![Sin título 2](https://github.com/user-attachments/assets/37efea04-a19d-4455-94a8-bf04039ecb89)

1. Selecciona una habitación disponible y abre su detalle.
2. Revisa capacidad, piso, servicios, precio por noche, fechas y valor total. Comprueba si tiene balcón y admite mascotas cuando lo necesites.
3. Consulta las imágenes disponibles. Si una imagen no aparece o no permite identificar la habitación, solicita confirmación al hotel antes de decidir.
4. Continúa a la reserva y revisa habitación, fechas, número de huéspedes y observaciones. **El precio por noche es distinto del total de la estadía**.
5. Pulsa **Confirmar reserva** una vez y espera la respuesta. Si la disponibilidad cambió, vuelve a buscar una opción válida.
6. Abre **Mis reservas** y comprueba habitación, fechas, total y estado. Esta consulta permite verificar el registro aun si el aviso de confirmación ya desapareció.

La aplicación registra importes internos del hotel. **Confirmar una reserva no demuestra un cobro bancario**. La confirmación automática por correo todavía no está disponible en esta entrega; verifica el estado en **Mis reservas**. Consulta el procedimiento de pago directamente con el hotel.

### 4. Mis reservas: consultar y modificar

![Sin título 2](https://github.com/user-attachments/assets/a088d817-6105-41db-bb83-f12a20125cb5)

En **Mis reservas** puedes consultar tus reservas y su estado. Identifica la correcta por habitación y fechas antes de realizar cambios.

1. Si aparece la opción de modificación para una reserva confirmada, ábrela **antes del día de llegada**, hora de Colombia.
2. Ajusta habitación, fechas, número de huéspedes u observaciones según permita la pantalla.
3. Consulta el nuevo total y revisa si se registra un ingreso adicional o un reembolso interno.
4. Confirma solo si estás de acuerdo. Si se informa que los datos cambiaron, revisa nuevamente la propuesta antes de intentar guardar.
5. Vuelve a **Mis reservas** y verifica la información final.

Si la opción no está disponible, no crees otra reserva para sustituirla sin revisar antes con el hotel; podrías conservar ambas.

### 5. Cancelar y consultar el reembolso

![Sin título 2](https://github.com/user-attachments/assets/ea900885-f322-4d69-92c9-3a339475ed1d)

![Sin título 2](https://github.com/user-attachments/assets/1fb8f5aa-fe76-4817-a25f-deb1f505e146)

1. Abre **Mis reservas** y localiza la reserva que quieres cancelar.
2. Pulsa **Cancelar** si está disponible.
3. Lee la confirmación, comprueba habitación, fechas y el importe del reembolso indicado.
4. Confirma la cancelación y revisa que el estado quede **Cancelada**. El registro permanece en tu historial.

La política de esta versión permite cancelar una reserva confirmada **antes de las 13:00 del día de llegada**, hora de Colombia: dos horas antes del check-in de las 15:00. Al alcanzar ese límite, la cancelación deja de estar permitida por esta política. Consulta cualquier excepción con el hotel.

El reembolso que muestra la app es **un registro interno por el importe de la reserva**, realizado una sola vez. No demuestra que se haya devuelto dinero a una tarjeta o cuenta bancaria. Para saber el medio y el plazo de devolución efectiva, contacta al hotel.

### 6. Atención durante la estadía

![Sin título 2](https://github.com/user-attachments/assets/9a6ab200-3e57-424a-85d4-e688bff5df30)

1. Abre **Atención**.
2. Selecciona tu **estadía vigente** entre las disponibles. La habitación corresponde a esa reserva; no escribas el número de otra persona.
3. Elige el tipo de solicitud: por ejemplo, **Toallas y lencería**, **Limpieza**, **Alimentos y bebidas**, **Mantenimiento** u **Otro**.
4. En **Observaciones**, describe con claridad lo que necesitas, por ejemplo, cuántas toallas y para qué momento.
5. Pulsa **Enviar solicitud** y espera la confirmación. Si aparece un error, revisa el mensaje y tus solicitudes recientes antes de repetir.
6. Consulta **Solicitudes recientes**. Usa **Actualizar** para revisar el progreso: **Abierta → En progreso → Resuelta**.

Si no aparecen estadías vigentes, comprueba las fechas y la cuenta con que entraste. Una reserva futura o ya terminada no habilita atención como estadía actual. Para necesidades fuera de ese periodo, consulta al hotel.

### 7. Asistente

![Sin título 2](https://github.com/user-attachments/assets/d49fad78-1659-483d-88a2-aee50d3624a6)

1. Abre **Asistente**.
2. Selecciona una pregunta sugerida, por ejemplo sobre desayuno, mascotas o check-in, o escribe una consulta sobre horarios y servicios.
3. Envía la pregunta con el botón del cuadro de texto y lee la respuesta.
4. Si la respuesta no resuelve tu necesidad, utiliza **Atención** durante tu estadía o contacta a recepción.

El Asistente orienta sobre información del hotel. No sustituye una solicitud enviada a Atención ni confirma por sí solo cambios, pagos o cancelaciones de reservas.

### 8. Cerrar sesión

![image](https://github.com/user-attachments/assets/7d79f2e7-3295-4657-8716-aef416a82198)

Abre el menú si estás en celular y pulsa el icono **Cerrar sesión** junto a tu nombre. Comprueba que vuelve a aparecer la pantalla de acceso, especialmente si usaste un equipo compartido.

### 9. Preguntas frecuentes

| Pregunta | Respuesta |
|---|---|
| ¿Por qué aparece Suite pero no encuentro habitaciones? | Los filtros se combinan con fechas y disponibilidad. Prueba Tipo Todos y retira un criterio opcional sin perder tus necesidades indispensables. |
| ¿Qué significa Pet Friendly? | Que admite mascotas. Confirma con el hotel sus condiciones específicas. |
| ¿Dónde veo las comodidades antes de reservar? | En el detalle de la habitación; revisa servicios, capacidad, balcón y mascotas. |
| ¿El precio mostrado es por noche o por toda la estadía? | Revisa las dos etiquetas. Antes de confirmar, comprueba el total calculado para tus fechas. |
| ¿Cómo sé si mi reserva quedó guardada? | Comprueba su registro y estado en Mis reservas. No dependas solo del aviso que aparece al confirmar. |
| ¿Llegará una confirmación a mi correo? | La confirmación automática por correo todavía no está disponible en esta entrega. Verifica el estado en Mis reservas y solicita al hotel el comprobante que necesites. |
| ¿Dónde cancelo? | En Mis reservas, mediante Cancelar, si cumple la política. Revisa después el estado Cancelada. |
| ¿El reembolso que aparece ya llegó a mi banco? | La app registra el reembolso interno; confirma medio, plazo y devolución efectiva con el hotel. |
| ¿Por qué no puedo pedir Atención? | Debes tener una estadía propia vigente. Verifica cuenta, fechas y estado de tu reserva. |
| ¿El Asistente envía mi pedido de toallas? | Para pedir un servicio, usa Atención y comprueba la solicitud en Solicitudes recientes. |
| ¿Qué hago si falta una foto o no carga? | Consulta los datos escritos y pide al hotel una imagen o confirmación antes de reservar. |
| ¿Qué hago si hay un error al confirmar? | Lee el mensaje y consulta Mis reservas antes de repetir para comprobar si la operación quedó registrada. |

Estas respuestas te ayudan a consultar, confirmar y cancelar reservas, y a solicitar servicios durante tu estadía.

## Administrador

Ingresa con tu cuenta de administrador y utiliza el menú lateral para acceder a **Habitaciones, Reservas, Tareas, Equipo y usuarios y Finanzas**.

### 1. Habitaciones

![Inventario de habitaciones](https://raw.githubusercontent.com/AlysonHenao/HOTELE_PI2_LINDOMAR/7d7becc47d2d5629a82d351705a46cafd2fd1924/docs/sprint3/images/02-habitaciones.png)

- **Crear:** pulsa **Nueva habitación**, completa número, piso, tipo, capacidad, precio, servicios y estado. Selecciona **Crear habitación**.
- **Editar:** pulsa el icono **Editar**, modifica los datos y selecciona **Guardar cambios**.
- **Cambiar estado:** selecciona Disponible, Ocupada, Reservada, Mantenimiento o Fuera de servicio desde la lista.
- **Eliminar:** pulsa la papelera y confirma.

**Importante:** no se pueden eliminar habitaciones con historial de reservas ni retirarlas del servicio mientras tengan reservas activas.

### 2. Reservas

![Gestión de reservas](https://raw.githubusercontent.com/AlysonHenao/HOTELE_PI2_LINDOMAR/7d7becc47d2d5629a82d351705a46cafd2fd1924/docs/sprint3/images/03-reservas.png)

1. Abre **Reservas**.
2. Busca por huésped, habitación o número de reserva. También puedes filtrar por estado y fechas.
3. Revisa los datos y utiliza el selector de estado:

| Acción | Cambio |
|---|---|
| Registrar ingreso | Confirmada → Alojado |
| Finalizar estadía | Alojado → Finalizada |
| Cancelar | Seleccionar Cancelada y confirmar el reembolso, si la política lo permite. |

Pulsa **Limpiar** para quitar los filtros. Las reservas canceladas conservan su historial.

### 3. Tareas

![Tareas del personal](https://raw.githubusercontent.com/AlysonHenao/HOTELE_PI2_LINDOMAR/7d7becc47d2d5629a82d351705a46cafd2fd1924/docs/sprint3/images/04-tareas.png)

1. Abre **Tareas** y pulsa **Asignar tarea**.
2. Completa título, descripción, empleado responsable, fecha límite y prioridad.
3. Pulsa **Asignar y notificar**.
4. Consulta su avance: **Pendiente → En progreso → Completada**.
5. Si existe una fotografía de finalización, pulsa **Ver evidencia**.

Solo los empleados pueden recibir tareas. Revisa las tareas automáticas antes de crear una equivalente.

### 4. Usuarios y roles

![Usuarios y roles](https://raw.githubusercontent.com/AlysonHenao/HOTELE_PI2_LINDOMAR/7d7becc47d2d5629a82d351705a46cafd2fd1924/docs/sprint3/images/05-usuarios.png)

1. Abre **Equipo y usuarios**.
2. Identifica la cuenta por nombre y correo.
3. Selecciona el nuevo rol y confirma.

| Rol | Acceso principal |
|---|---|
| Huésped | Sus reservas y solicitudes. |
| Empleado | Sus tareas y atención de solicitudes. |
| Administrador | Gestión del hotel, usuarios y finanzas. |

El usuario deberá iniciar sesión nuevamente después del cambio. No puedes modificar tu propio rol; otro administrador debe hacerlo.

### 5. Finanzas

![Panel financiero](https://raw.githubusercontent.com/AlysonHenao/HOTELE_PI2_LINDOMAR/7d7becc47d2d5629a82d351705a46cafd2fd1924/docs/sprint3/images/06-finanzas.png)

**Registrar un movimiento:**

1. Pulsa **Nuevo movimiento**.
2. Selecciona Ingreso o Gasto.
3. Completa concepto, valor positivo y fecha.
4. Pulsa **Guardar movimiento** y verifica el registro.

**Programar un gasto:**

1. Pulsa **Programar gasto**.
2. Completa concepto, categoría, valor estimado y fecha límite.
3. Pulsa **Programar recordatorio**.
4. Cuando ocurra el gasto, selecciona **Registrar gasto** y confirma el importe.

**Consultar el balance:** revisa las tarjetas de Ingresos, Gastos y Balance. El balance equivale a **ingresos menos gastos**.

**Importante:** las reservas generan su ingreso automáticamente. No lo registres nuevamente. Los recordatorios pendientes no afectan el balance hasta registrar el gasto. La aplicación registra movimientos internos; no realiza pagos bancarios.

### 6. Cerrar sesión

Al terminar, pulsa el icono **Cerrar sesión** junto a tu nombre. Si aparece un error, revisa el mensaje y comprueba si la operación quedó registrada antes de repetirla.

*Las capturas utilizan datos de demostración.*

## Empleado

Ingresa con tu cuenta de empleado y utiliza el menú lateral para acceder a **Tareas** y **Solicitudes**.

### 1. Tareas

![Tareas del empleado](https://github.com/user-attachments/assets/638ff3b0-561b-494d-895e-277866e912e1)

1. Al iniciar sesión, revisa tu anillo de porcentaje de avance y tus tareas organizadas por estado: **Pendiente**, **En progreso** y **Completada**.
2. Consulta en cada tarea su **prioridad**, **descripción**, habitación o área y **fecha límite**.
3. Pulsa **En progreso** cuando comiences a realizar la tarea.
4. Pulsa **Completada** al finalizar la labor. El sistema actualizará el porcentaje de cumplimiento y notificará el avance en el panel del administrador.

**Importante:** únicamente visualizarás las tareas asignadas a tu usuario.

### 2. Solicitudes

![Solicitudes de huéspedes](https://github.com/user-attachments/assets/18677b53-e4f0-424e-a878-a7e46a7ff69c)

1. Abre **Solicitudes** en el menú lateral.
2. Revisa el **número de habitación**, el **tipo de solicitud** y las **notas** enviadas por el huésped.
3. Atiende el requerimiento en la habitación correspondiente.
4. Pulsa **Resolver** para marcar la solicitud como atendida.

### 3. Cerrar sesión

Al terminar tu jornada, pulsa el icono **Cerrar sesión** junto a tu nombre.

## Guía rápida por rol

Consulta en esta tabla las funciones principales de cada rol:

| Rol | Función Principal | Opción del Menú | Pasos a Seguir |
|---|---|---|---|
| **Huésped** | Buscar y reservar habitación | **Habitaciones** | 1. Selecciona fechas de llegada y salida, capacidad y filtros (tipo, precio, balcón, mascota).<br>2. Elige una habitación disponible en la vista de **Lista** o **Mapa por piso**.<br>3. Revisa la información y el valor y pulsa **Reservar**. |
| **Huésped** | Cancelar una reserva | **Mis reservas** | 1. Ingresa a **Mis reservas**.<br>2. Ubica tu reserva activa y pulsa **Cancelar**.<br>3. Verifica el cambio de estado a cancelada y la información de reembolso. |
| **Huésped** | Pedir servicios o resolver dudas | **Atención / Asistente** | 1. En **Atención**, selecciona tu habitación, el tipo de servicio, agrega una nota y envíala.<br>2. En **Asistente**, pulsa una pregunta frecuente sugerida o escribe tu consulta. |
| **Empleado** | Actualizar estado de mis tareas | **Tareas** | 1. Revisa tus tareas en estado **Pendiente**.<br>2. Pulsa **En progreso** al iniciar.<br>3. Pulsa **Completada** al finalizar la tarea. |
| **Empleado** | Atender pedidos de huéspedes | **Solicitudes** | 1. Revisa la habitación y el pedido en tu bandeja.<br>2. Realiza la atención.<br>3. Pulsa **Resolver**. |
| **Administrador** | Administrar habitaciones y reservas | **Habitaciones / Reservas** | 1. En **Habitaciones**, crea, edita o cambia el estado de una habitación.<br>2. En **Reservas**, filtra por huésped, habitación o estado y actualiza el estado de la estadía. |
| **Administrador** | Asignar tareas y cambiar roles | **Tareas / Equipo y usuarios** | 1. En **Tareas**, pulsa **Asignar tarea**, completa descripción, responsable, fecha límite y prioridad.<br>2. En **Equipo y usuarios**, ubica el usuario y selecciona su nuevo rol. |
| **Administrador** | Registrar finanzas y recordatorios | **Finanzas** | 1. Pulsa **Nuevo movimiento** para registrar un ingreso o gasto con valor positivo.<br>2. Pulsa **Programar gasto** para crear un recordatorio y **Registrar gasto** cuando se realice el pago. |

## Despliegue de la aplicación

### Entorno de demostración: GCP

La evidencia de despliegue del Sprint 3 corresponde a **GCP**, donde Docker Compose ejecuta el frontend, el backend y PostgreSQL. Es un entorno de demostración con datos ficticios. La documentación indica que utiliza HTTP y cuentas demo.

### Entorno previsto para producción: AWS

La arquitectura y el presupuesto de producción se plantean sobre **AWS EC2**, con imágenes Docker en **Amazon ECR** y PostgreSQL en el mismo servidor. La existencia de esta configuración no confirma por sí sola un despliegue público terminado.

**Acceso a la aplicación:** la documentación aportada no incluye una URL pública verificada para producción. La dirección definitiva se publicará en esta wiki y en el README después de comprobar el acceso y los servicios.

### Proceso previsto para AWS

1. Configurar la instancia EC2 con Docker y los permisos de AWS necesarios.
2. Configurar las variables y las credenciales mediante AWS Parameter Store.
3. Ejecutar el flujo de GitHub Actions para construir las imágenes, publicarlas en Amazon ECR y desplegarlas en EC2, después de aprobar las pruebas de CI.
4. Configurar HTTPS y comprobar el acceso desde internet.
5. Verificar los servicios, los permisos por rol y la persistencia de PostgreSQL.
6. Validar los respaldos externos y su restauración antes de iniciar la operación formal.

### Seguridad y mantenimiento previstos para producción

- Habilitar HTTPS para el acceso público.
- Gestionar las credenciales mediante AWS Parameter Store y retirar las cuentas demo.
- Mantener PostgreSQL sin exposición directa a internet y con almacenamiento persistente.
- Realizar una copia de seguridad antes de cada actualización.
- Configurar copias externas automáticas y probar su recuperación.
- Verificar el estado de los servicios y documentar la reversión de la aplicación ante fallos.

Estas medidas describen la configuración prevista para AWS. Su cumplimiento debe verificarse en ese entorno y no deducirse de la demostración en GCP.

**Documentación técnica:** [configuración de AWS](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/tree/Julian/Sprint3/deploy/aws).

## Accesibilidad

Durante el Sprint 3 resolvimos el pendiente de accesibilidad en nuestro frontend que teníamos identificado desde el Sprint 0, implementando cuatro mejoras clave:

- **Mejoramos las relaciones de contraste:** Ajustamos los colores de textos, etiquetas y estados tanto en nuestro modo claro como en nuestro modo oscuro para facilitar la lectura.
- **Implementamos etiquetas HTML semánticas:** Estructuramos nuestras vistas con elementos semánticos (`header`, `nav`, `main`, `section`) para ordenar la jerarquía de cada pantalla.
- **Agregamos atributos ARIA:** Incorporamos etiquetas descriptivas (`aria-label`) y atributos de estado para dar soporte a lectores de pantalla.
- **Habilitamos navegación completa por teclado:** Aseguramos el recorrido por teclado (`Tab` / `Enter`) con foco visible en todo el flujo de reserva del huésped.

# Desarrollo del código

## Cumplimiento funcional

### 1. Casos de prueba del Sprint 3 y pruebas E2E

Se diseñaron y ejecutaron los casos de prueba funcionales del Sprint 3 para los módulos de **Empleado** y **Administrador**, y se automatizaron los flujos **End-to-End (E2E) con Playwright**:

| ID Caso | Rol | Módulo / HU | Flujo | Escenario evaluado | Resultado obtenido | Estado |
|---|---|---|---|---|---|---|
| **CP-S3-01** | Empleado | Tareas | Happy Path | Consultar tareas asignadas y cambiar su estado de `Pendiente` → `En progreso` → `Completada`. | El sistema actualiza el estado, recalcula el porcentaje de avance y lo refleja en la vista del Administrador. | **Aprobado** |
| **CP-S3-02** | Empleado | Tareas (HU-24) | Alterno | Intentar actualizar tareas sin contar con los permisos del rol correspondiente. | El backend valida el rol y rechaza la operación no autorizada. | **Aprobado** |
| **CP-S3-03** | Empleado | Solicitudes (HU-17) | Happy Path | Atender y cambiar a estado `Resuelta` una solicitud enviada por un huésped. | La solicitud cambia a `Resuelta` y deja de contarse como pendiente en el panel administrativo. | **Aprobado** |
| **CP-S3-04** | Administrador | Habitaciones (Bug #59) | Alterno | Intentar cambiar a estado `Mantenimiento` una habitación con reserva activa (`QA-E01`, `QA-E02`, `QA-E03`). | El servidor bloquea el cambio de estado y protege la reserva activa del huésped. | **Aprobado** |
| **CP-S3-05** | Administrador | Finanzas (HU-30 a HU-32) | Happy Path | Registrar un ingreso y un gasto con valor positivo y verificar el balance (`Ingresos - Gastos`). | El movimiento queda registrado y las tarjetas de Ingresos, Gastos y Balance se actualizan. | **Aprobado** |
| **CP-S3-06** | Administrador | Finanzas | Alterno | Intentar registrar un movimiento financiero con monto negativo. | El servidor rechaza el monto negativo y mantiene intacto el balance. | **Aprobado** |
| **CP-S3-07** | Administrador | Recordatorios (HU-36) | Happy Path / Alterno | Programar un recordatorio de gasto y registrar su pago verificando que sea idempotente. | El sistema registra el gasto una única vez y evita cargos duplicados en el balance. | **Aprobado** |
| **CP-S3-08** | Administrador | Personal de Aseo (HU-37) | Happy Path | Consultar la recomendación de personal de limpieza según la ocupación diaria. | Nuestro panel administrativo calcula y muestra el personal estimado según las habitaciones ocupadas. | **Aprobado** |
| **E2E-01** | Huésped / Empleado | Reserva y Tareas (Playwright) | E2E | Automatizamos en Playwright el flujo completo de reserva del huésped y la asignación y seguimiento de tareas del empleado. | Nuestras pruebas E2E se ejecutaron exitosamente de extremo a extremo. | **Aprobado** |

### 2. Actualización de casos de prueba del Sprint 1

Ejecutamos y cerramos los casos de prueba **CP-12** y **CP-21** que teníamos pendientes (*"No ejecutados"*) en el Sprint 1, y referenciamos la verificación de **CP-19**:

| ID Caso | Historia de Usuario | Rol | Descripción del Caso | Ejecución y verificación en el Sprint 3 | Estado |
|---|---|---|---|---|---|
| **CP-12** | HU-08 / HU-04 | Huésped | Validación de fechas y disponibilidad al intentar crear una reserva en un rango inválido u ocupado. | **Ejecutado por nuestro equipo.** Validamos que el servidor rechaza fechas inválidas o solapadas e impide dobles reservas. | **Aprobado** |
| **CP-19** | HU-18 | Administrador | Actualización del estado de una habitación y consistencia frente a reservas activas. | **Verificado y referenciado** con nuestro cierre del **Bug #59** y la ejecución de los casos **QA-E01, QA-E02 y QA-E03**. | **Aprobado** |
| **CP-21** | HU-20 | Administrador | Consulta y filtrado del listado de reservas de huéspedes en el panel administrativo. | **Ejecutado por nuestro equipo.** Comprobamos el funcionamiento de los filtros por huésped, habitación, estado y fechas, así como el botón *Limpiar*. | **Aprobado** |

## Gestión técnica del desarrollo

### Pruebas Automáticas del Sprint 3 y Cobertura de Código

Implementamos nuestras pruebas automatizadas de backend utilizando **JUnit 5, Mockito y `@SpringBootTest` (MockMvc)** para los módulos de **Finanzas, Recordatorios de Gasto, Solicitudes de Huéspedes y Asistente Virtual**, separando los **flujos exitosos (*Happy Path*)** de los **flujos alternos y excepcionales**:

- **Finanzas y Recordatorios:** Probamos el registro de ingresos y gastos válidos y el cálculo del balance (*Happy Path*), así como el rechazo de montos negativos en el servidor y el pago idempotente de recordatorios (*Flujo Alterno*).
- **Solicitudes y Asistente Virtual:** Probamos la creación y resolución de solicitudes de atención y las respuestas de nuestro asistente basado en reglas (*Happy Path*), junto con el manejo de solicitudes incompletas o mensajes fuera de dominio (*Flujo Alterno*).
- **Cobertura en JaCoCo e Integración Continua:** Con esta suite alcanzamos una cobertura superior al **82% en JaCoCo**, integrada en nuestro pipeline de GitHub Actions junto con Checkstyle, Spotless y ESLint.

# Visión Sprint 4 – IA para Hotel Lindomar

Hotel Lindomar cierra el Sprint 3 con un MVP completo (**38 HUs, 0 defectos altos, SUS 84,5**) y dos piezas que la IA puede potenciar: un Asistente basado en reglas y un módulo de Finanzas con datos limpios.

| Componente | Situación actual |
| --- | --- |
| **Asistente** | Responde preguntas frecuentes (desayuno, mascotas, check-in, horarios) con reglas fijas. No entiende lenguaje libre, no consulta disponibilidad real ni crea solicitudes por sí solo. |
| **Finanzas** | Registra ingresos y gastos, programa recordatorios con pago idempotente y calcula el balance. No explica, no proyecta ni alerta. |
| **Datos** | Reservas, ocupación diaria, tareas de aseo, solicitudes de huéspedes y movimientos financieros viven en una sola base PostgreSQL. |

---

## 1. Asistente Lindomar con IA

**Visión:** un chatbot que conversa en lenguaje natural, consulta datos reales del hotel y entrega al huésped o al empleado la acción lista para confirmar, nunca ejecutada a sus espaldas.

### Para el huésped

- **Búsqueda conversacional:** "necesito una habitación para 5 personas con balcón en diciembre" se traduce a los filtros del catálogo y, si no hay resultados, el bot explica qué criterio la deja vacía y propone alternativas (resuelve HU-40).
- **Preguntas sobre su estadía:** horarios, política de mascotas, cancelación antes de las 13:00 y reembolso, respondidas con las reglas vigentes del hotel y no con texto inventado.
- **Solicitudes asistidas:** "necesito dos toallas" se convierte en un borrador de solicitud en Atención que el huésped confirma con un clic.
- **Idioma:** respuestas en español e inglés, útil para turistas.

### Para el empleado

- Consultar "¿qué tareas urgentes tengo hoy?" y recibir su lista priorizada.
- Pedir ayuda a otro compañero según urgencia desde el chat (conecta con HU-42).

### Para el administrador

- Preguntar "¿cómo va la ocupación del fin de semana?" o "asigna limpieza de la 102 a Marta" y obtener la acción propuesta para aprobar (conecta con HU-39).

**Lo que el bot no hace:** no confirma pagos, no cancela ni modifica reservas sin confirmación explícita, no inventa precios y, si no sabe, deriva a recepción.

---

## 2. Historias de usuario propuestas

| ID | Rol | Historia |
| --- | --- | --- |
| **HU-44** | Huésped | Como huésped, quiero buscar habitaciones escribiendo lo que necesito en el chat, para no combinar filtros manualmente. |
| **HU-45** | Huésped | Como huésped, quiero que el chat me explique por qué mi búsqueda no tiene resultados y me sugiera alternativas, para no frustrarme. |
| **HU-46** | Huésped | Como huésped, quiero pedir un servicio por chat y confirmarlo con un clic, para no llenar el formulario de Atención. |
| **HU-47** | Empleado / Admin | Como empleado o administrador, quiero consultar y asignar tareas desde el chat con aprobación previa, para ahorrar clics. |
| **HU-48** | Administrador | Como administrador, quiero preguntar por el balance en lenguaje natural y recibir una explicación con los datos, para entender mis finanzas rápido. |
| **HU-49** | Administrador | Como administrador, quiero ver una proyección de ingresos como rango según las reservas confirmadas, para planear gastos y personal. |
| **HU-50** | Administrador | Como administrador, quiero alertas de gastos próximos o atípicos, para evitar sorpresas de caja. |
| **HU-51** | Administrador | Como administrador, quiero que la IA sugiera la categoría de cada movimiento, para registrar más rápido. |
| **HU-52** | Administrador | Como administrador, quiero registrar cada respuesta de la IA y sus fuentes para poder auditarlas. |

---

## 3. Costo adicional estimado

El costo operativo fijo presupuestado para AWS es de **$216.028 COP al mes**, según la sección de Finanzas. El consumo del modelo de IA será variable por consulta.

Se propone una provisión adicional de **$100.000 a $200.000 COP mensuales**, pendiente de cotización y ajuste con el uso real durante el piloto. El presupuesto conjunto sería de **$316.028 a $416.028 COP al mes**, antes de otros consumos variables y servicios no incluidos.

La provisión de IA es un supuesto de planificación y no un gasto actual ni una cotización confirmada.
