# Verificación de costos AWS — SAAD

**Región:** us-east-1  
**Fuentes:** AWS Cost Explorer (facturación real) y AWS Pricing API (precios de lista)  
**Actualización:** 30-11-2026, costo real medido del despliegue as-built y proyección mensual  
**Antecedentes:** 15-11-2026, estimación de lista del as-built; 12-10-2026, estimación to-be (ATB-SAAD-2026, sección 4)

> **Costo mensual vigente: ≈ US$48,73 + IVA (19 %) = US$57,99 al mes**, unos **US$696 al año**. Se calculó
> con el uso real facturado entre el 12-11 y el 30-11-2026 y los precios de lista verificados el 30-11.
> El 99,9 % del costo es fijo (la API, el balanceador y las IP públicas, encendidos las 24 horas). El costo
> que depende del tráfico es prácticamente cero y lo cubre la capa gratuita.

---

## Costo real medido (Cost Explorer, 12-11 al 30-11-2026)

Las pilas `Saad` y `SaadCi` se crearon el 12-11-2026. En septiembre y octubre la cuenta costó US$0,14 al
mes, por recursos ajenos al SAAD: un snapshot de EBS archivado y un repositorio de ECR en São Paulo.
Desde el 12-11 el costo diario es estable, en **≈ US$1,61 al día antes de IVA**.

### Facturado en noviembre (≈ 18,4 días de operación)

| Servicio | Uso medido | US$ sin IVA |
|---|---|---|
| Fargate · tarea `saad-api` | 215,8 vCPU·h + 863,3 GB·h (431,7 h de tarea, 0,5 vCPU · 2 GB) | 12,57 |
| Application Load Balancer | 432 h + 0,045 LCU·h | 9,72 |
| IPv4 públicas | 1.295 IP·h (3 IP: 2 del ALB + 1 de la tarea) | 6,48 |
| S3, ECR | 0,9 GB-mes en S3; imagen de la API ≈ 0,27 GB comprimida | 0,08 |
| CloudFront | ≈ 3.200 solicitudes HTTPS, ≈ 0,06 GB de salida | 0,00 (capa gratuita) |
| CloudWatch | 7 alarmas, 1 métrica de logs, 0,009 GB de logs ingeridos | 0,00 (capa gratuita) |
| CodeBuild / CodePipeline V2 | 12 min de build / 16 min de acción | 0,00 (capa gratuita) |
| SNS, Lambda (despliegue del sitio), KMS, CloudFormation | Uso marginal | 0,00 |
| Cost Explorer (consultas a la API) | 7 consultas de verificación | 0,07 |
| Recursos ajenos al SAAD | Snapshot EBS archivado | 0,10 |
| **Subtotal** | | **29,01** |
| Impuesto (IVA) | 19,0 % del subtotal, consistente con el IVA a servicios digitales en Chile | 5,51 |
| **Total facturado en noviembre** | | **34,52** |

Comprobación con los precios de lista:
- **Fargate:** 215,8 × 0,04048 + 863,3 × 0,004445 = 12,57.
- **ALB:** 432 × 0,0225 = 9,72.
- **IPv4:** 1.295 × 0,005 = 6,48.

La factura coincide al centavo con el modelo de costos.

**Tráfico y uso real.**
- El ALB recibió **2.830 solicitudes** a la API en 18 días, unas 157 al día.
- La CPU de la tarea promedió **0,3 %**, con picos al 100 % solo al cargar los datos al arrancar.
- La memoria llegó como **máximo al 24 %** de los 2 GB, ≈ 0,5 GB (CloudWatch, 19-11 al 30-11).

### Estimación mensual vigente (uso real proyectado a 730 h)

| Servicio | Cálculo | US$/mes |
|---|---|---|
| Fargate · tarea `saad-api` | 0,5 × 0,04048 × 730 + 2 × 0,004445 × 730 | 21,27 |
| Application Load Balancer | 0,0225 × 730; LCU medidas ≈ 0,08 LCU·h/mes | 16,43 |
| IPv4 públicas | 3 × 0,005 × 730 | 10,95 |
| S3 + ECR | ≈ 2 GB en S3 y 0,27 GB en ECR | 0,08 |
| CloudFront, CloudWatch, CodeBuild, CodePipeline, SNS, Parameter Store | Dentro de la capa gratuita con el uso medido | 0,00 |
| **Subtotal** | | **48,73** |
| IVA 19 % | | 9,26 |
| **Total mensual** | | **57,99** |
| **Total anual (12 meses)** | 48,73 × 12 = 584,76 + IVA | **695,86** |

