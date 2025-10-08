## 🧠 Introducción

Los requisitos de un sistema representan la base sobre la cual se construye todo el desarrollo del proyecto.  
En esta fase se ha realizado un **análisis de necesidades** partiendo de la **idea del producto**, los **objetivos académicos de la asignatura** y la **interacción esperada entre los distintos tipos de usuarios**.  
Para su identificación se han empleado diversas técnicas como:

- Revisión de casos de uso de plataformas similares (por ejemplo, Bandcamp o SoundCloud).  
- Discusiones en grupo y sesiones de *brainstorming* para determinar las funcionalidades mínimas necesarias.  
- Clasificación de los requisitos según su **tipo (funcional o no funcional)**, **prioridad** y **dependencias**.  

Esta documentación servirá como **guía de desarrollo y validación** del proyecto.  
Durante las próximas fases, los requisitos definidos aquí permitirán:

- Estructurar el **backlog de producto** y las historias de usuario.  
- Asegurar la **coherencia del diseño** y la **planificación de los sprints**.  
- Facilitar la **evaluación y verificación** del sistema en las etapas de prueba.  

---

## 👥 Actores del sistema

- **Usuario (U):** crea cuenta, explora, escucha, compra/apoya, sigue artistas, comenta/valora.  
- **Artista (A):** gestiona su perfil, sube y vende música, ve estadísticas, gestiona catálogo y precios.  
- **Discográfica (D):** gestiona perfiles de varios artistas, catálogos, acuerdos de reparto y reportes.  
- **Administrador (ADM):** modera contenido y usuarios, configura reglas, gestiona incidencias.  

---

## ⚙️ Requisitos Funcionales (RF)

| **Código** | **Rol** | **Descripción** | **Prioridad** | **Dependencias** |
|-------------|----------|------------------|----------------|------------------|
| **RF1** | U/A/D | Registro y autenticación (correo/contraseña + OAuth 2.0). | Alta | — |
| **RF2** | U/A/D | Inicio/cierre de sesión, gestión de sesión segura. | Alta | RF1 |
| **RF3** | A | Perfil de artista: bio, imagen, géneros, enlaces. | Alta | RF2 |
| **RF4** | D | Perfil de discográfica: datos fiscales/legales y catálogo asociado. | Media | RF2 |
| **RF5** | A/D | Subida de música (canción/álbum), metadatos (título, portada, género, año), archivos (mp3/wav). | Alta | RF3 ∨ RF4 |
| **RF6** | U | Reproducción en streaming (completo o preview si aplica). | Alta | RF5 |
| **RF7** | U | Exploración/búsqueda por género, artista, álbum, etiquetas, tendencias. | Alta | RF5 |
| **RF8** | U | Recomendaciones personalizadas por historial de escucha/compra. | Media | RF2, RF6 |
| **RF9** | U | Compras y apoyos económicos con pasarela de pago. | Alta | RF2, RF5 |
| **RF10** | A/D | Estadísticas: reproducciones, ventas, oyentes únicos, top canciones. | Media | RF6, RF9 |
| **RF11** | U/A/D | Gestión de cuenta: datos, contraseña, eliminación de cuenta. | Media | RF2 |
| **RF12** | ADM | Moderación de contenido/usuarios, bloqueo, retirada de obras. | Alta | RF2 |
| **RF13** | U | Seguir/Dejar de seguir artistas y recibir novedades. | Media | RF2, RF3 |
| **RF14** | U | Listas/colecciones (favoritos, playlists simples). | Media | RF2, RF6 |
| **RF15** | U | Comentarios y valoraciones en álbum/canción (con reporte de abuso). | Media | RF2, RF5 |
| **RF16** | A/D | Gestión de precios y disponibilidad (gratis/“paga lo que quieras”/precio fijo), preventas. | Alta | RF5 |
| **RF17** | A/D | Gestión de catálogos (orden, visibilidad, etiquetas, créditos, letras, avisos “explicit”). | Media | RF5 |
| **RF18** | A/D | Merchandising básico (opcional): alta de ítems, stock y enlace externo de compra. | Baja | RF3 ∨ RF4 |
| **RF19** | U | Carrito/checkout, impuestos mostrados (IVA), recibo y factura descargable. | Alta | RF9 |
| **RF20** | A/D | Pagos a artistas/labels: registro de método de cobro, calendario de liquidaciones, historial. | Alta | RF9 |
| **RF21** | A/D | Split de ingresos configurable por obra (% artista / % discográfica). | Alta | RF16, RF20 |
| **RF22** | ADM | Gestión de disputas (contenido no autorizado), proceso de takedown y contraaviso. | Alta | RF12 |
| **RF23** | U | Descarga de pistas/álbum tras compra (si está permitido), con marcado/huella en archivo. | Media | RF9, RF16 |
| **RF24** | U | Notificaciones (email/in-app) por lanzamientos de artistas seguidos, compras, mensajes del sistema. | Media | RF13 |
| **RF25** | U | Multimoneda (visualización de precios y conversión informativa). | Media | RF16 |
| **RF26** | U | Localización/i18n (ES/EN al menos) para interfaz y metadatos clave. | Media | — |
| **RF27** | A/D | Programación de lanzamientos (fecha/hora), publicación/borrador, visibilidad por regiones. | Media | RF5 |
| **RF28** | A/D | Transcodificación automática a bitrates/calidades web y generación de previews. | Alta | RF5 |
| **RF29** | U/A/D | Centro de ayuda y soporte (FAQ, tickets). | Media | RF2 |
| **RF30** | ADM | Panel de observabilidad (métricas de uso, colas de transcodificación, errores). | Media | RF28 |
| **RF31** | U | Políticas de privacidad y cookies: consentimiento, preferencias y retirada del consentimiento. | Alta | — |
| **RF32** | U | Derechos RGPD: descarga de datos personales, rectificación y solicitud de borrado. | Alta | RF11 |
| **RF33** | A/D | Gestión de eventos (opcional): anunciar conciertos con enlace externo. | Baja | RF3 ∨ RF4 |
| **RF34** | A/D | Cupones/promociones (códigos de descuento, caducidad, límites). | Media | RF16 |
| **RF35** | U | Historial de escuchas y compras exportable (CSV/PDF). | Media | RF6, RF9 |
| **RF36** | ADM | Gestión de roles y permisos (U, A, D, ADM) y asignación de artistas a discográficas. | Alta | RF1 |

