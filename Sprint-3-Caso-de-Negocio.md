# Sprint 3 borrador — Caso de negocio

[Volver al índice](Sprint-3-Borrador)

## 1. Resumen ejecutivo

Hotel Lindomar dispone de un MVP web para consultar habitaciones, gestionar reservas, atender solicitudes, coordinar tareas y registrar movimientos internos del hotel. La entrega académica reúne código, documentación y evidencia de pruebas; la adopción comercial exige cerrar seguridad, continuidad, operación y financiación.

El juicio provisional es **Viable con ajustes**, sujeto a aprobación del PO. El costo inicial presupuestado es COP 28.130.000; los beneficios monetarios no están demostrados con datos del hotel y el escenario base conservador no recupera esa inversión en doce meses.

[COMPLETAR: aprobación del resumen, alcance contractual y objetivos medibles; obtener acta del PO y documento maestro].

## 2. Descripción del negocio

Los usuarios previstos son huéspedes, empleados y administradores. La propuesta consiste en centralizar disponibilidad y reservas y hacer visible la atención y el trabajo operativo. No se acredita que el hotel ya haya sustituido sus registros ni adoptado la plataforma diariamente.

[COMPLETAR: ubicación, capacidad, operación actual, volumen de reservas, canales de venta, problema cuantificado y responsables del hotel; obtener entrevista y validación del PO].

## 3. Análisis de mercado

El público objetivo incluye viajeros que reservan alojamiento y personal que necesita coordinar el servicio. Las pruebas recibidas identifican fricciones de filtros y asignación de tareas; esa muestra no permite estimar demanda, participación de mercado ni ingresos.

[COMPLETAR: segmentación, tamaño y fuentes del mercado, competidores, comparación de precios, ventajas y retroalimentación incorporada; recuperar las secciones aprobadas del caso de negocio y Semana 14].

## 4. Producto y servicio

**Producto:** aplicación web con perfiles huésped, empleado y administrador y datos persistentes. **Servicio:** instalación, configuración, capacitación, soporte y mantenimiento, cuyos responsables y condiciones deben acordarse con el hotel. Un registro financiero de la app no equivale a una transacción bancaria.

[COMPLETAR: propuesta de valor aprobada, alcance de soporte, propiedad/licencia, niveles de servicio y criterios de entrega; obtener acuerdo con PO].

## 5. Finanzas

### 5.1 Inversión preoperativa

Se conserva el presupuesto original. **Supuesto presupuestal; valida el PO:** cantidades, dedicaciones, tarifas y contratación efectiva no están acreditadas por facturas. Cada subtotal se calcula como costo unitario × cantidad.

