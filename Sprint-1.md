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

Detrás de las cifras del sector hotelero colombiano hay una situación que afecta especialmente a los hoteles pequeños. Para un hotel como Lindomar, una menor ocupación significa habitaciones vacías y menos ingresos, mientras los gastos de nómina, servicios y mantenimiento continúan.

Colombia ha presentado una disminución en la ocupación hotelera, pasando de **61,4% en 2022 a 47,4% durante el primer semestre de 2026**, según datos del DANE y análisis de Cotelco. Esta situación afecta con mayor fuerza a los establecimientos pequeños, que presentan niveles de ocupación inferiores a los hoteles de mayor tamaño.

Además, el aumento de los costos laborales y el crecimiento del alojamiento informal han generado mayor presión sobre estos negocios. Por esta razón, mejorar la eficiencia de la operación se vuelve cada vez más importante. Una reserva equivocada, una tarea que se pierde entre mensajes de WhatsApp o una solicitud de un huésped que no se atiende a tiempo pueden representar pérdidas para el hotel.

El mercado ya demuestra que existe interés por implementar tecnología. Soluciones como **LobbyPMS** y **MiniHotel PMS** muestran que los hoteles pequeños están dispuestos a utilizar herramientas digitales cuando estas son sencillas y accesibles.

Sin embargo, muchas de estas plataformas se concentran principalmente en reservas, facturación y conexión con plataformas como Booking o Expedia. Lindomar busca complementar este enfoque, poniendo mayor atención en la **operación interna del hotel**, como la coordinación de empleados, las solicitudes de los huéspedes y el seguimiento de tareas de limpieza y mantenimiento.

#### Referencias

- Asociación Hotelera y Turística de Colombia (Cotelco). (2026). *Informes y análisis del comportamiento del sector de alojamiento turístico en Colombia*. https://cotelco.org/

- Departamento Administrativo Nacional de Estadística (DANE). (2026). *Encuesta Mensual de Alojamiento (EMA)*. https://www.dane.gov.co/index.php/estadisticas-por-tema/servicios/encuesta-mensual-de-alojamiento-ema

- Forbes Colombia. (2026). *Información y análisis sobre la disminución de la ocupación, los ingresos y el empleo en el sector hotelero colombiano*.

- Hosteltur. (2026). *Análisis sobre tendencias, tecnología y transformación digital en el sector hotelero*.

- Infobae Colombia. (2026). *Cobertura sobre la caída de la ocupación hotelera, los ingresos y la situación del alojamiento formal en Colombia durante el primer semestre de 2026*.

- La FM. (2026). *Cobertura sobre la situación del sector hotelero, ocupación, ingresos y empleo durante 2026*.

- Loggro. (2026). *Soluciones tecnológicas para la gestión y digitalización empresarial*.

- LobbyPMS. (2026). *Plataforma de gestión hotelera: reservas, habitaciones, canales de venta, facturación y reportes*. https://lobbypms.com/

- Mini Hotel Colombia. (2026). *Solución PMS para la gestión de pequeños hoteles y alojamientos*.

- Observatorio de Turismo – Proyecto Armenia. (2026). *Información y análisis sobre el comportamiento y las tendencias del sector turístico y de alojamiento*.

- Portafolio. (2026). *Análisis sobre el comportamiento económico y turístico del sector hotelero colombiano*.

- Hosroom. (2026). *Soluciones tecnológicas para la gestión de hoteles y alojamientos*.


### Segmentación del Mercado

Para definir el mercado de Lindomar se tienen en cuenta principalmente el **tamaño del hotel y su nivel de digitalización**.

**Por tamaño**, el segmento principal son los hoteles de **20 a 40 habitaciones**, ya que tienen suficiente movimiento para necesitar una herramienta de gestión, pero normalmente no cuentan con el presupuesto o la necesidad de utilizar sistemas empresariales complejos.

| Segmento | Habitaciones | ¿Por qué importa? |
| --- | --- | --- |
| Micro-hoteles / hostales | 1–20 | Tienen necesidades similares, pero su presupuesto puede limitar la adopción de software. |
| **Hoteles pequeños (objetivo)** | **20–40** | **Segmento principal de Lindomar y acorde con el dimensionamiento definido en Sprint 0.** |
| Hoteles medianos | 51–150 | Posible mercado futuro, aunque muchos ya utilizan PMS comerciales. |
| Hoteles grandes / cadenas | +150 | Fuera del alcance inicial por utilizar sistemas empresariales más robustos. |

Por nivel de digitalización encontramos tres grupos:

