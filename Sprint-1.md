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


## Sección 3. Diseño de Casos de Pruebas Funcionales

### 3.1. Información de la ejecución

- **Aplicación evaluada:** Hotel Lindomar
- **Ambiente de prueba:** Local (`localhost:3000`)
- **Navegador:** Google Chrome
- **Fecha de ejecución:** 09/09/2026
- **Tipo de prueba:** Funcional manual
- **Evidencia:** Capturas de pantalla obtenidas durante la ejecución

> **Convención de resultados:** `Pasó` indica que el comportamiento observado cumple el criterio funcional evaluado. `Falló` indica una diferencia frente al criterio de aceptación. `No ejecutado` se utiliza cuando las capturas disponibles no permiten demostrar de forma suficiente la ejecución completa del caso.

---

## Casos de Prueba (CP)

### HU-01: Registro de huésped

**CA-01:** Dado que el usuario no tiene cuenta, cuando completa el formulario de registro con datos válidos, entonces el sistema crea la cuenta y permite iniciar sesión.  
**CA-02:** Dado que el correo ya está registrado, cuando el usuario intenta registrarse con ese correo, entonces el sistema muestra un error y no crea la cuenta duplicada.

| CP-ID | CA | Pasos | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|---|
| CP-01 | CA-01 | Ir a **Registrarse** → llenar nombre, correo, teléfono y contraseña válidos → enviar | Cuenta creada y acceso al sistema | Se diligenció correctamente el formulario y el sistema creó la cuenta, mostrando posteriormente el panel del huésped | **Pasó** |
| CP-02 | CA-02 | Registrarse con un correo ya existente, por ejemplo `huesped@lindomar.co` | Mensaje de error y no creación de duplicado | El sistema mostró el mensaje **“Ya existe una cuenta registrada con ese correo”** | **Pasó** |
| CP-03 | CA-01 | Enviar formulario con campos obligatorios vacíos o contraseña muy corta | Mensaje de validación y no creación de cuenta | El sistema mostró validación de campo obligatorio y el mensaje **“La contraseña debe tener entre 6 y 72 caracteres”** | **Pasó** |

#### Evidencias HU-01

**CP-01 – Registro con datos válidos**

<p align="center"><img src="https://github.com/user-attachments/assets/4c99b210-b329-4916-9909-1de8f2b7f347" alt="CP-01 - Registro con datos válidos" width="900"></p>

**CP-01 – Cuenta creada y acceso al panel de huésped**

<p align="center"><img src="https://github.com/user-attachments/assets/ce3dd6fd-c842-44ec-9e4e-81064991f7bb" alt="CP-01 - Cuenta creada y acceso al panel" width="900"></p>

**CP-02 – Intento de registro con correo duplicado**

<p align="center"><img src="https://github.com/user-attachments/assets/02abdcc0-fa8e-4765-9e96-4517fd2df0f4" alt="CP-02 - Correo duplicado" width="900"></p>

**CP-03 – Contraseña demasiado corta**

<p align="center"><img src="https://github.com/user-attachments/assets/db41eee1-84ed-4fe3-a192-469a11a516f8" alt="CP-03 - Contraseña demasiado corta" width="500"></p>

**CP-03 – Campo obligatorio vacío**

<p align="center"><img src="https://github.com/user-attachments/assets/afdb02d9-5268-4a35-8f07-1ffdec088056" alt="CP-03 - Campo obligatorio vacío" width="500"></p>

---

### HU-02: Login

**CA-01:** Dado un usuario registrado, cuando ingresa credenciales correctas, entonces accede a su panel según su rol (huésped/empleado/administrador).  
**CA-02:** Dado credenciales incorrectas, cuando intenta iniciar sesión, entonces el sistema muestra un error y no otorga acceso.

