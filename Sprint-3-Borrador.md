# Sprint 3 borrador — Hotel Lindomar

Proyecto Integrador 2 · EAFIT · Entrega: **04/11/2026**.

Documento de revisión, pendiente de validación del equipo y del Product Owner (PO). Conserva la [página actual del Sprint 3](Sprint-3) para comparar. No constituye acta de aceptación ni autorización de producción.

## Índice de la entrega

1. [Caso de negocio: finanzas, riesgos y viabilidad](Sprint-3-Caso-de-Negocio).
2. [Pruebas de usabilidad: protocolo, resultados y decisiones](Sprint-3-Pruebas-de-Usabilidad).
3. [Manual de usuario: huésped, administrador y empleado](Sprint-3-Manual-de-Usuario).
4. [Despliegue, accesibilidad desde internet y documentación](Sprint-3-Despliegue).
5. [Desarrollo, backlog y evidencia técnica](Sprint-3-Desarrollo).
6. [Ceremonias y sustentación](Sprint-3-Ceremonias).
7. [Informe de cierre](Sprint-3-Informe-de-Cierre).
8. [Pendientes y contradicciones corregidas](Sprint-3-Revision-Editorial).

## Fuentes y límites de la revisión

- Wiki publicada, revisión `9e9486d`, y observaciones de participantes entregadas por Julián en la conversación. Los participantes se identifican por códigos.
- Código y estados de issues/PR consultados el 04/11/2026. Referencia técnica: [`main`, aa3fcf3](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/commit/aa3fcf3faf7abb96fa4a5c50687ed18fed8804f3).
- [CI del commit de referencia: exitoso](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/actions/runs/41860731641). [Deploy AWS del mismo commit: fallido](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/actions/runs/41861195546). No se atribuyen resultados de otra rama al commit final.
- [COMPLETAR: adjuntar el documento maestro del Sprint 3 y las diapositivas de Semana 14; obtenerlos del aula virtual o del equipo y cotejar rúbrica, escala de riesgos y retroalimentación]. No estaban disponibles entre los archivos recibidos.
- Todo supuesto financiero requiere validación del **PO**. Las cifras de costos de nube son presupuestales, no facturas.

## Decisiones editoriales

Se adopta **AWS EC2 + Docker Compose + ECR + GitHub Actions** como única arquitectura objetivo de este borrador. La página anterior registra un entorno histórico en GCP; ese antecedente no acredita un despliegue en AWS ni se traslada a su presupuesto. Confirmar con el PO la decisión antes del cierre.

**URL pública: [COMPLETAR: URL verificada].** La misma cadena debe aparecer en el README hasta que exista una verificación externa.

Las mejoras HU-39…HU-43 son propuestas de la wiki. No se enlazan a los issues #39…#43, que corresponden a épicas distintas. Implementación y aceptación se registran solo con PR, pruebas y evidencia.
