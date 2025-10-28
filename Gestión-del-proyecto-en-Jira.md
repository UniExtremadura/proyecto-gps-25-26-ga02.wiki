## Organización

Para el desarrollo de esta práctica se ha optado por una **planificación minuciosa** que garantice un uso óptimo del tiempo y una correcta coordinación entre los integrantes del grupo. La herramienta seleccionada para la gestión del trabajo ha sido **Jira**, ya que permite estructurar las tareas, realizar un seguimiento preciso del progreso y detectar posibles incidencias de forma centralizada. Gracias a esta estructura, se facilita la comunicación entre los miembros del equipo y se mejora la trazabilidad de cada avance dentro del proyecto.

---

## Metodología

El proyecto se ha llevado a cabo siguiendo la metodología **SCRUM**, con un enfoque iterativo e incremental. El trabajo se ha dividido en **tres sprints**, cada uno enfocado en un conjunto concreto de funcionalidades o requisitos del sistema. Cada sprint contiene varias **Historias de Usuario**, agrupadas bajo **Tareas Épicas**, lo que permite mantener una visión jerárquica y ordenada del desarrollo.  

Esta estructura posibilita trabajar de forma ágil, priorizando la entrega continua de valor y la revisión constante del producto. Además, se han definido roles y responsabilidades claras para asegurar que cada fase avance de manera fluida y coordinada con el resto del equipo.

---

## Creación de Tareas Épicas e Historias de Usuario

Cada sprint incluye su propio conjunto de **Tareas Épicas** y **Historias de Usuario**. Antes de crear una nueva Tarea Épica, se revisa el listado existente para evitar duplicidades y garantizar la coherencia entre las distintas funcionalidades del sistema. De igual forma, las Historias de Usuario se asocian a su **Sprint** y **Tarea Épica** correspondiente, manteniendo la relación entre objetivos generales y acciones específicas.  

---

## Historias de Usuario y Tareas Épicas

A continuación, se presenta la relación entre las **Tareas Épicas** definidas en el proyecto y las **Historias de Usuario** asociadas a cada una.  
Cada historia representa una funcionalidad específica que contribuye al cumplimiento de los objetivos del sistema, tanto para usuarios como para artistas y discográficas. 

Cada una de estas historias de usuario, cuentan con sus respectivas subtareas asignadas, divididas con las etiquetas "Frontend" y "Backend". Cabe destacar que a pesar de no utilizar una metodología UP (Unified Process), se han utilizado elementos de tipo "subtarea" para la representación en JIRA, para indicar las tareas asociadas a cada una de las historias de usuario, aportando una jerarquía para facilitar su comprensión.

---

### 🎫 Épica: Registro e Inicio de Sesión
- Como usuario quiero registrarme con mi correo y contraseña para acceder a la plataforma.  
- Como usuario quiero poder iniciar sesión para usar mis funciones personalizadas.  
- Como usuario quiero poder cerrar sesión para mantener mi cuenta segura.  
- Como usuario quiero recuperar mi contraseña mediante correo electrónico para no perder acceso a mi cuenta.  

---

### 🎵 Épica: Subida de Música
- Como artista quiero subir una canción en formato MP3 para compartirla con mis seguidores.  
- Como artista quiero añadir portada, título, género y año a mi canción para que los usuarios puedan identificarla fácilmente.  
- Como artista quiero subir un álbum completo con varias canciones para venderlo de forma conjunta.  
- Como discográfica quiero asociar canciones a diferentes artistas de mi catálogo para gestionarlas desde un mismo perfil.  

---

### 🎧 Épica: Reproducción en Streaming
- Como usuario quiero escuchar una canción completa en streaming para disfrutar de la música.  
- Como usuario quiero escuchar una muestra (preview) de canciones de pago antes de comprarlas.  
- Como usuario quiero pausar, adelantar o retroceder en la reproducción para tener control sobre lo que escucho.  

---

### 💳 Épica: Compras y Checkout
- Como usuario quiero añadir un álbum al carrito para poder comprarlo después.  
- Como usuario quiero ver el precio y los impuestos aplicados en el carrito para conocer el coste real.  
- Como usuario quiero descargar mi factura en PDF después de la compra para tener un comprobante.  

---

### 📊 Épica: Estadísticas
- Como artista quiero ver cuántas reproducciones tiene cada canción para conocer su popularidad.  
- Como artista quiero consultar el número de ventas de mis álbumes para analizar mis ingresos.  
- Como discográfica quiero ver estadísticas agregadas de todos mis artistas para gestionar mejor mi catálogo.  

---