| CP-ID | CA | Pasos | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|---|
| CP-04 | CA-01 | Login con `huesped@lindomar.co` / `demo123` | Accede al panel de huésped | El sistema autenticó al huésped y mostró el dashboard correspondiente al rol | **Pasó** |
| CP-05 | CA-01 | Login con `empleado@lindomar.co` / `demo123` | Accede al panel de empleado | El sistema autenticó al empleado y mostró el módulo **Mis tareas** | **Pasó** |
| CP-06 | CA-01 | Login con `admin@lindomar.co` / `demo123` | Accede al panel de administrador | El sistema autenticó al administrador y mostró el **Resumen operativo** | **Pasó** |
| CP-07 | CA-02 | Login con contraseña incorrecta | Mensaje de error y acceso denegado | El sistema mostró el mensaje **“Correo o contraseña incorrectos”** y no inició sesión | **Pasó** |

#### Evidencias HU-02

**CP-04 – Inicio de sesión como huésped**

<p align="center"><img src="https://github.com/user-attachments/assets/7e5ca4f4-e689-4d77-bca8-55921665d09e" alt="CP-04 - Login huésped" width="500"></p>

<p align="center"><img src="https://github.com/user-attachments/assets/5532376e-8f37-4378-ad05-9960def7b10f" alt="CP-04 - Dashboard huésped" width="900"></p>

**CP-05 – Inicio de sesión como empleado**

<p align="center"><img src="https://github.com/user-attachments/assets/efd49489-4079-4fa1-aa5e-5a21f6f9b60f" alt="CP-05 - Login empleado" width="500"></p>

<p align="center"><img src="https://github.com/user-attachments/assets/5fffe514-c9fc-429a-bb51-793548a2423d" alt="CP-05 - Dashboard empleado" width="900"></p>

**CP-06 – Inicio de sesión como administrador**

<p align="center"><img src="https://github.com/user-attachments/assets/b7467cf0-5159-4778-a95f-d50801faed52" alt="CP-06 - Login administrador" width="500"></p>

<p align="center"><img src="https://github.com/user-attachments/assets/38e64d32-5c4e-49cb-abbe-bb22b9abd241" alt="CP-06 - Dashboard administrador" width="900"></p>

**CP-07 – Credenciales incorrectas**

<p align="center"><img src="https://github.com/user-attachments/assets/4460459a-21cb-4ab8-abc8-53b54b3188c1" alt="CP-07 - Credenciales incorrectas" width="500"></p>

---

### HU-04: Buscar habitaciones disponibles

**CA-01:** Dado un rango de fechas y filtros, cuando el huésped busca, entonces el sistema muestra solo las habitaciones disponibles que cumplen los criterios seleccionados.  
**CA-02:** Dado que no hay habitaciones que cumplan los criterios, cuando realiza la búsqueda, entonces el sistema muestra un mensaje de “sin resultados”.

| CP-ID | CA | Pasos | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|---|
| CP-08 | CA-01 | Buscar con fechas válidas y criterios de capacidad/tipo | Lista de habitaciones disponibles que cumplen los criterios | El sistema mostró las habitaciones 101 y 102 disponibles para los criterios seleccionados | **Pasó** |
| CP-09 | CA-02 | Buscar con criterios que ninguna habitación cumple | Mensaje de “sin resultados”, sin errores | El sistema mostró **“No encontramos habitaciones”** sin presentar errores | **Pasó** |
| CP-10 | CA-01 | Intentar seleccionar una fecha de salida anterior a la fecha de llegada | El sistema debe impedir una combinación inválida | El selector de fecha de salida restringe las fechas anteriores a la llegada, evitando ejecutar una búsqueda inválida | **Pasó** |

#### Evidencias HU-04

**CP-08 – Búsqueda con resultados disponibles**

<p align="center"><img src="https://github.com/user-attachments/assets/69285614-dd97-4117-88df-57e6a00ecae2" alt="CP-08 - Búsqueda con resultados disponibles" width="900"></p>

**CP-09 – Búsqueda sin resultados**

<p align="center"><img src="https://github.com/user-attachments/assets/acf2441d-6c54-47d3-8a67-d6e9b9ae8955" alt="CP-09 - Búsqueda sin resultados" width="900"></p>

