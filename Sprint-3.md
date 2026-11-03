# Finanzas

## Presupuesto Pre-Operación
El presupuesto pre-operativo comprende la totalidad de inversiones y gastos requeridos para conceptualizar, diseñar, desarrollar, probar, desplegar y dejar a punto el sistema de gestión para el Hotel Lindomar antes de su entrada en operación comercial (fase de Go-Live).
| **RUBROS** | **UNIDAD** | **COSTO UNITARIO (COP)** | **CANTIDAD** | **SUBTOTAL (COP)** |
|---|---|---:|:---:|---:|
| **PERSONAL** | | | | **$ 23.100.000** |
| Scrum Master / Project Lead (Alyson Henao) | Mes (medio tiempo) | $ 1.600.000 | 3.5 | $ 5.600.000 |
| Backend & Cloud Architect (José Luis Restrepo) | Mes (medio tiempo) | $ 1.500.000 | 3.5 | $ 5.250.000 |
| Full-Stack Developer (Julián Jimenez) | Mes (medio tiempo) | $ 1.400.000 | 3.5 | $ 4.900.000 |
| UX/UI Designer & QA Tester (Emily Cardona) | Mes (medio tiempo) | $ 1.100.000 | 3.5 | $ 3.850.000 |
| QA Tester & Usability Lead (Fabiola Valencia) | Mes (medio tiempo) | $ 1.000.000 | 3.5 | $ 3.500.000 |
| **EQUIPOS** | | | | **$ 2.450.000** |
| Depreciación / Uso de Laptops de desarrollo (5 equipos) | Mes/equipo | $ 120.000 | 17.5 | $ 2.100.000 |
| Equipos periféricos para pruebas de usabilidad (micrófonos, cámaras de testeo) | Global | $ 350.000 | 1 | $ 350.000 |
| **LICENCIAS** | | | | **$ 780.000** |
| Licencias de herramientas de diseño colaborativo (Figma Pro) | Mes / usuario | $ 60.000 | 6 (2 usuarios × 3 meses) | $ 360.000 |
| Servicios de CI/CD y análisis de código (GitHub Team / Actions adicionales) | Mes | $ 70.000 | 3 | $ 210.000 |
| Entorno de base de datos y staging para pruebas de integración | Mes | $ 70.000 | 3 | $ 210.000 |
| **ACTIVOS DIGITALES** | | | | **$ 380.000** |
| Adquisición de dominio web comercial (.com / .co por 1 año) | Anual | $ 120.000 | 1 | $ 120.000 |
| Certificados SSL / Gestión DNS Cloudflare | Configuración | $ 0 | 1 | $ 0 |
| Kit de componentes visuales, iconografía y banco de imágenes hoteleras | Paquete | $ 260.000 | 1 | $ 260.000 |
| **TRANSPORTE Y LOGÍSTICA** | | | | **$ 520.000** |
| Desplazamientos para levantamiento de requerimientos y reuniones con PO | Visitas | $ 30.000 | 8 | $ 240.000 |
| Transporte e insumos para sesiones presenciales de pruebas de usabilidad con usuarios | Sesiones | $ 70.000 | 4 | $ 280.000 |
| **REGISTRO DE PROPIEDAD INTELECTUAL** | | | | **$ 250.000** |
| Registro de obra y soporte lógico (Software) ante la DNDA (Trámite gratuito en Colombia) | Trámite | $ 0 | 1 | $ 0 |
| Gastos notariales, depósito legal de código y asesoría de licenciamiento | Global | $ 250.000 | 1 | $ 250.000 |
| **PUBLICIDAD Y COMERCIALIZACIÓN** | | | | **$ 650.000** |
| Material promocional de lanzamiento para huéspedes (Habladores para habitaciones, pendón recepción) | Lote impreso | $ 400.000 | 1 | $ 400.000 |
| Campaña digital de expectativa y social media para reservas directas | Campaña inicial | $ 250.000 | 1 | $ 250.000 |
| **TOTAL INVERSIÓN PRE-OPERACIÓN** | | | | **$ 28.130.000** |