**Composición del costo:**
- Fargate: 44 %.
- ALB: 34 %.
- IP públicas: 22 %.

Con el tráfico actual, cada solicitud a la API cuesta ≈ US$0,01. La cifra no refleja eficiencia: refleja
que la infraestructura está casi ociosa, y el costo no cambia si el tráfico sube varias veces.

### Conciliación con la estimación de lista del 15-11 (US$59,27 sin IVA)

| Partida | 15-11 (US$) | Real (US$) | Causa |
|---|---|---|---|
| LCU del ALB | 5,84 | 0,00 | Se supuso 1 LCU constante; con el tráfico real se usan ≈ 0,0001 LCU por hora |
| CloudWatch (logs, alarmas, métrica) | 1,53 | 0,00 | 7 alarmas y 1 métrica caben en las 10 gratuitas; 0,009 GB de logs frente a 5 GB gratuitos |
| CodeBuild + CodePipeline | 2,76 | 0,00 | Se supusieron 38 ejecuciones al mes; hubo 12 min de build, dentro de los 100 min gratuitos |
| ECR | 0,44 | 0,03 | Se estimó con 5 imágenes sin comprimir; ECR guarda ≈ 0,27 GB comprimidos |
| Fargate, ALB por hora, IPv4, S3 | 48,70 | 48,70 | Coinciden |
| **Total sin IVA** | **59,27** | **48,73** | −10,54 |

La estimación del 15-11 no incluía el IVA. La diferencia viene de supuestos conservadores de uso y de no
aplicar la capa gratuita; ningún precio unitario cambió.

### Escenarios de uso (US$ al mes, sin IVA)

| Escenario | Supuestos | Cambios respecto del actual | US$/mes | Con IVA |
|---|---|---|---|---|
| **Actual (medido)** | ≈ 157 solicitudes a la API al día | — | 48,73 | 57,99 |
| **Piloto** | 50 usuarios, 200 sesiones al día de ≈ 2 MB (≈ 12 GB al mes por CloudFront) | LCU ≈ 0,05; CloudFront sigue en la capa gratuita | 48,78 | 58,05 |
| **Producción RM** | 2.000 usuarios, 5.000 sesiones al día (≈ 300 GB y 6 M de solicitudes al mes por CloudFront); 2 tareas en 2 zonas por disponibilidad; CI y monitoreo a precio de lista | +21,27 de la segunda tarea; +3,65 de su IP; LCU 1,22; CI y monitoreo 4,29; ECR 0,41 | 79,57 | 94,69 |
| **API apagada entre evaluaciones** | `api_desired_count=0`: el servicio queda creado sin tareas | −21,27 de Fargate y −3,65 de la IP de la tarea | 23,81 | 28,33 |

En los tres primeros escenarios CloudFront sigue dentro de su capa gratuita permanente (1 TB de salida y
10 M de solicitudes al mes). La segunda tarea de Producción RM es por disponibilidad y no por carga: con
0,3 % de CPU promedio, una tarea de 0,5 vCPU absorbe holgadamente 5.000 sesiones al día.

### Optimizaciones posibles (escenario actual, US$ al mes sin IVA)

| Medida | Cálculo | Ahorro | Condición |
|---|---|---|---|
| Bajar la memoria de 2 GB a 1 GB | 1 × 0,004445 × 730 | −3,24 | El máximo medido es 0,5 GB. Hay que validar el pico de carga al arrancar con un redespliegue forzado |
| Fargate en ARM (Graviton) | 0,5 × 0,03238 × 730 + 2 × 0,00356 × 730 = 17,02 frente a 21,27 | −4,25 | Exige construir la imagen para arm64 |
| Ambas medidas | 0,5 × 0,03238 × 730 + 1 × 0,00356 × 730 = 14,42 | −6,85 | Las dos condiciones anteriores |
| Horario hábil (lun–vie, 08–20 h, 264 h al mes) | Fargate 21,27 × 264/730 = 7,69; IP de la tarea solo 264 h | −15,91 | Encendido y apagado programados; la API no responde fuera de horario |
| Compute Savings Plans (1 o 3 años) | No cotizado: la Pricing API no publica estas tarifas | — | Compromiso de gasto por hora |