> **Nota:** “∨” indica “o”. Ejemplo: RF3 ∨ RF4 significa “requiere perfil de artista o discográfica”.

---

## 🧱 Requisitos No Funcionales (RNF)

| **Código** | **Descripción** | **Prioridad** | **Dependencias** |
|-------------|------------------|----------------|------------------|
| **RNF1** | Multiplataforma: responsive web y PWA (progresiva) cuando sea posible. | Alta | — |
| **RNF2** | Rendimiento: inicio < 2 s en 4G razonable; streaming empieza < 5 s. | Alta | RF6 |
| **RNF3** | Seguridad: OAuth 2.0/OIDC, contraseñas hasheadas, TLS, CSP, protección contra CSRF/XSS. | Alta | RF1 |
| **RNF4** | Cumplimiento: RGPD (consentimiento, minimización), términos/privacidad accesibles. | Alta | RF31, RF32 |
| **RNF5** | Escalabilidad horizontal para streaming y transcodificación (uso de colas). | Alta | RF28 |
| **RNF6** | Disponibilidad ≥ 95% mensual (MVP); camino a ≥ 99% en producción. | Alta | — |
| **RNF7** | Observabilidad: logs estructurados, métricas y trazas; alertas ante errores críticos. | Media | RF30 |
| **RNF8** | CDN para servir audio/imágenes; caché para catálogos/portadas. | Alta | RF6 |
| **RNF9** | Límites: tamaño máx. por archivo (p.ej. 200 MB), formatos permitidos, control de tasa (rate limiting). | Alta | RF5 |
| **RNF10** | Transcodificación offline/asincrónica con reintentos y notificación al completar. | Alta | RF28 |
| **RNF11** | Antifraude en pagos (3DS2, límites por usuario, monitoreo de chargebacks). | Alta | RF9 |
| **RNF12** | Facturación: impuestos (IVA) correctos según país; factura descargable (PDF). | Alta | RF19 |
| **RNF13** | Protección de contenido: streaming con token temporal, descargas marcadas (watermark/ID). | Alta | RF23 |
| **RNF14** | Accesibilidad WCAG 2.1 AA para reproductor y navegación. | Media | RF6 |
| **RNF15** | i18n/l10n para UI y metadatos básicos; detección de locale. | Media | RF26 |
| **RNF16** | Backups diarios y política de retención; restauración verificada. | Alta | — |
| **RNF17** | Política de datos: borrado seguro y anonimización al cerrar cuenta. | Alta | RF32 |
| **RNF18** | Integraciones: pasarela de pago con webhooks firmados y reintentos. | Media | RF9, RF20 |
| **RNF19** | Privacidad de menores: etiquetas “contenido explícito” y filtros parentales básicos. | Media | RF17 |
| **RNF20** | Trazabilidad: auditoría de acciones clave (subidas, cambios de precio, borrados). | Alta | RF16, RF36 |