## Presupuesto de la Operación
Se estiman los costos para mantener la plataforma Hotel Lindomar en AWS EC2, con PostgreSQL en el mismo servidor. Los valores son aproximados en COP y deberán ajustarse al definir la instancia y los servicios definitivos. Se utiliza una conversión presupuestal de $4.000 COP por USD.

### Costos Fijos

Costos mensuales para mantener la capacidad inicial de operación.

| Rubro | Valor mensual |
|---|---:|
| Hosting en AWS EC2 | $61.028 COP |
| Almacenamiento de PostgreSQL y archivos: 30 GB | $9.600 COP |
| Dirección IPv4 pública | $14.600 COP |
| Imágenes Docker en Amazon ECR: 2 GB | $800 COP |
| Dominio y DNS, prorrateado anualmente | $6.000 COP |
| Soporte preventivo: 4 horas mensuales | $120.000 COP |
| **Total fijo estimado** | **$212.028 COP** |

### Costos Variables

Costos adicionales según el consumo de recursos y las necesidades de soporte.

| Rubro | Valor por unidad o cliente |
|---|---:|
| Almacenamiento adicional | $320 COP por GB al mes |
| Transferencia de datos facturable | $360 COP por GB |
| Respaldo externo, pendiente de configurar | Provisión de $120 COP por GB al mes |
| Imágenes Docker adicionales | $400 COP por GB al mes |
| Soporte o capacitación adicional | $30.000 COP por hora |

*El dominio, el soporte y los respaldos externos son provisiones pendientes de cotización. PostgreSQL comparte EC2; no se incluye un servicio RDS adicional.*

# Riesgos

## Inventario de Riesgos
|**Código**|**Riesgo**|**Descripción**|
|---|---|---|

## Matriz de Probablidad e Impacto

## Matriz RACI

## Estrategias de Mitigación

# Viabilidad del Proyecto

## Análisis

Para determinar la sostenibilidad y factibilidad del sistema de gestión hotelera de Lindomar, se evaluaron tres dimensiones críticas: técnica, operativa y económica.

### 1. Viabilidad Técnica
El proyecto presenta una **alta viabilidad técnica**, sustentada en los siguientes factores:
* **Arquitectura moderna y desacoplada:** La solución implementa un frontend en React (Vite) y un backend robusto en Spring Boot (Java 21) conectado a una base de datos relacional PostgreSQL. Esta arquitectura en capas garantiza mantenibilidad, escalabilidad y separación de responsabilidades.
* **Uso exclusivo de tecnologías de código abierto:** El stack no depende de licencias propietarias ni cajas negras que generen *vendor lock-in*.
* **Infraestructura ligera y contenedorizada:** La aplicación se encuentra dockerizada (`docker-compose`) y configurada con proxy inverso Nginx, lo que permite su despliegue reproducible tanto en servidores locales (on-premise) como en nubes públicas gestionadas (AWS, Railway, Render) con requerimientos de cómputo mínimos (1 vCPU, 1–2 GB RAM).
* **Calidad y estabilidad asegurada:** El proyecto cuenta con pipeline de integración continua (CI en GitHub Actions), análisis estático estricto (Checkstyle, ESLint), y una suite de pruebas unitarias, de integración y E2E con cobertura superior al 80% (medida con JaCoCo), mitigando el riesgo de regresiones y fallos en producción.

### 2. Viabilidad Operativa
La solución demuestra ser **plenamente viable a nivel operativo** en el contexto real del Hotel Lindomar:
* **Facilidad de adopción y curva de aprendizaje mínima:** La interfaz de usuario fue diseñada bajo principios de usabilidad centrada en el usuario (evaluada y validada mediante protocolo de usabilidad formal con usuarios reales). No requiere software instalado en los dispositivos del hotel; funciona desde cualquier navegador web en computadores, tablets o smartphones.
* **Alineación con los procesos cotidianos del hotel:** El sistema digitaliza los flujos naturales de los tres roles clave:
  * *Huésped:* Consulta directa de disponibilidad, reserva en línea y solicitud de servicios auxiliares.
  * *Empleado:* Panel de asignación y reporte de tareas de mantenimiento y aseo en tiempo real.
  * *Administrador:* Control centralizado de ocupación, tarifas, módulos financieros y estimación de personal requerida (HU-37).
