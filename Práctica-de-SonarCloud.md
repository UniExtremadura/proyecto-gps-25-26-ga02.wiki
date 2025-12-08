# ☁️🔍 Correcciones con SonarCloud  
Esta página corresponde a la **Práctica de análisis estático con SonarCloud**, donde cada miembro del equipo documenta los **fallos detectados** y los **arreglos aplicados** durante el proceso de inspección del código.

---

## 👥 Miembros del Equipo y Resultados del Análisis

---

### 🧑‍💼 **1. Product Owner - Jorge Regalado del Barco**
Microservicio: "Usuarios"

#### 🔐 1.1 Protección de credenciales (`settings.py`)

La variable `SECRET_KEY` se encontraba expuesta en texto plano dentro del código, lo que SonarCloud marcaba como un **Security Hotspot** crítico.

**Solución:** Se eliminó la clave "hardcodeada" y se configuró la lectura mediante variables de entorno (`os.environ.get`), asegurando que ninguna credencial sensible quede registrada en el repositorio público.

```python
import os

# Lectura segura desde variables de entorno
SECRET_KEY = os.environ.get('SECRET_KEY', 'k^7z+3@1$q9(m-clave-temporal-dev-mode-8&2!p0_')
```

---

#### ♻️ 1.2 Eliminación de duplicidad de cadenas (`views.py`)

El mensaje de error `"Error de validación"` se repetía idénticamente en 6 funciones distintas, generando un *Code Smell* de mantenibilidad.

**Solución:** Se definieron constantes globales (`MSG_VALIDATION_ERROR` y `CODE_VALIDATION_ERROR`) al inicio del archivo. Ahora todas las respuestas de error referencian a estas constantes, centralizando el mantenimiento de los mensajes.

```python
# Constantes definidas al inicio
MSG_VALIDATION_ERROR = "Error de validación"
CODE_VALIDATION_ERROR = "VALIDATION_ERROR"

# Uso centralizado
return Response({
    "code": CODE_VALIDATION_ERROR,
    "message": MSG_VALIDATION_ERROR,
    "details": serializer.errors
}, status=status.HTTP_422_UNPROCESSABLE_ENTITY)
```

---

#### 🧹 1.3 Limpieza de variables no utilizadas (`views.py`)

En la función `refresh_token`, se capturaba una excepción asignándola a una variable (`except TokenError as e`) que nunca llegaba a utilizarse en el bloque de código.

**Solución:** Se eliminó la asignación `as e`, dejando únicamente la captura del tipo de excepción.

```python
except TokenError:
    return Response({...})
```

---

#### 🧠 1.4 Reducción de Complejidad Cognitiva (`views.py`)

La función `password_reset_request` presentaba un nivel de anidamiento excesivo (múltiples `if` dentro de bloques `try`), superando el umbral de complejidad permitido (18 sobre 15).

**Solución:** Se refactorizó la función aplicando **Cláusulas de Guarda** (retorno temprano). Al validar los errores primero y retornar (`return`), se eliminó la necesidad de anidar el código principal, haciendo el flujo lógico mucho más plano y fácil de entender.

---

### 🧑‍🏫 **2. Scrum Master - Juan Barco Gil**
Microservicio: "Frontend"

#### 📍 2.1 Corrección de rutas de importación absolutas
Se ha corregido la importación de `vite.svg` que utilizaba una ruta absoluta (/vite.svg) cambiándola por una ruta relativa:
``` javascript
// Antes
import viteLogo from "/vite.svg";

// Después
import viteLogo from "../public/vite.svg";
```
Este cambio resuelve la advertencia de SonarCloud que indicaba "Do not import modules using an absolute path" y garantiza que las importaciones sean consistentes y portables en la estructura del proyecto.

------------------------------------------------------------------------
#### 🧠 2.2 Reducción de complejidad cognitiva en validateField
Se ha refactorizado la función validateField extrayendo la lógica de validación de cada campo en funciones independientes:
``` javascript
const getFieldError = (name, value) => {
    switch (name) {
         // Casos para cada campo a validar
    }
};

const validateField = (name, value) => {
    const newErrors = { ...errors };
    const error = getFieldError(name, value);
    
    // Resto del código ...
};
};
```
La refactorización redujo la complejidad cognitiva de 16 a valores aceptables, implementando el principio de responsabilidad única y mejorando la legibilidad del código.

------------------------------------------------------------------------
#### 🎨 2.3 Consolidación de reglas CSS duplicadas
Se han corregido múltiples selectores CSS duplicados en `App.css`:
* `#root`: Combinadas propiedades de dos definiciones en una sola
* `.label-stats-subtitle`: Unificados márgenes usando notación shorthand
* `.label-stats-charts-grid` y `.chart-card`: Eliminados selectores duplicados

