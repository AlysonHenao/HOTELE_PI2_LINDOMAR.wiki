# Sprint 3 borrador — Informe de cierre

[Volver al índice](Sprint-3-Borrador)

## 1. Alcance y estado real

El MVP reúne búsqueda y reservas de huésped, solicitudes de atención, tareas de empleado y administración de habitaciones, cuentas, reservas y finanzas. Hay PRs integrados y CI exitoso para el SHA consultado. La aceptación del hotel, seguridad de producción, despliegue AWS y algunas evidencias siguen pendientes. No se declara cierre comercial completo.

Backlog, PR y pruebas: [Desarrollo](Sprint-3-Desarrollo). Resultados observados: [Usabilidad](Sprint-3-Pruebas-de-Usabilidad). Costos y juicio de viabilidad: [Caso de negocio](Sprint-3-Caso-de-Negocio).

## 2. Métricas y fuentes

| Afirmación anterior | Redacción revisada y fuente |
|---|---|
| 75 % menos tiempo de reserva | **Estimación previa no validada**. Medir (tiempo manual − tiempo app) ÷ tiempo manual × 100. [COMPLETAR: mediciones comparables, muestra, fechas y reporte; obtener recepción/QA] |
| 0 % overbooking | No acreditado como métrica operativa. Pruebas de conflictos y concurrencia no demuestran cero incidentes futuros. [COMPLETAR: incidentes ÷ reservas observadas, periodo y fuente; obtener recepción/issues] |
| 0 defectos altos | No acreditado sin corte de defectos y clasificación. [COMPLETAR: listado de issues abiertos/cerrados, severidad y fecha del cierre; obtener QA] |
| Cobertura >82 % | No verificada para main final. Histórico local: 867 ÷ 1.059 × 100 = 81,87 %, [resumen histórico](https://raw.githubusercontent.com/wiki/AlysonHenao/HOTELE_PI2_LINDOMAR/sprint3-borrador-evidence/quality-summary-2026-11-01.json). [COMPLETAR: reporte final del SHA aa3fcf3; obtener Actions] |
| 93,3 % de tareas completadas | Tabla recibida: 10 ÷ 11 × 100 = **90,9 % reportado**, con límites de corroboración y escenarios. [Detalle](Sprint-3-Pruebas-de-Usabilidad) |
| SUS promedio 84,5 | Media aritmética de valores declarados, no verificada con cuatro formularios faltantes. Solo P1 permite recalcular 33 × 2,5 = 82,5 |
| 100 % de 38 HUs / 580 h / 39 h por persona | [COMPLETAR: alcance contractual, esfuerzo real y fuente por integrante; obtener tablero/registro de horas/PO]. No se repiten como logros acreditados |
| Capacitación de 30 min o menos de 2 h | **Duración real no medida en fuentes recibidas**. [COMPLETAR: duración y contenido de capacitación efectivamente realizada; obtener acta y registro de PO/QA]. No se selecciona una de las cifras sin evidencia |

[CI aa3fcf3: exitoso](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/actions/runs/41860731641); [Deploy AWS aa3fcf3: fallido](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/actions/runs/41861195546). Un build correcto no demuestra un despliegue correcto.

## 3. Riesgo residual y tolerancia

No consta aceptación formal de riesgo residual por el PO. Se registran condiciones propuestas para una tolerancia limitada en demostración; no son autorización de producción. Los puntajes son los supuestos de la matriz, no valores residuales medidos.

| Riesgo | Estado real y condición abierta | Condición para aceptar/cerrar |
|---|---|---|
| R1: disponibilidad | Abierto; AWS falló y el diseño depende de un nodo | Run exitoso, monitoreo externo, rollback probado y contingencia de recepción acordada |
| R2: datos | Abierto; backup previo configurado no cubre pérdida de nodo ni acredita copia externa | Respaldo externo cifrado, restauración y conciliación probadas; RPO/RTO aprobados |
| R4: accesos y secretos | Abierto; HTTPS, cuentas demo y permisos/secretos de AWS no verificados | Verificar TLS, retirar demo, rotar credenciales, mínimo privilegio y gestión externa con permisos locales revisados |
| R3: disponibilidad de habitaciones | Controles presentes; ausencia de incidentes no demostrada | Pruebas finales y procedimiento de conciliación con recepción |
| R5: adopción | Asignación completada por un administrador y abandonada por otro | Mejorar acceso/confirmación, reprueba y capacitación medida |
| R6: internet | Dependencia de red; red móvil no ensayada con hotel | Ensayo de respaldo y registro temporal autorizado |
| R7: regresiones | CI exitoso; reportes/defectos finales por consolidar | Trazabilidad del SHA, severidades y revisión independiente |
| R8–R10: mercado, legal y financiero | Sin validación completa | Aprobación de beneficios/fondos, tratamiento de datos y cotización actualizada |

[COMPLETAR: acta de aceptación o rechazo de cada riesgo residual, responsable, fecha, límites y vigencia; obtener PO y stakeholder].

## 4. Sostenibilidad y condiciones de entrega

No se presupone nube gratuita. Operación de referencia previa = COP 212.028; dominio corregido: 212.028 − 6.000 + 120.000 ÷ 12 = **COP 216.028/mes + variables**, supuesto a validar por PO. El presupuesto estudiantil propuesto suma COP 8.500.000 = 7.350.000 de aportes en especie + 1.150.000 de desembolsos previstos, con cálculo en el caso de negocio y validación pendiente del PO. No existe recuperación demostrada de la inversión mientras no se acrediten ahorros netos y financiación.

Juicio provisional: **Viable con ajustes**, condicionado a evidencia técnica, operación segura, adopción y fondos. Puede pasar a Inviable económicamente si no se validan financiación y beneficios. Antes de uso real: HTTPS verificado, cuentas demo retiradas, secretos gestionados, copias externas probadas, política de datos, soporte y entrenamiento real.

## 5. Transferencia, pendientes y aceptación

Entregar repositorio en main, wiki, manuales, instrucciones de despliegue y recuperación, reportes del SHA final y registros de ceremonias. Transferir accesos por un canal privado, sin incluir claves en Markdown. [COMPLETAR: inventario entregado, responsables de soporte y aceptación firmada; obtener acta de PO].

Mejoras propuestas: HU-39 y HU-40 de alcance sencillo se recomiendan antes de cerrar Sprint 3 si el equipo las implementa y reprueba; HU-41 requiere diagnóstico de carga; HU-42 diseño de ayuda; HU-43 separa fotos ya integradas en PR #99 de correo pendiente. No se presentan como historias creadas ni terminadas por redactar este borrador.
