# Sistema Integral de Gestión Hotelera

> **Nombre provisional del proyecto:** HotelSync  
> **Product Owner:** Marino Botero  
> **Tipo de producto:** Aplicación web para la gestión integral de un hotel  
> **Estado:** Definición inicial del producto – Sprint 0

---

# 1. Generalidades del proyecto

## 1.1. Descripción del problema y su solución software

Actualmente, la administración de un hotel involucra diferentes procesos operativos, como la gestión de reservas, la asignación de habitaciones, el control de disponibilidad, la coordinación del personal de limpieza, la administración de inventarios y el seguimiento de mantenimientos.

Cuando estos procesos se gestionan mediante herramientas separadas, documentos físicos, hojas de cálculo o comunicaciones informales, pueden presentarse dificultades como:

- Duplicidad de reservas.
- Desactualización en el estado de las habitaciones.
- Errores en la asignación de habitaciones.
- Retrasos en las actividades de limpieza.
- Falta de control sobre los inventarios.
- Poca trazabilidad de los mantenimientos realizados.
- Dificultades para obtener reportes internos.
- Falta de centralización de la información.

Como solución, se propone desarrollar un **software de gestión integral para hoteles**, mediante el cual se puedan centralizar y administrar los principales procesos operativos del establecimiento.

El sistema permitirá:

- Registrar, modificar y cancelar reservas.
- Consultar la disponibilidad de las habitaciones.
- Administrar el estado de las habitaciones.
- Asignar actividades al personal de limpieza.
- Gestionar los productos e insumos del hotel.
- Registrar solicitudes de mantenimiento.
- Consultar el avance de las reparaciones.
- Generar reportes internos.
- Visualizar la distribución de las habitaciones mediante un mapa interactivo.

El mapa visual permitirá identificar y seleccionar habitaciones según criterios como:

- Ubicación.
- Piso.
- Tipo de habitación.
- Capacidad.
- Disponibilidad.
- Estado de limpieza.
- Estado de mantenimiento.
- Estado de ocupación.

---

## 1.2. Objetivo general

Desarrollar una aplicación web que permita centralizar y optimizar la gestión operativa de un hotel, integrando los procesos de reservas, habitaciones, limpieza, inventarios, mantenimientos y generación de reportes internos.

---

## 1.3. Objetivos específicos

1. Gestionar el registro, modificación y cancelación de reservas.

2. Consultar la disponibilidad de habitaciones de manera actualizada.

3. Visualizar las habitaciones según su ubicación, tipo y estado.

4. Coordinar y hacer seguimiento a las actividades del personal de limpieza.

5. Controlar los productos e insumos utilizados en la operación del hotel.

6. Registrar y supervisar las solicitudes de mantenimiento.

7. Generar reportes relacionados con ocupación, reservas, limpieza, inventarios y mantenimientos.

8. Implementar diferentes permisos de acceso según el rol de cada usuario.

9. Centralizar la información operativa del hotel en una sola plataforma.

10. Facilitar la toma de decisiones por parte de la administración del hotel.

---

## 1.4. Personas y roles del proyecto

| Integrante | Rol en el proyecto | Correo institucional | Fotografía |
|---|---|---|---|
| Alyson Henao | Scrum Master y arquitecta de software | Por completar | `![Foto de Alyson](URL_DE_LA_IMAGEN)` |
| Emily Cardona | Diseñadora UX/UI | Por completar | `![Foto de Emily](URL_DE_LA_IMAGEN)` |
| Fabiola Valencia | Tester o analista de pruebas | Por completar | `![Foto de Fabiola](URL_DE_LA_IMAGEN)` |
| Julian Jiménez | Desarrollador | Por completar | `![Foto de Julian](URL_DE_LA_IMAGEN)` |
| José Luis Restrepo | Desarrollador | Por completar | `![Foto de José Luis](URL_DE_LA_IMAGEN)` |
| Marino Botero | Product Owner | Por completar | `![Foto de Marino](URL_DE_LA_IMAGEN)` |

### Descripción de los roles

#### Alyson Henao — Scrum Master y arquitecta de software

Será responsable de facilitar la aplicación de la metodología Scrum, apoyar la organización de las ceremonias, identificar impedimentos y acompañar al equipo durante el desarrollo de los sprints.

Como arquitecta de software, también participará en la definición de la estructura técnica del sistema, sus componentes, tecnologías, integraciones y decisiones arquitectónicas.

#### Emily Cardona — Diseñadora UX/UI

Será responsable de diseñar la experiencia de usuario y las interfaces gráficas del sistema.

Entre sus responsabilidades se encuentran:

- Diseñar los wireframes.
- Elaborar los mockups.
- Crear el prototipo interactivo.
- Definir la navegación de la aplicación.
- Validar la facilidad de uso del sistema.
- Mantener consistencia visual entre las interfaces.

#### Fabiola Valencia — Tester o analista de pruebas

Será responsable de verificar que el sistema cumpla con los requisitos funcionales y los criterios de aceptación establecidos.

Entre sus actividades se encuentran:

- Diseñar casos de prueba.
- Ejecutar pruebas funcionales.
- Reportar errores.
- Verificar las correcciones realizadas.
- Apoyar las pruebas de aceptación.
- Documentar los resultados obtenidos.

#### Julian Jiménez — Desarrollador

Será responsable de implementar las funcionalidades definidas para el sistema, participar en la construcción de la lógica de negocio y realizar las integraciones necesarias entre los diferentes componentes.

También apoyará las actividades de análisis técnico, pruebas, documentación y control de versiones.

#### José Luis Restrepo — Desarrollador

Será responsable de implementar las funcionalidades asignadas, participar en el desarrollo de la aplicación y apoyar la integración entre la interfaz, la lógica del sistema y la base de datos.

También participará en la solución de errores, pruebas técnicas y documentación del código.

#### Marino Botero — Product Owner

Será responsable de representar las necesidades del hotel y definir las prioridades del producto.

Entre sus funciones se encuentran:

- Comunicar las necesidades del cliente.
- Aprobar el alcance del producto.
- Priorizar las historias de usuario.
- Validar los prototipos.
- Resolver dudas funcionales.
- Revisar los incrementos desarrollados.
- Aceptar o rechazar las funcionalidades entregadas.

---

## 1.5. Público objetivo y contexto

El sistema está dirigido principalmente al personal administrativo y operativo de un hotel.

Los tipos de usuario propuestos son:

| Tipo de usuario | Descripción | Necesidades principales |
|---|---|---|
| Administrador del sistema | Persona encargada de configurar y administrar la plataforma | Crear usuarios, asignar permisos, configurar habitaciones y consultar reportes |
| Gerente o supervisor | Persona responsable de supervisar la operación general del hotel | Consultar indicadores, reportes, ocupación, mantenimientos e inventarios |
| Recepcionista | Persona encargada de atender a los huéspedes y gestionar las reservas | Registrar huéspedes, crear reservas, asignar habitaciones y gestionar entradas y salidas |
| Personal de limpieza | Persona encargada del aseo y preparación de las habitaciones | Consultar tareas asignadas, actualizar estados y reportar novedades |
| Encargado de mantenimiento | Persona responsable de atender daños y reparaciones | Consultar solicitudes, registrar diagnósticos y actualizar mantenimientos |
| Encargado de inventarios | Persona encargada de controlar productos e insumos | Registrar entradas, salidas, cantidades y alertas de existencias |
| Product Owner | Representante de las necesidades del hotel | Validar funcionalidades, priorizar necesidades y aprobar entregables |
| Huésped | Persona que utiliza los servicios del hotel | Su interacción directa con el sistema está pendiente de definición |

> **Nota:** Se debe confirmar con el Product Owner si el huésped podrá realizar reservas directamente desde el sistema o si todas las reservas serán registradas por el recepcionista.

---

## 1.6. Sistemas de software y hardware relacionados

### Sistemas de software

El sistema podrá interactuar con los siguientes elementos:

- Navegador web.
- Base de datos.
- Servicio de autenticación.
- Servicio de generación de reportes.
- Servicio de correo electrónico, en caso de implementar notificaciones.
- Plataforma de gestión del proyecto.
- Repositorio de código fuente.
- Herramientas de diseño y prototipado.

### Hardware

Para utilizar el sistema se requerirán dispositivos como:

- Computadores de escritorio.
- Computadores portátiles.
- Tabletas.
- Teléfonos móviles.
- Servidor local o servicio de alojamiento en la nube.
- Conexión a internet o red interna del hotel.

> **Pendiente por definir:** Se debe confirmar si el sistema funcionará exclusivamente mediante internet o si también podrá utilizarse dentro de una red local.

---

## 1.7. Diagrama de contexto

El siguiente diagrama representa de manera preliminar la interacción entre el sistema y sus principales usuarios.

```mermaid
flowchart LR
    Administrador[Administrador] --> Sistema[Sistema Integral de Gestión Hotelera]
    Gerente[Gerente o supervisor] --> Sistema
    Recepcionista[Recepcionista] --> Sistema
    Limpieza[Personal de limpieza] --> Sistema
    Mantenimiento[Personal de mantenimiento] --> Sistema
    Inventarios[Encargado de inventarios] --> Sistema
    ProductOwner[Product Owner] --> Sistema

    Sistema --> BaseDatos[(Base de datos)]
    Sistema --> Reportes[Servicio de reportes]
    Sistema --> Notificaciones[Servicio de notificaciones]


```mermaid
flowchart TB

    subgraph Users
        G["Guest"]
        A["Administrator"]
        E["Employee"]
    end

    subgraph System
        HMS["Lindomar Hotel Management System"]
    end

    subgraph External_Services
        DB[("Database")]
        AUTH["Authentication Service"]
        NOTIF["Notification Service"]
    end

    G -->|"Browse Rooms
Book Reservations"| HMS
    A -->|"Manage Hotel Operations"| HMS
    E -->|"Manage Assigned Tasks"| HMS

    HMS <-->|"Store & Retrieve Data"| DB
    HMS -->|"Authenticate Users"| AUTH
    HMS -->|"Send Notifications"| NOTIF
```