| **RUBROS** | **UNIDAD** | **COSTO UNITARIO (COP)** | **CANTIDAD** | **SUBTOTAL (COP)** |
|---|---|---:|:---:|---:|
| **PERSONAL** | | | | **$ 23.100.000** |
| Scrum Master / Project Lead (Alyson Henao) | Mes (medio tiempo) | $ 1.600.000 | 3.5 | $ 5.600.000 |
| Backend & Cloud Architect (José Luis Restrepo) | Mes (medio tiempo) | $ 1.500.000 | 3.5 | $ 5.250.000 |
| Full-Stack Developer (Julián Jimenez) | Mes (medio tiempo) | $ 1.400.000 | 3.5 | $ 4.900.000 |
| UX/UI Designer & QA Tester (Emily Cardona) | Mes (medio tiempo) | $ 1.100.000 | 3.5 | $ 3.850.000 |
| QA Tester & Usability Lead (Fabiola Valencia) | Mes (medio tiempo) | $ 1.000.000 | 3.5 | $ 3.500.000 |
| **EQUIPOS** | | | | **$ 2.450.000** |
| Depreciación / Uso de Laptops de desarrollo (5 equipos) | Mes/equipo | $ 120.000 | 17.5 | $ 2.100.000 |
| Equipos periféricos para pruebas de usabilidad (micrófonos, cámaras de testeo) | Global | $ 350.000 | 1 | $ 350.000 |
| **LICENCIAS** | | | | **$ 780.000** |
| Licencias de herramientas de diseño colaborativo (Figma Pro) | Mes / usuario | $ 60.000 | 6 (2 usuarios × 3 meses) | $ 360.000 |
| Servicios de CI/CD y análisis de código (GitHub Team / Actions adicionales) | Mes | $ 70.000 | 3 | $ 210.000 |
| Entorno de base de datos y staging para pruebas de integración | Mes | $ 70.000 | 3 | $ 210.000 |
| **ACTIVOS DIGITALES** | | | | **$ 380.000** |
| Adquisición de dominio web comercial (.com / .co por 1 año) | Anual | $ 120.000 | 1 | $ 120.000 |
| Certificados SSL / Gestión DNS Cloudflare | Configuración | $ 0 | 1 | $ 0 |
| Kit de componentes visuales, iconografía y banco de imágenes hoteleras | Paquete | $ 260.000 | 1 | $ 260.000 |
| **TRANSPORTE Y LOGÍSTICA** | | | | **$ 520.000** |
| Desplazamientos para levantamiento de requerimientos y reuniones con PO | Visitas | $ 30.000 | 8 | $ 240.000 |
| Transporte e insumos para sesiones presenciales de pruebas de usabilidad con usuarios | Sesiones | $ 70.000 | 4 | $ 280.000 |
| **REGISTRO DE PROPIEDAD INTELECTUAL** | | | | **$ 250.000** |
| Registro de obra y soporte lógico (Software) ante la DNDA (Trámite gratuito en Colombia) | Trámite | $ 0 | 1 | $ 0 |
| Gastos notariales, depósito legal de código y asesoría de licenciamiento | Global | $ 250.000 | 1 | $ 250.000 |
| **PUBLICIDAD Y COMERCIALIZACIÓN** | | | | **$ 650.000** |
| Material promocional de lanzamiento para huéspedes (Habladores para habitaciones, pendón recepción) | Lote impreso | $ 400.000 | 1 | $ 400.000 |
| Campaña digital de expectativa y social media para reservas directas | Campaña inicial | $ 250.000 | 1 | $ 250.000 |
| **TOTAL INVERSIÓN PRE-OPERACIÓN** | | | | **$ 28.130.000** |

Verificación: personal = 5.600.000 + 5.250.000 + 4.900.000 + 3.850.000 + 3.500.000 = **23.100.000**. Equipos = 2.100.000 + 350.000 = **2.450.000**. Licencias = 360.000 + 210.000 + 210.000 = **780.000**. Activos = 120.000 + 0 + 260.000 = **380.000**. Logística = 240.000 + 280.000 = **520.000**. Registro/asesoría = 0 + 250.000 = **250.000**. Publicidad = 400.000 + 250.000 = **650.000**.

Total = 23.100.000 + 2.450.000 + 780.000 + 380.000 + 520.000 + 250.000 + 650.000 = **COP 28.130.000**. Las tarifas cero son supuestos del presupuesto original; no prueban que un servicio ya esté contratado ni que un certificado esté instalado.

### 5.2 Operación mensual en AWS

**Supuestos; valida el PO:** 730 h/mes, EC2 t3.small en Norte de Virginia como escenario de cálculo, PostgreSQL en la misma instancia, 30 GB de disco y 2 GB de imágenes. Conversión presupuestal de **4.000 COP/USD**, no TRM observada. Requiere cotización vigente y prueba de capacidad.

| Rubro | Cálculo mensual (COP) | Subtotal |
|---|---|---:|
| EC2 | 730 × USD 0,0209 × 4.000 | 61.028 |
| EBS | 30 GB × USD 0,08 × 4.000 | 9.600 |
| IPv4 | 730 × USD 0,005 × 4.000 | 14.600 |
| ECR | 2 GB × USD 0,10 × 4.000 | 800 |
| Dominio corregido | 120.000 ÷ 12 | 10.000 |
| Soporte preventivo | 4 h × 30.000 | 120.000 |
| **Total fijo corregido** | 61.028 + 9.600 + 14.600 + 800 + 10.000 + 120.000 | **216.028** |

La tabla anterior de la wiki sumaba **212.028 = 61.028 + 9.600 + 14.600 + 800 + 6.000 + 120.000**. Se conserva como referencia solicitada, pero **no es un costo real facturado**. Corregir el dominio produce **212.028 − 6.000 + 10.000 = 216.028**. No es aritméticamente posible conservar ambos totales como una misma base. Se elimina el rango 350.000–500.000 sin sustento.