### 🔔 Épica: Seguimiento y Notificaciones
- Como usuario quiero seguir a un artista para recibir novedades de sus lanzamientos.  
- Como usuario quiero recibir una notificación cuando un artista al que sigo publique un nuevo álbum.  
- Como usuario quiero recibir confirmación de mis compras mediante correo electrónico.  

---

### 💬 Épica: Comentarios y Valoraciones
- Como usuario quiero comentar en un álbum para expresar mi opinión.  
- Como usuario quiero valorar una canción con estrellas para reflejar mi nivel de satisfacción.  
- Como usuario quiero poder denunciar un comentario abusivo para mantener un entorno sano.  

## 🗂️ Gestión de Sprints

La planificación del desarrollo se ha dividido en tres sprints principales, cada uno enfocado en un conjunto concreto de funcionalidades del sistema.  
A continuación, se detallan los sprints con sus fechas, objetivos y tareas incluidas.

### 👥 Identificación de Miembros en Jira

Para facilitar la lectura y el seguimiento de las tareas dentro de Jira, cada miembro del equipo está representado mediante un icono con sus iniciales y un color distintivo.  
La siguiente tabla muestra la correspondencia entre los miembros y sus identificadores visuales en el tablero de trabajo.

| Nombre completo            | Iniciales | Color del icono |
|----------------------------|------------|------------------|
| **Santiago Rodríguez-Arias** | SR         | 🟣 Morado        
| **Jorge Morgado**            | JG         | 🟡 Amarillo      
| **Juan Barco**               | JG         | 🟢 Verde         
| **Jorge Regalado**           | JB         | 🟠 Naranja      
| **Daniel Sánchez**           | DP         | 🟣 Morado      

🔁 Sprints
---
Para cada uno de los sprints, definimos al inicio y al final un conjunto de tareas generales de gestión de sprint.
Para cada inicio del sprint se realizan las tareas Sprint Grooming y Sprint Planning, mientras que al final de cada uno se realizan los Sprint Review y Sprint Retrospective. Estas tareas las realizará el Scrum Master de nuestro equipo, Juan Barco, aunque como con el resto de tareas, el resto de miembros pueden llevarlas a cabo. 

### 🌀 Sprint 1: MVP Funcional
**Código:** [SP1]  
**Duración:** Del 29 de octubre al 4 de noviembre  
**Número de actividades:** 15  

**Descripción:**  
Construir la base del sistema (registro, inicio de sesión, perfiles, subida de música, etc.).

**Historias de usuario:**  
<img alt="image" src="https://github.com/user-attachments/assets/4a49894f-1ade-4e00-80c0-fffa7179b76a" />

---

### 💰 Sprint 2: Monetización y Engagement
**Código:** [SP2]  
**Duración:** Del 5 al 11 de noviembre  
**Número de actividades:** 12  

**Descripción:**  
Añadir funcionalidades de monetización, de exploración y para ver el engagement.

**Historias de usuario:** 
<img alt="image" src="https://github.com/user-attachments/assets/b9fa4c6d-69b1-4eea-85bf-898de9dfae7a" />

---

### 🚀 Sprint 3: Escalado y Pulido
**Código:** [SP3]  
**Duración:** Del 12 al 18 de noviembre  
**Número de actividades:** 8 

**Descripción:**  
Añadir funcionalidades que no forman parte de la base funcional del sistema, pero que completan y refinan su comportamiento.
 
**Historias de usuario:**  
<img alt="image" src="https://github.com/user-attachments/assets/381854f1-4ffd-4c01-b556-267c561bdf20" />


## 🕒 Cronograma

El **cronograma** es una herramienta de planificación que permite representar de manera visual y ordenada la distribución temporal de las actividades del proyecto.  
Su principal objetivo es facilitar el seguimiento del progreso, asegurando que las tareas se desarrollen dentro de los plazos establecidos y en el orden adecuado según sus dependencias.

En este proyecto, el cronograma se ha utilizado para coordinar los diferentes **sprints**, asignando fechas específicas a cada conjunto de tareas.  
Gracias a esta estructura, el equipo puede:
- Visualizar el avance de cada fase del desarrollo.  
- Identificar posibles retrasos o cuellos de botella.  
- Mantener una visión global del estado del proyecto en cualquier momento.  
- Verificar que las entregas cumplan con los objetivos marcados en la planificación inicial.

El cronograma, además, actúa como una guía de referencia durante las reuniones de seguimiento y revisión, ayudando a priorizar tareas y distribuir la carga de trabajo de forma equilibrada entre los miembros del equipo.

El cronograma resultante de la distribución de las tareas dadas se muestra tal que:
<img alt="ga02_gps25_2025-10-28_08 58pm" src="https://github.com/user-attachments/assets/ab5cdab8-bb48-4a20-9c87-2ebbe75c9ad0" />


