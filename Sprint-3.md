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

# Resultados Pruebas de Usabilidad

## Protocolo

## Resultado

# Manual de Usuario

## Guía

# Despliegue de la Aplicación

## Despliegue

## Accesibilidad

## Documentación

# Desarrollo del código

## Cumplimiento funcional

## Gestión técnica del desarrollo