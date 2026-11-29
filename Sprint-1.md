## 1. Sprint Planning

**Objetivos del sprint (Sprint Goal):**
Propósito principal: Desarrollar la interfaz inicial de la aplicación y las funciones básicas del Bloque A (Sistema de Alertas): que el paciente pueda enviar una señal SOS y que su supervisor la vea y la gestione desde su panel. Además, construir la base de datos y el backend sobre los que se apoyarán los siguientes sprints.

**Roles Scrum:** los definidos en el README del repositorio.

**Entradas:** Product Backlog inicial, mejoras de la Retrospectiva del Sprint 0 y capacidad del equipo.

**¿Qué se puede hacer en este sprint?** El equipo seleccionó estas historias del Product Backlog:

| ID | Historia | Tamaño | Prioridad |
|---|---|---|---|
| 1 | Botón SOS del paciente | Mediano | Muy alta |
| 2 | Panel interactivo del supervisor | Mediano | Muy alta |
| 3 | Confirmación de envío del SOS | Pequeño | Alta |
| 4 | Marcar alerta como atendida | Pequeño | Alta |
| 24 | Alerta SOS única ante pulsaciones repetidas | Pequeño | Alta |
| 5 | Persistencia de la información | Mediano | Muy alta |
| 20 | Registro de perfil con datos básicos | Pequeño | Muy alta |

Además, se preparó el servidor para historias de sprints posteriores: la API de alarmas (historia 21) y la de vinculación (historia 13).

**¿Cómo se hará el trabajo?** Con interfaz (HTML/CSS), lógica del cliente (JavaScript) y servidor (Flask + SQLAlchemy) separados, para trabajar en paralelo. Las historias se asignaron en GitHub Projects (In Progress, In Review, Done).

**Mejora de proceso incluida (Retrospectiva del Sprint 0):** todos avanzan en todas las partes y el resto revisa los cambios.

**Definición de "Terminado":** versión 1 de la [Definición de Terminado](Definición-de-Terminado).

## 2. Trabajo realizado y logros del Sprint

### A. Sistema de alertas SOS (Bloque A)

Se han completado las cinco historias de usuario del bloque incluidas en este sprint:

- **Botón SOS del paciente.** Se ha creado la pantalla del paciente (`paciente.html` y `paciente.css`) con un botón SOS grande, de alto contraste y accesible: etiqueta ARIA, indicador de foco para navegación por teclado y diseño adaptado a móviles. Al pulsarlo, `conexion.js` envía la señal al servidor mediante `POST /api/sos`.
- **Confirmación de envío.** El paciente recibe un mensaje de confirmación cuando el aviso se ha enviado correctamente y otro de error si falla la conexión.
- **Panel interactivo del supervisor.** Se ha creado el panel del supervisor (`supervisor.html`, `supervisor.css` y `supervisor.js`). El panel consulta al servidor cada 3 segundos (`GET /api/supervisores/<id>/alertas`) y solo se repinta cuando cambia algo. Cuando hay una alerta activa, la tarjeta se muestra en rojo con parpadeo y el contador de alertas se actualiza.
- **Marcar alerta como atendida.** Cada alerta incluye un botón "Marcar como atendida" que llama a `POST /api/alertas/<id>/atender` y devuelve el panel al estado "Todo está bien".
- **Control de duplicados.** Si el paciente ya tiene una alerta activa, el servidor la reutiliza en lugar de crear otra.

### B. Persistencia de datos y backend (Bloque B)

- **Backend en Flask** (`app.py`) con base de datos **SQLite** gestionada con SQLAlchemy (`app_salud.db`). Las tablas se crean automáticamente al arrancar, de modo que los datos no se pierden al reiniciar la aplicación.
- **Modelo de datos** (`models.py`) con las tablas:
  - `User`: datos personales (nombre, apellidos, teléfono, edad, peso, altura y rol: dependiente o supervisor).
  - `MedicalProfile`: ficha médica (grupo sanguíneo, alergias, enfermedades crónicas, medicación y contacto de emergencia).
  - `HealthMetric`: métricas diarias (horas de sueño y estado de ánimo).
  - `Alarm`: alarmas con título, hora, repetición y estado activa/inactiva.
  - `AlertSOS`: alertas con fecha, hora y estado (`ACTIVA` o `ATENDIDA`).
  - Tabla intermedia `supervisor_dependiente` para vincular supervisores con dependientes (relación muchos a muchos).
- **Datos de prueba** (`seed.py`): crea un supervisor y una paciente vinculados, con su ficha médica.

### C. Perfiles y vínculos familiares (Bloques C y D)

- Registro de usuarios con datos básicos y tipo de cuenta (`POST /api/usuarios`) y consulta de un usuario (`GET /api/usuarios/<id>`).
- Vinculación de un supervisor con un familiar dependiente (`POST /api/vinculos`).
- Creación y actualización de la ficha médica (`PUT /api/usuarios/<id>/ficha-medica`).

### D. Alarmas (preparación del Bloque B)