Costos variables, todos **supuestos a validar por PO**: disco adicional = GB × 0,08 USD × 4.000 = GB × COP 320/mes; transferencia facturable = GB × 0,09 USD × 4.000 = GB × COP 360; respaldo externo = GB × 0,03 USD × 4.000 = GB × COP 120/mes; imágenes adicionales = GB × 0,10 USD × 4.000 = GB × COP 400/mes; soporte adicional = horas × COP 30.000. Son provisiones, especialmente transferencia y backup, pendientes de cotización, impuestos y franquicias. Evitar doble conteo de capacidad incluida.

**Vₘ = 320Dₘ + 360Tₘ + 120Bₘ + 400Eₘ + 30.000Hₘ**, con consumos adicionales por mes. **Costo operativo Cₘ = 216.028 + Vₘ**. [COMPLETAR: cotización AWS, dominio, impuestos, consumo y modalidad de pago anual o mensual; obtenerlos con PO y responsable de nube].

El dominio inicial ya está incluido en preoperación: su prorrateo es costo económico de uso, no un segundo pago anual. La proyección siguiente es económica; para tesorería, restar el prorrateo ya pagado y registrar la renovación solo cuando corresponda. [COMPLETAR: cronograma real de pagos y capitalización; validar con PO].

### 5.3 Beneficios y ahorro de comisiones

**Supuestos ilustrativos de la versión anterior; valida el PO:** ventas mensuales de alojamiento F = COP 15.000.000 y proporción migrada desde OTA a canal directo q = 35 %. El ahorro no se aplica sobre toda la facturación: **F × q × comisión**.

- Al 15 %: 15.000.000 × 0,35 × 0,15 = **COP 787.500/mes**.
- Al 18 %: 15.000.000 × 0,35 × 0,18 = **COP 945.000/mes**.

Solo se cuentan ventas que antes pagaban comisión y efectivamente migran a directo. Si el hotel **hoy no usa OTAs**, el ahorro por este concepto es **COP 0 = ventas OTA migradas (0) × comisión**; vender directamente no genera por sí mismo una comisión evitada. [COMPLETAR: confirmar uso actual de OTAs, ventas comisionadas, tarifa contractual y proporción migrable; obtener registros comerciales del hotel y aprobación del PO].

Los ahorros previamente propuestos por sobreventa y limpieza se excluyen del beneficio base: faltan incidentes, costo por incidente, horas y tarifas observadas. No sumar tiempo ahorrado como dinero si no reduce gasto ni genera ingreso realizable. [COMPLETAR: mediciones de pérdidas y horas antes/después; obtener recepción, nómina y PO].

### 5.4 Proyección económica de doce meses

**Supuesto conservador, valida el PO:** inversión económica completa al mes 0; ahorros reconocidos Aₘ = 0 mientras no se acrediten; Vₘ se deja explícito, nunca se presume consumo gratuito. Meses relativos a la puesta en operación, aún sin fecha real. Cada fila usa **flujo acumulado = −28.130.000 + suma(Aₘ − 216.028 − Vₘ)**.

| Mes | Inversión (COP) | Operación (COP) | Ahorros reconocidos | Flujo acumulado (COP) |
|---|---:|---|---:|---|
| 0 | 28.130.000 | 0 (sin operación) | 0 | −28.130.000 |
| 1 | 0 | 216.028 + V1 | 0 | −28.130.000 − 1 × 216.028 − ΣV(1…1) = −28.346.028 − ΣV(1…1) |
| 2 | 0 | 216.028 + V2 | 0 | −28.130.000 − 2 × 216.028 − ΣV(1…2) = −28.562.056 − ΣV(1…2) |
| 3 | 0 | 216.028 + V3 | 0 | −28.130.000 − 3 × 216.028 − ΣV(1…3) = −28.778.084 − ΣV(1…3) |
| 4 | 0 | 216.028 + V4 | 0 | −28.130.000 − 4 × 216.028 − ΣV(1…4) = −28.994.112 − ΣV(1…4) |
| 5 | 0 | 216.028 + V5 | 0 | −28.130.000 − 5 × 216.028 − ΣV(1…5) = −29.210.140 − ΣV(1…5) |
| 6 | 0 | 216.028 + V6 | 0 | −28.130.000 − 6 × 216.028 − ΣV(1…6) = −29.426.168 − ΣV(1…6) |
| 7 | 0 | 216.028 + V7 | 0 | −28.130.000 − 7 × 216.028 − ΣV(1…7) = −29.642.196 − ΣV(1…7) |
| 8 | 0 | 216.028 + V8 | 0 | −28.130.000 − 8 × 216.028 − ΣV(1…8) = −29.858.224 − ΣV(1…8) |
| 9 | 0 | 216.028 + V9 | 0 | −28.130.000 − 9 × 216.028 − ΣV(1…9) = −30.074.252 − ΣV(1…9) |
| 10 | 0 | 216.028 + V10 | 0 | −28.130.000 − 10 × 216.028 − ΣV(1…10) = −30.290.280 − ΣV(1…10) |
| 11 | 0 | 216.028 + V11 | 0 | −28.130.000 − 11 × 216.028 − ΣV(1…11) = −30.506.308 − ΣV(1…11) |
| 12 | 0 | 216.028 + V12 | 0 | −28.130.000 − 12 × 216.028 − ΣV(1…12) = −30.722.336 − ΣV(1…12) |