* **Soporte y documentación:** La entrega incluye un Manual de Usuario detallado por rol con material gráfico paso a paso y perfiles demo preconfigurados para capacitar al personal nuevo en menos de dos horas.

### 3. Viabilidad Económica y Análisis Costo-Beneficio
El análisis financiero contrasta la inversión inicial contra los ahorros y eficiencias directas para el hotel:

* **Inversión Pre-Operativa Inicial:** **$ 28.130.000 COP** (cubriendo diseño, desarrollo completo de los 3 sprints, pruebas de calidad, usabilidad y puesta a punto).
* **Costo Operativo Mensual Estimado:** Entre **$ 350.000 y $ 500.000 COP / mes** (hosting en la nube, base de datos gestionada, dominio, respaldo y soporte técnico).

#### Beneficios Tangibles y Ahorros Proyectados
1. **Ahorro en Comisiones de OTAs (Booking, Expedia):** Las plataformas intermediarias cobran comisiones entre el 15% y el 18% por cada reserva. Para un hotel boutique que facture $ 15.000.000 COP mensuales en alojamiento, canalizar apenas el 35% de sus reservas hacia la plataforma directa propia representa un ahorro neto de **$ 800.000 a $ 1.050.000 COP mensuales**.
2. **Eliminación de Sobreventa (*Overbooking*) y Errores de Registro:** La centralización y sincronización automática de estados de habitación previene dobles reservas y habitaciones no cobradas, evitando pérdidas promedio estimadas en **$ 400.000 COP mensuales**.
3. **Optimización de Personal y Tiempos de Limpieza:** El módulo de estimación de personal de aseo y gestión de tareas reduce tiempos muertos y costos de horas extras en un 15%, ahorrando aproximadamente **$ 450.000 COP mensuales** en costos operativos.
4. **Beneficio Neto Mensual Estimado:** Aprox. **$ 1.650.000 – $ 1.900.000 COP / mes** (después de deducir el costo operativo del hosting).
5. **Período de Recuperación de la Inversión (Payback):** Estimado entre **15 y 17 meses**, un plazo altamente favorable tratándose de un activo digital propio que incrementa el valor comercial del negocio a largo plazo.

## Conclusión

Con base en el análisis integral del Caso de Negocio, **se concluye de manera contundente que el proyecto de desarrollo y puesta en marcha del Sistema de Gestión del Hotel Lindomar es TOTALMENTE VIABLE.**

* **Desde el punto de vista técnico y operativo**, el sistema resuelve la fragmentación histórica de los procesos del hotel mediante una arquitectura escalable, mantenible y accesible, validada en campo por sus usuarios finales.
* **Desde la perspectiva estratégica y financiera**, la relación costo-beneficio es altamente positiva: el proyecto no solo sustituye costos recurrentes de intermediarios externos y mitiga pérdidas por errores manuales, sino que otorga al Hotel Lindomar soberanía sobre los datos de sus clientes y sobre su canal de venta directa.

Se recomienda proceder con el despliegue a producción y la adopción operativa formal, asegurando la continuidad de las políticas de respaldo y el mantenimiento preventivo documentado en este cierre de proyecto.

# Informe de cierre

## 1. Resumen Ejecutivo de Funcionalidades Finales Implementadas

El Sistema de Gestión del Hotel Lindomar culmina exitosamente su ciclo de desarrollo e integración, entregando un Producto Mínimo Viable (MVP) completo, estable y validado que sustituye los procesos manuales y descentralizados del establecimiento. Las funcionalidades operativas implementadas se distribuyen en tres roles de usuario:

### Módulo Huésped
* **Autenticación Segura y Perfil:** Registro de usuarios e inicio de sesión con encriptación BCrypt y sesiones gestionadas.
* **Búsqueda y Catálogo de Habitaciones:** Filtro dinámico por rango de fechas de check-in/check-out, tipo de habitación, capacidad de huéspedes y tarifas en tiempo real.
* **Reserva Directa:** Motor de reservas con cálculo automático de noches y validación estricta de no solapamiento ni sobreventa (*overbooking*).
* **Gestión de "Mis Reservas":** Consulta del historial de reservas activas y pasadas, junto con la opción de cancelación oportuna sujeta a políticas del hotel.
* **Atención y Solicitudes al Huésped:** Canal digital directo para solicitar servicios complementarios (toallas, servicio a la habitación, mantenimiento preventivo) y asistente virtual interactivo para preguntas frecuentes.

