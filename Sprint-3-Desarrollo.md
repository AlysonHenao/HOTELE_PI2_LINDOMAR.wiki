# Sprint 3 borrador — Desarrollo

[Volver al índice](Sprint-3-Borrador)

## 1. Backlog y trazabilidad

Consulta de GitHub del 04/11/2026: se encontraron trece historias con etiqueta Sprint 3, todas con issue cerrado. Cierre de issue no demuestra por sí mismo aceptación de PO ni aprobación de todos los criterios. Referencia de código: [main aa3fcf3](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/commit/aa3fcf3faf7abb96fa4a5c50687ed18fed8804f3).

| ID / issue | Título | Estado GitHub y alcance verificado | Evidencia | Casos de prueba / pendiente |
|---|---|---|---|---|
| [HU-03](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/3) | Información personal | Cerrada; vista de perfil presente en main | [Código main](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/blob/main/frontend/src/main.jsx) | [COMPLETAR: PR específico y casos de lectura/edición/permisos; obtener responsable HU-03] |
| [HU-10](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/10) | Modificar reserva propia | Cerrada; integrada | [PR #95](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/pull/95) | GuestStaySprint3IntegrationTest: cotización, cambio, permisos, versión, concurrencia y diferencia financiera |
| [HU-12](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/12) | Solicitar asistencia | Cerrada; integrada | [PR #95](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/pull/95) | GuestStaySprint3IntegrationTest: estadía propia vigente, validaciones, reintentos y estados |
| [HU-19](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/19) | Eliminar habitación | Cerrada; PR integrado | [PR #100](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/pull/100) | [COMPLETAR: casos de borrado permitido, reservas/historial y permisos; obtener QA] |
| [HU-21](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/21) | Modificar reserva de huésped como admin | Cerrada; falta rastrear aceptación | [Código main](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/blob/main/backend/src/main/java/co/lindomar/web/HotelController.java) | [COMPLETAR: PR y casos específicos administrativos, distintos de HU-10; obtener responsable] |
| [HU-22](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/22) | Gestionar cancelaciones | Cerrada; integrada | [PR #93](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/pull/93) | [COMPLETAR: casos exactos de elegibilidad, origen, historial y reembolso del SHA final; obtener QA] |
| [HU-23](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/23) | Gestionar cuentas | Cerrada; PR integrado | [PR #100](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/pull/100) | [COMPLETAR: casos de creación, edición y restricciones; obtener QA] |
| [HU-29](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/29) | Avisos de tareas | Cerrada; integrada | [PR #93](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/pull/93) | [COMPLETAR: casos de destinatario, lectura y reasignación; obtener responsable] |
| [HU-30](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/30) | Registrar ingresos | Cerrada; integrada | [PR #95](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/pull/95) | FinanceSprint3IntegrationTest: importe/fecha/concepto/rol; CP-S3-05/06 de wiki anterior, evidencia final pendiente |
| [HU-31](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/31) | Registrar gastos | Cerrada; integrada | [PR #95](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/pull/95) | FinanceSprint3IntegrationTest: validación y movimientos; evidencia final pendiente |
| [HU-32](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/32) | Consultar balance | Cerrada; integrada | [PR #95](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/pull/95) | Balance ingresos − gastos; recordatorio pendiente no afecta saldo |
| [HU-36](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/36) | Programar recordatorios | Cerrada; PRs integrados | [PR #94](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/pull/94), [PR #95](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/pull/95) | FinanceSprint3IntegrationTest: pago repetido/simultáneo, edición e historial; CP-S3-07 por vincular a evidencia |
| [HU-37](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/37) | Recomendar personal de aseo | Cerrada; PR integrado | [PR #94](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/pull/94) | [COMPLETAR: prueba de fórmula, umbrales, ocupación cero y CP-S3-08; obtener QA y PO] |

La ficha HU-10 antigua decía no priorizada; el estado actual cambia con el PR #95 integrado. Los recordatorios se reportan como HU-36, aunque haya comentarios históricos HU-15 en código.

## 2. Cierre del backlog

Conteo observado: **13 cerradas ÷ 13 issues etiquetados Sprint 3 = 100 % de cierre de issues**, no 100 % de aceptación funcional ni del proyecto. [COMPLETAR: backlog comprometido oficial, cambios de alcance y aceptación por criterio con PO; obtener tablero y acta de review].

Propuestas HU-39…HU-43: pendientes según [tabla de decisiones de usabilidad](Sprint-3-Pruebas-de-Usabilidad#6-hallazgos-y-decisiones). No enlazar con los issues #39…#43: son épicas de autenticación, búsqueda, reservas, servicios y asistente. No se cierran mejoras solo por redactarlas.

## 3. Pruebas y calidad

[Suite GuestStaySprint3IntegrationTest en main](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/blob/main/backend/src/test/java/co/lindomar/GuestStaySprint3IntegrationTest.java) y [FinanceSprint3IntegrationTest](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/blob/main/backend/src/test/java/co/lindomar/FinanceSprint3IntegrationTest.java) permiten revisar flujos válidos, excepciones, permisos y concurrencia. Ejemplos identificables: `quoteHasNoSideEffectsAndChangeAdjustsIncomeAndPreparation`, `twoChangesCannotClaimSameRoomAndPeriod` y `simultaneousAssistanceRetriesCreateOnlyOneRequest`.

Ejecución histórica local del 01/11/2026: 106 invocaciones, 0 fallos y 0 errores; cobertura de líneas **867 ÷ (867 + 192) × 100 = 81,87 %**. [Resumen histórico conservado](https://raw.githubusercontent.com/wiki/AlysonHenao/HOTELE_PI2_LINDOMAR/sprint3-borrador-evidence/quality-summary-2026-11-01.json). Su propio encabezado identifica árbol de trabajo sin commit; no es cobertura de main final y no sustenta «>82 %».

[CI exitoso del SHA final consultado](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/actions/runs/41860731641). [COMPLETAR: descargar y enlazar artefactos Surefire/JaCoCo/Checkstyle del mismo SHA, totales finales y cobertura por líneas/instrucciones; obtener Actions]. Sin esos reportes no se sustituye el dato histórico por una métrica final inventada.

Los CP-S3-01…08, CP-12, CP-19 y CP-21 aparecen en la wiki anterior como aprobados. [COMPLETAR: para cada caso, fecha, pasos, entrada, esperado, obtenido, ejecutor, SHA, captura y defecto asociado; obtener matriz QA]. La wiki sola no acredita más de 35 pruebas ni 100 % de aprobación. Playwright/E2E: [COMPLETAR: código, comando, entorno y reporte de ejecución; obtener QA]. El workflow CI consultado no ejecuta Playwright.

Reproducción:

```powershell
cd backend
mvn --batch-mode --no-transfer-progress verify
cd ../frontend
npm ci
npm run lint
npm run build
```

Java 21 y Node 22 según CI. Consultar reportes generados en backend/target y artefactos de Actions; no reutilizar resultados de otro SHA.

## 4. Evidencia de Git

Se observaron ramas `Julian/Sprint3`, `Sprint3/Jose`, `alyson/sprint3-hu36-hu37`, `alyson/sprint3-hu19-hu23` y PRs integrados a main. Los PR #93, #94, #95 y #100 permiten revisar autor, cambios, revisión y merge. [COMPLETAR: acuerdo formal de estrategia de ramas y revisión independiente, responsables y checks obligatorios; obtener equipo/administración GitHub].

El historial contiene mensajes `fix:`, `feat(...)` y `build(deps)` junto con mensajes libres: no se afirma una convención obligatoria universal. **Propuesta:** `tipo(área): cambio breve`, con referencia a HU/issue y validación en PR; tipos feat, fix, docs, test y build. [COMPLETAR: convención aprobada por equipo; obtener acuerdo técnico].

## 5. Checklist de README

- [x] Explica propósito, perfiles y ejecución local con Docker.
- [x] Incluye comandos de pruebas y alcance de HU-10/HU-12 y HU-22/HU-29.
- [x] Enlace técnico de este borrador apunta a main.
- [ ] Incluir **[COMPLETAR: URL verificada]**, enlace al borrador y manual de huésped en README por cambio documental revisable.
- [ ] Separar credenciales demo de instrucciones de producción y verificar que no existan en entorno público.
- [ ] Confirmar versión de ejecución, variables, respaldo/restauración y limitaciones actuales con responsable.
- [ ] Registrar aceptación final y enlaces a reportes/ceremonias accesibles para evaluación.

## 6. Ceremonias

Consultar [registro de ceremonias](Sprint-3-Ceremonias). Los registros semanales vacíos de octubre/noviembre no se rellenan con reuniones inventadas.
