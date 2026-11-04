# Sprint 3 borrador — Despliegue

[Volver al índice](Sprint-3-Borrador)

## 1. Despliegue: arquitectura y estado

**Arquitectura objetivo elegida: AWS EC2 + Docker Compose + Amazon ECR + GitHub Actions.** React se sirve con Nginx, la API usa Spring Boot y los datos se almacenan en PostgreSQL. Caddy está configurado para actuar como proxy HTTPS. La existencia de archivos de configuración no demuestra su operación en internet.

Diagrama de la configuración prevista:

```text
PR → revisión → main → CI (Maven, lint, build, Docker)
                          ↓ si termina correctamente
                    GitHub Actions Deploy
                    OIDC → ECR (imágenes por SHA)
                          ↓ SSM
Internet → Caddy (80/443) → Nginx/React → Spring Boot → PostgreSQL
           └──────────────── EC2 + Docker Compose ─────────────┘
Parameter Store → lectura por rol de EC2 → archivo .env restringido
Volúmenes: datos PostgreSQL y certificados
Backup previo local → copia externa y restauración: pendientes
```

Código de referencia en [deploy/aws sobre main](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/tree/main/deploy/aws). No se usa la rama personal como enlace técnico final.

| Elemento | Evidencia y estado |
|---|---|
| CI de main aa3fcf3 | [Ejecución exitosa](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/actions/runs/41860731641) |
| Despliegue AWS del mismo SHA | [Ejecución fallida](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/actions/runs/41861195546); no acredita servicio público |
| HTTPS | Configurado en Caddy/workflow; certificado y acceso externo pendientes de verificación |
| Secretos | Código preparado para Parameter Store, rol y archivo local restringido; recursos/permisos y rotación pendientes de comprobar |
| Datos y respaldos | Persistencia y copia previa configuradas; backup externo y prueba de restauración en AWS pendientes |

La página anterior reporta una demostración histórica en GCP. Ese registro requiere su propia evidencia y no acredita AWS. Este borrador no afirma que se haya migrado ni que la infraestructura objetivo ya esté operativa.

## 2. Accesibilidad desde internet

**URL pública: [COMPLETAR: URL verificada].** Repetir exactamente esta referencia en el README. `localhost` solo sirve para desarrollo local.

[COMPLETAR: región, instancia, dominio, causa del fallo y nuevo run de Deploy exitoso; obtener responsable de nube y logs de Actions].

Verificación requerida desde una conexión ajena a la VM: resolver DNS, abrir URL por HTTPS sin advertencias, consultar catálogo, iniciar sesión con una cuenta autorizada de prueba y recorrer los tres perfiles. Registrar SHA, fecha/hora, red de prueba y evidencias anonimizadas. [COMPLETAR: registro de acceso externo y estado HTTP/certificado; obtener QA y responsable de nube]. No publicar la dirección de una demo insegura como prueba de producción.

