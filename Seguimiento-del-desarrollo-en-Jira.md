Conforme se ha ido desarrollando el proyecto de la asignatura ASEE, se ha utilizado Jira para dos propósitos principales:

*   **[Gestión del Proyecto](Gestión-del-proyecto-en-Jira)**.
*   **Seguimiento del Desarrollo**.

En este apartado nos centraremos en el **seguimiento del desarrollo**. Para ello, vamos a estructurar esta página en 3 partes, una para cada sprint.

Antes de entrar en detalle en cada sprint, hablaremos de una serie de cuestiones y herramientas que han servido de apoyo para esta tarea.

---

### Metodología y Herramientas de Apoyo

Durante las sesiones de laboratorio de la asignatura, aprovechábamos para realizar el *Sprint Planning* y el *Sprint Grooming*, así como la *Sprint Review* del sprint anterior y la *Sprint Retrospective*. Todas estas ceremonias eran supervisadas por el Scrum Master de nuestro grupo, tal y como se comentó en el apartado destinado a la gestión del proyecto en Jira.

Además, todos los viernes de cada sprint realizábamos una reunión de alrededor de 2 horas de duración. En ellas, poníamos en común dudas sobre cómo implementar cada uno de los microservicios, tomábamos decisiones conjuntas sobre implementación, diseño del frontend, etcétera.

#### Integración GitHub con Jira

Se ha hecho uso de la integración de GitHub con Jira, tal y como fue indicado por el profesorado de la asignatura. Gracias a esta integración, se puede realizar un seguimiento más detallado y profundo desde la interfaz de Jira.

Con ella, podemos visualizar:
*   El número de *commits* dedicados a las tareas.
*   Las ramas destinadas a cada historia de usuario.
*   Las mejoras de calidad de vida que proporciona el uso de **Smart Commits**, permitiendo registrar el tiempo dedicado a cada tarea junto a un comentario de forma orgánica durante la implementación técnica.

<img width="411" height="174" alt="image" src="https://github.com/user-attachments/assets/d45d97fd-fd3e-4e19-94c4-bbc3e59b9224" />
<br></br>
<img width="476" alt="image" src="https://github.com/user-attachments/assets/4384311e-719a-40d5-a353-6085f9062239" />
<br></br>
<img width="460" height="227" alt="image" src="https://github.com/user-attachments/assets/54a8b9f9-3e6e-4bb9-bd41-999a3c4f350a" />


#### Estrategia de Ramas y *Commits*

Por otro lado, las ramas de los repositorios siguen una nomenclatura específica y tienen un aspecto similar al siguiente:

<img width="396" height="242" alt="image" src="https://github.com/user-attachments/assets/23d17570-49ac-45a5-b75b-ccbb6de4fe57" />

Como se puede observar, se ha utilizado la estrategia de un *commit* por tarea y la opción `--no-ff` (no *fast-forwarding*) para los *merges*. Esto permite una vista en árbol del desarrollo, mucho más clara y comprensible.

Además de esto, se han protegido las ramas más sensibles: _**main**_ y _**develop**_.

### Protecciones de Ramas

#### **Protecciones en MAIN**
- **Prohibición de borrado**: se impide que se pueda borrar la rama, bajo ningún concepto.
- **Obligatorio el uso de *Pull Request* antes de hacer *merge***:
  - Vistos buenos necesarios: 1.
  - Invalidar aprobaciones anteriores si se hacen nuevos *commits* en la *Pull Request*, de esta forma se evita que se filtre a la rama código no revisado.
  - Es obligatorio que la última versión de la *Pull Request* esté aprobada, para así no permitir que la persona que hizo la petición apruebe su propio cambio.
  - Obligatorio resolver todos los comentarios antes de hacer *merge*, garantizando que no se ignore ninguna observación realizada.
- **Prohibido el uso de *push* forzados** con `--force`.

#### **Protecciones en DEVELOP**
- **Prohibición de borrado**: se impide que se pueda borrar la rama, bajo ningún concepto.
- **Obligatorio el uso de *Pull Request* antes de hacer *merge***:
  - Vistos buenos necesarios: 0.
  - Invalidar aprobaciones anteriores si se hacen nuevos *commits* en la *Pull Request*:  de esta forma se evita que se filtre a la rama código no revisado.
  - Obligatorio resolver todos los comentarios antes de hacer *merge*, garantizando que no se ignore ninguna observación realizada.
