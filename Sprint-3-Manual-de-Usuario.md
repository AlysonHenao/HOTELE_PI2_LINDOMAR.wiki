# Manual de usuario — Hotel Lindomar

**Sprint 3 · Proyecto Integrador 2 · EAFIT**

## Propósito e índice

Guía de consulta para huéspedes, empleados y administradores. Explica dónde encontrar las opciones y cómo comprobar que una acción quedó registrada. Necesitas navegador y conexión a internet. Las capturas pendientes deben tomarse en main actualizado con datos ficticios. No se reutilizan imágenes históricas como evidencia de la versión final.

1. [Huésped: manual completo](Sprint-3-Manual-Huesped).
2. [Administrador](#administrador).
3. [Empleado](#empleado).
4. [Preguntas frecuentes de huésped](Sprint-3-Manual-Huesped#9-preguntas-frecuentes).
5. [Dudas de administración y soporte](#dudas-de-administración-y-soporte).

Dirección: **[COMPLETAR: URL verificada]**.

## Huésped

Consulta el [capítulo completo de Huésped](Sprint-3-Manual-Huesped), con registro, inicio de sesión, filtros, reserva, Mis reservas, modificación, cancelación y reembolso, Atención, Asistente, salida y preguntas frecuentes. Las capturas que faltan están señaladas como `[CAPTURA: descripción]`.

## Administrador

### Inicio: Resumen e indicador de personal de aseo

Al ingresar, revisa **Resumen**: ocupación, habitaciones, reservas, solicitudes, tareas y balance. La tarjeta **Estimación de personal** muestra la recomendación de personas de aseo y su explicación según los datos registrados; no significa que ya se haya contratado o asignado ese personal.

[CAPTURA: pantalla inicial de administrador en main con la tarjeta Estimación de personal y su explicación, usando datos ficticios].

Para asignar trabajo entra al menú **Tareas** y pulsa **Asignar tarea**. El indicador de aseo por sí mismo no acredita una asignación ni se presenta como acceso directo ya implementado. Completa título, descripción, responsable, fecha límite y prioridad. Después de **Asignar y notificar**, localiza la tarea en la lista y comprueba título, empleado, fecha y estado. Si no la encuentras, revisa el mensaje antes de crear otra.

La descripción sirve para indicar qué debe hacerse y dónde, por ejemplo, dejar toallas en una habitación. Es obligatoria aunque la pantalla no muestre un asterisco. Si la fecha actual se rechaza, revisa el mensaje y reporta el caso; no cambies la fecha solo para ocultar un error. La incidencia de la prueba necesita diagnóstico.


Ingresa con tu cuenta de administrador y utiliza el menú lateral para acceder a **Habitaciones, Reservas, Tareas, Equipo y usuarios y Finanzas**.

### 1. Habitaciones

[CAPTURA: Inventario de habitaciones en main actualizado, con datos ficticios]

- **Crear:** pulsa **Nueva habitación**, completa número, piso, tipo, capacidad, precio, servicios y estado. Selecciona **Crear habitación**.
- **Editar:** pulsa el icono **Editar**, modifica los datos y selecciona **Guardar cambios**.
- **Cambiar estado:** selecciona Disponible, Ocupada, Reservada, Mantenimiento o Fuera de servicio desde la lista.
- **Eliminar:** pulsa la papelera y confirma.

**Importante:** no se pueden eliminar habitaciones con historial de reservas ni retirarlas del servicio mientras tengan reservas activas.

### 2. Reservas

[CAPTURA: Gestión de reservas en main actualizado, con datos ficticios]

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

[CAPTURA: Tareas del personal en main actualizado, con datos ficticios]

1. Abre **Tareas** y pulsa **Asignar tarea**.
2. Completa título, descripción, empleado responsable, fecha límite y prioridad.
3. Pulsa **Asignar y notificar**.
4. Consulta su avance: **Pendiente → En progreso → Completada**.
5. Si existe una fotografía de finalización, pulsa **Ver evidencia**.

Solo los empleados pueden recibir tareas. Revisa las tareas automáticas antes de crear una equivalente.

### 4. Usuarios y roles

[CAPTURA: Usuarios y roles en main actualizado, con datos ficticios]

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

[CAPTURA: Panel financiero en main actualizado, con datos ficticios]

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

[CAPTURA: Tareas del empleado en main actualizado, con datos ficticios]

1. Al iniciar sesión, revisa tu anillo de porcentaje de avance y tus tareas organizadas por estado: **Pendiente**, **En progreso** y **Completada**.
2. Consulta en cada tarea su **prioridad**, **descripción**, habitación o área y **fecha límite**.
3. Pulsa **En progreso** cuando comiences a realizar la tarea.
4. Pulsa **Completada** al finalizar la labor. Si se solicita una fotografía y no puedes adjuntarla, informa a soporte; no se ha acreditado una corrección del fallo reportado en la prueba de usabilidad. La aplicación actualizará el porcentaje de cumplimiento y notificará el avance en el panel del administrador.

**Importante:** únicamente visualizarás las tareas asignadas a tu usuario.

### 2. Solicitudes

[CAPTURA: Solicitudes de huéspedes en main actualizado, con datos ficticios]

1. Abre **Solicitudes** en el menú lateral.
2. Revisa el **número de habitación**, el **tipo de solicitud** y las **notas** enviadas por el huésped.
3. Atiende el requerimiento en la habitación correspondiente.
4. Usa las acciones disponibles para avanzar de **Abierta** a **En progreso** y luego a **Resuelta** cuando esté atendida. Revisa el estado final antes de repetir la acción.

### 3. Cerrar sesión

Al terminar tu jornada, pulsa el icono **Cerrar sesión** junto a tu nombre.



## Dudas de administración y soporte

| Pregunta | Orientación |
|---|---|
| ¿Dónde asigno tareas? | En el menú Tareas, botón Asignar tarea. |
| ¿Cómo compruebo la asignación? | Busca el título en la lista y verifica empleado, fecha y estado. |
| ¿La tarjeta de aseo ya asignó el trabajo? | Muestra una estimación. La asignación se confirma en Tareas. |
| ¿Puedo dejar notas como toallas o vino? | Escribe instrucciones claras en Descripción y comprueba responsable y plazo. |
| ¿Por qué pide descripción si no tiene asterisco? | Es un campo obligatorio; la mejora de su señalización está pendiente de reprueba. |
| ¿Dónde cambio el rol? | En Equipo y usuarios. Lee los permisos y confirma la cuenta correcta. |
| ¿Por qué alguien debe volver a entrar después del cambio de rol? | El cambio invalida sus sesiones anteriores. |
| ¿Qué hago si no puedo cargar evidencia? | Reporta el error con pasos y captura anonimizada; no se da por corregido el fallo observado. |

Soporte: [COMPLETAR: contacto oficial de recepción, soporte técnico, responsable y horarios; obtener PO]. Incluye pantalla, pasos, hora y mensaje; no compartas claves ni datos de huéspedes en la wiki pública.

[COMPLETAR: revisión final de los tres perfiles y capturas contra el entorno entregado; obtener responsables de manuales y aceptación del PO].

## Estado de las capturas del manual

Se descargó `origin/main` y se preparó una copia separada en el commit **aa3fcf3faf7abb96fa4a5c50687ed18fed8804f3**. No se generaron capturas nuevas en esta revisión: la herramienta de control de navegador se detuvo al no poder verificar con suficiente confianza la URL activa en Windows. No se sustituyen por capturas de una versión anterior.

[COMPLETAR: capturar y revisar visualmente las pantallas del manual desde main actualizado, anotar SHA, fecha y entorno, y sustituir cada marcador CAPTURA; obtener acceso funcional al navegador y QA]. La reproducción local es un entorno de demostración; no acredita una URL pública ni resultados de producción.