---

## 🔗 Relaciones entre requisitos

La lógica de dependencias entre los requisitos puede verse como una cadena que va **desde el registro del usuario hasta el consumo, la monetización y la administración**.

### 1. Identidad y cuentas
- **RF1 (Registro)** es la base de todo → necesario para **RF2 (Inicio de sesión)**.  
- **RF2 (Inicio de sesión)** es requisito previo para todas las funcionalidades que requieren usuario autenticado (**RF3–RF4 perfiles, RF9 compras, RF11 gestión de cuenta, RF13 seguir artistas, RF15 comentarios, etc.**).  

### 2. Perfiles y catálogo
- **RF3 (Perfil de artista)** o **RF4 (Perfil de discográfica)** son necesarios para **RF5 (Subida de música)**.  
- **RF5 (Subida de música)** alimenta a muchas otras funciones:
  - RF6 (Streaming)  
  - RF7 (Exploración)  
  - RF15 (Comentarios)  
  - RF16 (Gestión de precios)  
  - RF17 (Gestión de catálogo)  
  - RF27 (Programación de lanzamientos)  
  - RF28 (Transcodificación)  

### 3. Consumo
- **RF6 (Streaming)** y **RF7 (Exploración)** dependen de que exista música subida (**RF5**).  
- **RF8 (Recomendaciones)** depende de **RF6 (Streaming)** y de que el usuario esté autenticado (**RF2**).  
- **RF14 (Listas/colecciones)** dependen de que haya música reproducible (**RF6**).  

### 4. Comercio y monetización
- **RF16 (Gestión de precios)** depende de **RF5 (Subida)** y es requisito previo para:
  - RF9 (Compras y apoyos)  
  - RF19 (Checkout/factura)  
  - RF21 (Split de ingresos)  
  - RF34 (Cupones/promociones)  
- **RF9 (Compras)** requiere usuario autenticado (**RF2**) y que existan obras con precio definido (**RF16**).  
- **RF19 (Checkout)** depende de **RF9 (Compras)**.  
- **RF20 (Pagos a artistas/labels)** depende de **RF9 (Compras)**.  
- **RF21 (Split ingresos)** depende de **RF16 (Precios)** y **RF20 (Pagos)**.  
- **RF23 (Descarga)** depende de **RF9 (Compra)** y de que el artista haya definido disponibilidad (**RF16**).  
- **RF25 (Multimoneda)** depende de **RF16 (Precios)**.  

### 5. Estadísticas y notificaciones
- **RF10 (Estadísticas)** depende de **RF6 (Streaming)** y **RF9 (Compras)**.  
- **RF13 (Seguir artistas)** depende de **RF3 (Perfil de artista)**.  
- **RF24 (Notificaciones)** depende de **RF13 (Seguir)** y de eventos como nuevos lanzamientos (**RF27**) o compras (**RF9**).  
- **RF35 (Historial de escuchas y compras)** depende de **RF6 (Streaming)** y **RF9 (Compras)**.  