- **Hoteles que trabajan manualmente:** utilizan Excel, WhatsApp y cuadernos para organizar reservas y tareas.
- **Hoteles que utilizan OTAs:** tienen presencia en plataformas como Booking o Airbnb, pero mantienen gran parte de su operación interna de forma manual.
- **Hoteles con PMS:** tienen digitalizadas las reservas y otros procesos, pero pueden seguir teniendo dificultades para coordinar las tareas internas.

Por esto, Lindomar se enfocará inicialmente en **hoteles independientes de 20 a 40 habitaciones en Colombia**, que necesiten una solución sencilla y económica para organizar su operación.


### Clientes Objetivo

#### El administrador del hotel — quien decide si compra o no

Es el propietario, gerente o administrador del hotel. Es quien debe controlar reservas, disponibilidad, empleados y problemas del día a día. Actualmente puede tener esta información repartida entre Excel, WhatsApp y otros medios.

Lindomar busca facilitar su trabajo ofreciéndole una visión clara de las reservas, habitaciones disponibles y tareas pendientes, sin exigir conocimientos técnicos avanzados. La idea es que pueda implementar y utilizar el sistema fácilmente.

#### El huésped — quien reserva directamente

Es la persona que utiliza la plataforma para consultar y realizar una reserva. Busca encontrar rápidamente una habitación según características como precio, capacidad, balcón o posibilidad de llevar mascotas.

Además, durante su estadía puede utilizar Lindomar para realizar solicitudes y comunicarse con el hotel de una manera más organizada.

#### El empleado — quien utiliza el sistema todos los días

Principalmente corresponde al personal de limpieza y mantenimiento. Actualmente puede recibir instrucciones mediante mensajes o de manera verbal, lo que facilita que algunas tareas se olviden o no tengan seguimiento.

Con Lindomar podrá consultar sus tareas, conocer qué debe realizar y actualizar su estado cuando las termine, facilitando también el seguimiento por parte del administrador.

Por eso, Lindomar busca **conectar la gestión de reservas con la operación diaria del hotel**, reduciendo procesos manuales y mejorando la comunicación entre administradores, empleados y huéspedes.


# Diseño de Casos de Pruebas Funcionales – Sprint 1

## 1. Casos de Prueba (CP)

### HU-01: Registro de huésped
**CA-01:** Dado que el usuario no tiene cuenta, cuando completa el formulario de registro con datos válidos, entonces el sistema crea la cuenta y permite iniciar sesión.
**CA-02:** Dado que el correo ya está registrado, cuando el usuario intenta registrarse con ese correo, entonces el sistema muestra un error y no crea la cuenta duplicada.

| CP-ID | CA | Pasos | Resultado esperado | Resultado | Evidencia |
|-------|----|-------|---------------------|-----------|-----------|
| CP-01 | CA-01 | Ir a "Registrarse" → llenar nombre, correo, contraseña válidos → enviar | Cuenta creada, redirige a login/dashboard | Pendiente | |
| CP-02 | CA-02 | Registrarse con un correo ya existente (ej. huesped@lindomar.co) | Mensaje de error, no crea duplicado | Pendiente | |
| CP-03 | CA-01 | Enviar formulario con campos vacíos o contraseña muy corta | Mensaje de validación, no crea cuenta | Pendiente | |

### HU-02: Login
**CA-01:** Dado un usuario registrado, cuando ingresa credenciales correctas, entonces accede a su panel según su rol (huésped/empleado/administrador).
**CA-02:** Dado credenciales incorrectas, cuando intenta iniciar sesión, entonces el sistema muestra un error y no otorga acceso.

| CP-ID | CA | Pasos | Resultado esperado | Resultado | Evidencia |
|-------|----|-------|---------------------|-----------|-----------|
| CP-04 | CA-01 | Login con huesped@lindomar.co / demo123 | Accede al panel de huésped | Pendiente | |
| CP-05 | CA-01 | Login con empleado@lindomar.co / demo123 | Accede al panel de empleado | Pendiente | |
| CP-06 | CA-01 | Login con admin@lindomar.co / demo123 | Accede al panel de administrador | Pendiente | |
| CP-07 | CA-02 | Login con contraseña incorrecta | Mensaje de error, no ingresa | Pendiente | |

### HU-04: Buscar habitaciones disponibles
**CA-01:** Dado un rango de fechas y filtros, cuando el huésped busca, entonces el sistema muestra solo las habitaciones disponibles que cumplen los filtros.
**CA-02:** Dado que no hay habitaciones que cumplan los filtros, cuando busca, entonces el sistema muestra un mensaje de "sin resultados".

