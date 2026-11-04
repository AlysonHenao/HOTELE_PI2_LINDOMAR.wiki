# Sprint 3 borrador — Ceremonias y sustentación

[Volver al índice](Sprint-3-Borrador)

## Evidencias de ceremonias

| Ceremonia | Evidencia requerida | Estado |
|---|---|---|
| Planning | Objetivo, capacidad, historias comprometidas, estimación y cambios de alcance | [COMPLETAR: fecha, asistentes y enlace a acta/tablero de planning; obtener SM] |
| Seguimiento / daily | Avances, bloqueos y decisiones | [COMPLETAR: registros reales y enlaces por fecha; obtener SM y Weekly] |
| Refinamiento | Criterios de aceptación y priorización de mejoras | [COMPLETAR: acta y decisión sobre propuestas HU-39…HU-43; obtener PO/SM] |
| Review | Demostración por HU, feedback y aceptación/rechazo | [COMPLETAR: acta, grabación autorizada y decisiones del PO; obtener equipo] |
| Retrospectiva | Qué funcionó, qué mejorar y acciones con responsable | [COMPLETAR: fecha, asistentes y compromisos; obtener SM] |
| Entrega y transferencia | Versión, documentación, accesos, riesgos y condiciones | [COMPLETAR: acta de cierre y aceptación condicionada del cliente; obtener PO] |

Comprobar permisos de acceso del profesor. Los nombres de los integrantes no prueban asistencia. La información vacía de Weekly se completa con registros reales.

## Guion propuesto de sustentación — cinco minutos

Distribución propuesta, a coordinar con el equipo; no acredita asistencia ni asignación definitiva. Cinco intervenciones de 60 s: **5 × 60 = 300 s = 5 min**. Preparar las pantallas antes de comenzar; no perder tiempo buscando enlaces.

| Tiempo | Integrante | Guion e indicación visual |
|---|---|---|
| 0:00–1:00 | Alyson Henao | «Hotel Lindomar integra reservas, atención y operación en tres perfiles. El Sprint 3 reúne estas historias y PRs en main. Distinguimos issues cerrados de aceptación del cliente: esta tabla muestra la evidencia y lo que falta». Mostrar índice y backlog. Cerrar con objetivo y límite de entrega |
| 1:00–2:00 | Julián Jiménez | «El huésped puede consultar, modificar una reserva elegible y solicitar Atención durante su estadía. Finanzas valida valores y evita duplicar un gasto al repetir el pago de un recordatorio. El reembolso es un registro interno, no una devolución bancaria automática». Mostrar Mis reservas y caso de pago repetido con evidencia del mismo SHA |
| 2:00–3:00 | José Luis Restrepo | «La arquitectura elegida para el borrador es AWS EC2 con Compose, ECR y Actions. CI pasó, pero el run de Deploy consultado falló: la URL pública sigue pendiente. Para operar faltan verificación HTTPS, gestión de secretos y prueba de respaldo externo/recuperación». Mostrar diagrama, runs y riesgos R1/R2/R4 |
| 3:00–4:00 | Fabiola Valencia | «La tabla suma once tareas, diez reportadas como completadas: 90,9 %. No implica éxito sin ayuda en todos los casos. Un administrador no asignó la tarea en cinco minutos y otro necesitó 2:27 y tuvo dudas de confirmación. Priorizamos acceso directo, campos obligatorios y reprueba». Mostrar tabla por participante y decisiones; mencionar tiempos/evidencias faltantes sin inventarlos |
| 4:00–5:00 | Emily Cardona | «El manual cubre los tres perfiles e incorpora las dudas observadas. El presupuesto estudiantil suma 8.500.000 (7.350.000 en especie + 1.150.000 de desembolso supuesto); corregir dominio lleva la base fija de 212.028 a 216.028 más variables. El ahorro OTA depende de uso real y migración de ventas; sin ello no afirmamos payback. El juicio es viable con ajustes, sujeto a las condiciones y aceptación del PO». Mostrar manual, finanzas y cierre condicionado |

Si un dato continúa como `[COMPLETAR]`, nombrarlo como pendiente. Las capturas de manual deben proceder del main actualizado; no presentar fotos o resultados históricos como repruebas de la versión final.