El ALB (US$16,43) y sus dos IP (US$7,30) son el piso fijo mientras exista el balanceador. Bajarlo exigiría
cambiar la arquitectura de entrada a la API, lo que queda fuera de este análisis.

---

## Estimación de lista as-built (15-11-2026, antecedente)

Recursos tomados de `infra/aws/cdk/saad_stack.py` y `infra/aws/cdk/ci_stack.py`, con el tamaño de
tarea en servicio (0,5 vCPU, 2 GB). Diagrama: `docs/07-diagramas/despliegue_aws_as_built.drawio`.

### Diferencias con la estimación to-be

| Cambio | Efecto mensual (US$) |
|---|---|
| No se desplegó la tarea Fargate del pipeline ni EventBridge: el pipeline corre en el equipo y sus outputs se suben a S3 con `subir_datos.sh` (C-42 pendiente) | −1,05 (tarea e IP temporal) |
| Sin dominio propio: no hay certificado de ACM (CloudFront usa `*.cloudfront.net`) | 0,00 |
| Volumen real en S3: los outputs publicados suman ≈ 0,3 GB, no 12,5 GB | −0,24 |
| ECR conserva solo las 5 imágenes más recientes (regla de ciclo de vida de `publicar_imagen.sh`) | +0,09 |
| Se agregaron 7 alarmas de CloudWatch y 1 métrica personalizada (`SAAD/ErroresApi`) con aviso por SNS | +1,00 |
| Se agregó la pila de CI/CD (CodePipeline V2 y CodeBuild) | +2,76 |

### Precios unitarios verificados (15-11-2026)

| Servicio | Dimensión | API (US$) | Unidad |
|---|---|---|---|
| Fargate (Linux x86) | vCPU | 0,04048 | vCPU·h |
| Fargate (Linux x86) | Memoria | 0,004445 | GB·h |
| Application Load Balancer | Por hora | 0,0225 | h |
| Application Load Balancer | LCU usada | 0,008 | LCU·h |
| IPv4 pública | Por hora | 0,005 | IP·h |
| S3 Standard | Almacenamiento (0–50 TB) | 0,023 | GB-mes |
| ECR | Almacenamiento de imágenes | 0,10 | GB-mes |
| CloudWatch Logs | Ingestión / almacenamiento | 0,50 / 0,03 | GB |
| CloudWatch | Alarma estándar | **0,10** | alarma-mes |
| CloudWatch | Métrica personalizada (primeras 10.000) | **0,30** | métrica-mes |
| CodeBuild | `general1.small` Linux (`STANDARD_7_0`, `SMALL`) | **0,005** | minuto |
| CodePipeline V2 | Minuto de ejecución de acción | **0,002** | minuto |

En negrita, los precios nuevos respecto de la verificación del 12-10-2026. Servicios consultados:
`AmazonECS`, `AWSELB`, `AmazonVPC`, `AmazonS3`, `AmazonECR`, `AmazonCloudWatch`, `CodeBuild`,
`AWSCodePipeline`.

### Tabla de costos mensuales