### 6. Administración y cumplimiento
- **RF12 (Moderación)** depende de usuarios autenticados (**RF2**) y de que exista contenido (**RF5**).  
- **RF22 (Disputas/Takedown)** depende de **RF12 (Moderación)**.  
- **RF30 (Panel de observabilidad)** depende de datos de **RF28 (Transcodificación)**.  
- **RF36 (Roles y permisos)** depende de **RF1 (Registro)**.  
- **RF31 (Políticas de privacidad)** y **RF32 (Derechos RGPD)** están ligados a **RF11 (Gestión de cuenta)**.  
---

## 🧩 Granularidad de Requisitos

En un proyecto ágil como este, los requisitos funcionales definidos (RF) se descomponen en **historias de usuario (HU)** más pequeñas y manejables. Estas historias permiten que cada sprint entregue un incremento funcional claro, medible y con valor para el usuario final.

Cada HU debe cumplir con las propiedades **INVEST**:

- **Independiente** (no depende directamente de otras para completarse).  
- **Negociable** (puede ajustarse en alcance).  
- **Valiosa** (aporta valor a un actor del sistema).  
- **Estimable** (puede planificarse).  
- **Small (Pequeña)** (realizable en un sprint).  
- **Testable** (validable con criterios de aceptación).  

---

### 🧮 Ejemplo de descomposición de requisitos

#### RF1 y RF2 – Registro e inicio de sesión
- **HU1.1:** Como usuario quiero registrarme con mi correo y contraseña para acceder a la plataforma.  
- **HU1.2:** Como usuario quiero poder iniciar sesión para usar mis funciones personalizadas.  
- **HU1.3:** Como usuario quiero poder cerrar sesión para mantener mi cuenta segura.  
- **HU1.4:** Como usuario quiero recuperar mi contraseña mediante correo electrónico para no perder acceso a mi cuenta.  

#### RF5 – Subida de música
- **HU5.1:** Como artista quiero subir una canción en formato mp3 para compartirla con mis seguidores.  
- **HU5.2:** Como artista quiero añadir portada, título, género y año a mi canción para que los usuarios puedan identificarla.  
- **HU5.3:** Como artista quiero subir un álbum completo con varias canciones para venderlo de forma conjunta.  
- **HU5.4:** Como discográfica quiero asociar canciones a diferentes artistas de mi catálogo para gestionarlas en un mismo perfil.  

#### RF6 – Reproducción en streaming
- **HU6.1:** Como usuario quiero escuchar una canción completa en streaming para disfrutar de la música.  
- **HU6.2:** Como usuario quiero escuchar una muestra (preview) de canciones de pago antes de comprarlas.  
- **HU6.3:** Como usuario quiero pausar, adelantar o retroceder en la reproducción para tener control sobre lo que escucho.  

#### RF9 y RF19 – Compras y checkout
- **HU9.1:** Como usuario quiero añadir un álbum al carrito para poder comprarlo después.  
- **HU9.2:** Como usuario quiero ver el precio y los impuestos aplicados en el carrito para conocer el coste real.  
- **HU9.3:** Como usuario quiero descargar mi factura en PDF después de la compra para tener un comprobante.  

#### RF10 – Estadísticas
- **HU10.1:** Como artista quiero ver cuántas reproducciones tiene cada canción para conocer su popularidad.  
- **HU10.2:** Como artista quiero consultar el número de ventas de mis álbumes para analizar mis ingresos.  
- **HU10.3:** Como discográfica quiero ver estadísticas agregadas de todos mis artistas para gestionar mejor mi catálogo.  

#### RF13 y RF24 – Seguimiento y notificaciones
- **HU13.1:** Como usuario quiero seguir a un artista para recibir novedades de sus lanzamientos.  
- **HU24.1:** Como usuario quiero recibir una notificación cuando un artista al que sigo publique un nuevo álbum.  
- **HU24.2:** Como usuario quiero recibir confirmación de mis compras mediante correo electrónico.  

#### RF15 – Comentarios y valoraciones
- **HU15.1:** Como usuario quiero comentar en un álbum para expresar mi opinión.  
- **HU15.2:** Como usuario quiero valorar una canción con estrellas para reflejar mi nivel de satisfacción.  
- **HU15.3:** Como usuario quiero poder denunciar un comentario abusivo para mantener un entorno sano.  