- Se ha preparado la parte del servidor: creación de alarmas (`POST /api/alarmas`) y activación/desactivación (`PATCH /api/alarmas/<id>/estado`).
- La interfaz para que el paciente cree y consulte sus alarmas y el aviso a la hora programada quedan para el siguiente sprint.

### E. Gestión del equipo

- Se ha mantenido el repositorio en GitHub y el tablero de GitHub Projects, con las historias asignadas a este sprint y las columnas In Progress, In Review y Done.
- Se han realizado las reuniones de Daily Scrum y la sesión de Sprint Planning.

### F. Incremento del sprint

Primer incremento funcional del producto: una aplicación web en la que el paciente pulsa SOS y recibe confirmación, y el supervisor ve la alerta en su panel en pocos segundos y puede marcarla como atendida. El incremento está respaldado por una base de datos inicial y es utilizable y demostrable al cliente.

## 3. Retrospectiva

En el Sprint 0, nos organizamos un poco dividiendo el trabajo entre los integrantes, asignando una tarea diferente a cada uno. No obstante, nos dimos cuenta de que esa organización no seguía el método SCRUM. Por lo tanto, en este Sprint hemos tenido una organización mucho más centralizada en la que cada uno ha ido avanzando en todos los aspectos.

Además, tratamos de hacer un daily scrum en el que hablamos de los avances que ha hecho cada persona y nos informamos de algunos errores o nuevos riesgos que hayan podido surgir. Nos hemos dado cuenta de que nos ayuda mucho saber exactamente por dónde avanza cada uno para poder revisar y ser conscientes de las partes nuevas del proyecto, que luego serán revisadas por el resto.

En general, hemos visto un gran cambio en la organización que ha sido muy positivo.

**Acciones de mejora para el Sprint 2** (pasan a su Sprint Backlog):
1. Mantener el Daily Scrum para informar de avances, errores y nuevos riesgos.
2. Seguir con la organización en la que todos avanzan en todas las partes y el resto revisa los cambios.
3. Dedicar tiempo del sprint a corregir los puntos débiles detectados en la Review.

## 4. Review
**Asistentes:** Equipo Scrum y cliente.

**Demostración:** flujo completo de SOS (paciente → servidor → panel del supervisor → alerta atendida).

**Historias terminadas:** 1, 2, 3, 4, 5, 20 y 24.

**No terminadas (preparadas parcialmente en servidor, vuelven al Product Backlog):** 21 (interfaz de alarmas, solo se preparó la API del servidor) y 13 (vinculación desde la app, solo se preparó la API).

**Nueva necesidad detectada en la Review (incorporada al Product Backlog):** 22 (inicio de sesión, para sustituir a los usuarios fijados en el código; no formaba parte del Sprint Planning inicial).

**Product Backlog revisado:** el Product Owner prioriza estas historias para el Sprint Planning del Sprint 2.

Hemos decidido dividir el review entre las cosas que hemos hecho correctamente y aquellas que habría que mejorar:

**Qué ha ido bien**

A diferencia del Sprint 0, ya tenemos un producto que funciona y que el cliente puede ver. Se trata de una página web en la que el paciente puede pulsar el botón SOS y recibir confirmación. El supervisor ve la alerta en su panel en pocos segundos y puede marcarla como atendida. De esta forma, el cliente puede valorar y, si fuera necesario, redirigir nuestro trabajo. Por otro lado, el cambio de tecnologías decidido en el Sprint 0 ha permitido avanzar con más rapidez, pues hemos elegido trabajar principalmente con Python (y, para ciertos archivos, Java Script) puesto que es un lenguaje de programación más frecuentado en las páginas web por su sintaxis sencilla, entre otras cosas. Por último, la separación entre interfaz (HTML/CSS), lógica del cliente (JS) y servidor (Flask) nos ha permitido trabajar en paralelo sin pisarnos.

**Qué hay que mejorar**

Primero, los usuarios están fijados provisionalmente en el código (`USER_ID` y `SUPERVISOR_ID`) porque aún no hay sistema de login. Se trata de un error que es muy importante de arreglar puesto que si no, nuestra aplicación carece de sentido. No obstante, como este Sprint 1 hemos estado adaptándonos a las nuevas tecnologías y sistemas de conexión, decidimos dejarlo para el Sprint 2 porque no nos iba a dar tiempo a terminarlo. Segundo, el panel del supervisor consulta al servidor cada 3 segundos (polling) en lugar de recibir los avisos en tiempo real. Para que nuestra aplicación sea más eficaz, en el próximo Sprint trataremos de cambiarlo a un sistema de avisos al instante en el que la pantalla se actualizará en el momento exacto en que ocurra. En tercer lugar, la parte del panel del supervisor sigue siendo texto estático (nombre del paciente, "Última conexión" y "Actividad reciente"), y aún no se alimenta de la base de datos. Para mejorarlo, deberemos conectar la pantalla con la base de datos real.

**Objetivos para el siguiente sprint:**
- Interfaz del paciente para crear, consultar, activar y desactivar alarmas.
- Aviso a la hora programada de cada alarma.
- Sustituir los datos estáticos del panel del supervisor por datos reales de la base de datos.
- Registro diario de métricas de salud (sueño y estado de ánimo).