La accesibilidad de interfaz y WCAG se documenta en [Pruebas de usabilidad](Sprint-3-Pruebas-de-Usabilidad#7-accesibilidad-de-la-interfaz).

## 3. Documentación

### 3.1 Prerrequisitos

Cuenta AWS y facturación aprobadas por PO; región e instancia Linux x86_64 con memoria/disco validados; EBS cifrado; Docker Engine y Compose v2 compatible con `--wait`; AWS CLI v2; SSM Agent; Bash, curl, tar, base64 y flock. DNS dirigido a IP estable. Repositorios ECR de backend/frontend. Conectividad de salida a AWS y descarga de imágenes.

El diseño expone 80/443 mediante Caddy y no publica PostgreSQL ni API en el host. Verificar security groups y configuración real; no deducirlo solo del Compose. OIDC debe restringirse al repositorio y environment `aws-production`; los roles deben usar mínimo privilegio. [COMPLETAR: inventario real de recursos, permisos y revisión de seguridad; obtener Tech Lead].

### 3.2 Variables y secretos

| Variable de GitHub/environment | Uso | Estado |
|---|---|---|
| AWS_REGION | Región de EC2, ECR y Parameter Store | [COMPLETAR: región elegida; responsable AWS] |
| AWS_ROLE_ARN | Rol de Actions con OIDC | [COMPLETAR: ARN y política revisada; responsable AWS] |
| EC2_INSTANCE_ID | Instancia registrada en SSM | [COMPLETAR: ID real; responsable AWS] |
| ECR_BACKEND_REPOSITORY | Imágenes API | [COMPLETAR: nombre real; responsable AWS] |
| ECR_FRONTEND_REPOSITORY | Imágenes web | [COMPLETAR: nombre real; responsable AWS] |
| PUBLIC_HOST | Dominio, sin protocolo ni ruta | [COMPLETAR: DNS real; responsable AWS/PO] |
| SSM_PARAMETER_PREFIX | Prefijo de parámetros | [COMPLETAR: prefijo real; responsable AWS] |

Parámetros SecureString previstos: `db-password`, `admin-email`, `admin-password`. Documentar nombres y responsables, **nunca valores**. El script valida formato y genera un `.env` con acceso restringido. La fuente externa de secretos no implica que desaparezcan de la VM: también están en configuración de ejecución. Revisar permisos, retención de releases y rotación. Cambiar el parámetro de bootstrap no cambia una contraseña ya persistida, ni cambiar la clave de PostgreSQL en el archivo actualiza automáticamente el rol de la base.

### 3.3 Workflow de GitHub Actions

[CI en main](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/blob/main/.github/workflows/ci.yml) ejecuta Maven `verify`, sube reportes JaCoCo y Surefire/Checkstyle, instala dependencias frontend, ejecuta lint/build y construye imágenes Docker. Sus triggers incluyen PR y push a main, además de ejecución manual.

[Deploy en main](https://github.com/AlysonHenao/HOTELE_PI2_LINDOMAR/blob/main/.github/workflows/deploy-aws.yml) se activa tras un CI exitoso por push a main del mismo repositorio; también admite ejecución manual en main con validación previa. Comprueba variables y que el candidato siga siendo main, asume rol OIDC, construye/publica imágenes etiquetadas por SHA y envía archivos revisados mediante SSM. Espera resultado y verifica web y catálogo por HTTPS. Los grupos de concurrencia y bloqueo del script evitan despliegues simultáneos.

Que CI esté configurado no prueba protección efectiva de rama. [COMPLETAR: reglas y checks obligatorios, revisores y permisos del environment; obtener administración del repositorio]. No se afirma que Playwright esté en CI: el workflow consultado no incluye ese paso.

### 3.4 Pasos manuales de preparación y réplica

1. Obtener la versión aprobada de `main`; registrar SHA y comprobar CI.
2. Configurar recursos, SSM, ECR, DNS, roles OIDC y parámetros con el responsable AWS.
3. En un clon local, validar el Compose público con las variables de un entorno de prueba; `docker compose -f deploy/aws/compose.yml config --quiet`. No mostrar secretos en consola compartida.
4. Configurar el environment de GitHub y completar las variables anteriores. Confirmar bootstrap y demo desactivada en una base nueva; retirar cuentas demo preexistentes requiere procedimiento separado.
5. Ejecutar **Deploy AWS EC2** sobre main o integrar un cambio aprobado que active el flujo. Guardar URL del run, SHA y comando SSM.
6. Verificar servicios, URL externa y recorridos por rol; probar actualización y recuperación antes de aceptar producción.
7. Para replicar en otra cuenta o región, crear recursos y permisos nuevos, ajustar variables, DNS y parámetros, ejecutar el mismo SHA y repetir toda la verificación. Los datos reales requieren migración y autorización separadas.

Para un ensayo local desde main:

```powershell
git switch main
git pull --ff-only origin main
docker compose up --build -d --wait
docker compose ps
```

Ese comando usa el Compose local y no acredita AWS, HTTPS ni una URL pública. No ejecutar borrado de volúmenes para actualizar datos del hotel.

### 3.5 Verificación y mantenimiento

En EC2, después del despliegue, usar SSM para consultar los servicios sin imprimir `.env`:

```bash
cd /opt/lindomar/current
docker compose --project-name lindomar-production --env-file .env -f compose.yml ps
docker compose --project-name lindomar-production --env-file .env -f compose.yml logs --tail=100 backend
```

Confirmar salud, persistencia después de reinicio, cuentas apropiadas y ausencia de puertos de base/API públicos. Configurar copias externas cifradas, retención y alertas de disco/costo; ensayar restauración en base aislada y conciliar registros posteriores. [COMPLETAR: evidencias, responsables, periodicidad, RTO y RPO aprobados; obtener Tech Lead y PO].

### 3.6 Rollback

El script conserva releases por SHA y un enlace `current`. Si falla la actualización de app o la prueba de salud, intenta levantar las imágenes previas de backend, frontend y proxy; en la primera ejecución no hay versión anterior. El intento debe verificarse, no se promete recuperación automática infalible.

Para recuperación manual, identificar la release previa en `/opt/lindomar/releases`, revisar compatibilidad de esquema y levantar sus servicios de aplicación con su archivo de configuración bajo supervisión del responsable. Probar salud y recorridos antes de actualizar `current`. Registrar SHA retirado y restaurado. **No restaurar PostgreSQL automáticamente:** Hibernate actualiza esquema; revertir imágenes no revierte datos ni DDL. Restaurar primero en base separada y autorizar conciliación con PO.

[COMPLETAR: ensayo de rollback y restauración con tiempos reales y run/registro asociado; obtener responsable AWS y QA].

### 3.7 Costos, mantenibilidad y escalabilidad

Se usa la misma [base financiera](Sprint-3-Caso-de-Negocio): referencia previa 212.028 COP/mes; con dominio corregido, 212.028 − 6.000 + (120.000 ÷ 12) = **216.028 COP/mes**, más variables. Todos son supuestos a validar por PO; no se presupone nube gratuita.

Versionar Compose, scripts y workflow permite revisar cambios por PR, repetir una versión por SHA y centralizar comprobaciones. Esa es la justificación de mantenibilidad, condicionada a permisos, documentación y pruebas reales. EC2 puede aumentar capacidad verticalmente, pero hay que medir RAM/CPU/disco y costos. **Un solo nodo y PostgreSQL local limitan disponibilidad y escalado horizontal**. Crecer a varios nodos requiere separar persistencia/base, revisar sesiones, almacenamiento y balanceo; no se declara esa capacidad ya implementada.