- **Prohibido el uso de *push* forzados** con `--force`.

Las reglas en **Develop son más laxas** que en *Main* al no ser una rama tan crítica. Se han establecido 0 vistos buenos necesarios para las *Pull Requests* de Develop debido a que el equipo es reducido y con limitaciones de tiempo, lo que hace inviable esperar revisiones cruzadas sistemáticamente. Por el mismo motivo, no se requiere que la persona que aprueba la petición sea diferente de quien la creó.

#### **Roles con Bypass**
Los usuarios con los siguientes roles no se verán afectados por estas restricciones:
- **Administrador de la organización.**

---

## Sprint 1

Para el primer sprint se ha generado el siguiente informe de trabajo completado:

<img width="1197" height="402" alt="image" src="https://github.com/user-attachments/assets/dc9310cc-fbc0-462a-b8c0-26c88c14ced4" />

Este sprint comenzó con buen pie, tal y como muestra la línea verde (trabajo completado) situada por encima de la línea gris (directriz o tasa de evolución ideal). Sin embargo, al cabo de 1 o 2 días, y por razones ajenas al control del grupo, el desarrollo se quedó estancado durante gran parte del sprint.

Al final del mismo se observa cómo, en cuanto se tuvo tiempo, se reanudó la implementación, pero el sprint llegó a su fin con una implementación muy inferior a lo esperado.

Por esta razón, se decidió en la *Sprint Retrospective* recolocar las actividades pendientes entre los dos sprints restantes, para intentar equilibrar la carga de trabajo.

## Sprint 2

Pasando al segundo sprint, obtenemos este informe:

<img width="1200" height="399" alt="image" src="https://github.com/user-attachments/assets/aec4a144-e741-47ba-8ad9-3f3d726f9cd6" />

De nuevo, se cometieron los mismos errores y la implementación se quedó muy corta respecto a lo esperado en este segundo sprint. La gráfica generada es prácticamente idéntica a la del primer sprint.

## Sprint 3

Por último, respecto al tercer sprint, tenemos el siguiente informe de trabajo realizado:

<img width="1282" height="428" alt="image" src="https://github.com/user-attachments/assets/c39591b9-efbf-4db1-af9e-58134da562f8" />


A lo largo de este sprint se pueden observar dos cosas:

*   La primera, que el desarrollo se mantuvo por debajo de lo esperado por la directriz generada por Jira.
*   La segunda, que el progreso fue mucho más notable respecto a los sprints anteriores, por lo que podemos concluir que hubo un aprendizaje de los errores pasados.

En vistas de una fecha límite de entrega de la aplicación muy temprana, en la asignatura ASEE se decidió, por consenso grupal de todos los miembros, posponer la entrega, resultando en 1 semana más para la implementación.

Debido a esta decisión, el desarrollo no se considera como fallido a fecha de redacción de este informe.

## Informe de flujo acumulado
El diagrama de flujo acumulado es tal que así:

<img width="1634" height="478" alt="image" src="https://github.com/user-attachments/assets/27ab1a25-a0dc-41c6-a2a9-539f85ceb2d5" />


Podemos concluir que el progreso de esta parte del proyecto se encuentra en **un 50% aproximadamente**.

---

## Problemas Encontrados

* Al principio del desarrollo, uso incorrecto de *merge*, no se usaba la opción `--no-ff`.
* Acumulación excesiva del trabajo de otros sprints.
* Falta de comentarios y registro de tiempo de las tareas en las fases más tempranas del desarrollo.

## Conclusiones

El análisis del desarrollo de este proyecto nos muestra una evolución positiva del equipo a través de los tres sprints. Si bien es cierto que en los dos primeros sprints tuvimos dificultades para mantener el ritmo de trabajo como habíamos planificado, en el tercero se demostró una mejora, reflejando un aprendizaje. La redistribución de tareas y la prorrogación del plazo también afectaron a cómo se desarrolló la implementación.

La integración de Github con Jira resultó ser mucho más útil de lo esperado, permitiendo un seguimiento sencillo y aportando gran trazabilidad mediante Smart Commits y una estructura de ramas clara. Las tareas destinadas a la metodología ágil seguida, concretamente las retrospectivas, nos permitieron ajustar la carga de trabajo y la forma de desarrollar.