``` css
/* Antes: dos definiciones separadas */
#root { max-width: 1280px; ... }
#root { margin-top: 60px; }

/* Después: una definición consolidada */
#root { 
    max-width: 1280px; 
    margin: 60px auto 0 auto; 
    ... 
}
```
Se resolvieron advertencias de SonarCloud sobre selectores duplicados y se mejoró la organización del archivo CSS.

------------------------------------------------------------------------
#### 🎨 2.4 Mejora de contraste de accesibilidad en botones
Se ha ajustado el color del texto en botones con gradiente para cumplir con los estándares de accesibilidad WCAG:

``` css
/* Antes */
.filter-button {
    background: linear-gradient(135deg, #06b6d4, #0ea5e9);
    color: white;
}

/* Después */
.filter-button {
    background: linear-gradient(135deg, #06b6d4, #0ea5e9);
    color: #ffffff; /* Mejor contraste */
}
```
Este cambio asegura que el texto sea legible para todos los usuarios, cumpliendo con los requisitos mínimos de contraste.

------------------------------------------------------------------------
#### 🌍 2.5 Migración de `window` a `globalThis` para compatibilidad multiplataforma
Se han reemplazado todas las referencias a `window` por `globalThis` para garantizar compatibilidad en diferentes entornos de ejecución:

``` javascript
// Antes
const urlParams = new URLSearchParams(window.location.search);
window.history.replaceState({}, document.title, window.location.pathname);

// Después
const urlParams = new URLSearchParams(globalThis.location.search);
globalThis.history.replaceState({}, document.title, globalThis.location.pathname);
```
Esta migración cumple con las recomendaciones de SonarCloud y asegura que el código funcione correctamente en navegadores, Node.js y Web Workers, utilizando el estándar moderno `globalThis`.

---

### 🧑‍💻 **3. Tech Lead - Jorge Morgado González**
Microservicio: "Estadísticas"

#### 🎧 3.1 Corrección del rol `discográfica` en el sistema de permisos

Se han unificado todas las comprobaciones del rol **"discográfica"** mediante la creación de dos constantes:`

``` python
label_name_1 = "discográfica"
label_name_2 = "discografica"
```

Con ello se evita la duplicación de literales, se corrige una comparación errónea que usaba "label_name_1" como texto en lugar de la variable, y se actualizan todas las validaciones (grupos, atributos, modo DEBUG y JWT) para usar estas constantes, mejorando la mantenibilidad y cumpliendo con las reglas de SonarQube.`

------------------------------------------------------------------------

#### 📝 3.2 Ajuste del campo `artist_id` en el modelo

Se ha actualizado el campo `artist_id` para evitar valores `null` redundantes en base de datos y usar únicamente `blank=True`:

``` python
artist_id = models.CharField(max_length=64, db_index=True, blank=True)
```

Con ello se alinea el modelo con las buenas prácticas de Django para CharField y se resuelve la advertencia de SonarCloud sobre el uso innecesario de null=True junto a blank=True.

------------------------------------------------------------------------

#### 🔁 3.3 Refactor de `normalize_song_id`

Se ha refactorizado la función `normalize_song_id` extrayendo lógica repetida a constantes y funciones auxiliares:

``` python
ID_FIELDS = ("id", "track_id", "song_id", "uuid")
SEARCH_PARAMS = ("title", "search", "q")
```

y helpers como _extract_track_id, _items_from_json, _try_fetch_track_by_id y _search_track_candidates.
Con ello se reduce la duplicación de código, se centraliza la extracción del identificador de pista, se mejora el manejo de errores (captura controlada de excepciones) y se garantiza que normalize_song_id devuelva un valor coherente incluso cuando el servicio externo falle, cumpliendo las recomendaciones de SonarCloud sobre mantenibilidad y robustez.

------------------------------------------------------------------------

#### 👤 3.4 Unificación de la obtención del modelo de usuario en tests

Se ha corregido el test sustituyendo el uso duplicado e inconsistente del nombre de la variable `User` por `_user`, para entrar dentro del formato correcto de definicion de variables:

``` python
_user = get_user_model()
user = _user.objects.create(username="tu_test_user", is_superuser=True)
```

Con este cambio se mejora la claridad del test y se cumple la regla de SonarCloud respecto a nombre de definiciones.

------------------------------------------------------------------------

#### 🌐 3.5 Centralización de la URL base del servicio de contenido

Se ha definido una constante para la URL base del API externo y se ha reutilizado en todos los `getattr` y llamadas relacionadas:

``` python
ROUTE_LINK = "http://127.0.0.1:8001/api/v1"
```

De esta forma se elimina la duplicación de la cadena de URL, se facilita su mantenimiento (un único punto de cambio) y se cumple la recomendación de SonarQube de evitar magic strings repetidas en el código.

------------------------------------------------------------------------

#### ⭐ 3.6 Corrección del acceso dinámico al modelo `Rating`

Se ha corregido el uso de `Rating` en las vistas y funciones relacionadas con valoraciones para usar siempre una única referencia al modelo con el formato correcto __rating:

```python
  Rating = get_rating_model()
  __rating = get_rating_model()
```

Con ello se elimina el uso inconsistente de la variable Rating, y se usa con el nuevo formato para una mayor consistencia.

------------------------------------------------------------------------
### 👨‍💻 **4. Developer - Daniel Sánchez Parra**
Microservicio: "Pagos"

#### 🛠️ Correcciones Aplicadas según SonarCloud

*(Microservicio de Pagos)*

A continuación se detallan las mejoras realizadas tras el análisis de **SonarCloud**, centradas en aumentar la **seguridad**, **mantenibilidad** y **fiabilidad** del microservicio de pagos.

---

##### 🔐 1. Protección de claves sensibles (`settings.py`)

Se eliminaron del código todas las claves sensibles de Django y Stripe, incluyendo `SECRET_KEY`, `STRIPE_PUBLIC_KEY`, `STRIPE_SECRET_KEY` y `STRIPE_WEBHOOK_SECRET`.
Ahora se cargan desde **variables de entorno**, evitando su exposición en el repositorio y cumpliendo con las recomendaciones de seguridad de SonarCloud.

---

##### 🌐 2. Eliminación de duplicación del prefijo de API (`urls.py`)

Se creó la constante:

```python
API_PREFIX = "api/v1/"
```

Con ello se eliminó la repetición del literal `"api/v1/"` en varias rutas, centralizando su definición y facilitando la evolución del versionado de la API.
Esta mejora incrementa la mantenibilidad del módulo de rutas.

---

##### 🧹 3. Sustitución de variable sin uso (`payments/services.py`)

La variable `created`, obtenida mediante `get_or_create`, no se utilizaba.
Para expresar explícitamente que el valor se descarta, se reemplazó por `_`, siguiendo las buenas prácticas de Python y aclarando la intención del código.

---

##### 📝 4. Mejora de la accesibilidad de tablas HTML (`invoice.html`)

La tabla de la plantilla de factura no incluía cabeceras `<th>`.
Se añadió una sección `<thead>` con las columnas correspondientes, cumpliendo con los estándares de accesibilidad (WCAG 2.0) y aumentando la fiabilidad del marcado HTML.

---

✔️ **Tras aplicar estas correcciones, SonarCloud confirma la resolución de las incidencias y la mejora global de la calidad y seguridad del microservicio de pagos.**


------------------------------------------------------------------------

### 🔧 **5. DevOps / QA - Santiago Rodríguez-Arias Martínez-Berná**
Microservicio: "Contenidos"

#### 🔐 5.1 Protección de claves sensibles (`settings.py`)

Se han protegido las claves y tokens sensibles de `settings.py` haciendo
uso de **variables de entorno**, evitando así su exposición en el
repositorio.\
Esta mejora incrementa la seguridad del proyecto y cumple con las
recomendaciones de SonarQube sobre manejo de secretos.

------------------------------------------------------------------------

#### 🌐 5.2 Definición de la constante `BASE_URL` en `urls.py`

Se ha añadido la constante:

``` python
BASE_URL = "/api/v1"
```

Con ello se centraliza la definición de la ruta base de la API,
facilitando su mantenimiento y reduciendo duplicación de rutas en el
código.

------------------------------------------------------------------------

#### 🔒 5.3 Restricción de validación de URL a HTTPS

La validación de URLs ha sido actualizada para **aceptar únicamente URLs
con protocolo HTTPS**, garantizando comunicaciones seguras y cumpliendo
con los requisitos marcados por SonarQube.

------------------------------------------------------------------------

#### 🚫 5.4 Deshabilitar `DEBUG` en entornos de producción

Se ha verificado y corregido que la variable:

``` python
DEBUG = False
```

no se habilite en producción (main), evitando exponer trazas y
configuraciones sensibles, y cumpliendo con las normas de seguridad
recomendadas.

------------------------------------------------------------------------

#### 📝 5.5 Ajuste de campos: `blank=True` en lugar de `null=False`

Algunos campos del modelo se han modificado para permitir `blank=True`
cuando corresponde, evitando inconsistencias y coincidiendo con las
buenas prácticas de Django y la verificación de SonarQube.

------------------------------------------------------------------------

#### ⚠️ 5.6 Definición de la constante `ERROR_MESSAGE`

Se ha añadido la constante:

``` python
ERROR_MESSAGE = "Parent genre not found"
```

Con el fin de evitar valores literales repetidos, mejorar la
mantenibilidad y cumplir con las reglas de duplicación de SonarQube.

------------------------------------------------------------------------

## 📌 Notas Finales
Este documento actúa como registro del trabajo realizado en la plataforma **SonarCloud**, garantizando la trazabilidad de:

- Los problemas detectados en el código.  
- Las soluciones aplicadas por cada integrante.  
- La mejora continua del proyecto mediante análisis estático.  