| CP-ID | CA | Pasos | Resultado esperado | Resultado | Evidencia |
|-------|----|-------|---------------------|-----------|-----------|
| CP-08 | CA-01 | Buscar con fechas válidas y filtro de capacidad/tipo | Lista solo habitaciones disponibles que cumplen filtro | Pendiente | |
| CP-09 | CA-02 | Buscar con filtros que ninguna habitación cumple | Mensaje "sin resultados", sin errores | Pendiente | |
| CP-10 | CA-01 | Buscar con fecha de salida anterior a la de entrada | Mensaje de validación, no ejecuta búsqueda | Pendiente | |

### HU-06: Ver detalle de habitación
**CA-01:** Dado que una habitación existe, cuando el huésped selecciona verla, entonces el sistema muestra su información completa (fotos, precio, capacidad, servicios).

| CP-ID | CA | Pasos | Resultado esperado | Resultado | Evidencia |
|-------|----|-------|---------------------|-----------|-----------|
| CP-11 | CA-01 | Seleccionar una habitación desde el listado de búsqueda | Muestra detalle completo (fotos, precio, capacidad) | Pendiente | |
| CP-12 | CA-01 | Acceder a una habitación inexistente/eliminada (URL directa) | Mensaje de error o "no encontrado" | Pendiente | |

### HU-08: Hacer reserva
**CA-01:** Dada una habitación disponible en las fechas seleccionadas, cuando el huésped confirma la reserva, entonces el sistema la crea y descuenta la disponibilidad.
**CA-02:** Dado que las fechas seleccionadas ya están reservadas, cuando el huésped intenta confirmar, entonces el sistema muestra un error y no crea la reserva.

| CP-ID | CA | Pasos | Resultado esperado | Resultado | Evidencia |
|-------|----|-------|---------------------|-----------|-----------|
| CP-13 | CA-01 | Seleccionar habitación disponible, elegir fechas válidas, confirmar | Reserva creada, aparece en "Mis reservas" | Pendiente | |
| CP-14 | CA-02 | Intentar reservar una habitación ya ocupada en esas fechas | Mensaje de error, no crea reserva duplicada | Pendiente | |
| CP-15 | CA-01 | Intentar reservar con fecha de salida antes de la de entrada | Mensaje de validación, no crea reserva | Pendiente | |

### HU-16: Editar información de habitación
**CA-01:** Dado que el administrador edita datos de una habitación existente, cuando guarda cambios válidos, entonces el sistema actualiza la información.
**CA-02:** Dado que deja campos obligatorios vacíos o con datos inválidos, cuando intenta guardar, entonces el sistema muestra error y no guarda.

| CP-ID | CA | Pasos | Resultado esperado | Resultado | Evidencia |
|-------|----|-------|---------------------|-----------|-----------|
| CP-16 | CA-01 | Editar precio/descripción de una habitación existente y guardar | Cambios reflejados en el listado y detalle | Pendiente | |
| CP-17 | CA-02 | Guardar con precio negativo o campos vacíos | Mensaje de error, no guarda | Pendiente | |

### HU-17: Editar el estado de la habitación
**CA-01:** Dado una habitación existente, cuando el admin/empleado cambia su estado (disponible/ocupada/mantenimiento), entonces el sistema lo actualiza y se refleja en el mapa de disponibilidad.

| CP-ID | CA | Pasos | Resultado esperado | Resultado | Evidencia |
|-------|----|-------|---------------------|-----------|-----------|
| CP-18 | CA-01 | Cambiar estado de una habitación a "mantenimiento" | Estado actualizado, visible en el mapa | Pendiente | |
| CP-19 | CA-01 | Cambiar estado de una habitación con reserva activa | Verificar comportamiento esperado (bloqueo o alerta) | Pendiente | |

### HU-18: Ver las reservaciones de un cliente
**CA-01:** Dado un huésped autenticado, cuando accede a "Mis reservas", entonces ve el listado de sus reservas.
**CA-02:** Dado un empleado/administrador, cuando consulta las reservas de un cliente específico, entonces el sistema muestra solo las de ese cliente.

| CP-ID | CA | Pasos | Resultado esperado | Resultado | Evidencia |
|-------|----|-------|---------------------|-----------|-----------|
| CP-20 | CA-01 | Ingresar como huésped y abrir "Mis reservas" | Lista sus reservas activas y pasadas | Pendiente | |
| CP-21 | CA-02 | Ingresar como admin/empleado y buscar reservas de un cliente | Muestra solo las reservas de ese cliente | Pendiente | |
| CP-22 | CA-01 | Huésped sin reservas abre "Mis reservas" | Lista vacía, sin error | Pendiente | |

---

## 2. Ejecución de Pruebas y Reporte de Errores

