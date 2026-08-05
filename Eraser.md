# Eraser — Funcionalidades Adicionales del Producto

> **Nota de contexto:** Esta página recoge funcionalidades nuevas propuestas para el *Lindomar Hotel Management System*, complementarias a la [Definición del Producto](Sprint-0) del Sprint 0. Se documentan aquí como borrador de trabajo para luego integrarlas formalmente a la Wiki de Sprint 0 (Requisitos Funcionales, Backlog y Arquitectura).
>
> **Última actualización:** 04-08-2026

---

## Principios de diseño que guían estas funcionalidades

Antes de detallar cada funcionalidad, es importante dejar explícitos tres principios que el equipo acordó y que deben guiar tanto el diseño como la arquitectura del sistema:

1. **Escala reducida:** Lindomar es un hotel de tamaño pequeño/mediano. El sistema **no requiere** una infraestructura compleja (microservicios, colas de mensajería, clústeres, etc.). Se debe priorizar una arquitectura simple, mantenible y de bajo costo operativo.
2. **Usabilidad para un administrador no técnico:** El administrador del hotel no tiene conocimientos avanzados de tecnología. Todas las pantallas e interacciones —especialmente el dashboard administrativo— deben ser intuitivas, con lenguaje claro y mínima curva de aprendizaje.
3. **Experiencia del huésped como prioridad:** Varias funcionalidades nuevas están pensadas para reducir fricción y tiempos de espera del huésped (atención en habitación, checkout más rápido), reforzando la propuesta de valor frente a la competencia.

---

## Funcionalidades nuevas incorporadas a la solución

### 1. Balance financiero (Gestión financiera)

**Rol principal:** Administrador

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

Un agente de IA simple, entrenado con información básica del hotel (horarios, servicios, políticas, preguntas frecuentes), disponible para resolver dudas comunes sin intervención humana. No se plantea como un sistema conversacional complejo, sino como un asistente ligero enfocado en tareas e información básica.

**Alcance sugerido para el MVP:** respuestas a preguntas frecuentes (horarios de check-in/check-out, servicios disponibles, políticas de cancelación, ubicación de instalaciones). Se recomienda evaluar una integración simple con un modelo de lenguaje vía API en lugar de entrenar un modelo propio desde cero, dado el tamaño del hotel y del equipo de desarrollo.

**Por qué importa:** mejora la experiencia del huésped al dar respuestas inmediatas 24/7, y libera tiempo del personal para tareas que sí requieren atención humana.

---

### 4. Promedio inteligente de personal de aseo

**Rol principal:** Administrador

El sistema incorpora un modelo estadístico que estima cuánto personal de aseo se necesita según la temporada/época del año (ocupación esperada). Esto permite planear turnos con anticipación, agilizar el proceso de *checkout* (habitaciones listas más rápido) y, en consecuencia, aumentar la capacidad de nuevas reservas.

**Alcance sugerido para el MVP:** un modelo estadístico simple basado en históricos de ocupación (por ejemplo, promedio de habitaciones ocupadas por temporada dividido entre el tiempo promedio de limpieza por habitación), no un modelo de machine learning complejo. Esto es coherente con el principio de mantener la solución simple para un hotel de este tamaño.

**Por qué importa:** conecta directamente una decisión operativa (cuánto personal de aseo asignar) con dos objetivos del negocio: velocidad de *checkout* y aumento de reservas.

---

### 5. Mapa de habitaciones (vista tipo cine)

**Rol principal:** Administrador / Empleado

Vista visual de todas las habitaciones del hotel, similar a la selección de asientos en un cine, que muestra de un vistazo el estado de cada habitación (disponible, ocupada, en limpieza, en mantenimiento). Facilita al personal identificar rápidamente disponibilidad sin tener que revisar listas o tablas.

**Por qué importa:** reduce el tiempo de gestión operativa del personal y del administrador, y es coherente con el requisito de que el sistema sea intuitivo para alguien sin conocimientos técnicos.

---

### 6. Recordatorios programados de gastos necesarios

**Rol principal:** Administrador

El sistema envía recordatorios urgentes sobre acciones que impliquen gastos necesarios para el hotel (por ejemplo: reabastecimiento de insumos, mantenimiento preventivo, pagos de facturas próximas a vencer). Esto ayuda a mantener un buen inventario y evitar atrasos en pagos.