Operación fija anual = 12 × 216.028 = **COP 2.592.336**. Necesidad económica bruta a doce meses = 28.130.000 + 2.592.336 + ΣV = **COP 30.722.336 + ΣV**. No significa deuda requerida: descontar inversiones ya pagadas y aportes confirmados. En caja, si el dominio del primer año ya se pagó al mes 0, evitar duplicarlo: 30.722.336 − 120.000 = **COP 30.602.336 + ΣV**, antes de otros ajustes contables/tributarios. [COMPLETAR: gastos ya incurridos, efectivo disponible, aportes, impuestos y flujo de caja real; obtener PO].

### 5.5 Escenarios, equilibrio, payback y financiación

**Escenarios de sensibilidad, todos supuestos pendientes de validación del PO; no son pronósticos aprobados.** V es el costo variable mensual de cada escenario, por cotizar. Los ahorros no incluyen beneficios sin medición.

| Escenario | Ahorro bruto mensual A | Beneficio neto mensual N = A − 216.028 − V | Recuperación simple de inversión |
|---|---|---|---|
| Pesimista: sin OTA y sin ahorros demostrados; V más alto por definir | 0 | −216.028 − V | No hay payback con N ≤ 0 |
| Base conservador: no reconocer ahorros no verificados | 0 | −216.028 − V | No hay payback hasta demostrar beneficios |
| Optimista condicional: migración OTA al 18 % | 15.000.000 × 35 % × 18 % = 945.000 | 945.000 − 216.028 − V = 728.972 − V | 28.130.000 ÷ (728.972 − V), si positivo |

Sensibilidad adicional al 15 %: N = 787.500 − 216.028 − V = **571.472 − V**. Con V = 0 únicamente como límite matemático, no costo real, payback = 28.130.000 ÷ 571.472 = **49,22 meses**; al 18 % = 28.130.000 ÷ 728.972 = **38,59 meses**. Los costos variables alargan esos plazos; se elimina el payback 15–17 meses sin beneficio neto verificable.

**Equilibrio operativo:** A ≥ 216.028 + V al mes. Si se valida F = 15.000.000 y comisión 15 %, q mínimo = (216.028 + V) ÷ (15.000.000 × 0,15); con V = 0 como límite = **9,60 %**. Al 18 %, q mínimo = (216.028 + V) ÷ 2.700.000; límite = **8,00 %**. **Recuperación en doce meses:** A ≥ 28.130.000 ÷ 12 + 216.028 + V = **2.560.194,67 + V** por mes, superior al ahorro OTA ilustrativo. No confundir equilibrio operativo con recuperación de la inversión.

**Burn rate neto operativo:** max(0, 216.028 + V − A) COP/mes. **Runway:** efectivo disponible después de inversión ÷ burn rate; si burn rate es cero, no hay agotamiento por este flujo, pero siguen pendientes reservas y otros gastos. **Financiación requerida:** max(0, pagos pendientes de inversión + egresos de caja de doce meses − ahorros realizables − efectivo/aportes confirmados). [COMPLETAR: fuente de financiamiento, condiciones, aportes y caja inicial; obtener PO]. No se inventa una duración de runway sin caja disponible.

## 6. Riesgos

### 6.1 Inventario y evaluación