**CP-10 – Control de fechas**

<p align="center"><img src="https://github.com/user-attachments/assets/d724fa47-2a0b-4179-9ee8-4acc4cc1820e" alt="CP-10 - Control de fechas" width="900"></p>

---

### HU-06: Ver detalle de habitación

**CA-01:** Dado que una habitación existe, cuando el huésped selecciona verla, entonces el sistema muestra la información asociada a la habitación, incluyendo sus características principales, precio, capacidad y servicios, y permite continuar al proceso de reserva.

| CP-ID | CA | Pasos | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|---|
| CP-11 | CA-01 | Seleccionar una habitación desde el listado de búsqueda | Mostrar la información asociada a la habitación y permitir continuar con la reserva | El modal mostró correctamente número, tipo, capacidad, servicios, fechas y precio, y permitió continuar con el proceso de reserva | **Pasó** |
| CP-12 | CA-01 | Acceder a una habitación inexistente/eliminada mediante URL directa | Mensaje de error o “no encontrado” | No se cuenta con evidencia de una prueba mediante URL directa a una habitación inexistente | **No ejecutado** |

#### Evidencias HU-06

**CP-11 – Modal de información de la habitación**

<p align="center"><img src="https://github.com/user-attachments/assets/50c76f38-fe7d-4d68-86bf-0734168d9a40" alt="CP-11 - Modal de información de la habitación" width="900"></p>

<p align="center"><img src="https://github.com/user-attachments/assets/131c1f36-a691-400e-934e-d7be8d55f504" alt="CP-11 - Detalle y proceso de reserva de la habitación" width="900"></p>

---

### HU-08: Hacer reserva

**CA-01:** Dada una habitación disponible en las fechas seleccionadas, cuando el huésped confirma la reserva, entonces el sistema la crea y descuenta la disponibilidad.  
**CA-02:** Dado que las fechas seleccionadas ya están reservadas, cuando el huésped intenta reservar, entonces el sistema no debe permitir una reserva duplicada.

| CP-ID | CA | Pasos | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|---|
| CP-13 | CA-01 | Seleccionar habitación disponible, elegir fechas válidas y confirmar | Reserva creada y visible en **Mis reservas** | La reserva de la habitación 102 fue creada para el 17/09/2026 al 30/09/2026 y aparece como **Confirmada** | **Pasó** |
| CP-14 | CA-02 | Buscar nuevamente la habitación en un rango que se superpone con la reserva activa | La habitación ocupada no debe poder reservarse nuevamente | Al buscar un rango que se superpone con la reserva activa, el sistema no ofrece la habitación como disponible, evitando la doble reserva | **Pasó** |
| CP-15 | CA-01 | Intentar usar una fecha de salida anterior a la fecha de entrada durante el flujo de reserva | El sistema impide crear la reserva con fechas inválidas | El control de fechas evita seleccionar una salida anterior a la llegada | **Pasó** |

#### Evidencias HU-08

**CP-13 – Reserva confirmada en “Mis reservas”**

<p align="center"><img src="https://github.com/user-attachments/assets/ab77b78d-26ee-4402-97cb-57f30b848b5e" alt="CP-13 - Reserva confirmada en Mis reservas" width="900"></p>

**CP-14 – Búsqueda posterior con fechas superpuestas**

<p align="center"><img src="https://github.com/user-attachments/assets/6fa760f5-2489-4cb7-8610-3b3eeb31163d" alt="CP-14 - Búsqueda con fechas superpuestas" width="900"></p>

**CP-15 – Validación preventiva de fechas**

<p align="center"><img src="https://github.com/user-attachments/assets/d2eee9ae-b066-4fe6-a692-ab2aff24dfaf" alt="CP-15 - Validación preventiva de fechas" width="900"></p>

---

### HU-17: Editar información de habitación