**Por qué importa:** previene interrupciones operativas (falta de insumos, mantenimiento atrasado) que afectarían directamente la experiencia del huésped.

---

## Funcionalidades por rol (actualizado)

| Rol | Funcionalidades ya definidas (Sprint 0) | Funcionalidades nuevas agregadas |
|---|---|---|
| **Huésped** | Registro/login, explorar habitaciones, filtrar (tipo, precio, capacidad, balcón, pet-friendly, servicios), reservar, revisar/modificar/cancelar reserva | Botón de atención a la habitación (con observación opcional); Asistente de IA para preguntas frecuentes |
| **Administrador** | Gestionar disponibilidad y datos de habitaciones, gestionar reservas, asignar tareas de mantenimiento, monitorear ocupación, gestionar cuentas de empleados | Balance financiero (ingresos/gastos); Promedio inteligente de personal de aseo; Mapa de habitaciones tipo cine; Recordatorios de gastos necesarios |
| **Empleado** | Recibir notificaciones, revisar tareas de mantenimiento, actualizar progreso, reportar finalización | Recibir y atender solicitudes del botón de atención a la habitación; Mapa de habitaciones tipo cine (para ubicar tareas) |

---

## Requisitos funcionales derivados (insumo para el Backlog)

| ID | Como... | Quiero... | Para... |
|---|---|---|---|
| RF-01 | Administrador | ver el balance financiero actualizado automáticamente con cada pago y gasto | tener control financiero sin procesos manuales |
| RF-02 | Administrador | registrar un gasto del hotel en el sistema | que se descuente automáticamente del balance |
| RF-03 | Huésped | presionar un botón desde mi habitación para pedir atención | resolver una necesidad sin llamar a recepción |
| RF-04 | Huésped | dejar una observación al solicitar atención | que el personal llegue mejor preparado a resolver mi necesidad |
| RF-05 | Empleado | recibir la notificación de una solicitud de atención de habitación | atenderla rápidamente |
| RF-06 | Huésped | consultar un asistente de IA sobre información del hotel | resolver dudas básicas sin esperar a que un humano me atienda |
| RF-07 | Administrador | ver una recomendación del personal de aseo necesario según la temporada | planear turnos y agilizar el checkout |
| RF-08 | Administrador/Empleado | ver un mapa visual de habitaciones con su estado actual | identificar disponibilidad rápidamente sin revisar tablas |
| RF-09 | Administrador | recibir recordatorios sobre gastos necesarios pendientes | evitar atrasos en pagos y desabastecimiento de insumos |

*Estas historias son un punto de partida; deberán refinarse y ampliarse hasta completar el mínimo de 20 historias de usuario agrupadas en épicas que exige la rúbrica de Sprint 0.*

---

## Implicaciones para la Arquitectura (a tener en cuenta más adelante)

- **Sin sobre-ingeniería:** dado el tamaño del hotel, se recomienda una arquitectura monolítica simple (o modular, no distribuida) en lugar de microservicios.
- **IA como servicio externo:** para el asistente de IA, se recomienda integrar una API de un modelo de lenguaje existente en vez de entrenar un modelo propio, reduciendo complejidad y costo.
- **Modelo estadístico simple:** el "promedio inteligente de personal de aseo" puede implementarse como un cálculo basado en reglas/históricos, sin requerir infraestructura de machine learning.
- **UI centrada en simplicidad:** el dashboard del administrador y el mapa de habitaciones deben priorizar claridad visual sobre densidad de información, dado que el usuario administrador no es técnico.

---

## Pendiente (próximos pasos del Sprint 0)

- [ ] Validar estas funcionalidades con el Product Owner y registrarlo en los [Acuerdos con el cliente](PO-Agreements)
- [ ] Incorporar las historias de usuario resultantes al Story Mapping y al Backlog (mínimo 20 historias en épicas)
- [ ] Reflejar estas funcionalidades en el Diseño de Arquitectura (Modelado de dominio, Componentes, Diagrama de componentes) dentro de [Sprint 0](Sprint-0)
- [ ] Incluir estas funcionalidades en los mockups/prototipo interactivo