| Servicio | Configuración | US$/mes |
|---|---|---|
| Fargate · tarea `saad-api` | 0,5 vCPU · 2 GB · 730 h | 21,27 |
| Application Load Balancer | 730 h · 1 LCU | 22,27 |
| IPv4 públicas | 3 IPs fijas (2 del ALB en dos zonas + 1 de la tarea) × 730 h | 10,95 |
| Amazon CloudFront | Capa gratuita permanente (<1 TB salida, <10 M solicitudes) | 0,00 |
| Amazon S3 Standard | ≈ 2 GB (datos ≈ 0,3 GB con versiones anteriores, sitio y assets de CDK) | 0,05 |
| Amazon ECR | 5 imágenes × ≈ 0,87 GB (cota superior, tamaño sin comprimir) | 0,44 |
| CloudWatch Logs | 1 GB ingerido + 1 GB almacenado (API y CodeBuild, retención de 2 semanas) | 0,53 |
| CloudWatch alarmas | 7 alarmas estándar | 0,70 |
| CloudWatch métrica personalizada | `SAAD/ErroresApi` (filtro de logs) | 0,30 |
| CodeBuild | ≈ 384 min/mes (supuesto de uso, ver cálculo 9) | 1,92 |
| CodePipeline V2 | ≈ 422 min de acción/mes (`saad-despliegue` y `saad-pr`) | 0,84 |
| SNS (correo de alarmas) | <1.000 notificaciones por correo | 0,00 |
| Parameter Store, CodeConnections, CloudFormation | Parámetros estándar, conexión y pilas sin costo | 0,00 |
| **Total** | | **59,27** |
| Aurora Serverless v2 (pausada, no desplegada) | 0,5 ACU · 60 h/mes + 1 GB | ≈3,70 |
| Aurora Serverless v2 (sin pausa, no desplegada) | 0,5 ACU · 730 h/mes + 1 GB | ≈43,90 |
| Tarea Fargate del pipeline (si se implementa C-42) | 4 vCPU · 16 GB · 4,35 h/mes + IP temporal | ≈1,05 |

Las alarmas, la métrica personalizada, CodeBuild y CodePipeline se cobran a precio de lista sin
descontar su capa gratuita (10 alarmas, 10 métricas, 100 min de CodeBuild `general1.small` y 100 min de
acción de CodePipeline V2 al mes). Así el total no depende de las condiciones de la cuenta; con la capa
gratuita las alarmas y la métrica quedan en US$0, CodeBuild baja a US$1,42 (284 min) y CodePipeline a
US$0,64 (322 min), y el total a ≈ US$57,57. CloudFront se mantiene en su capa
gratuita, como en la estimación original.

**Uso actual de CI:** desde el 17-11 la conexión `saad-github` está `AVAILABLE` y los pipelines se
ejecutan con cada push que los dispara (`saad-pr` en ramas distintas de `main`; `saad-despliegue` en `main`
cuando cambian `infra/aws/**` o `frontend/**`). En un mes sin ejecuciones, CodeBuild y CodePipeline cuestan
US$0 y el total es ≈ US$56,51; cada ejecución suma minutos según el detalle de abajo.

### Detalle de cálculos

1. **Fargate api:** (0,5 × $0,04048 × 730) + (2 × $0,004445 × 730) = $14,775 + $6,497 = **$21,27**
2. **ALB:** ($0,0225 × 730) + ($0,008 × 1 × 730) = $16,43 + $5,84 = **$22,27**
3. **IPv4:** 3 × $0,005 × 730 = **$10,95**. El ALB público ocupa una IP por zona (dos zonas) y la tarea
   usa IP pública porque la VPC no tiene NAT Gateway. Durante un redespliegue convive una segunda tarea
   unos minutos; su costo es despreciable.
4. **S3:** 2 × $0,023 = **$0,046 ≈ $0,05**. Lo que sube `subir_datos.sh` suma 252 MB de
   `data/processed/`, 35 MB de `reports/` y 11 MB de `data/raw/poblacion/`. El bucket es versionado, por
   lo que cada publicación conserva la versión anterior; 2 GB deja margen para varias publicaciones.
5. **ECR:** 4,4 × $0,10 = **$0,44**. Cota superior: ECR guarda las capas comprimidas, más livianas que
   los 866 MB que reporta Docker.
6. **CloudWatch Logs:** (1 × $0,50) + (1 × $0,03) = **$0,53**
7. **Alarmas:** 7 × $0,10 = **$0,70** (`api-sin-tareas-sanas`, `api-errores-5xx`, `alb-errores-5xx`,
   `api-memoria-alta`, `api-cpu-alta`, `api-errores-en-logs`, `cloudfront-errores-5xx`). Las métricas de
   ECS, ALB y CloudFront que usan son gratuitas.
8. **Métrica personalizada:** 1 × $0,30 = **$0,30**
9. **CodeBuild:** supuesto de 30 verificaciones (push a ramas, `saad-pr`) y 8 despliegues (push a
   `main` que toque `infra/aws/**` o `frontend/**`) al mes; `saad-verificar` ≈ 8 min y `saad-desplegar` ≈
   10 min. (30 × 8) + (8 × (8 + 10)) = 384 min × $0,005 = **$1,92**
