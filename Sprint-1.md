# Primera versión del Caso de Negocio

## Sección 1. Descripción del Negocio

### Descripción del Negocio
Hotel Lindomar gestiona sus reservas y operaciones internas de forma manual, lo que genera errores, retrasos y mala comunicación entre el personal. Los huéspedes no tienen una plataforma en línea para buscar y reservar habitaciones, y administradores/empleados carecen de herramientas centralizadas para operar el hotel.

Para resolverlo se propone el Lindomar Hotel Management System, una aplicación web con control de acceso por roles (RBAC):

* _Huésped:_ busca, filtra y reserva habitaciones; gestiona sus reservas.
* _Administrador:_ gestiona habitaciones, reservas, ocupación, empleados y tareas de mantenimiento desde un dashboard.
* _Empleado:_ recibe y actualiza tareas de mantenimiento asignadas.

### Misión y Visión
* **Misión**: Ofrecer a nuestros huéspedes una experiencia de alojamiento cómoda, cálida y confiable, en la que cada detalle —desde la reserva hasta la salida— refleje atención genuina y calidad de servicio. Buscamos que cada huésped se sienta bien recibido y acompañado durante toda su estadía, respaldados por un equipo comprometido y una operación interna organizada.

* **Visión**: Ser reconocidos como un hotel de referencia en su categoría, destacando por la calidad de su servicio, la satisfacción constante de sus huéspedes y la solidez de su gestión interna. Aspiramos a crecer de manera sostenible, manteniendo siempre la cercanía y la atención personalizada que nos distinguen, incluso a medida que la operación se vuelve más compleja.

* **Coherencia con la solución propuesta**: Para cumplir esta misión y visión, Hotel Lindomar necesita que su operación interna funcione de forma organizada y sin errores que afecten la experiencia del huésped. El Lindomar Hotel Management System responde a esa necesidad, centralizando la gestión de reservas, disponibilidad de habitaciones y tareas del personal, de modo que el equipo pueda dedicar más tiempo y atención al huésped en lugar de a procesos manuales y desconectados.

* **Propuesta de valor**: Para Hotel Lindomar, la propuesta de valor está en contar con una herramienta simple, accesible y adaptada a su tamaño, que le permita sostener la calidad de servicio que persigue su visión, sin asumir la complejidad ni el costo de un software empresarial pensado para cadenas hoteleras más grandes.

## Sección 2. Análisis del Mercado

### Investigación de mercado

El sector hotelero formal en Colombia atraviesa un momento de presión estructural que hace especialmente relevante contar con herramientas de gestión eficientes y de bajo costo:

- **Caída sostenida de la ocupación:** la ocupación hotelera nacional pasó de 61,4% en 2022 a 56,7% en 2025, y cerró el primer semestre de 2026 en 47,4% (DANE - Encuesta Mensual de Alojamiento, análisis Cotelco), su cuarto año consecutivo de descenso.
- **Los hoteles pequeños son los más golpeados:** los establecimientos de 1 a 50 habitaciones —el segmento donde se ubica Lindomar— registran una ocupación cercana al 46%, muy por debajo de los hoteles grandes (>200 habitaciones), que superan el 60%. En el primer semestre de 2026, el 65,6% de los hoteles pequeños reportó caída en ventas (Cotelco).
- **Presión de costos:** el incremento del salario mínimo (23% en 2026) y la reforma laboral golpean con más fuerza a los hoteles pequeños, que perdieron un 15,1% de su empleo formal en el último año, frente al 6,9% de los hoteles grandes (Observatorio de Turismo / DANE).
- **Competencia informal:** entre 2019 y 2025 las viviendas turísticas sin registro formal (RNT) crecieron 609%, generando una competencia desigual para los hoteles formales que sí asumen cargas tributarias y laborales.

Este contexto genera un mercado de "hacer más con menos": los hoteles pequeños y medianos necesitan reducir costos operativos y mejorar su eficiencia interna, pero no pueden asumir el precio ni la complejidad de un PMS empresarial.

En paralelo, el mercado de software de gestión hotelera (PMS) para este segmento ya está en expansión en Colombia. Plataformas como **LobbyPMS** (más de 500 hoteles en Colombia y Latinoamérica, nacida como spin-off apoyado por la Universidad Nacional y MinTIC), **MiniHotel PMS** (más de 1.400 alojamientos) y **Segurihotel** confirman que existe demanda real y validada por hoteles pequeños y medianos que buscan digitalizar sus operaciones sin asumir el costo de soluciones como Cloudbeds u Opera PMS. Sin embargo, la mayoría de estas herramientas se enfocan en el motor de reservas y el channel manager (conexión con OTAs como Booking o Expedia), y dejan en segundo plano la **gestión operativa interna** (tareas de mantenimiento, comunicación entre roles, solicitudes de huéspedes en tiempo real), que es justamente el vacío que Lindomar busca cubrir.