Se preservan R1–R7 y se amplía el inventario. Arquitectura evaluada: AWS EC2, nodo único con PostgreSQL. **Supuesto cualitativo; valida PO con Tech Lead:** puntuaciones propuestas, no frecuencias medidas. La wiki publicada usa 5 × 5, con posible = 3, probable = 4 y mayor = 4; no permite reconstruir la escala completa del documento maestro.

[COMPLETAR: escala oficial completa, definiciones de P/I, umbrales y tolerancia del documento maestro; obtener aula virtual y PO]. Hasta cotejarla, se usa escala provisional P e I de 1 a 5, de menor a mayor; puntaje P × I. No se atribuyen bandas oficiales a valores no verificados.

| ID | Riesgo | P | I | P × I | Condición abierta |
|---|---|---:|---:|---:|---|
| R1 | Indisponibilidad de EC2/contenedores | 3 | 4 | 12 | Un nodo; despliegue AWS fallido; recuperación sin evidencia en AWS |
| R2 | Pérdida/corrupción de PostgreSQL | 3 | 4 | 12 | Backup externo y restauración verificable en AWS pendientes |
| R3 | Sobreventa o mantenimiento incompatible | 2 | 4 | 8 | Validaciones no acreditan ausencia absoluta de incidentes |
| R4 | Acceso no autorizado/credenciales expuestas | 4 | 4 | 16 | HTTPS, retirada de demo y secretos externos pendientes de verificación |
| R5 | Errores de uso/adopción del personal | 3 | 3 | 9 | P4 no completó asignación; capacitación sin duración medida |
| R6 | Corte de internet en el hotel | 3 | 3 | 9 | Respaldo móvil no probado con el hotel |
| R7 | Regresiones al integrar cambios | 3 | 4 | 12 | CI exitoso no equivale a ausencia de defectos |
| R8 | Mercado: adopción o reservas directas insuficientes | 3 | 4 | 12 | Demanda y uso actual de OTAs sin validar |
| R9 | Legal: tratamiento indebido de datos personales | 3 | 5 | 15 | Política, autorizaciones y atención de derechos por verificar |
| R10 | Financiero: TRM, consumos y fondos insuficientes | 4 | 4 | 16 | Costos en USD y financiación sin aprobar |

### 6.2 Cuadrícula de probabilidad e impacto

Filas: probabilidad P; columnas: impacto I. Ubicaciones provisionales consistentes con la tabla.

| P \ I | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 5 | — | — | — | — | — |
| 4 | — | — | — | R4, R10 | — |
| 3 | — | — | R5, R6 | R1, R2, R7, R8 | R9 |
| 2 | — | — | — | R3 | — |
| 1 | — | — | — | — | — |

### 6.3 RACI por actividad

**Propuesta de gobernanza; valida PO**, sin afirmar nombramientos oficiales. R ejecuta, A responde por aprobación, C consulta e I recibe información. Un solo A por actividad. [COMPLETAR: nombres y aceptación de los roles PO, SM, Tech Lead, desarrolladores, QA y stakeholder; obtener acta del equipo/cliente].

| Actividad | PO | SM | Tech Lead | Desarrolladores | QA | Stakeholder |
|---|---|---|---|---|---|---|
| Identificar riesgos | A | R | R | R | R | C |
| Estimar P/I y priorizar | A | R | R | C | C | C |
| Aprobar presupuesto y tolerancia | A | R | C | I | C | C |
| Diseñar y aplicar controles técnicos | C | I | A | R | C | I |
| Verificar controles y repruebas | C | I | C | R | A | I |
| Coordinar incidentes | I | A | R | R | C | I |
| Revisar obligaciones sobre datos | A | R | C | C | C | C |
| Monitorear costos y TRM | A | R | C | I | I | C |
| Aceptar riesgo residual y cerrar | A | R | C | I | C | C |

### 6.4 Prevención y respuesta

Las acciones son planes propuestos. Los tiempos son **objetivos supuestos, validados por PO**, no SLA contratados ni mediciones. RTO/RPO de recuperación: [COMPLETAR: objetivos aprobados y pruebas; obtener Tech Lead y PO].