- Ejecutar cada CP marcando **Resultado: Pasó / Falló** y adjuntar evidencia (captura/video).
- Todo CP que falle genera un Issue tipo `bug` en GitHub con: pasos para reproducir, resultado esperado vs. obtenido, evidencia, y referencia a la HU y al CP que lo detectó.

---

## 3. Conexión HU–CP–Errores

| HU | CA | CP | Resultado | Bug (si aplica) |
|----|----|----|-----------|------------------|
| HU-01 Registro | CA-01/02 | CP-01, CP-02, CP-03 | Pendiente | — |
| HU-02 Login | CA-01/02 | CP-04 a CP-07 | Pendiente | — |
| HU-04 Buscar habitaciones | CA-01/02 | CP-08, CP-09, CP-10 | Pendiente | — |
| HU-06 Ver detalle habitación | CA-01 | CP-11, CP-12 | Pendiente | — |
| HU-08 Hacer reserva | CA-01/02 | CP-13, CP-14, CP-15 | Pendiente | — |
| HU-16 Editar info. habitación | CA-01/02 | CP-16, CP-17 | Pendiente | — |
| HU-17 Editar estado habitación | CA-01 | CP-18, CP-19 | Pendiente | — |
| HU-18 Ver reservas de cliente | CA-01/02 | CP-20, CP-21, CP-22 | Pendiente | — |

# Calidad del Software

## Estándares de nombramiento

## Análisis estático de código

## Extras

### Branching Strategy

**Estrategia usada:** GitHub Flow

Hotel Lindomar Management System sigue GitHub Flow como estrategia de ramificación, dado que el equipo es pequeño (5 personas) y el proyecto no requiere múltiples versiones en producción simultáneamente.

**Reglas del flujo:** main es la única rama de larga duración y siempre debe estar en estado desplegable (docker compose up --build funcional).
Cada historia de usuario o tarea técnica se desarrolla en una rama corta con un nombre descriptivo (por ejemplo: `feature/HU-01`, `feature/TT-02` o `feature/EXTRA-02-ci`).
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
| Backend Build & Test | Compila el backend con Java 21 y ejecuta las pruebas automatizadas (JUnit) mediante `mvn verify` | Maven |
| Frontend Build | Instala las dependencias con `npm ci` y compila el frontend (React + Vite) | npm/Vite |
| Docker Build Check | Verifica que la imagen se construya correctamente (`docker compose build`) | Docker |

**Regla de bloqueo**

Mediante Branch Protection Rules en GitHub, `main` debe configurarse para que un Pull Request no pueda fusionarse hasta que:

1. Todos los checks del pipeline estén en estado ✅ (green).
2. Exista al menos 1 aprobación de revisión de pares (approval).

La aprobación de pares ya está configurada. Después de fusionar el PR del pipeline, la persona propietaria del repositorio debe agregar como verificaciones obligatorias `Backend - Build and test`, `Frontend - Build` y `Docker - Build images`, ya que este cambio requiere permisos administrativos.

**Justificación:** Se eligió GitHub Actions porque está nativamente integrado con el repositorio (sin necesidad de configurar un servicio externo como Jenkins o CircleCI), es gratuito para repositorios de este tamaño, y permite definir fácilmente los checks obligatorios que se conectan directamente con las branch protection rules ya configuradas para GitHub Flow.

### Herramientas de análisis de seguridad y vulnerabilidades

Dado que el prototipo actual tiene limitaciones de seguridad conocidas y documentadas (contraseñas en texto plano, sin Spring Security, sin validación de permisos en el servidor), el equipo incorpora dos herramientas de análisis de seguridad integradas nativamente en GitHub:

| Herramienta | Qué analiza | Frecuencia |
|---|---|---|
| **Dependabot** | Versiones y vulnerabilidades conocidas (CVEs) en dependencias Maven/npm | Revisión semanal de versiones; alertas de seguridad cuando GitHub detecta una dependencia vulnerable |
| **CodeQL** | Análisis estático de seguridad del código fuente (SQL injection, XSS, manejo inseguro de credenciales, etc.) | En cada Pull Request hacia `main` |

### Justificación

Se eligieron estas herramientas porque:

- Están integradas de forma nativa en GitHub, sin costo adicional y sin necesidad de configurar un servicio externo como SonarQube o Snyk.
- Dependabot realiza actualizaciones semanales mediante `.github/dependabot.yml`. Las actualizaciones de seguridad dependen además de que Dependabot Alerts y Dependabot Security Updates estén habilitados en la configuración del repositorio.
- CodeQL detecta patrones de código inseguro directamente en el PR, complementando (sin reemplazar) las tareas técnicas ya planeadas.
- No introduce fricción operativa: los resultados aparecen como alertas o checks directamente en GitHub, igual que el pipeline de CI ya configurado.