**Fuentes consultadas:** Cotelco (Asociación Hotelera y Turística de Colombia) y DANE - Encuesta Mensual de Alojamiento (2026); Observatorio de Turismo - Proyecto Armenia; Portafolio, Infobae y Forbes Colombia (coberturas 2026 sobre ocupación y empleo hotelero); Hosteltur, Loggro y Hosroom (panorama de software PMS en Colombia).

### Segmentación del Mercado

El mercado se segmenta considerando el tamaño del hotel y su nivel de madurez digital, ya que ambos factores determinan la capacidad de pago y la necesidad real de un sistema como Lindomar.

**Por tamaño del establecimiento:**

| Segmento | Habitaciones | Relevancia para Lindomar |
| --- | --- | --- |
| Micro-hoteles / hostales | 1–20 | Alto potencial, pero con presupuesto muy limitado; buscan la solución más simple posible |
| **Hoteles pequeños (segmento objetivo)** | **20–40** | **Coincide con el dimensionamiento definido para Lindomar en Sprint 0; suficiente volumen de operación para justificar un sistema, sin la complejidad de una cadena** |
| Hoteles medianos | 51–150 | Potencial secundario; probablemente ya usan algún PMS comercial, requeriría diferenciación adicional |
| Hoteles grandes / cadenas | +150 | Fuera de alcance; ya cuentan con sistemas empresariales (Opera PMS, Cloudbeds Enterprise) |

**Por nivel de madurez digital:**

- **Operación manual o en Excel/papel:** hoteles que gestionan reservas, tareas y finanzas sin ningún sistema digital. Es el segmento con mayor dolor y el más receptivo a un cambio, pero requiere una curva de adopción sencilla.
- **Usan solo un motor de reservas u OTA (Booking/Airbnb):** tienen presencia digital de cara al huésped, pero ninguna herramienta para coordinar al personal interno (mantenimiento, limpieza, solicitudes).
- **Ya usan un PMS comercial general:** cubren reservas y facturación, pero según los hallazgos de la investigación, estas plataformas priorizan el channel manager y dejan débil la gestión operativa interna (tareas y comunicación entre roles), que es el diferencial de Lindomar.

**Segmento priorizado:** hoteles independientes (no cadenas) de 20 a 40 habitaciones, en Colombia, sin equipo de TI propio, que actualmente operan de forma manual o con herramientas dispersas (Excel, WhatsApp, cuadernos) para coordinar reservas y tareas del personal.

### Clientes Objetivo

**Cliente objetivo primario — Administrador/propietario de hotel pequeño**

- Dueño o gerente de un hotel independiente de 20-40 habitaciones, sin formación técnica ni personal de sistemas.
- Preocupación principal: sostener la ocupación y los ingresos en un entorno donde la ocupación de su segmento (~46%) y las ventas vienen cayendo, mientras los costos laborales suben.
- Hoy coordina reservas, mantenimiento y equipo por medios informales (Excel, WhatsApp, papel), lo que le genera errores, doble reserva de habitaciones y falta de visibilidad sobre lo que pasa en el hotel en tiempo real.
- Busca una herramienta con una relación costo-beneficio clara: no puede pagar tarifas de software empresarial (Cloudbeds, Opera) ni asumir la complejidad de implementación de esos sistemas, pero sí valora poder autohospedar la solución con `docker compose up` a bajo costo, como ya se definió en el diseño arquitectónico de Lindomar (Sprint 0).
- Prioriza la simplicidad de uso por encima de funciones avanzadas: quiere ver ocupación, reservas y tareas pendientes de un vistazo, no un dashboard complejo pensado para una cadena hotelera.

**Cliente objetivo secundario — Huésped que reserva directamente**

- Viajero nacional (el turismo doméstico es el que más ha caído según Cotelco, por lo que recuperar reservas directas es clave para el hotel) que busca alojamiento y valora poder filtrar por tipo de habitación, precio, capacidad y servicios sin pasar por comisiones de OTAs.
- Espera un proceso de reserva simple y una comunicación fluida con el hotel durante su estadía (solicitudes de atención a la habitación).

**Usuario objetivo interno — Empleado operativo**

- Personal de mantenimiento/limpieza que hoy recibe tareas de forma verbal o por mensajes sueltos, sin trazabilidad.
- Necesita un canal claro y simple para ver sus tareas asignadas y actualizar su estado, sin curva de aprendizaje.

Estos tres perfiles validan directamente el modelo de roles (Huésped, Administrador, Empleado) definido en el RBAC de Lindomar desde el Sprint 0: cada uno tiene una necesidad distinta, y el valor del producto está en resolver las tres de forma integrada en una sola plataforma económica.


