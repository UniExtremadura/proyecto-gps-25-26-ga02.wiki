## ⏱️ Importancia del Cálculo de Esfuerzo
En la planificación de proyectos software, uno de los aspectos fundamentales es conocer la **capacidad real del equipo**. La capacidad se entiende como el esfuerzo efectivo en horas-hombre que los miembros del equipo pueden dedicar al desarrollo del proyecto durante un periodo de tiempo determinado (normalmente un sprint).

Este cálculo es esencial porque:

- 📋 Permite comprobar si los requisitos priorizados caben en un sprint o es necesario repartirlos en varias iteraciones.
- ⚠️ Ayuda a evitar la sobrecarga de trabajo y a estimar plazos realistas.
- 💰 Sirve de base para calcular el coste total del proyecto, al relacionar esfuerzo con horas facturables o coste salarial.

## 📐 Metodología de Cálculo
Para calcular el esfuerzo, se siguen los siguientes pasos (basado en la guía de planificación vista en clase):

1. 🕒 Definir las horas teóricas disponibles de cada miembro del equipo por día (habitualmente 6–8 horas).
2. ➖ Restar las horas no dedicadas al proyecto, tales como:
   - Tiempo asignado a otros proyectos.
   - Tiempo personal o de descanso.
   - Reuniones de gestión y coordinación.
3. 📊 Obtener las horas-esfuerzo reales por persona y por día.
4. ➕ Sumar las horas de todo el equipo para conocer la capacidad diaria total.
5. ✖️ Multiplicar por los días de duración del sprint para calcular el esfuerzo del sprint.

## 👥 Capacidad del Equipo
En este proyecto contamos con un equipo de 5 roles bien definidos:

- 🎯 Product Owner: Jorge Regalado del Barco
- 💻 Tech Lead: Jorge Morgado
- 🔧 DevOps/QA: Santiago Rodríguez-Arias
- 📋 Scrum Master: Juan Barco Gil
- 👨‍💻 Developer: Daniel Sánchez

## 📊 Disponibilidad del Equipo

| Rol/Persona | Horas teóricas/día | Otros proyectos | Tiempo personal | Gestión | Horas-esfuerzo disponibles/día |
|-------------|-------------------|----------------|----------------|---------|-------------------------------|
| Product Owner | 8 | 2 | 1 | 2 | 3 |
| Tech Lead | 8 | 2 | 1 | 1 | 4 |
| DevOps/QA | 8 | 1,5 | 1 | 0,5 | 5 |
| Scrum Master | 8 | 2 | 1 | 1 | 4 |
| Developer | 8 | 1 | 0,5 | 0,5 | 6 |
| **Total/día** | **40** | **8,5** | **4,5** | **5** | **22** |

## 🗓️ Cálculo del Esfuerzo por Sprint
Si consideramos un sprint de 6 días hábiles:

\[ \text{Capacidad total del equipo} = 22h / día \times 6 días = 132h / sprint \]

Por tanto, el equipo puede dedicar aproximadamente **132 horas de esfuerzo efectivo por sprint.**