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

### Segmentación del Mercado

### Clientes Objetivo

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

Hotel Lindomar Management System sigue GitHub Flow como estrategia de ramificación (branching strategy), dado que el equipo es pequeño (5 personas) y el proyecto no requiere múltiples versiones en producción simultáneamente.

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

### Herramientas propuestas: Dependabot + CodeQL (GitHub Advanced Security)

Dado que el prototipo actual (PROTOTIPO_2) tiene limitaciones de seguridad conocidas y documentadas (contraseñas en texto plano, sin Spring Security, sin validación de permisos en el servidor — ver HU-22 y HU-24), el equipo incorpora dos herramientas de análisis de seguridad integradas nativamente en GitHub:

| Herramienta | Qué analiza | Frecuencia |
|---|---|---|
| **Dependabot** | Vulnerabilidades conocidas (CVEs) en dependencias del proyecto (librerías de Maven/npm) | Automático, semanal + al agregar dependencias |
| **CodeQL** | Análisis estático de seguridad del código fuente (SQL injection, XSS, manejo inseguro de credenciales, etc.) | En cada Pull Request hacia `main` |

### Justificación

Se eligieron estas herramientas porque:

- Están integradas de forma nativa en GitHub, sin costo adicional y sin necesidad de configurar un servicio externo como SonarQube o Snyk.
- Dependabot cubre el riesgo de dependencias desactualizadas o con vulnerabilidades reportadas, algo crítico dado que el backend usa Spring Boot y el frontend usa múltiples paquetes npm.
- CodeQL detecta patrones de código inseguro directamente en el PR, complementando (sin reemplazar) las tareas técnicas ya planeadas como TT-02 (hash de contraseñas con BCrypt).
- No introduce fricción operativa: los resultados aparecen como alertas o checks directamente en GitHub, igual que el pipeline de CI ya configurado.

### Relación con hallazgos existentes

Estas herramientas no reemplazan las tareas de seguridad ya identificadas (HU-22, HU-24, TT-02), sino que sirven para detectar nuevos riesgos a medida que el código crece, y evitar que se introduzcan vulnerabilidades adicionales durante el desarrollo del Sprint 1 en adelante.