## Sección 3. Producto o Servicio

### Descripción del Producto/Servicio

### Propuesta de Valor

# Diseño de casos de Pruebas Funcionales

## Casos de Pruebas (CP)

### Casos de Pruebas

### Ejecución de Pruebas y Reportes de Errores

### Conexión HU-CP-Errores

# Calidad del Software

## Estándares de nombramiento

## Análisis estático de código

## Extras

### Branching Strategy

**Estrategia usada:** GitHub Flow

Hotel Lindomar Management System sigue GitHub Flow como estrategia de ramificación, dado que el equipo es pequeño (5 personas) y el proyecto no requiere múltiples versiones en producción simultáneamente.

**Reglas del flujo:** main es la única rama de larga duración y siempre debe estar en estado desplegable (docker compose up --build funcional).
Cada historia de usuario o tarea técnica se desarrolla en una rama corta llamada feature/HU-XX (ejemplo: feature/HU-01, feature/TT-02).
Al terminar el desarrollo, se abre un Pull Request (PR) hacia main.
El PR debe cumplir la Definition of Done antes de poder fusionarse (criterios de aceptación cumplidos, validación en servidor, pruebas si aplica, sin errores en consola). Una vez aprobado y fusionado, la rama feature/HU-XX se elimina.

**Justificación:** GitHub Flow se eligió porque:

* Es más simple que GitFlow (no requiere ramas develop, release o hotfix), lo cual reduce la sobrecarga de gestión para un equipo pequeño.
* A diferencia de Trunk Based Development, permite revisión de código vía PR antes de integrar a main, dando un espacio de control de calidad que el equipo necesita al no tener aún un pipeline de CI/CD maduro.
* Mantiene main siempre estable y desplegable, alineado con el objetivo del Sprint 1 de tener un MVP funcional en todo momento.

### Pipeline de Integración

**Herramienta:** GitHub Actions

El equipo implementa un pipeline de integración continua usando GitHub Actions, integrado directamente en el repositorio del proyecto. El pipeline se ejecuta automáticamente en cada Pull Request hacia main y verifica que el código cumpla los estándares de calidad antes de permitir la fusión.

**Etapas del pipeline (jobs)**

| Job | Qué valida | Herramienta |
|---|---|---|
| Backend Build & Test | Compila el backend (Java 21 + Spring Boot) y ejecuta las pruebas automatizadas (JUnit) | Maven/Gradle |
| Backend Static Analysis | Verifica estándares de nombramiento y calidad de código | Checkstyle / SpotBugs |
| Frontend Build & Lint | Compila el frontend (React + Vite) y valida las reglas de linting | npm/Vite + ESLint |
| Docker Build Check | Verifica que la imagen se construya correctamente (`docker compose build`) | Docker |

**Regla de bloqueo**

Mediante Branch Protection Rules en GitHub, se configura `main` para que un Pull Request no pueda fusionarse hasta que:

1. Todos los checks del pipeline estén en estado ✅ (green).
2. Exista al menos 1 aprobación de revisión de pares (approval).

**Justificación:** Se eligió GitHub Actions porque está nativamente integrado con el repositorio (sin necesidad de configurar un servicio externo como Jenkins o CircleCI), es gratuito para repositorios de este tamaño, y permite definir fácilmente los checks obligatorios que se conectan directamente con las branch protection rules ya configuradas para GitHub Flow.

### Herramientas de análisis de seguridad y vulnerabilidades

Dado que el prototipo actual tiene limitaciones de seguridad conocidas y documentadas (contraseñas en texto plano, sin Spring Security, sin validación de permisos en el servidor), el equipo incorpora dos herramientas de análisis de seguridad integradas nativamente en GitHub:

| Herramienta | Qué analiza | Frecuencia |
|---|---|---|
| **Dependabot** | Vulnerabilidades conocidas (CVEs) en dependencias del proyecto (librerías de Maven/npm) | Automático, semanal + al agregar dependencias |
| **CodeQL** | Análisis estático de seguridad del código fuente (SQL injection, XSS, manejo inseguro de credenciales, etc.) | En cada Pull Request hacia `main` |

### Justificación

Se eligieron estas herramientas porque:

- Están integradas de forma nativa en GitHub, sin costo adicional y sin necesidad de configurar un servicio externo como SonarQube o Snyk.
- Dependabot cubre el riesgo de dependencias desactualizadas o con vulnerabilidades reportadas, algo crítico dado que el backend usa Spring Boot y el frontend usa múltiples paquetes npm.
- CodeQL detecta patrones de código inseguro directamente en el PR, complementando (sin reemplazar) las tareas técnicas ya planeadas.
- No introduce fricción operativa: los resultados aparecen como alertas o checks directamente en GitHub, igual que el pipeline de CI ya configurado.