10. **CodePipeline V2:** mismas ejecuciones, sumando ≈ 1 min de la acción de fuente.
    (30 × 9) + (8 × 19) = 422 min × $0,002 = **$0,84**
11. **Aurora pausada:** (0,5 × $0,12 × 60) + (1 × $0,10) = **$3,70**
12. **Aurora sin pausa:** (0,5 × $0,12 × 730) + (1 × $0,10) = **$43,90**

---

## Estimación to-be original (12-10-2026, antecedente)

Costeo del diseño to-be antes del despliegue. Todos los precios unitarios y totales coincidieron con la
AWS Pricing API a esa fecha. Incluía la tarea Fargate del pipeline programada con EventBridge, que no se
desplegó.

| Servicio | Configuración | US$/mes |
|---|---|---|
| Fargate · tarea api | 0,5 vCPU · 2 GB · 730 h | 21,27 |
| Fargate · tarea pipeline | 4 vCPU · 16 GB · 4,35 h/mes · 30 GiB efímeros extra | 1,03 |
| Application Load Balancer | 730 h · 1 LCU | 22,27 |
| IPv4 públicas | 3 IPs fijas × 730 h + 1 IP pipeline × 4,35 h | 10,97 |
| Amazon CloudFront | Capa gratuita (<1 TB salida, <10 M req.) | 0,00 |
| Amazon S3 Standard | 12,5 GB | 0,29 |
| Amazon ECR | 3,5 GB | 0,35 |
| CloudWatch Logs | 1 GB ingerido + 1 GB almacenado | 0,53 |
| EventBridge Scheduler | ~4 invocaciones/mes (capa gratuita) | 0,00 |
| AWS Certificate Manager | Certificados públicos (sin costo) | 0,00 |
| **Total base to-be** | | **56,71** |

Fargate pipeline: (4 × $0,04048 × 4,35) + (16 × $0,004445 × 4,35) + (30 × $0,000111 × 4,35) = $0,704 +
$0,309 + $0,014 = $1,03. Almacenamiento efímero sobre 20 GiB: $0,000111 por GiB·h.

### Evidencia del AWS Pricing Calculator

Enlace: <https://calculator.aws/#/estimate?id=1da7b171122c6261d3c64797db55485928d23129>

Archivos: [estimacion-costos-aws.pdf](estimacion-costos-aws.pdf) y [estimacion-costos-aws.csv](estimacion-costos-aws.csv) (exportados el 12-10-2026, us-east-1).

El calculador entrega **US$107,62/mes** con todos los servicios cargados. Corresponde al diseño to-be y
no incluye las alarmas ni la pila de CI del as-built.

| Servicio | Calculador (US$) | To-be (US$) | Causa de la diferencia |
|---|---|---|---|
| Fargate · api | 21,27 | 21,27 | Coincide |
| Fargate · pipeline | 4,97 | 1,03 | Calculador: 4 vCPU, **8 GB**, 5 h × 5/mes = 25 h, 30 GB efímeros. To-be: 16 GB, 4,35 h |
| ALB | 22,27 | 22,27 | Coincide |
| IPv4 públicas | no incluida | 10,97 | Faltó agregar Public IPv4 en el calculador |
| CloudFront | 10,50 | 0,00 | El calculador no aplicó la capa gratuita permanente |
| S3 / ECR | 0,29 / 0,35 | 0,29 / 0,35 | Coincide |
| CloudWatch | 1,26 | 0,53 | El calculador incluyó eventos OTEL móviles y logs entregados a S3, fuera del diseño |
| EventBridge / ACM | 0,00 | 0,00 | Coincide |
| Aurora (opcional) | 46,71 | 3,70 – 43,90 | Calculador con 1 ACU; el diseño usa 0,5 ACU |

Conciliación: 107,62 − 46,71 (Aurora) − 10,50 (CloudFront, capa gratuita) − 0,73 (CloudWatch fuera de diseño) − 3,94 (pipeline: 4,97 vs 1,03) + 10,97 (IPv4 faltante) = **56,71**.