**CA-01:** Dado que el administrador edita datos de una habitación existente, cuando guarda cambios válidos, entonces el sistema actualiza la información.  
**CA-02:** Dado que el administrador ingresa información inválida en uno de los campos de edición, cuando intenta guardar los cambios, entonces el sistema debe validar correctamente la información, mostrar el error correspondiente y evitar almacenar datos inválidos.

| CP-ID | CA | Pasos | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|---|
| CP-16 | CA-01 | Editar el precio de una habitación existente y guardar | Cambios reflejados en el listado | Se modificó el precio de la habitación 101 a `$187.981` y el nuevo valor quedó reflejado correctamente en el listado | **Pasó** |
| CP-17 | CA-02 | Ingresar un valor inválido en un campo de la habitación e intentar guardar los cambios | El sistema debe validar la información, informar el error y evitar almacenar datos inválidos | Durante la ejecución del caso se identificó que el comportamiento de validación no cumple completamente con lo establecido en el CA-02 | **Falló** |

#### Evidencias HU-17

**CP-16 – Edición del precio de la habitación 101**

<p align="center"><img src="https://github.com/user-attachments/assets/ddd733f0-26b7-4750-b83d-d5761723066f" alt="CP-16 - Edición del precio de la habitación 101" width="900"></p>

**CP-16 – Precio actualizado en el listado**

<p align="center"><img src="https://github.com/user-attachments/assets/18e15ddc-35d5-45d7-92e7-b363758c554f" alt="CP-16 - Precio actualizado en el listado" width="750"></p>

**CP-17 – Validación de información inválida**

<p align="center"><img src="https://github.com/user-attachments/assets/2b0a6588-5568-4acc-9b6b-5222b79a92b9" alt="CP-17 - Validación de información inválida" width="900"></p>