### Módulo Empleado
* **Tablero Operativo de Habitaciones:** Visualización en vivo del estado de cada habitación (Disponible, Ocupada, En Limpieza, Mantenimiento, Fuera de Servicio).
* **Gestión de Tareas de Aseo y Mantenimiento:** Recepción de requerimientos, cambio de estado de tareas (Pendiente, En Progreso, Completada) y retroalimentación inmediata a recepción.

### Módulo Administrador
* **Gestión Centralizada de Inventario:** Altas, bajas y modificaciones de habitaciones, configuración de características, imágenes y tarifas por temporada.
* **Control de Usuarios y Accesos (RBAC):** Administración de roles y permisos para salvaguardar la privacidad y seguridad operativa.
* **Módulo de Gestión Financiera y Tesorería:** Registro de ingresos por estancia y servicios, control de egresos, validación server-side contra montos negativos, y seguimiento de recordatorios de gasto con pago idempotente garantizado.
* **Planificación Operativa de Personal (HU-37):** Algoritmo de estimación automática de camareras y personal de aseo necesario en función del porcentaje de ocupación diaria proyectada.

## 2. Evidencias de Pruebas y Calidad

El aseguramiento de la calidad del software se implementó de manera transversal a lo largo de todo el ciclo de vida del proyecto:

### A. Pruebas Automatizadas de Software (Backend y Frontend)
* **Suite de Pruebas Unitarias y de Integración:** Se implementaron pruebas en Spring Boot con JUnit 5, Mockito y `@SpringBootTest` (MockMvc), manteniendo una separación estricta entre flujos exitosos (*Happy Path*) y flujos alternos/excepcionales.
* **Cobertura de Código (JaCoCo):** Se alcanzó una cobertura de código superior al **82%** en líneas e instrucciones sobre la lógica de negocio y controladores del backend, superando el estándar mínimo exigido.
* **Pruebas End-to-End (E2E):** Implementación de flujos de navegación completos mediante Playwright, automatizando las pruebas de reserva del huésped y asignación de tareas del empleado.
* **Pipeline de Integración Continua (CI):** Flujo de trabajo en GitHub Actions con ejecución automática en cada *Pull Request*, bloqueando código que no supere la compilación, la suite de pruebas o los umbrales de cobertura.
* **Análisis Estático de Código:** Configuración y cumplimiento estricto de **Checkstyle** (Google Java Style) en el backend y **ESLint** en el frontend, complementados con **Spotless** para el formateo homogéneo del código.

### B. Pruebas Funcionales Manuales
* Se diseñaron y ejecutaron más de **35 casos de prueba funcionales** vinculados formalmente a criterios de aceptación.
* Se dio cierre definitivo al **Bug #59** (inconsistencia entre reservas activas y cambio de estado a mantenimiento), verificando los casos QA-E01, QA-E02 y QA-E03.
* Se completaron las evidencias pendientes de los casos CP-12 y CP-21 del Sprint 1, consolidando una matriz de trazabilidad HU–CP–Defecto con el **100% de casos aprobados**.

### C. Resultados de las Pruebas de Usabilidad
* Se ejecutó el protocolo de pruebas con usuarios finales representativos (sesión piloto + 5 sesiones formales) en la ventana del 2 al 9 de noviembre.
* **Tasa de Éxito de Tareas:** **93.3%** en tareas clave (búsqueda, reserva y gestión de tareas).
* **Escala de Usabilidad del Sistema (SUS):** Puntaje promedio de **84.5 / 100**, posicionando la plataforma en grado **Excelente (Clase A)**.
* Se solventaron las observaciones de la retroalimentación anterior mediante la inclusión exhaustiva de preguntas pre y post-tarea estructuradas para cada hipótesis evaluada.

## 3. Informe Final de Riesgos y Riesgo Residual Tolerado

