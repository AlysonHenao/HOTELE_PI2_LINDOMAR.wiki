# Eraser — Funcionalidades, Requisitos, Backlog y Arquitectura

> **Nota de contexto:** Esta página complementa la [Definición del Producto](Sprint-0) del Sprint 0 con: funcionalidades diferenciales, requisitos funcionales, análisis de competencia, story mapping, backlog, planeación del Sprint 1 y diseño de arquitectura. **Actualización importante:** al revisar el código del repositorio (`/backend`, `/frontend`), se confirmó que la mayoría de las funcionalidades descritas abajo **ya están implementadas** en el prototipo funcional, no son solo una propuesta. El estado real de cada una (verificado en código) se indica explícitamente.
>
> **Última actualización:** 05-08-2026

---

## Principios de diseño que guían estas funcionalidades

1. **Escala reducida:** Lindomar es un hotel de tamaño pequeño/mediano. El sistema **no requiere** una infraestructura compleja (microservicios, colas de mensajería, clústeres, etc.). Se debe priorizar una arquitectura simple, mantenible y de bajo costo operativo.
2. **Usabilidad para un administrador no técnico:** El administrador del hotel no tiene conocimientos avanzados de tecnología. Todas las pantallas e interacciones —especialmente el dashboard administrativo— deben ser intuitivas, con lenguaje claro y mínima curva de aprendizaje.
3. **Experiencia del huésped como prioridad:** Varias funcionalidades están pensadas para reducir fricción y tiempos de espera del huésped (atención en habitación, checkout más rápido), reforzando la propuesta de valor frente a la competencia.

---

## Funcionalidades diferenciales incorporadas a la solución

### 1. Balance financiero (Gestión financiera)