| Riesgo | Prevención | Disparador | Responsable propuesto | Pasos reactivos | Objetivo de respuesta inicial |
|---|---|---|---|---|---|
| R1 | Healthchecks, monitoreo externo y versión anterior | Web inaccesible o error 502/504 | Tech Lead | Revisar EC2 y logs; revertir app si causó el incidente; comprobar catálogo y reservas; coordinar registro temporal | 15 min |
| R2 | Backup externo cifrado, retención y simulacro | Datos ausentes, corrupción o disco perdido | Tech Lead + desarrolladores | Pausar escrituras; conservar evidencia; restaurar en base aislada; conciliar reservas; autorizar recuperación con PO | 30 min |
| R3 | Validar cruces, estados y concurrencia | Conflicto de habitación/fechas | Desarrolladores + recepción | Bloquear nueva asignación conflictiva; verificar reservas; acordar reubicación con recepción y huésped; corregir y probar | Atención inmediata en recepción; plazo técnico por acordar |
| R4 | HTTPS verificado, mínimo privilegio, retirar demo y rotar secretos | Credencial expuesta o acceso sospechoso | Tech Lead | Restringir acceso; revocar sesiones; rotar claves; preservar logs; verificar alcance y coordinar con PO | 20 min |
| R5 | Manual, campos visibles y ensayo por rol | Abandono o duda repetida | QA + UX | Registrar pasos; guiar en entorno ficticio; corregir acceso/confirmación; repetir tarea sin guía | Dentro del turno; duración por acordar |
| R6 | Probar conectividad alternativa y procedimiento de recepción | Corte de internet | SM + recepción | Validar red móvil; registrar operaciones temporalmente; conciliar al recuperar conexión | 5 min |
| R7 | Revisión independiente y checks obligatorios verificados | CI falla o regresión reportada | QA + desarrolladores | Detener integración/despliegue; reproducir en el SHA; corregir en rama; ejecutar casos afectados; revisar PR | 1 h |
| R8 | Validar canales, demanda y entrenamiento | Uso por debajo del objetivo aprobado | PO + stakeholder | Revisar embudo y fricciones; ajustar adopción; revisar beneficio esperado y decisión comercial | Siguiente revisión comercial; fecha por acordar |
| R9 | Inventario de datos, política, autorización aplicable y retención | Reclamo del titular o incidente de datos | PO + asesoría competente | Restringir tratamiento afectado; preservar evidencia; evaluar obligaciones; atender derechos y comunicaciones legales aplicables | Inmediata evaluación; términos legales por validar |
| R10 | Alertas de costo, cotización y reserva aprobada | Consumo/TRM supera presupuesto | PO + SM | Revisar factura y recursos; ajustar capacidad/retención; financiar o limitar gastos con aprobación; actualizar proyección | Siguiente revisión de costos; umbral por aprobar |

La [Ley 1581 de 2012](https://www1.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=49981) establece el marco de protección de datos personales, derechos de los titulares y deberes del responsable. El proyecto debe verificar política, finalidades, autorización aplicable, seguridad y canal de consultas/reclamos. Esta revisión documental no acredita cumplimiento legal. [COMPLETAR: responsable del tratamiento, avisos, autorizaciones y revisión jurídica del flujo con PO].

## 7. Viabilidad

| Dimensión | Juicio provisional | Fundamento y condición |
|---|---|---|
| Técnica | Viable con ajustes | React, Spring Boot y PostgreSQL cuentan con código y CI. AWS no está acreditado como operativo; cerrar R1, R2 y R4 con pruebas reales |
| Económica | Viable con ajustes, condicionada | Equilibrio exige ahorro ≥ 216.028 + V; no hay evidencia suficiente de beneficio ni fondos. Base no recupera inversión; si PO no confirma financiación/beneficios, reclasificar como Inviable para explotación comercial |
| Operativa | Viable con ajustes | Resultados desiguales en administración; corregir asignación, comprobar capacitación, soporte y contingencias con personal del hotel |

No se declara viabilidad total. **Para hacerlo real:** verificar URL y HTTPS desde internet; retirar cuentas demo de producción; rotar credenciales y gestionar su fuente fuera de la VM; probar backups externos y restauración; aprobar política de datos y soporte; medir carga y costos; aprobar fondos; capacitar y validar tareas por rol. La configuración AWS usa secretos recuperados a un archivo local de ejecución: un gestor externo no elimina por sí solo toda copia del secreto dentro de la VM.

[COMPLETAR: decisión final Viable / Viable con ajustes / Inviable, riesgos aceptados, condiciones, fecha y firma del PO; obtener revisión de cierre].