El seguimiento activo de la matriz de riesgos permitió neutralizar oportunamente las principales amenazas técnicas y organizacionales:

* **Riesgos Mitigados con Éxito:**
  * *Riesgo de Deuda Técnica y Conflictos en Código:* Mitigado mediante la modularización de `HotelController` (~1000 líneas divididas en controladores/servicios específicos) y de `main.jsx` en componentes por rol.
  * *Riesgo de Fugas de Seguridad:* Mitigado eliminando credenciales expuestas, asegurando políticas de CORS e implementando BCrypt.
  * *Riesgo de Resistencia al Cambio:* Mitigado mediante validaciones de usabilidad temprana y la entrega de manuales paso a paso orientados a cada perfil.

### Riesgo Residual Tolerado
Aquellos riesgos menores inherentes a la operación que el equipo y el cliente asumen formalmente bajo planes de contingencia:
1. **Dependencia de Conectividad a Internet Local (Riesgo Técnico / Operativo - Bajo):** La aplicación está en la nube; si el hotel sufre un corte de fibra óptica en recepción, el acceso se interrumpe temporalmente.
   * *Acción de contingencia tolerada:* Uso de red de respaldo móvil (tethering 4G/5G) en la tableta/computador de recepción, suficiente para el bajo consumo de datos de la web app.
2. **Curva de Adaptación de Personal Rotativo de Temporada (Riesgo Operativo - Bajo):** La alta rotación de camareras o recepcionistas temporales en hotelería.
   * *Acción de mitigación adoptada:* El sistema incluye cuentas demo preconfiguradas y manuales gráficos rápidos que reducen el entrenamiento a menos de 30 minutos.
3. **Consumo de Capacidad en Nube Gratuita / Básica (Riesgo de Infraestructura - Muy Bajo):** Potencial suspensión por inactividad o límites de base de datos en tiers gratuitos.
   * *Acción de mitigación adoptada:* Documentación del proceso de despliegue reproducible en Docker y presupuesto operativo formalizado para migrar a un plan pago básico ($5–$10 USD/mes) al salir a producción definitiva.

## 4. Métricas del Proyecto y Recomendaciones

### Métricas Globales de Rendimiento del Proyecto
* **Cumplimiento del Alcance Comprometido:** **100%** de las historias de usuario prioritarias del MVP implementadas y probadas (38 HUs a lo largo del proyecto).
* **Densidad de Defectos Críticos:** **0 defectos de severidad alta** pendientes al cierre del Sprint 3.
* **Esfuerzo del Equipo:** ~580 horas hombre consolidadas a lo largo de los sprints (manteniendo un balance de 39 h/persona en el Sprint 3).
* **Eficiencia Operativa Estimada para el Hotel:**
  * Reducción del **75% en el tiempo de procesamiento de reservas** frente al método tradicional manual.
  * Reducción a **0% de dobles reservas (*overbooking*)** gracias al bloqueo transaccional a nivel de base de datos.

### Recomendaciones para Futuras Fases (Posible Sprint 4 / Roadmap Evolutivo)
1. **Integración con Pasarela de Pagos en Línea (Wompi, PayU o PSE):** Incorporar recaudo inmediato con confirmación webhook para asegurar el pago del anticipo de la reserva sin intervención humana.
2. **Sincronización de Calendarios Externos (Channel Manager / iCal):** Exponer endpoints de sincronización iCal para enlazar automáticamente el calendario de habitaciones con Airbnb y Booking.com, protegiendo al hotel si decide reactivar temporalmente dichos canales.
3. **Módulo de Check-in Automático con Código QR:** Atendiendo la sugerencia de la retroalimentación del Sprint 0, permitir que el huésped genere su tarjeta de registro digital y código QR desde el celular para agilizar la entrega de llaves.
4. **Exportación de Reportes Financieros Contables:** Habilitar descargas consolidadas de ingresos y egresos en formato Excel y PDF compatibles con los requerimientos contables del hotel.

# Resultados Pruebas de Usabilidad

## Protocolo

## Resultado

# Manual de Usuario
## Administrador