**Rol principal:** Administrador
**Estado:** ⚠️ Implementado parcialmente — el balance (ingresos − gastos) se calcula y muestra correctamente en el dashboard, pero hoy el ingreso debe registrarse manualmente; no se genera solo al confirmar una reserva pagada. Ver [HU-14](https://github.com/jose1uis/HOTELE_PI2_LINDOMAR/issues/14).

Cada vez que una reserva se paga, el monto se suma automáticamente al balance del hotel. Cuando se registra un gasto (mantenimiento, insumos, nómina, etc.), el sistema lo resta del balance. De esta forma el administrador tiene, en todo momento, una visión clara y actualizada de la salud financiera del hotel sin necesidad de hojas de cálculo externas.

```mermaid
flowchart LR
    R["Reserva pagada"] -->|"+ monto"| B(("Balance del Hotel"))
    G["Gasto registrado"] -->|"− monto"| B
    B --> D["Dashboard del Administrador"]
```

**Por qué importa:** le da al administrador —que no es experto en finanzas ni en tecnología— una sola cifra confiable y siempre actualizada, sin procesos manuales propensos a error.

---

### 2. Botón de atención a la habitación

**Rol principal:** Huésped → Empleado
**Estado:** ⚠️ Implementado parcialmente — el huésped ya puede enviar la solicitud con observación y ver su propio estado, pero ningún rol de staff tiene todavía una pantalla para verla y resolverla. Ver [HU-17](https://github.com/jose1uis/HOTELE_PI2_LINDOMAR/issues/17).

Desde la vista del huésped, un botón permite solicitar atención del personal del hotel directamente desde su habitación. Al presionarlo, el huésped puede (opcionalmente) dejar una observación describiendo su necesidad, para que el personal llegue mejor preparado a atenderla.

```mermaid
flowchart LR
    H["Huésped presiona el botón"] --> O{"¿Deja observación?"}
    O -->|Sí| N["Solicitud + observación"]
    O -->|No| N2["Solicitud simple"]
    N --> P["Notificación al personal"]
    N2 --> P
    P --> E["Empleado atiende y actualiza estado"]
```

**Por qué importa:** es la funcionalidad con mayor impacto directo en la **experiencia del huésped**: reduce la fricción de tener que llamar por teléfono o bajar a recepción, y agiliza la respuesta del personal.

---

### 3. Asistente de IA — Información del hotel

**Rol principal:** Huésped (y opcionalmente Administrador/Empleado)
**Estado:** ✅ Implementado como motor de reglas por palabra clave (horarios, wifi, mascotas, piscina, check-in/out), no como modelo de lenguaje real todavía — coherente con el alcance simple sugerido para el MVP.

Un agente de IA simple, entrenado con información básica del hotel (horarios, servicios, políticas, preguntas frecuentes), disponible para resolver dudas comunes sin intervención humana. No se plantea como un sistema conversacional complejo, sino como un asistente ligero enfocado en tareas e información básica.

**Por qué importa:** mejora la experiencia del huésped al dar respuestas inmediatas 24/7, y libera tiempo del personal para tareas que sí requieren atención humana.

---

### 4. Promedio inteligente de personal de aseo

**Rol principal:** Administrador
**Estado:** ✅ Implementado con una fórmula simple sobre habitaciones ocupadas y reservas activas (se muestra en el dashboard como "Estimación de personal"), tal como se recomendaba para el MVP — sin necesidad de un modelo de machine learning.

El sistema incorpora un modelo estadístico que estima cuánto personal de aseo se necesita según la temporada/época del año (ocupación esperada). Esto permite planear turnos con anticipación, agilizar el proceso de *checkout* (habitaciones listas más rápido) y, en consecuencia, aumentar la capacidad de nuevas reservas.

**Por qué importa:** conecta directamente una decisión operativa (cuánto personal de aseo asignar) con dos objetivos del negocio: velocidad de *checkout* y aumento de reservas.

---

### 5. Mapa de habitaciones (vista tipo cine)

**Rol principal:** Administrador / Empleado
**Estado:** ✅ Implementado — disponible como alternativa de vista ("Mapa") dentro de la búsqueda de habitaciones.

Vista visual de todas las habitaciones del hotel, similar a la selección de asientos en un cine, que muestra de un vistazo el estado de cada habitación (disponible, ocupada, en limpieza, en mantenimiento). Facilita al personal identificar rápidamente disponibilidad sin tener que revisar listas o tablas.

**Por qué importa:** reduce el tiempo de gestión operativa del personal y del administrador, y es coherente con el requisito de que el sistema sea intuitivo para alguien sin conocimientos técnicos.

---

### 6. Recordatorios programados de gastos necesarios

**Rol principal:** Administrador
**Estado:** ❌ Pendiente. Ver [HU-15](https://github.com/jose1uis/HOTELE_PI2_LINDOMAR/issues/15).

El sistema enviará recordatorios urgentes sobre acciones que impliquen gastos necesarios para el hotel (por ejemplo: reabastecimiento de insumos, mantenimiento preventivo, pagos de facturas próximas a vencer). Esto ayuda a mantener un buen inventario y evitar atrasos en pagos.

**Por qué importa:** previene interrupciones operativas (falta de insumos, mantenimiento atrasado) que afectarían directamente la experiencia del huésped.

---

## Funcionalidades por rol (actualizado)

| Rol | Funcionalidades ya definidas (Sprint 0) | Funcionalidades diferenciales agregadas |
|---|---|---|
| **Huésped** | Registro/login, explorar habitaciones, filtrar (tipo, precio, capacidad, balcón, pet-friendly, servicios), reservar, revisar/modificar/cancelar reserva | Botón de atención a la habitación (con observación opcional); Asistente de IA para preguntas frecuentes |
| **Administrador** | Gestionar disponibilidad y datos de habitaciones, gestionar reservas, asignar tareas de mantenimiento, monitorear ocupación, gestionar cuentas de empleados | Balance financiero (ingresos/gastos); Promedio inteligente de personal de aseo; Mapa de habitaciones tipo cine; Recordatorios de gastos necesarios |
| **Empleado** | Recibir notificaciones, revisar tareas de mantenimiento, actualizar progreso, reportar finalización | Recibir y atender solicitudes del botón de atención a la habitación; Mapa de habitaciones tipo cine (para ubicar tareas) |

---

## Requisitos Funcionales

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

---

## Análisis de Competencia

Se identificaron tres soluciones reales de gestión hotelera (PMS) dirigidas, entre otros públicos, a hoteles pequeños e independientes:

| Aplicación | Empresa | Costo aproximado | Diferenciador de Lindomar |
|---|---|---|---|
| **Cloudbeds** | Cloudbeds, Inc. (EE. UU.) | Plan de entrada gratuito/freemium; planes pagos desde aprox. USD 150–200+/mes según el tamaño del hotel | Suite robusta orientada a *channel management* multi-canal (OTAs), pensada para hoteles medianos/cadenas. Implica mayor curva de aprendizaje y costo que no se ajusta al presupuesto ni a la simplicidad que necesita un hotel pequeño con un administrador no técnico como Lindomar. |
| **Little Hotelier** (SiteMinder) | SiteMinder Ltd. (Australia) | Aprox. €80–150/mes | Diseñado para hoteles pequeños, pero es un PMS + *channel manager* genérico. No incluye funcionalidades para la experiencia del huésped durante la estadía (botón de atención, asistente de información), ni herramientas operativas propias como el mapa de habitaciones tipo cine. |
| **RoomRaccoon** | RoomRaccoon (Países Bajos) | Cotización por hotel; enfocado en automatización operativa para hoteles pequeños | Fuerte en automatización de *revenue management* y precios dinámicos, pero no ofrece una experiencia interactiva en tiempo real para el huésped, que es un diferenciador central de la propuesta de Lindomar. |

**Ventaja competitiva de Lindomar:** a diferencia de los PMS genéricos del mercado (orientados principalmente a inventario, tarifas y distribución en OTAs), Lindomar centra su diferenciación en la **experiencia del huésped durante la estadía** (botón de atención, asistente de información) y en la **simplicidad operativa para un hotel pequeño con un administrador no técnico** (balance financiero, mapa de habitaciones tipo cine, estimación de personal de aseo) — funcionalidades que hoy no están cubiertas de forma nativa por ninguna de las tres soluciones analizadas.

*(Nota: precios de referencia pública; se recomienda verificarlos directamente con cada proveedor antes de citarlos en la sustentación, ya que cambian con frecuencia.)*

**Fuentes:** [Hotel Tech Report — Los 10 mejores programas de gestión hotelera de 2026](https://hoteltechreport.com/operations/hotel-management-software) · [Mews — 10 mejores programas de gestión hotelera](https://www.mews.com/es/blog/programas-de-gestion-hotelera) · [Mara Solutions — Mejores PMS para hoteles pequeños](https://www.mara-solutions.com/post/pms-system-for-small-hotels)

---

## Story Mapping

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

---

## Backlog del Producto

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

---

## Sprint 1 Planning

El prototipo actual ya cubre gran parte del flujo principal (ver columna Estado en Requisitos Funcionales). Por eso, el Sprint 1 se enfoca en **cerrar las brechas funcionales detectadas** y dar los **primeros pasos de seguridad**, priorizando lo que más impacta la experiencia real de huésped/staff:

| Historia | Tareas | Criterios de aceptación | Estimación | Responsable (sugerido) |
|---|---|---|---|---|
| [HU-02: Registro de nuevos huéspedes](https://github.com/jose1uis/HOTELE_PI2_LINDOMAR/issues/2) | Formulario de registro · endpoint `POST /api/auth/register` · validar correo único · conectar frontend | Un huésped nuevo puede crear su cuenta; correo duplicado muestra error; puede iniciar sesión inmediatamente después | 5 pts | Julián Jiménez |
| [HU-08: Modificar fechas/huéspedes de una reserva](https://github.com/jose1uis/HOTELE_PI2_LINDOMAR/issues/8) | Acción "Modificar" en Mis Reservas · formulario de edición · validar disponibilidad · recalcular total | El huésped puede cambiar fechas/huéspedes de una reserva confirmada; se rechaza si no hay disponibilidad; el total se recalcula | 3 pts | José Luis Restrepo |
| [HU-14: Ingreso automático al confirmar reserva pagada](https://github.com/jose1uis/HOTELE_PI2_LINDOMAR/issues/14) | Definir con el PO cuándo se considera "pagada" · generar `FinanceEntry` INCOME automático · evitar duplicados | El balance aumenta automáticamente al confirmarse una reserva; no hay movimientos duplicados | 3 pts | Julián Jiménez |
| [HU-17: Vista de staff para atender solicitudes](https://github.com/jose1uis/HOTELE_PI2_LINDOMAR/issues/17) | Sección "Solicitudes" en nav de Admin/Empleado · listar solicitudes abiertas · cambiar estado | El personal ve y resuelve solicitudes activas; el huésped ve el cambio de estado reflejado | 5 pts | José Luis Restrepo |
| [HU-22: Cifrado de contraseñas](https://github.com/jose1uis/HOTELE_PI2_LINDOMAR/issues/22) | Incorporar Spring Security + BCrypt · migrar SeedData · reemplazar comparación directa de contraseñas | Ninguna contraseña en texto plano; el login sigue funcionando con cuentas demo | 8 pts | José Luis Restrepo (apoyo: Alyson Henao) |
| [HU-15: Recordatorios de gastos necesarios](https://github.com/jose1uis/HOTELE_PI2_LINDOMAR/issues/15) | Definir tipos de gasto que generan recordatorio · estructura de datos (concepto, fecha límite, estado) · mostrarlos en el dashboard | El administrador puede programar un recordatorio con fecha límite; el dashboard muestra los próximos a vencer | 5 pts | Julián Jiménez |

*Asignación sugerida según el rol principal de cada integrante (ver tabla de equipo en [Sprint 0](Sprint-0)); el equipo debe confirmarla según disponibilidad real. Validación de criterios de aceptación a cargo de Emily Cardona y Fabiola Valencia (pruebas funcionales y de usabilidad); Alyson Henao facilita la ceremonia como Scrum Master.*

---

## Diseño de Arquitectura

### Alcance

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

### Dimensiones del sistema y Requisitos No Funcionales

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

### Modelado del Dominio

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

### Descripción de Componentes

| Componente | Tecnología | Responsabilidad |
|---|---|---|
| **Frontend Web** | React 18 + Vite, iconos `lucide-react` | Interfaz única (SPA) con las tres experiencias (huésped, empleado, administrador); consume la API REST del backend |
| **Servidor web / proxy** | Nginx | Sirve los archivos estáticos del frontend compilado y redirige las peticiones `/api/*` al backend |
| **Backend API** | Java 21 + Spring Boot 3.3.2 (Spring Web, Spring Data JPA) | Expone los endpoints REST (`/api/...`), contiene la lógica de negocio (filtros de disponibilidad, cálculo de balance, estimación de personal de aseo, asistente de reglas) y el acceso a datos vía JPA |
| **Base de datos** | PostgreSQL 16 | Almacenamiento persistente de todas las entidades del dominio, con datos de ejemplo cargados por `SeedData` |
| **Orquestación** | Docker Compose | Levanta y conecta los tres servicios (`postgres`, `backend`, `frontend`) en una sola red, con un solo comando |

Es una arquitectura de **tres capas** (presentación / lógica de negocio / datos), intencionalmente simple: coherente con el principio de no sobre-diseñar la solución para un hotel de este tamaño.

### Diagrama de Componentes del Sistema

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

**Justificación del diseño:** se eligió una arquitectura monolítica de tres capas, contenida en Docker Compose, porque:
1. El tamaño del hotel (ver dimensiones arriba) no justifica microservicios ni infraestructura distribuida.
2. Nginx como *reverse proxy* permite servir el frontend y enrutar la API bajo el mismo origen, evitando configuración adicional de CORS en producción.
3. PostgreSQL es una base de datos relacional robusta y gratuita, adecuada para un modelo de dominio con entidades bien definidas y relacionadas.
4. Todo el sistema se despliega con un solo comando (`docker compose up`), clave dado que el administrador del hotel no tiene experiencia técnica.

### Mockups / Prototipo Interactivo

*(Pendiente — requiere una herramienta de diseño como Figma. El equipo de UX/UI [Emily Cardona, Fabiola Valencia] puede tomar como referencia las pantallas ya construidas en el prototipo funcional (`frontend/src/main.jsx`) para elaborar el prototipo interactivo formal exigido por la rúbrica, y una sesión real de pruebas con usuarios/cliente una vez esté listo.)*

---

## Pendiente (próximos pasos del Sprint 0)

- [ ] Sesión real de elicitación de requisitos con el equipo/cliente (técnica, fecha, participantes, evidencia)
- [ ] Validar estas funcionalidades con el Product Owner y registrarlo en los [Acuerdos con el cliente](PO-Agreements)
- [x] Backlog con historias de usuario en épicas → [GitHub Issues](https://github.com/jose1uis/HOTELE_PI2_LINDOMAR/issues)
- [x] Diseño de Arquitectura (Alcance, NFR, Modelado de dominio, Componentes, Diagrama de componentes)
- [ ] Mockups / prototipo interactivo (Figma) y prueba de prototipo con usuarios
- [ ] Evidencias de ceremonias del equipo (grabaciones, fotos, actas) — ver [Weekly](Weekly)
