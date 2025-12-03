# ☁️🔍 Correcciones con SonarCloud  
Esta página corresponde a la **Práctica de análisis estático con SonarCloud**, donde cada miembro del equipo documenta los **fallos detectados** y los **arreglos aplicados** durante el proceso de inspección del código.

---

## 👥 Miembros del Equipo y Resultados del Análisis

---

### 🧑‍💼 **1. Product Owner - Jorge Regalado del Barco**
Microservicio: ""
- **❌ Fallos detectados:**  
  - *(Describe aquí los errores encontrados en su módulo / scripts / documentación automatizada si aplicara)*

- **✔️ Arreglos realizados:**  
  - *(Acciones correctivas aplicadas por este miembro)*

---

### 🧑‍🏫 **2. Scrum Master - Juan Barco Gil**
Microservicio: ""
- **❌ Fallos detectados:**  
  - *(Incidencias halladas en automatizaciones, scripts, documentación o configuraciones supervisadas)*

- **✔️ Arreglos realizados:**  
  - *(Prácticas corregidas, configuraciones ajustadas o mejoras en calidad)*

---

### 🧑‍💻 **3. Tech Lead - Jorge Morgado González**
Microservicio: "Estadísticas"
## 🎧 Corrección del rol `discográfica` en el sistema de permisos

Se han unificado todas las comprobaciones del rol **"discográfica"** mediante la creación de dos constantes:

```python
label_name_1 = "discográfica"
label_name_2 = "discografica"

Con ello se evita la duplicación de literales, se corrige una comparación errónea que usaba "label_name_1" como texto en lugar de la variable, y se actualizan todas las validaciones (grupos, atributos, modo DEBUG y JWT) para usar estas constantes, mejorando la mantenibilidad y cumpliendo con las reglas de SonarQube.

## 📝 Ajuste del campo `artist_id` en el modelo

Se ha actualizado el campo `artist_id` para evitar valores `null` redundantes en base de datos y usar únicamente `blank=True`:

```python
artist_id = models.CharField(max_length=64, db_index=True, blank=True)

Con ello se alinea el modelo con las buenas prácticas de Django para CharField y se resuelve la advertencia de SonarCloud sobre el uso innecesario de null=True junto a blank=True.

## 🔁 Refactor de `normalize_song_id`

Se ha refactorizado la función `normalize_song_id` extrayendo lógica repetida a constantes y funciones auxiliares:

```python
ID_FIELDS = ("id", "track_id", "song_id", "uuid")
SEARCH_PARAMS = ("title", "search", "q")

y helpers como _extract_track_id, _items_from_json, _try_fetch_track_by_id y _search_track_candidates.
Con ello se reduce la duplicación de código, se centraliza la extracción del identificador de pista, se mejora el manejo de errores (captura controlada de excepciones) y se garantiza que normalize_song_id devuelva un valor coherente incluso cuando el servicio externo falle, cumpliendo las recomendaciones de SonarCloud sobre mantenibilidad y robustez.

## 👤 Unificación de la obtención del modelo de usuario en tests

Se ha corregido el test sustituyendo el uso duplicado e inconsistente del nombre de la variable `User` por `_user`, para entrar dentro del formato correcto de definicion de variables:

```python
_user = get_user_model()
user = _user.objects.create(username="tu_test_user", is_superuser=True)

Con este cambio se mejora la claridad del test y se cumple la regla de SonarCloud respecto a nombre de definiciones.
---

## 🌐 Centralización de la URL base del servicio de contenido

Se ha definido una constante para la URL base del API externo y se ha reutilizado en todos los `getattr` y llamadas relacionadas:

```python
ROUTE_LINK = "http://127.0.0.1:8001/api/v1"

De esta forma se elimina la duplicación de la cadena de URL, se facilita su mantenimiento (un único punto de cambio) y se cumple la recomendación de SonarQube de evitar magic strings repetidas en el código.

### 👨‍💻 **4. Developer - Daniel Sánchez Parra**
Microservicio: "Pagos"
- **❌ Fallos detectados:**  
  - *(Errores en métodos, variables no usadas, complejidad ciclomática, bugs detectados por SonarCloud…)*

- **✔️ Arreglos realizados:**  
  - *(Funciones optimizadas, eliminación de variables, tratamiento de errores, mejoras de legibilidad…)*

---

### 🔧 **5. DevOps / QA - Santiago Rodríguez-Arias Martínez-Berná**
Microservicio: "Contenidos"
- **❌ Fallos detectados:**  
  - *(Problemas en pipeline, configuración de análisis, calidad del test coverage, warnings de seguridad…)*

- **✔️ Arreglos realizados:**  
  - *(Corrección CI/CD, actualización de reglas de calidad, ampliación de cobertura, ajustes en workflows…)*

---

## 📌 Notas Finales
Este documento actúa como registro del trabajo realizado en la plataforma **SonarCloud**, garantizando la trazabilidad de:

- Los problemas detectados en el código.  
- Las soluciones aplicadas por cada integrante.  
- La mejora continua del proyecto mediante análisis estático.  
