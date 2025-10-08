## 📊 Descripción General
La estimación de los requisitos permite calcular el esfuerzo necesario para desarrollar las funcionalidades del sistema, determinando su complejidad y tiempo de implementación.

Se ha utilizado la técnica Planning Poker, con una escala de puntos de historia (SP) según la complejidad de cada requisito, aplicando la equivalencia aproximada de 1 SP ≈ 3 horas de esfuerzo.

Esta estimación se ajusta a una planificación de tres sprints de seis días hábiles, con una capacidad total del equipo de 396 horas (132 horas por sprint).

La carga estimada de trabajo es de 375 horas, por lo que se dispone de un margen de tiempo adicional de 21 horas (~5 %) reservado para tareas de revisión, documentación y resolución de incidencias.

## 📋 Estimación de Requisitos Funcionales (RF)

| Código | Prioridad (MoSCoW) | SP | Estimación (h) | Notas rápidas |
|--------|-------------------|----|----------------|--------------|
| RF1 | Must | 2 | 6 | Registro/OAuth básico. |
| RF2 | Must | 2 | 6 | Inicio y cierre de sesión. |
| RF3 | Must | 3 | 9 | Perfil de artista. |
| RF5 | Must | 5 | 15 | Subida de música y metadatos. |
| RF6 | Should | 8 | 24 | Reproductor en streaming. |
| RF7 | Should | 5 | 15 | Exploración/búsqueda. |
| RF9 | Must | 6 | 18 | Compras y apoyos. |
| RF10 | Should | 5 | 15 | Estadísticas básicas. |
| RF12 | Must | 4 | 12 | Moderación de contenido. |
| RF16 | Must | 5 | 15 | Gestión de precios y disponibilidad. |
| RF19 | Must | 5 | 15 | Checkout y facturación. |
| RF20 | Should | 4 | 12 | Pagos a artistas/labels. |
| RF21 | Should | 4 | 12 | Distribución de ingresos. |
| RF28 | Must | 8 | 24 | Transcodificación automática. |
| RF31 | Must | 2 | 6 | Políticas de privacidad. |
| RF32 | Must | 3 | 9 | Derechos RGPD. |
| RF36 | Must | 4 | 12 | Gestión de roles y permisos. |

**📈 Totales RF: 75 SP ≈ 225 h**

## 🔧 Estimación de Requisitos No Funcionales (RNF)
Los RNF se consideran tareas técnicas asociadas a los RF (enablers). Se estiman para reservar capacidad y garantizar la calidad técnica del sistema.

| Código | Prioridad | SP | Estimación (h) | Notas rápidas |
|--------|-----------|----|----------------|--------------|
| RNF1 | Alta | 3 | 9 | Multiplataforma / responsive. |
| RNF2 | Alta | 4 | 12 | Rendimiento del sistema. |
| RNF3 | Alta | 4 | 12 | Seguridad: OAuth, TLS. |
| RNF4 | Alta | 3 | 9 | Cumplimiento RGPD. |
| RNF5 | Alta | 5 | 15 | Escalabilidad del streaming. |
| RNF6 | Alta | 3 | 9 | Disponibilidad (SLA). |
| RNF7 | Media | 3 | 9 | Observabilidad (logs, métricas). |
| RNF8 | Alta | 3 | 9 | CDN / caché. |
| RNF10 | Alta | 4 | 12 | Transcodificación asincrónica. |
| RNF11 | Alta | 3 | 9 | Antifraude en pagos. |
| RNF12 | Alta | 3 | 9 | Facturación (IVA, PDF). |
| RNF13 | Alta | 3 | 9 | Protección de contenido. |
| RNF16 | Alta | 3 | 9 | Backups y restauración. |
| RNF17 | Alta | 3 | 9 | Política de borrado de datos. |
| RNF20 | Alta | 3 | 9 | Trazabilidad de acciones. |

**📈 Totales RNF: 50 SP ≈ 150 h**

## 📊 Resumen General

| Tipo | Total SP | Estimación (h) |
|------|----------|----------------|
| RF | 75 | 225 h |
| RNF | 50 | 150 h |
| **Total general** | **125 SP** | **≈ 375 h** |

## 🗓️ Distribución por Sprint

| Sprint | Enfoque principal | Requisitos incluidos | Estimación (h) |
|--------|-------------------|---------------------|----------------|
| **Sprint 1 – Base del sistema** | Autenticación, perfiles y subida de música. | RF1, RF2, RF3, RF5, RF28, RF31, RF32 + RNF3, RNF8, RNF10 | ≈ 130 h |
| **Sprint 2 – Reproducción y comercio** | Streaming, exploración y monetización. | RF6, RF7, RF9, RF16, RF19, RF20, RF21 + RNF2, RNF5, RNF11, RNF12, RNF13 | ≈ 132 h |
| **Sprint 3 – Administración y mejoras** | Administración, estadísticas y privacidad. | RF10, RF12, RF36 + RNF1, RNF4, RNF6, RNF7, RNF16, RNF17, RNF20 | ≈ 134 h |

## ✅ Conclusión
El proyecto se estima en un total de **125 puntos de historia (~375 horas)**, distribuidos de manera equilibrada en **tres sprints de seis días hábiles**, con una **capacidad total de 396 horas**.

Este margen de tiempo garantiza la posibilidad de realizar **pruebas, documentación y ajustes finales**, asegurando la finalización completa y de calidad del sistema dentro del período establecido.