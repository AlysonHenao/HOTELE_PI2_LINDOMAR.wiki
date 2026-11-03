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

## Conclusión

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