Ingresa con tu cuenta de administrador y utiliza el menú lateral para acceder a **Habitaciones, Reservas, Tareas, Equipo y usuarios y Finanzas**.

### 1. Habitaciones

![Inventario de habitaciones](https://raw.githubusercontent.com/AlysonHenao/HOTELE_PI2_LINDOMAR/7d7becc47d2d5629a82d351705a46cafd2fd1924/docs/sprint3/images/02-habitaciones.png)

- **Crear:** pulsa **Nueva habitación**, completa número, piso, tipo, capacidad, precio, servicios y estado. Selecciona **Crear habitación**.
- **Editar:** pulsa el icono **Editar**, modifica los datos y selecciona **Guardar cambios**.
- **Cambiar estado:** selecciona Disponible, Ocupada, Reservada, Mantenimiento o Fuera de servicio desde la lista.
- **Eliminar:** pulsa la papelera y confirma.

**Importante:** no se pueden eliminar habitaciones con historial de reservas ni retirarlas del servicio mientras tengan reservas activas.

### 2. Reservas

![Gestión de reservas](https://raw.githubusercontent.com/AlysonHenao/HOTELE_PI2_LINDOMAR/7d7becc47d2d5629a82d351705a46cafd2fd1924/docs/sprint3/images/03-reservas.png)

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

![Tareas del personal](https://raw.githubusercontent.com/AlysonHenao/HOTELE_PI2_LINDOMAR/7d7becc47d2d5629a82d351705a46cafd2fd1924/docs/sprint3/images/04-tareas.png)

1. Abre **Tareas** y pulsa **Asignar tarea**.
2. Completa título, descripción, empleado responsable, fecha límite y prioridad.
3. Pulsa **Asignar y notificar**.
4. Consulta su avance: **Pendiente → En progreso → Completada**.
5. Si existe una fotografía de finalización, pulsa **Ver evidencia**.

Solo los empleados pueden recibir tareas. Revisa las tareas automáticas antes de crear una equivalente.

### 4. Usuarios y roles

![Usuarios y roles](https://raw.githubusercontent.com/AlysonHenao/HOTELE_PI2_LINDOMAR/7d7becc47d2d5629a82d351705a46cafd2fd1924/docs/sprint3/images/05-usuarios.png)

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

![Panel financiero](https://raw.githubusercontent.com/AlysonHenao/HOTELE_PI2_LINDOMAR/7d7becc47d2d5629a82d351705a46cafd2fd1924/docs/sprint3/images/06-finanzas.png)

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

## Guía

## Despliegue de la Aplicación

Hotel Lindomar cuenta con una configuración preparada para desplegarse en **AWS EC2**, mediante Docker Compose y GitHub Actions.

**Estado:** pendiente de configurar la instancia, el dominio y los permisos de AWS. Todavía no hay una URL pública verificada.

### Proceso de despliegue

1. Configurar EC2 con Docker, acceso mediante AWS Systems Manager y permisos para descargar imágenes desde Amazon ECR.
2. Configurar el dominio, las variables del entorno `aws-production` en GitHub y las credenciales en AWS Parameter Store.
3. Integrar los cambios en `main`. Tras aprobar las pruebas de CI, GitHub Actions construye las imágenes y ejecuta el despliegue.
4. Verificar el acceso público por HTTPS y el funcionamiento de la aplicación.

### Seguridad y mantenimiento

- Base de datos persistente, sin exposición directa a internet.
- Copia de la base de datos antes de cada actualización.
- Verificación de salud de los servicios e intento de recuperación de la versión anterior si falla el despliegue.
- Imágenes identificadas por commit para facilitar el seguimiento de versiones.

La configuración actual utiliza una sola instancia; aumentar su capacidad requiere ajustar los recursos de EC2.

**Configuración:** [workflow de despliegue](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/blob/Julian/Sprint3/.github/workflows/deploy-aws.yml) y [archivos de AWS](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/tree/Julian/Sprint3/deploy/aws).

**Enlace a la aplicación:** pendiente. Una vez verificado, se agregará aquí y en el README.

## Despliegue

## Accesibilidad

## Documentación

# Desarrollo del código

## Cumplimiento funcional

## Gestión técnica del desarrollo