> **Hallazgo [#59](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/59):** Durante la ejecución del CP-17 asociado a la HU-17/CA-02 se identificó un incumplimiento en la validación de información inválida durante la edición de una habitación.

---

### HU-18: Editar el estado de la habitación

**CA-01:** Dada una habitación existente, cuando el administrador cambia su estado, entonces el sistema actualiza la información y la refleja correctamente en la disponibilidad de la habitación.

| CP-ID | CA | Pasos | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|---|
| CP-18 | CA-01 | Cambiar el estado de una habitación a **Mantenimiento** | Estado actualizado y reflejado en el sistema | La habitación 101 se cambió a **Mantenimiento** y el listado reflejó correctamente el nuevo estado | **Pasó** |
| CP-19 | CA-01 | Cambiar el estado de una habitación con una condición que pueda afectar su disponibilidad | El sistema debe mantener una disponibilidad coherente y evitar inconsistencias | La evidencia disponible no permite demostrar completamente este escenario | **No ejecutado** |

#### Evidencias HU-18

**CP-18 – Cambio de estado a mantenimiento**

<p align="center"><img src="https://github.com/user-attachments/assets/195220bb-e3b0-42cb-9a15-0a0fe47220f0" alt="CP-18 - Cambio de estado a mantenimiento" width="900"></p>

**CP-18 – Estado actualizado en el listado**

<p align="center"><img src="https://github.com/user-attachments/assets/5259d52e-6e33-4fb8-aa53-a36fe344464c" alt="CP-18 - Estado actualizado en el listado" width="750"></p>

<p align="center"><img src="https://github.com/user-attachments/assets/1264a22c-333d-469e-acdb-c71fa498510d" alt="CP-18 - Estado de mantenimiento reflejado en el sistema" width="900"></p>

---

### HU-09: Ver mis reservas — Prueba funcional adicional

**CA-01:** Dado un huésped autenticado con reservas registradas, cuando accede a **Mis reservas**, entonces el sistema muestra sus reservas.  
**CA-02:** Dado un huésped autenticado sin reservas, cuando accede a **Mis reservas**, entonces el sistema muestra un estado vacío informativo sin generar errores.

| CP-ID | CA | Pasos | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|---|
| CP-20 | CA-01 | Ingresar como huésped con una reserva y abrir **Mis reservas** | Lista de reservas correspondiente al huésped | Mariana Torres visualiza su reserva confirmada de la habitación 102 con fechas y total | **Pasó** |
| CP-22 | CA-02 | Ingresar como huésped sin reservas y abrir **Mis reservas** | Lista vacía o mensaje informativo, sin error | El sistema mostró **“No tienes reservas todavía”** correctamente | **Pasó** |

#### Evidencias HU-09

**CP-20 – Reserva visible para el huésped**

<p align="center"><img src="https://github.com/user-attachments/assets/ab77b78d-26ee-4402-97cb-57f30b848b5e" alt="CP-20 - Reserva visible para el huésped" width="900"></p>

**CP-22 – Huésped sin reservas**

<p align="center"><img src="https://github.com/user-attachments/assets/5d66aeb0-252c-4e96-919a-c57c2ebbc5f1" alt="CP-22 - Huésped sin reservas" width="900"></p>

---

### HU-20: Ver las reservaciones de un cliente

**CA-01:** Dado un administrador autenticado, cuando consulta las reservas de los huéspedes, entonces el sistema muestra la información de las reservas registradas y permite identificar al huésped asociado.

| CP-ID | CA | Pasos | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|---|
| CP-21 | CA-01 | Ingresar como administrador y consultar el módulo de reservas | Mostrar las reservas registradas junto con el huésped, habitación, fechas, total y estado | El administrador visualiza la reserva de Mariana Torres; sin embargo, al existir una sola reserva en la evidencia no se demuestra completamente el filtrado entre varios clientes | **No ejecutado** |

#### Evidencias HU-20

**CP-21 – Vista de reservas desde administrador**

<p align="center"><img src="https://github.com/user-attachments/assets/53f783dd-2115-484e-92c0-7c96be423187" alt="CP-21 - Vista de reservas desde administrador" width="900"></p>

---

## Ejecución de Pruebas y Reporte de Errores

| CP-ID | Resultado | Evidencia | Bug reportado |
|---|---|---|---|
| CP-01 | **Pasó** | E01, E02 | — |
| CP-02 | **Pasó** | E03 | — |
| CP-03 | **Pasó** | E04, E05 | — |
| CP-04 | **Pasó** | E06, E07 | — |
| CP-05 | **Pasó** | E08, E09 | — |
| CP-06 | **Pasó** | E10, E11 | — |
| CP-07 | **Pasó** | E12 | — |
| CP-08 | **Pasó** | E13 | — |
| CP-09 | **Pasó** | E14 | — |
| CP-10 | **Pasó** | E15 | — |
| CP-11 | **Pasó** | E16 | — |
| CP-12 | **No ejecutado** | Sin evidencia | — |
| CP-13 | **Pasó** | E17 | — |
| CP-14 | **Pasó** | E18 | — |
| CP-15 | **Pasó** | E15 | — |
| CP-16 | **Pasó** | E19, E20 | — |
| CP-17 | **Falló** | E21 | [#59](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/59) |
| CP-18 | **Pasó** | E22, E23 | — |
| CP-19 | **No ejecutado** | Sin evidencia suficiente | — |
| CP-20 | **Pasó** | E17 | — |
| CP-21 | **No ejecutado** | E24 (evidencia parcial) | — |
| CP-22 | **Pasó** | E25 | — |

### Resumen de resultados

| Métrica | Resultado |
|---|---:|
| Casos de prueba definidos | 22 |
| Casos ejecutados con evidencia suficiente | 19 |
| Casos que pasaron | 18 |
| Casos que fallaron | 1 |
| Casos no ejecutados/comprobados completamente | 3 |
| Porcentaje de aprobación sobre casos ejecutados | **94,74 %** |

---

## Reporte de Bug identificado

### BUG #59 – HU-17 / CA-02 / CP-17: Fallo en la validación de información al editar una habitación

**Tipo:** `bug`  
**Severidad:** Media  
**Relacionado con:** HU-17 - Editar información de habitación / CA-02 / CP-17

**Descripción:**  
Durante la ejecución del caso de prueba **CP-17**, correspondiente a la **HU-17: Editar información de habitación** y asociado al **CA-02**, se evaluó el comportamiento del sistema al ingresar información inválida durante la edición de una habitación.

Se identificó que el comportamiento de validación observado no cumple completamente con el criterio de aceptación establecido. Por esta razón, el caso de prueba fue marcado como **Falló** y el defecto fue registrado en GitHub mediante el Issue **#59**.

**Pasos para reproducir:**

1. Iniciar sesión como administrador.
2. Acceder al módulo de habitaciones.
3. Seleccionar una habitación existente.
4. Abrir la opción de edición.
5. Ingresar un valor inválido en uno de los campos de la habitación.
6. Intentar guardar los cambios.
7. Verificar el comportamiento de la validación.

**Resultado esperado:**  
El sistema debe validar correctamente la información modificada, informar al administrador cuando los datos ingresados no son válidos y evitar que información incorrecta sea almacenada.

**Resultado obtenido:**  
Durante la ejecución del CP-17 se identificó que la validación del dato inválido no cumple completamente con el comportamiento definido en el CA-02 de la HU-17.

**Issue reportado:** [#59](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/59)

**Evidencia:**

<p align="center"><img src="https://github.com/user-attachments/assets/2b0a6588-5568-4acc-9b6b-5222b79a92b9" alt="CP-17 - HU-17 validación de información inválida" width="900"></p>

> **Hallazgo [#59](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/59):** Durante la ejecución del CP-17 de la HU-17, asociado al CA-02, se identificó un incumplimiento en la validación de información inválida durante la edición de una habitación.

---

## Conclusión de la ejecución

Las pruebas funcionales realizadas permitieron validar los principales flujos de registro, autenticación por roles, búsqueda de habitaciones, consulta de información de habitaciones, creación de reservas, edición de información de habitaciones, actualización de estado y consulta de reservas. De los **19 casos ejecutados con evidencia suficiente, 18 cumplieron el comportamiento esperado y 1 presentó una diferencia frente al criterio de aceptación**.

El principal hallazgo corresponde a la **HU-17: Editar información de habitación**, específicamente al **CA-02 evaluado mediante el CP-17**, donde se identificó un incumplimiento en la validación de información inválida durante el proceso de edición. Este defecto fue registrado como **Bug #59** en GitHub.

La **HU-06 / CP-11** fue validada satisfactoriamente, debido a que el sistema presenta la información principal de la habitación y permite continuar con el proceso de reserva.

Los casos **CP-12, CP-19 y CP-21** requieren una ejecución adicional para obtener evidencia concluyente antes de ser marcados como aprobados o fallidos.

### Conexión HU–CP–Errores

| HU | CA | CP | Bug (si aplica) |
|---|---|---|---|
| HU-01 Registro | CA-01/02 | CP-01, CP-02, CP-03 | — |
| HU-02 Login | CA-01/02 | CP-04 a CP-07 | — |
| HU-04 Buscar habitaciones | CA-01/02 | CP-08, CP-09, CP-10 | — |
| HU-06 Ver detalle de habitación | CA-01 | CP-11, CP-12 | — |
| HU-08 Hacer reserva | CA-01/02 | CP-13, CP-14, CP-15 | — |
| HU-17 Editar información de habitación | CA-01/02 | CP-16, CP-17 | [#59](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/issues/59) |
| HU-18 Editar estado de habitación | CA-01 | CP-18, CP-19 | — |
| HU-09 Ver mis reservas | CA-01/02 | CP-20, CP-22 | — |
| HU-20 Ver reservas de huéspedes | CA-01 | CP-21 | — |

# Calidad del Software

## Estándares de nombramiento

El proyecto sigue estándares de nombramiento oficiales y reconocidos por la comunidad, en lugar de definir uno propio, para reducir la curva de aprendizaje del equipo y permitir su *enforcement* automático mediante herramientas de análisis estático.

#### Backend (Java 21 + Spring)

Se sigue la Google Java Style Guide, complementada por las Code Conventions for the Java Programming Language de Oracle.

| Elemento | Convención | Ejemplo |
|---|---|---|
| Clases e interfaces | `PascalCase` | `ReservaService`, `HabitacionRepository` |
| Métodos y variables | `camelCase` | `crearReserva()`, `fechaLlegada` |
| Constantes | `UPPER_SNAKE_CASE` | `MAX_HUESPEDES_POR_HABITACION` |
| Paquetes | minúsculas, sin guiones | `com.lindomar.reservas` |
| Tablas y columnas (BD) | `snake_case` | `tabla_reservas`, `fecha_salida` |

## Análisis Estático de Código

### Herramientas seleccionadas

Dado que el proyecto tiene dos stacks distintos (backend en Java/Spring Boot y frontend en React), se selecciona una herramienta de análisis estático por cada uno, más un formateador automático para cada stack:

| Stack | Análisis estático | Formateador automático |
|---|---|---|
| Backend (Java) | **Checkstyle** | **Spotless** (con `google-java-format`) |
| Frontend (React/JS) | **ESLint** | **Prettier** |

### Justificación de la elección

**Checkstyle (backend)**
Se eligió Checkstyle porque es el estándar más usado en la comunidad Java/Spring Boot, tiene una configuración predefinida ampliamente adoptada (`google_checks.xml`), y permite **forzar estándares de nombramiento** de forma explícita: nombres de clases en PascalCase, métodos y variables en camelCase, constantes en UPPER_SNAKE_CASE, etc. Se configura en **modo estricto basado en la guía de estilo de Google**, ya que es un estándar reconocido por la comunidad y no requiere que el equipo diseñe reglas desde cero.

**Spotless (backend)**
Se complementa Checkstyle con Spotless porque Checkstyle por sí solo solo reporta errores, no los corrige. Spotless usa `google-java-format` para reformatear automáticamente el código (indentación, espacios, imports desordenados) con un solo comando, evitando discusiones de estilo entre el equipo y ahorrando tiempo de revisión manual en los Pull Requests.

**ESLint (frontend)**
Se eligió ESLint con la configuración `eslint-config-airbnb` (más reglas de React) porque es el estándar de facto en proyectos React/JavaScript, detecta errores comunes (variables no usadas, hooks mal utilizados, imports rotos) y permite definir reglas de nombramiento (camelCase para variables/funciones, PascalCase para componentes).

**Prettier (frontend)**
Se usa junto a ESLint porque Prettier se encarga exclusivamente del formateo automático (comillas, punto y coma, longitud de línea), mientras ESLint se enfoca en la calidad y corrección del código — es la combinación recomendada oficialmente por la comunidad de React para evitar que ambas herramientas choquen entre sí.

### Cumplimiento de estándares de nombramiento

Ambas herramientas se configuran para **enforzar** (no solo sugerir) los estándares de nombramiento documentados por el equipo:

- Checkstyle: la regla `google_checks.xml` incluye `MethodName`, `LocalVariableName`, `ConstantName`, `TypeName`, que fallan el build si no se cumplen.
- ESLint: las reglas `camelcase` y `react/jsx-pascal-case` están activadas en modo `error` (no `warning`), de forma que un nombre incorrecto rompe el análisis y no permite el merge.

### Corrección automática

Ambas herramientas seleccionadas soportan formateo automático:

- Backend: `mvn spotless:apply` reformatea todo el código automáticamente.
- Frontend: `npm run format` (Prettier) o `npm run lint -- --fix` (ESLint) corrigen automáticamente los errores estéticos detectados.

### Conexión con el pipeline de CI

Los comandos `mvn verify` (que incluye Checkstyle) y `npm run lint` se integran como jobs dentro del pipeline de GitHub Actions (**Backend Static Analysis** y **Frontend Build & Lint**), de forma que ningún Pull Request se fusiona a `main` sin pasar este análisis.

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

