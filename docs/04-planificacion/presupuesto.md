# Presupuesto del proyecto — SAAD

**Estado:** estimación referencial, pendiente de validar con el equipo y la docente.
**Moneda:** CLP. Los costos cloud se expresan en USD y se convierten con un tipo de cambio referencial de **US$1 = $950 CLP**.
**Período:** semestre de 18 semanas (Definición del Proyecto APT, factibilidad).

> Desembolso real del equipo ≈ $0 durante el desarrollo; las cifras de RRHH son valores referenciales para dimensionar el costo del desarrollo. No hay presupuesto de infraestructura asignado (RO-02).

---

## Supuestos

| Supuesto | Valor | Fuente / criterio |
|---|---|---|
| Duración | 18 semanas | Definición del Proyecto APT |
| Integrantes | 4 | RO-01 (Especificación de Requisitos No Funcionales) |
| Dedicación semanal | 10 h por persona | Estimación; RO-01 solo indica "dedicación parcial". **Pendiente de validar** (ítem 8 de la Ficha) |
| Modalidad | Boleta de honorarios, sin contrato | Sin relación laboral: no aplica ingreso mínimo, ni cotizaciones de empleador, vacaciones ni indemnizaciones. El costo depende solo de las horas por persona |
| Valor hora (bruto) | $5.000–$7.000 CLP según rol | Piso $5.000 y techo $7.000 (rol más senior); valores referenciales para estudiantes, bajo el mercado freelance (≈ $17.000/h). Detalle por rol en la sección 1 |
| Meses con nube activa | 2 | Despliegue to-be para pruebas y validación (S13–S16) y presentación final (S17–S18) |
| Contingencia | 5 % | Límite inferior del rango estándar (5–10 %), coherente con un alcance acotado |

### Referencias del valor hora (Chile, 2026)

| Referencia | Valor | Fuente |
|---|---|---|
| Ingreso mínimo mensual (solo referencia, no aplica a boleta) (desde 01-05-2026) | $553.553 | Ley N° 21.830, Diario Oficial 22-06-2026 |
| Jornada ordinaria (desde 26-04-2026) | 42 h semanales | Ley N° 21.561 (40 horas) |
| Ingreso mínimo por hora | $553.553 ÷ 30 × 28 ÷ (42 × 4) ≈ $3.075 | Cálculo de valor hora usado en Chile |
| Practicante de informática, sector público | $234.633 mensuales | Convocatoria Comisión Ingresa |
| Desarrollador junior, jornada completa | desde $1.100.000 mensuales (≈ $6.500/h) | Referencias de mercado 2026 |

Al emitir boleta de honorarios no rige el ingreso mínimo, por lo que solo importan las horas por persona. El rango $5.000–$7.000/h es referencial de estudiante: el piso queda sobre el ingreso mínimo por hora y el techo bajo el mercado freelance (≈ $17.000/h).

Software, licencias, datos y hardware no se presupuestan: todo el software es open source (Python, pandas, PostGIS, FastAPI, React, Leaflet, PlantUML, Git), las fuentes son públicas (DEIS, INE, MDS, OSM, GTFS) y el cómputo de producción corre en la nube.

---

## 1. Recursos humanos

Fórmula: horas/semana × semanas × valor hora.

| Ítem | Cantidad | Costo unitario | Total | Tipo |
|---|---|---|---|---|
| PM / Scrum Master | 10 h × 18 sem = 180 h | $5.000 / h | $900.000 | Único |
| Data Engineer | 180 h | $6.000 / h | $1.080.000 | Único |
| Data Scientist | 180 h | $7.000 / h | $1.260.000 | Único |
| Full Stack / Geoespacial | 180 h | $5.500 / h | $990.000 | Único |
| **Subtotal RRHH (bruto boleteado)** | 720 h | | **$4.230.000** | |

Criterio: el valor hora sube con la seniority y complejidad del rol; el Data Scientist (modelos predictivos, núcleo analítico del producto) lleva el techo de $7.000 y el PM / Scrum Master el piso de $5.000.

Los montos son brutos (lo que se boletea por rol).

---

## 2. Infraestructura cloud (OPEX)

Costo del despliegue actual (as-built, pilas CDK `Saad` y `SaadCi`). Se calcula con el uso real facturado
del 12-11 al 30-11-2026 en Cost Explorer y con los precios de lista del 30-11, e **incluye el IVA de 19 %**
que AWS cobra a la cuenta. Detalle y verificación en
[costos_aws_verificacion.md](../08-arquitectura/costos_aws_verificacion.md).

| Ítem | Cantidad | Costo unitario | Total | Tipo |
|---|---|---|---|---|
| AWS as-built (Fargate, ALB, IPv4, S3, ECR; CloudFront, CloudWatch, CodeBuild y CodePipeline dentro de la capa gratuita con el uso medido) | 2 meses | US$48,73 + IVA = US$57,99 / mes (≈ $55.091) | US$115,98 (≈ $110.181) | Mensual |
| **Subtotal cloud** | | | **≈ $110.181** | |

Escenarios alternativos (no incluidos en el total; con IVA salvo los antecedentes):

| Escenario | US$/mes | CLP/mes |
|---|---|---|
| Piloto (50 usuarios, 200 sesiones al día) | ≈ 58,05 | ≈ $55.148 |
| Producción RM (2.000 usuarios, 2 tareas de la API por disponibilidad, CI y monitoreo a precio de lista) | ≈ 94,69 | ≈ $89.956 |
| API apagada entre evaluaciones (`api_desired_count=0`) | ≈ 28,33 | ≈ $26.914 |
| As-built + Aurora Serverless v2 pausada (no desplegada) | ≈ 62,39 | ≈ $59.271 |
| As-built + Aurora Serverless v2 sin pausa (no desplegada) | ≈ 110,23 | ≈ $104.719 |
| Estimación de lista as-built del 15-11 (antecedente, sin IVA ni capa gratuita) | 59,27 | ≈ $56.307 |
| Estimación to-be original (antecedente, sin IVA; con pipeline en Fargate, sin CI ni alarmas) | 56,71 | ≈ $53.875 |
| Total del AWS Pricing Calculator to-be sin conciliar (antecedente, sin IVA) | 107,62 | ≈ $102.239 |

---

## 3. Contingencia

| Ítem | Base | % | Total | Tipo |
|---|---|---|---|---|
| Imprevistos (re-trabajo, variación de precios cloud, tipo de cambio) | $4.340.181 | 5 % | $217.009 | Único |

---

## Resumen

| Categoría | Tipo | Total CLP |
|---|---|---|
| Recursos humanos (bruto) | Único (CAPEX) | $4.230.000 |
| Infraestructura cloud | Mensual (OPEX) × 2 meses | $110.181 |
| **Subtotal** | | **$4.340.181** |
| Contingencia (5 %) | | $217.009 |
| **Total valorizado del proyecto** | | **$4.557.190** |
| Desembolso real del equipo | | ≈ $0 en desarrollo; la nube desplegada cuesta ≈ $110.181 por los 2 meses (en noviembre se facturaron US$34,52 con IVA, ≈ $32.794, por 18 días de operación) |

Operación posterior al proyecto: ≈ US$58 al mes con IVA (≈ $55.091 CLP) mientras la plataforma siga desplegada.

---

## Pendientes

- Validar la dedicación semanal real por integrante y ajustar la tabla de RRHH.
- Confirmar con la docente si el presupuesto es valorizado (incluye horas del equipo) o solo de desembolso real.
- Confirmar si tiene plantilla propia o se integra como sección de la Ficha.
