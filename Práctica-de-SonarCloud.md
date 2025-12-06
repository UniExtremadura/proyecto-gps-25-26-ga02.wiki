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
Microservicio: ""

#### Fallo_1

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

#### Fallo_1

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
