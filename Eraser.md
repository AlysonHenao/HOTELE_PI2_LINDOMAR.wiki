> **Nota:** Esta página sigue el orden exacto del *Documento maestro — Sprint 0* (Proyecto Integrador 2): **Definición del Producto → Diseño de la Arquitectura → Diseño de Interfaces**. Los puntos ya cubiertos en [Sprint 0](Sprint-0) se reescriben aquí para que esta página quede completa y autocontenida, sin modificar esa página. **Verificación importante:** varias funcionalidades descritas aquí **ya están implementadas** en el prototipo funcional del repositorio (`/backend`, `/frontend` — `docker compose up --build`), confirmado revisando el código fuente directamente. El estado real de cada una se marca explícitamente: ✅ implementado · ⚠️ parcial · ❌ pendiente.
>
> **Última actualización:** 05-08-2026

---

# Definición del Producto

## Sección 1. Generalidades del Proyecto

### Descripción del problema y su solución software

**Problema:** Hotel Lindomar actualmente no cuenta con una plataforma integrada para gestionar reservas, disponibilidad de habitaciones y operaciones internas del hotel. La mayoría de estos procesos dependen de procedimientos manuales o herramientas desconectadas, lo que dificulta mantener la información actualizada y aumenta la posibilidad de errores operativos. Los huéspedes no cuentan con una plataforma en línea donde puedan explorar fácilmente las habitaciones disponibles, comparar características o completar reservas según sus preferencias. Los administradores necesitan un sistema centralizado para supervisar las operaciones del hotel, mientras que los empleados requieren una forma estructurada de recibir y gestionar tareas diarias como solicitudes de mantenimiento. Estas limitaciones afectan tanto la satisfacción del cliente como la eficiencia operativa, aumentando tiempos de respuesta, reduciendo la precisión de la información y dificultando la comunicación entre el personal.

**Solución de software:** la solución propuesta es *Lindomar Hotel Management System*, una aplicación web que centraliza la gestión de reservas y las operaciones del hotel en una sola plataforma, con un entorno seguro e intuitivo donde cada usuario interactúa según su rol mediante un modelo de **Control de Acceso Basado en Roles (RBAC)**. Se definen tres roles:

- **Huésped:** se registra, inicia sesión, explora habitaciones disponibles y reserva según sus preferencias, filtrando por tipo, balcón, opción pet-friendly, capacidad, precio y servicios adicionales. Puede revisar, modificar o cancelar sus reservas cuando esté permitido.
- **Administrador:** gestiona la operación diaria del hotel desde un dashboard dedicado: disponibilidad de habitaciones, reservas, información de habitaciones, asignación de tareas de mantenimiento, ocupación, y cuentas/permisos de empleados.
- **Empleado:** acceso únicamente a funcionalidades operativas: recibe notificaciones, revisa tareas de mantenimiento o reparación asignadas, actualiza el progreso y reporta cuando finaliza.

Adicionalmente, hoy la solución ya incorpora **funcionalidades diferenciales** orientadas a la experiencia del huésped y a la simplicidad operativa de un hotel pequeño:

| # | Funcionalidad | Rol principal | Estado en el prototipo |
|---|---|---|---|
| 1 | **Balance financiero** — cada reserva pagada suma al balance, cada gasto registrado resta | Administrador | ⚠️ Parcial — el balance se calcula bien, pero el ingreso aún debe registrarse manualmente ([HU-14](https://github.com/jose1uis/HOTELE_PI2_LINDOMAR/issues/14)) |
| 2 | **Botón de atención a la habitación** — solicitar ayuda del personal con una observación opcional | Huésped → Empleado | ⚠️ Parcial — el huésped ya puede enviarla, pero el personal aún no tiene pantalla para atenderla ([HU-17](https://github.com/jose1uis/HOTELE_PI2_LINDOMAR/issues/17)) |
| 3 | **Asistente de información del hotel** — resuelve preguntas básicas (horarios, wifi, mascotas, piscina, check-in/out) | Huésped | ✅ Implementado (motor de reglas por palabra clave, no IA generativa todavía) |
| 4 | **Estimación de personal de aseo** según ocupación, para agilizar el checkout | Administrador | ✅ Implementado (fórmula simple sobre ocupación y reservas activas) |
| 5 | **Mapa de habitaciones tipo cine** — vista visual del estado de cada habitación | Administrador / Empleado | ✅ Implementado |
| 6 | **Recordatorios programados de gastos necesarios** (insumos, mantenimiento, facturas) | Administrador | ❌ Pendiente ([HU-15](https://github.com/jose1uis/HOTELE_PI2_LINDOMAR/issues/15)) |

```mermaid
flowchart LR
    R["Reserva pagada"] -->|"+ monto"| B(("Balance del Hotel"))
    G["Gasto registrado"] -->|"− monto"| B
    H["Huésped presiona<br/>botón de atención"] --> N["Solicitud + observación<br/>(opcional)"] --> P["Personal atiende<br/>y actualiza estado"]
```

**Por qué importan:** estas funcionalidades son el diferenciador central de Lindomar frente a los PMS genéricos del mercado (ver *Análisis de la competencia* más abajo) — dan control financiero sin procesos manuales, reducen la fricción del huésped durante la estadía, y mantienen el sistema simple para un administrador sin experiencia técnica en un hotel de tamaño pequeño/mediano (no se requiere infraestructura compleja tipo microservicios).

**Control de Acceso Basado en Roles (RBAC):** para garantizar la seguridad de la información, la aplicación implementa un modelo RBAC:
- Los **Huéspedes** solo acceden a su perfil y a las funcionalidades de reserva.
- Los **Empleados** acceden a tareas operativas y solicitudes asignadas por administradores.
- Los **Administradores** tienen acceso completo a la gestión hotelera.

### Personas y roles del proyecto

| Integrante | Rol principal | Rol secundario | Responsabilidades | Correo |
|---|---|---|---|---|
| Alyson Henao | Scrum Master | Arquitecta de software (si se requiere) | Liderar la metodología Scrum, planear y facilitar reuniones del equipo, remover impedimentos, monitorear el avance del proyecto y apoyar la definición de la arquitectura cuando sea necesario. | adhenaof@eafit.edu.co |
| Emily Cardona | Diseñadora UX/UI | Tester | Diseñar la experiencia y la interfaz de usuario, crear prototipos, validar la usabilidad de la plataforma y participar en pruebas funcionales. | ecardonac2@eafit.edu.co |
| Julián Jiménez | Desarrollador de software | — | Implementar las funcionalidades del sistema, desarrollar frontend y backend según el plan del proyecto, corregir errores y participar en la integración de componentes. | jjimenezg3@eafit.edu.co |
| José Luis Restrepo | Desarrollador de software | Arquitecto de software (si se requiere) | Desarrollar las funcionalidades del sistema y colaborar en el diseño de la arquitectura definiendo la estructura técnica, tecnologías y buenas prácticas. | jlrestrepot@eafit.edu.co |
| Fabiola Valencia | Diseñadora UX/UI | Tester | Diseñar interfaces intuitivas centradas en el usuario, crear prototipos, validar la experiencia de usuario y realizar pruebas de funcionalidad y usabilidad. | fvalenciab@eafit.edu.co |

### Público objetivo y contexto

```mermaid
flowchart TB
subgraph Usuarios
    G["Huésped"]
    A["Administrador"]
    E["Empleado"]
end
subgraph Sistema
    HMS["Lindomar Hotel<br/>Management System"]
end
subgraph Servicios_Externos
    AUTH["Servicio de Autenticación"]
    NOTIF["Servicio de Notificaciones"]
end
G -->|"Explorar habitaciones<br/>Reservar"| HMS
A -->|"Gestionar operación del hotel"| HMS
E -->|"Gestionar tareas asignadas"| HMS
HMS --> AUTH
HMS --> NOTIF
```

El sistema está dirigido a tres tipos de personas: **huéspedes** (público general que busca alojamiento y valora una experiencia ágil durante su estadía), **administradores** del hotel (sin perfil técnico, necesitan una herramienta simple para operar el negocio) y **empleados** operativos (personal de aseo/mantenimiento que necesita claridad sobre sus tareas). El sistema interactúa con servicios externos de autenticación y notificaciones.

### Descripción del proceso de interacción

**Interacción del Huésped**
1. Accede al sitio web del hotel.
2. Si no tiene cuenta, se registra; si ya la tiene, inicia sesión.
3. El sistema lo autentica y habilita las funcionalidades de huésped.
4. Explora las habitaciones disponibles.
5. Filtra por tipo, precio, capacidad, balcón, mascotas y servicios adicionales.
6. Selecciona una habitación y procede con la reserva.
7. El sistema verifica disponibilidad para las fechas seleccionadas.
8. Si está disponible, la reserva se confirma y se guarda.
9. Puede revisar, modificar o cancelar reservas cuando las políticas del hotel lo permitan.

**Interacción del Administrador**
1. Inicia sesión.
2. El sistema lo autentica y muestra el dashboard administrativo.
3. Gestiona información de habitaciones (crear, actualizar, eliminar, cambiar disponibilidad).
4. Gestiona las reservas de los huéspedes.
5. Asigna tareas de mantenimiento o reparación a empleados.
6. Monitorea la ocupación y la operación del hotel.
7. Gestiona cuentas y permisos de empleados.
8. El sistema guarda los cambios y notifica a los empleados cuando se asigna una nueva tarea.

**Interacción del Empleado**
1. Inicia sesión.
2. El sistema lo autentica y muestra las tareas asignadas.
3. Revisa solicitudes de mantenimiento o reparación.
4. Actualiza el estado de cada tarea (Pendiente, En progreso o Completada).
5. El sistema registra el progreso y notifica al administrador.

### Glosario de términos

| Término | Definición |
|---|---|
| **RBAC (Control de Acceso Basado en Roles)** | Modelo de seguridad que restringe el acceso al sistema según el rol asignado al usuario. |
| **Huésped** | Usuario que accede a la plataforma para explorar habitaciones y hacer reservas. |
| **Administrador** | Usuario responsable de gestionar la operación del hotel: habitaciones, reservas, empleados y mantenimiento. |
| **Empleado** | Usuario responsable de completar tareas operativas y de mantenimiento asignadas por administradores. |
| **Reserva** | Reservación hecha por un huésped sobre una habitación específica durante un período determinado. |
| **Disponibilidad de habitación** | Estado que indica si una habitación puede reservarse en un período dado. |
| **Habitación** | Unidad de alojamiento que puede reservarse; tiene atributos como capacidad, precio y servicios. |
| **Tarea de mantenimiento** | Actividad de reparación o mantenimiento asignada por un administrador a un empleado. |
| **Dashboard** | Interfaz administrativa usada para monitorear y gestionar la operación del hotel. |
| **Autenticación** | Proceso de verificar la identidad de un usuario antes de darle acceso al sistema. |
| **Autorización** | Proceso de determinar qué acciones puede realizar un usuario según su rol. |
| **Ocupación** | Estado actual de las habitaciones del hotel (ocupada, disponible, reservada). |
| **Notificación** | Mensaje generado por el sistema informando sobre asignación de tareas, actualizaciones o cambios en reservas. |
| **Filtros de habitación** | Opciones de búsqueda que permiten al huésped encontrar habitaciones según sus preferencias. |
| **Cuenta de usuario** | Perfil personal con la información y credenciales de acceso del usuario. |
| **Balance financiero** | Diferencia entre ingresos (reservas pagadas) y gastos registrados por el administrador. |
| **Solicitud de atención** | Petición de servicio enviada por un huésped desde su habitación al personal del hotel. |

## Sección 2. Determinación de necesidades

### Requisitos Funcionales

> **Nota sobre el proceso de elicitación:** la rúbrica exige documentar qué técnica de elicitación se usó, quién participó y cuándo se realizó, adjuntando evidencias. Esa sesión con el equipo/cliente todavía debe registrarse formalmente — la siguiente tabla queda como plantilla pendiente de diligenciar (no se debe inventar esta evidencia).

| Técnica utilizada | Fecha | Participantes | Evidencia |
|---|---|---|---|
| *(pendiente)* | *(pendiente)* | *(pendiente)* | *(adjuntar foto/grabación/acta)* |

A partir de la definición del producto y de una revisión directa del prototipo funcional ya construido en este repositorio (`/backend`, `/frontend`), se consolidaron los siguientes requisitos funcionales por épica. La columna **Estado** refleja lo verificado en el código fuente actual, no una suposición:

| ID | Épica | Historia | Estado en el prototipo |
|---|---|---|---|
| RF-01 | Autenticación y Cuentas | Como huésped/empleado/administrador, quiero iniciar sesión con mi correo y contraseña, para acceder a las funciones de mi rol | ✅ Login implementado — ⚠️ registro de nuevos huéspedes aún no existe |
| RF-02 | Autenticación y Cuentas | Como administrador, quiero gestionar las cuentas y roles del equipo | ⚠️ Parcial — la API lo permite pero falta exponerlo en la interfaz |
| RF-03 | Exploración y Reservas | Como huésped, quiero filtrar habitaciones por tipo, precio, capacidad, balcón, mascotas y fechas | ✅ Implementado |
| RF-04 | Exploración y Reservas | Como huésped, quiero ver las habitaciones en lista o en un mapa tipo cine | ✅ Implementado |
| RF-05 | Exploración y Reservas | Como huésped, quiero reservar una habitación indicando fechas y huéspedes | ✅ Implementado |
| RF-06 | Exploración y Reservas | Como huésped, quiero consultar, modificar o cancelar mis reservas | ✅ Consultar/cancelar — ⚠️ modificar aún no tiene interfaz |
| RF-07 | Gestión de Habitaciones | Como administrador, quiero crear, editar y eliminar habitaciones | ✅ Editar — ⚠️ crear/eliminar aún no tienen interfaz |
| RF-08 | Gestión de Habitaciones | Como administrador, quiero cambiar el estado de una habitación (disponible/ocupada/mantenimiento) | ✅ Implementado |
| RF-09 | Gestión de Reservas | Como administrador, quiero ver y actualizar el estado de todas las reservas | ✅ Implementado |
| RF-10 | Gestión Financiera | Como administrador, quiero que cada reserva pagada sume automáticamente al balance | ⚠️ Parcial — el balance existe, pero hoy el ingreso debe registrarse manualmente; no se genera solo al confirmar la reserva |
| RF-11 | Gestión Financiera | Como administrador, quiero registrar un gasto para que se descuente del balance | ✅ Implementado |
| RF-12 | Gestión Financiera | Como administrador, quiero recibir recordatorios de gastos necesarios pendientes | ❌ Pendiente |
| RF-13 | Atención al Huésped | Como huésped, quiero presionar un botón desde mi habitación para solicitar atención | ✅ Implementado |
| RF-14 | Atención al Huésped | Como huésped, quiero dejar una observación al solicitar atención | ✅ Implementado |
| RF-15 | Atención al Huésped | Como empleado/administrador, quiero ver y resolver las solicitudes de atención de los huéspedes | ❌ Pendiente — el huésped puede crear la solicitud pero ningún rol de staff tiene pantalla para atenderla |
| RF-16 | Atención al Huésped | Como huésped, quiero consultar un asistente con información básica del hotel | ✅ Implementado (reglas por palabra clave, no IA generativa todavía) |
| RF-17 | Mantenimiento y Tareas | Como administrador, quiero asignar tareas a empleados específicos | ✅ Implementado |
| RF-18 | Mantenimiento y Tareas | Como empleado, quiero ver mis tareas y actualizar su progreso | ✅ Implementado |
| RF-19 | Personal de Aseo | Como administrador, quiero ver una estimación del personal de aseo necesario según la ocupación | ✅ Implementado (fórmula simple sobre ocupación y reservas activas) |

*(Se marca como implementado solo lo verificado directamente en el código del prototipo. Esto no reemplaza la sustentación ni pruebas de aceptación formales con el cliente.)*

### Análisis de la competencia

Se identificaron tres soluciones reales de gestión hotelera (PMS) dirigidas, entre otros públicos, a hoteles pequeños e independientes:

| Aplicación | Empresa | Costo aproximado | Diferenciador de Lindomar |
|---|---|---|---|
| **Cloudbeds** | Cloudbeds, Inc. (EE. UU.) | Plan de entrada gratuito/freemium; planes pagos desde aprox. USD 150–200+/mes según el tamaño del hotel | Suite robusta orientada a *channel management* multi-canal (OTAs), pensada para hoteles medianos/cadenas. Implica mayor curva de aprendizaje y costo que no se ajusta al presupuesto ni a la simplicidad que necesita un hotel pequeño con un administrador no técnico como Lindomar. |
| **Little Hotelier** (SiteMinder) | SiteMinder Ltd. (Australia) | Aprox. €80–150/mes | Diseñado para hoteles pequeños, pero es un PMS + *channel manager* genérico. No incluye funcionalidades para la experiencia del huésped durante la estadía (botón de atención, asistente de información), ni herramientas operativas propias como el mapa de habitaciones tipo cine. |
| **RoomRaccoon** | RoomRaccoon (Países Bajos) | Cotización por hotel; enfocado en automatización operativa para hoteles pequeños | Fuerte en automatización de *revenue management* y precios dinámicos, pero no ofrece una experiencia interactiva en tiempo real para el huésped, que es un diferenciador central de la propuesta de Lindomar. |

**Ventaja competitiva de Lindomar:** a diferencia de los PMS genéricos del mercado (orientados principalmente a inventario, tarifas y distribución en OTAs), Lindomar centra su diferenciación en la **experiencia del huésped durante la estadía** y en la **simplicidad operativa para un hotel pequeño con un administrador no técnico** — funcionalidades que hoy no están cubiertas de forma nativa por ninguna de las tres soluciones analizadas.

*(Nota: precios de referencia pública; se recomienda verificarlos directamente con cada proveedor antes de citarlos en la sustentación, ya que cambian con frecuencia.)*

**Fuentes:** [Hotel Tech Report — Los 10 mejores programas de gestión hotelera de 2026](https://hoteltechreport.com/operations/hotel-management-software) · [Mews — 10 mejores programas de gestión hotelera](https://www.mews.com/es/blog/programas-de-gestion-hotelera) · [Mara Solutions — Mejores PMS para hoteles pequeños](https://www.mara-solutions.com/post/pms-system-for-small-hotels)

## Sección 3. User Story Mapping y Backlog del Producto

### Story Mapping

Resumen del *story map* (columnas = actividades del usuario en el orden en que ocurren). Se recomienda pasarlo a una herramienta visual como Miro o Canva para la sustentación, tal como sugiere la rúbrica; esta tabla ya trae la estructura lista para trasladar:

**Huésped**

| Autenticarse | Explorar y filtrar | Reservar | Gestionar mi reserva | Solicitar atención | Consultar asistente |
|---|---|---|---|---|---|
| Iniciar sesión ✅ | Buscar por filtros ✅ | Confirmar reserva ✅ | Cancelar ✅ | Enviar solicitud + observación ✅ | Preguntar información básica ✅ |
| Registrarme ⚠️ pendiente | Ver mapa tipo cine ✅ | | Modificar fechas ⚠️ pendiente | Ver estado de mi solicitud ✅ | |

**Empleado**

| Autenticarse | Ver tareas asignadas | Actualizar progreso | Atender solicitudes de habitación |
|---|---|---|---|
| Iniciar sesión ✅ | Ver tablero pendiente/en progreso/completada ✅ | Cambiar estado de tarea ✅ | ⚠️ pendiente (sin interfaz aún) |

**Administrador**

| Autenticarse | Ver indicadores | Gestionar habitaciones | Gestionar reservas | Gestionar finanzas | Asignar tareas | Gestionar equipo |
|---|---|---|---|---|---|---|
| Iniciar sesión ✅ | Dashboard con ocupación, balance, estimación de aseo ✅ | Editar ✅ / Crear y eliminar ⚠️ pendiente | Ver y actualizar estado ✅ | Registrar ingresos/gastos ✅ / Generación automática al reservar ⚠️ pendiente / Recordatorios ⚠️ pendiente | Asignar y priorizar ✅ | Ver equipo ✅ / Editar roles ⚠️ pendiente |

### Backlog

El backlog completo — **24 historias de usuario en 9 épicas** — se gestiona como **GitHub Issues** en este repositorio: **[ver Backlog completo](https://github.com/jose1uis/HOTELE_PI2_LINDOMAR/issues)**. Cada historia está etiquetada con su épica (`epic-*`) y las seleccionadas para el Sprint 1 tienen además la etiqueta [`sprint-1`](https://github.com/jose1uis/HOTELE_PI2_LINDOMAR/issues?q=is%3Aissue+label%3Asprint-1).

| Épica | # Historias | Label |
|---|---|---|
| Autenticación y Cuentas | 3 | `epic-autenticacion` |
| Exploración y Reservas | 5 | `epic-exploracion-reservas` |
| Gestión de Habitaciones (Admin) | 3 | `epic-habitaciones` |
| Gestión de Reservas (Admin) | 1 | `epic-reservas-admin` |
| Gestión Financiera | 3 | `epic-finanzas` |
| Atención al Huésped | 3 | `epic-atencion-huesped` |
| Mantenimiento y Tareas | 2 | `epic-mantenimiento` |
| Personal de Aseo | 1 | `epic-aseo` |
| Seguridad y Calidad | 3 | `epic-seguridad` |
| **Total** | **24** | |

### Sprint 1 Planning

El prototipo actual ya cubre gran parte del flujo principal (ver columna Estado en Requisitos Funcionales). Por eso, el Sprint 1 se enfoca en **cerrar las brechas funcionales detectadas** y dar los **primeros pasos de seguridad**, priorizando lo que más impacta la experiencia real de huésped/staff:

| Historia | Tareas | Criterios de aceptación | Estimación | Responsable (sugerido) |
|---|---|---|---|---|
| [HU-02: Registro de nuevos huéspedes](https://github.com/jose1uis/HOTELE_PI2_LINDOMAR/issues/2) | Formulario de registro · endpoint `POST /api/auth/register` · validar correo único · conectar frontend | Un huésped nuevo puede crear su cuenta; correo duplicado muestra error; puede iniciar sesión inmediatamente después | 5 pts | Julián Jiménez |
| [HU-08: Modificar fechas/huéspedes de una reserva](https://github.com/jose1uis/HOTELE_PI2_LINDOMAR/issues/8) | Acción "Modificar" en Mis Reservas · formulario de edición · validar disponibilidad · recalcular total | El huésped puede cambiar fechas/huéspedes de una reserva confirmada; se rechaza si no hay disponibilidad; el total se recalcula | 3 pts | José Luis Restrepo |
| [HU-14: Ingreso automático al confirmar reserva pagada](https://github.com/jose1uis/HOTELE_PI2_LINDOMAR/issues/14) | Definir con el PO cuándo se considera "pagada" · generar `FinanceEntry` INCOME automático · evitar duplicados | El balance aumenta automáticamente al confirmarse una reserva; no hay movimientos duplicados | 3 pts | Julián Jiménez |
| [HU-17: Vista de staff para atender solicitudes](https://github.com/jose1uis/HOTELE_PI2_LINDOMAR/issues/17) | Sección "Solicitudes" en nav de Admin/Empleado · listar solicitudes abiertas · cambiar estado | El personal ve y resuelve solicitudes activas; el huésped ve el cambio de estado reflejado | 5 pts | José Luis Restrepo |
| [HU-22: Cifrado de contraseñas](https://github.com/jose1uis/HOTELE_PI2_LINDOMAR/issues/22) | Incorporar Spring Security + BCrypt · migrar SeedData · reemplazar comparación directa de contraseñas | Ninguna contraseña en texto plano; el login sigue funcionando con cuentas demo | 8 pts | José Luis Restrepo (apoyo: Alyson Henao) |
| [HU-15: Recordatorios de gastos necesarios](https://github.com/jose1uis/HOTELE_PI2_LINDOMAR/issues/15) | Definir tipos de gasto que generan recordatorio · estructura de datos (concepto, fecha límite, estado) · mostrarlos en el dashboard | El administrador puede programar un recordatorio con fecha límite; el dashboard muestra los próximos a vencer | 5 pts | Julián Jiménez |

*Asignación sugerida según el rol principal de cada integrante; el equipo debe confirmarla según disponibilidad real. Validación de criterios de aceptación a cargo de Emily Cardona y Fabiola Valencia (pruebas funcionales y de usabilidad); Alyson Henao facilita la ceremonia como Scrum Master.*

---

# Diseño de la Arquitectura

## Alcance

El MVP de Lindomar ya está materializado como un **prototipo funcional en este repositorio** (`docker compose up --build`), que cubre las tres experiencias definidas (huésped, empleado, administrador).

**Dentro del alcance del MVP:**
- Búsqueda, filtros y reserva de habitaciones (huésped)
- Botón de atención a la habitación y asistente de información básica (huésped)
- Gestión de habitaciones, reservas, tareas y finanzas (administrador)
- Gestión de tareas asignadas (empleado)
- Estimación simple de personal de aseo según ocupación
- Persistencia en base de datos relacional (PostgreSQL), desplegable con un solo comando

**Fuera del alcance del MVP (fase 2 o posterior):**
- Integración con canales de distribución externos (OTAs) o *channel manager*
- Pasarela de pagos real (hoy el pago no está conectado al balance de forma automática — ver [HU-14](https://github.com/jose1uis/HOTELE_PI2_LINDOMAR/issues/14))
- Aplicación móvil nativa
- Soporte multi-hotel / multi-tenant
- Asistente basado en un modelo de lenguaje real (hoy es un motor de reglas por palabra clave)
- Autenticación de nivel productivo (cifrado de contraseñas, permisos verificados en servidor — ver [HU-22](https://github.com/jose1uis/HOTELE_PI2_LINDOMAR/issues/22)/[HU-24](https://github.com/jose1uis/HOTELE_PI2_LINDOMAR/issues/24))

## Dimensiones del sistema y Requisitos no funcionales

Lindomar es un hotel pequeño/mediano, por lo que las dimensiones esperadas del sistema son deliberadamente modestas — es una decisión de diseño, no una limitación:

| Dimensión | Estimación |
|---|---|
| Habitaciones | ~20–40 |
| Empleados concurrentes | 5–15 |
| Administradores | 1–3 |
| Huéspedes registrados | Cientos (crecimiento gradual) |
| Usuarios concurrentes en hora pico | < 50 |
| Tiempo de respuesta esperado | < 2 s por página · < 500 ms por operación CRUD simple |
| Disponibilidad | Alta durante el horario de atención del hotel; no se requiere garantía 24/7 de nivel crítico |

**Requisitos no funcionales adicionales:**

- **Seguridad:** el prototipo actual usa contraseñas en texto plano y no verifica permisos por rol del lado del servidor (solo oculta opciones en el menú del frontend). Aceptable para una demo, **pero es un requisito crítico a resolver antes de cualquier uso real** (ver [HU-22](https://github.com/jose1uis/HOTELE_PI2_LINDOMAR/issues/22), [HU-24](https://github.com/jose1uis/HOTELE_PI2_LINDOMAR/issues/24)).
- **Usabilidad:** interfaces con lenguaje simple, iconografía clara y formularios cortos, pensadas para un administrador sin experiencia técnica — principio ya aplicado consistentemente en el prototipo actual.
- **Accesibilidad:** pendiente de evaluación formal (contraste de color, navegación por teclado, tamaños de fuente); se recomienda revisión con el equipo de UX/UI en un próximo sprint.
- **Mantenibilidad:** arquitectura de tres capas simple (frontend / API / base de datos), sin microservicios ni colas de mensajería, acorde al tamaño del equipo y del hotel.
- **Costo operativo:** la solución corre con `docker compose up`, autohospedable en un servidor pequeño o VPS económico, sin dependencias de servicios cloud costosos.

## Modelado del dominio

Entidades principales del dominio, ya implementadas en `backend/src/main/java/co/lindomar/domain/Domain.java`:

| Entidad | Descripción |
|---|---|
| **UserAccount** | Usuario del sistema con un rol (`GUEST`, `EMPLOYEE`, `ADMIN`) que determina sus permisos |
| **Room** | Habitación: número, piso, tipo, capacidad, precio, balcón, pet-friendly, servicios y estado (`AVAILABLE`, `OCCUPIED`, `MAINTENANCE`) |
| **Reservation** | Reserva de un huésped sobre una habitación, con fechas, huéspedes y estado (`CONFIRMED`, `CHECKED_IN`, `COMPLETED`, `CANCELLED`) |
| **ServiceRequest** | Solicitud de atención a la habitación, con categoría, observación y estado (`OPEN`, `IN_PROGRESS`, `RESOLVED`) |
| **StaffTask** | Tarea de mantenimiento asignada a un empleado, con prioridad, fecha límite y estado (`PENDING`, `IN_PROGRESS`, `DONE`) |
| **FinanceEntry** | Movimiento financiero (`INCOME` o `EXPENSE`) con concepto, monto y fecha; la suma constituye el balance |

```mermaid
erDiagram
    USERACCOUNT ||--o{ RESERVATION : "reserva (como huésped)"
    USERACCOUNT ||--o{ STAFFTASK : "atiende (como empleado)"
    USERACCOUNT ||--o{ SERVICEREQUEST : "solicita (como huésped)"
    ROOM ||--o{ RESERVATION : "es reservada en"

    USERACCOUNT {
        Long id
        string name
        string email
        Role role
    }
    ROOM {
        Long id
        string number
        string type
        int capacity
        BigDecimal price
        RoomStatus status
    }
    RESERVATION {
        Long id
        Long guestId
        Long roomId
        date checkIn
        date checkOut
        ReservationStatus status
    }
    SERVICEREQUEST {
        Long id
        Long guestId
        string roomNumber
        string category
        RequestStatus status
    }
    STAFFTASK {
        Long id
        Long employeeId
        string title
        TaskStatus status
    }
    FINANCEENTRY {
        Long id
        EntryType type
        BigDecimal amount
        date date
    }
```

*Nota: `FinanceEntry` aún no tiene relación formal con `Reservation` en el modelo actual — es justamente el vacío identificado en [HU-14](https://github.com/jose1uis/HOTELE_PI2_LINDOMAR/issues/14) (el ingreso no se genera automáticamente al confirmar una reserva).*

## Descripción de los componentes

| Componente | Tecnología | Responsabilidad |
|---|---|---|
| **Frontend Web** | React 18 + Vite, iconos `lucide-react` | Interfaz única (SPA) con las tres experiencias (huésped, empleado, administrador); consume la API REST del backend |
| **Servidor web / proxy** | Nginx | Sirve los archivos estáticos del frontend compilado y redirige las peticiones `/api/*` al backend |
| **Backend API** | Java 21 + Spring Boot 3.3.2 (Spring Web, Spring Data JPA) | Expone los endpoints REST (`/api/...`), contiene la lógica de negocio (filtros de disponibilidad, cálculo de balance, estimación de personal de aseo, asistente de reglas) y el acceso a datos vía JPA |
| **Base de datos** | PostgreSQL 16 | Almacenamiento persistente de todas las entidades del dominio, con datos de ejemplo cargados por `SeedData` |
| **Orquestación** | Docker Compose | Levanta y conecta los tres servicios (`postgres`, `backend`, `frontend`) en una sola red, con un solo comando |

Es una arquitectura de **tres capas** (presentación / lógica de negocio / datos), intencionalmente simple: coherente con el principio de no sobre-diseñar la solución para un hotel de este tamaño.

## Diagrama de componentes del sistema

```mermaid
flowchart TB
    subgraph Cliente
        B["Navegador del usuario<br/>(huésped / empleado / administrador)"]
    end

    subgraph "Docker Compose — red interna"
        F["Frontend<br/>Nginx + React (build estático)<br/>puerto 3000→80"]
        API["Backend API<br/>Spring Boot (Java 21)<br/>puerto 8080"]
        DB[("PostgreSQL 16<br/>volumen persistente")]
    end

    B -->|"HTTP :3000"| F
    F -->|"proxy_pass /api/*"| API
    API -->|"JPA / JDBC"| DB
```
```mermaid
flowchart TB

%% ===================== SUBSISTEMAS =====================
subgraph PORTAL["Portal del Huésped"]
  direction TB
  BUSQ["Búsqueda y Mapa<br/>de Habitaciones"]
  RESV["Motor de Reservas"]
  SOLI["Solicitudes<br/>de Atención"]
  ASIS["Asistente de<br/>Información"]
end

subgraph ADMIN["Gestión Administrativa"]
  direction TB
  CUEN["Cuentas y Roles<br/>RBAC"]
  INVE["Inventario de<br/>Habitaciones"]
  FIN["Balance<br/>Financiero"]
  RECO["Recordatorios<br/>de Gastos"]
end

subgraph OPER["Operación del Hotel"]
  direction TB
  BAND["Bandeja de<br/>Solicitudes"]
  TARE["Tareas del<br/>Personal"]
  ASEO["Estimación de<br/>Personal de Aseo"]
end

%% ============== INTERFACES PROVISTAS ==============
IAUT(("Autenticar y<br/>autorizar"))
IDIS(("Consultar<br/>disponibilidad"))
IRES(("Gestionar<br/>reservas"))
IMOV(("Registrar<br/>movimiento"))
IATE(("Atender<br/>solicitudes"))
ITAR(("Asignar<br/>tareas"))

%% ---- Quién PROVEE cada interfaz (línea continua) ----
CUEN --- IAUT
INVE --- IDIS
RESV --- IRES
FIN  --- IMOV
BAND --- IATE
TARE --- ITAR

%% ---- Quién la REQUIERE (línea punteada) ----
BUSQ -.-> IDIS
RESV -.-> IDIS
RESV -. "HU-14: ingreso automático" .-> IMOV
RECO -. "HU-15: gasto programado" .-> IMOV
SOLI -. "HU-17: cierra el ciclo" .-> IATE
ADMIN -.-> IRES
ADMIN -.-> ITAR
ASEO -.-> IDIS
PORTAL -.-> IAUT
OPER -.-> IAUT

%% ===================== PERSISTENCIA =====================
DB[("PostgreSQL 16")]
PORTAL --> DB
ADMIN --> DB
OPER --> DB

%% ===================== ESTILOS =====================
classDef comp fill:#ffffff,stroke:#5b6b68,stroke-width:1px,color:#0b1f1d
classDef iface fill:#f6ebd4,stroke:#a87f32,stroke-width:1.5px,color:#5e4a20
classDef datos fill:#dcf0ec,stroke:#155e56,stroke-width:1.5px,color:#0a2e2a

class BUSQ,RESV,SOLI,ASIS,CUEN,INVE,FIN,RECO,BAND,TARE,ASEO comp
class IAUT,IDIS,IRES,IMOV,IATE,ITAR iface
class DB datos

style PORTAL fill:#eff9f7,stroke:#2a9d8f,stroke-width:2px,color:#0a2e2a
style ADMIN  fill:#eef3fb,stroke:#3d6c9b,stroke-width:2px,color:#1e3a5c
style OPER   fill:#fdf0ec,stroke:#e76f51,stroke-width:2px,color:#7a3623
```


**Justificación del diseño:** se eligió una arquitectura monolítica de tres capas, contenida en Docker Compose, porque:
1. El tamaño del hotel (ver dimensiones arriba) no justifica microservicios ni infraestructura distribuida.
2. Nginx como *reverse proxy* permite servir el frontend y enrutar la API bajo el mismo origen, evitando configuración adicional de CORS en producción.
3. PostgreSQL es una base de datos relacional robusta y gratuita, adecuada para un modelo de dominio con entidades bien definidas y relacionadas.
4. Todo el sistema se despliega con un solo comando (`docker compose up`), clave dado que el administrador del hotel no tiene experiencia técnica.

---

# Diseño de Interfaces

## Prototipo

❌ **Pendiente.** La rúbrica exige un prototipo dinámico tipo mockup-interactivo (ej. Figma) para pruebas de aceptación con el usuario. Esto requiere una herramienta de diseño que no puedo generar directamente. El equipo de UX/UI (Emily Cardona, Fabiola Valencia) puede tomar como referencia directa las pantallas ya construidas y funcionando en el prototipo de código (`frontend/src/main.jsx`: Login, Inicio de huésped, Búsqueda/Mapa de habitaciones, Reservar, Mis reservas, Atención a la habitación, Asistente, Tareas de empleado, Resumen admin, Habitaciones admin, Reservas admin, Equipo/usuarios, Tareas admin, Finanzas) para construir el prototipo interactivo formal en Figma.

## Prueba de prototipo

❌ **Pendiente.** Requiere una sesión real de pruebas con usuarios/cliente sobre el prototipo interactivo (una vez exista en Figma), documentando si el usuario aceptó el diseño y el desarrollo. No se puede fabricar esta evidencia.

---

## Pendientes que requieren al equipo (no se pueden completar desde aquí)

- [ ] Sesión real de elicitación de requisitos con el equipo/cliente (técnica, fecha, participantes, evidencia)
- [ ] Validar estas funcionalidades con el Product Owner y registrarlo en los [Acuerdos con el cliente](PO-Agreements)
- [ ] Prototipo interactivo en Figma + prueba de prototipo con usuarios
- [ ] Evidencias de ceremonias del equipo (grabaciones, fotos, actas) — ver [Weekly](Weekly)
