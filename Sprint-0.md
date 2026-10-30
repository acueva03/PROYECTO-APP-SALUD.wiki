## 1. Objetivos del Sprint 0

* **Propósito Principal:** Planificar la estructura del proyecto, configurar la infraestructura de control de versiones en GitHub, establecer las bases del entorno tecnológico.

---

## 2. Trabajo Realizado y Logros del Sprint

### A. Planificación y Organización Ágil

* **Asignación de Roles:** Se definieron y estructuraron las responsabilidades del equipo bajo el marco Scrum (Product Owner, Scrum Master y Equipo de Desarrollo).

* **Eventos Scrum:** Se estableció la dinámica de trabajo organizando las sesiones de Sprint Planning, reuniones rápidas de sincronización (Daily Scrum), y las sesiones finales de Review & Retrospective (por hacer todavía).

### B. Infraestructura, Control de Versiones y Gestión en GitHub

* **Configuración del Repositorio Central:**
  * Se creó y configuró el repositorio remoto en GitHub para el proyecto.
  * Se incorporaron archivos esenciales de configuración, como el archivo `README.md` con la descripción del proyecto.

* **Gestión de Historias de Usuario:**
  * Se redactaron y clasificaron las **Historias de Usuario iniciales** por bloques de trabajo. En cada uno de los siguientes Sprint Planning decidiremos en cuáles de ellas trabajaremos en dicho sprint:

  1.  #### Bloque A: Sistema de Alertas y Conexión en Tiempo Real (Enfoque Sprint 1)

        * Como usuario, en una situación de emergencia quiero pulsar un botón SOS en la página web para enviar una señal de auxilio inmediata al sistema.

        * Como usuario supervisor, quiero ver un panel interactivo que se actualice en tiempo real para conocer el estado de las alertas de mi familiar al instante.

       * Como usuario, quiero recibir una confirmación cuando mi señal SOS haya sido enviada correctamente para saber que mi petición de ayuda ha sido recibida.
       * Como usuario supervisor, quiero poder marcar una alerta como atendida para indicar que ya he gestionado la situación.


  2. #### Bloque B: Motor de Tiempo y Persistencia de Datos

      * Como usuario, quiero que la aplicación guarde toda mi información y configuración para no perder mis datos si el programa se reinicia.

     * Como usuario, quiero que el sistema mande una alerta a la hora programada de la alarma para que me avise en el momento exacto.

     * Como usuario, quiero poder activar y desactivar mis alarmas para decidir cuándo quiero recibir sus avisos.
     * Como usuario, quiero poder consultar mis alarmas programadas para saber qué avisos tengo pendientes y a qué hora se producirán.

  3. #### Bloque C: Métricas de Salud y Enlaces Familiares

     * Como usuario, quiero registrar métricas diarias (como mi peso, horas de sueño y estado de ánimo) para generar estadísticas básicas sobre mi evolución.

     * Como usuario que teletrabaja, quiero configurar alertas que se repitan solas (como recordar beber agua cada 2 horas) para recibir avisos periódicos.

     * Como usuario supervisor, quiero vincular mi cuenta a la de un familiar dependiente para establecer un seguimiento constante de sus rutinas.

  4. #### Bloque D: Interfaz Visual Básica, Perfiles y Alertas

     * Como usuario, quiero visualizar una pantalla de inicio clara y estática para entender rápidamente el diseño general y cómo usar la aplicación.

     * Como usuario, quiero registrar mi perfil con datos básicos (nombre, edad, peso y tipo de cuenta) para disponer de un registro propio en el sistema.

     * Como usuario, quiero crear una alarma sencilla especificando la hora y una descripción para definir mis primeros recordatorios diarios.

     * Como usuario, quiero poder añadir varias de estas alertas a mi perfil para poder organizar toda mi rutina.

  5. #### Bloque E: Futuras Propuestas

     * Como usuario, quiero poder exportar mis resúmenes de salud en un documento para presentarlos físicamente en mis consultas médicas.

     * Como usuario, quiero recibir logros visuales por cumplir mis hábitos durante varios días seguidos para mantenerme motivado.

     * Como usuario, quiero recibir correos electrónicos automáticos de aviso cuando se active una alerta de SOS en la cuenta de mi familiar.

     * Como usuario supervisor, quiero recibir una advertencia de seguridad si mi familiar dependiente pasa mucho tiempo sin interactuar con el sistema.

* **Organización e Integración con GitHub Projects:**
  * Se configuró un tablero de trabajo en GitHub Projects para la gestión visual de las tareas del equipo. En cada sprint iremos añadiendo y asignando las historias de usuario que desarrollaremos en el mismo.
  * Se establecieron las columnas de estado (In Progress, In Review y Done) para supervisar el avance continuo durante las reuniones diarias (Daily Scrum).

## 3. Retrospectiva
Durante el Sprint 0 comenzamos a organizar el trabajo del equipo siguiendo las bases del método SCRUM. En un primer momento, repartimos las tareas entre los integrantes, asignando a cada uno responsabilidades diferentes en función de lo que había que preparar. Esto nos permitió avanzar de forma ordenada en Github y la planificación de las historias de usuario.

Sin embargo, al finalizar esta primera etapa, nos dimos cuenta de que esta forma de organizarnos podía provocar que cada integrante solo entendiese la parte del proyecto en la que había trabajado. Además, algunas de las historias de usuario iniciales eran demasiado generales y no permitían comprobar de forma objetiva si se habían completado correctamente.

En general, el Sprint 0 nos ha servido para establecer las bases del proyecto y, sobre todo, para identificar algunos aspectos de nuestra organización que debíamos mejorar. De cara al siguiente sprint, intentaremos fomentar una participación más compartida, mejorar la comunicación entre los integrantes y organizar las tareas de manera que todos podamos conocer y revisar las distintas partes del proyecto.

## 4. Review
Hemos decidido dividir el review entre las cosas que hemos hecho correctamente y aquellas que habría que mejorar:

**Qué ha ido bien**

Durante este Sprint 0 conseguimos establecer una buena base de organización para comenzar el desarrollo del proyecto. En primer lugar, definimos los roles y las responsabilidades de los integrantes del equipo, lo que nos permitió tener más claro quién debía encargarse de cada aspecto de la planificación. También creamos el repositorio central en GitHub y configuramos el tablero de GitHub Projects, herramientas que nos facilitarán el trabajo durante los siguientes sprints.

Por otro lado, conseguimos redactar y organizar las primeras historias de usuario en diferentes bloques. Esto nos permitió tener una visión general de los aspectos que queremos desarrollar y establecer el orden de prioridades. Además, desde el principio intentamos mantener una comunicación constante entre los integrantes para compartir ideas, resolver dudas y tomar decisiones conjuntamente.

**Qué hay que mejorar**

Aunque conseguimos completar las tareas de planificación, nos dimos cuenta de que nuestra organización todavía tenia cosas que mejorar. En primer lugar, al repartir las tareas de forma demasiado individual, cada integrante podía acabar especializándose en una parte concreta del proyecto, dificultando que todos entendiésemos el funcionamiento de la aplicación. Por ello, en los siguientes sprints intentaremos trabajar de una forma más colaborativa, revisando el trabajo de los demás y participando en diferentes partes del desarrollo.

Además, algunas de las historias de usuario que redactamos inicialmente eran demasiado generales y no tenían criterios suficientemente claros para determinar cuándo podían considerarse terminadas. Por tanto, deberemos concretarlas mejor y establecer objetivos que sean medibles y verificables. 

**Objetivos para el siguiente sprint:**
* Aplicar de forma más efectiva la metodología Scrum, fomentando la colaboración y la participación de todos los integrantes.
* Mejorar la definición de las historias de usuario, estableciendo objetivos más concretos y medibles.
* Comenzar a desarrollar una primera versión funcional de la aplicación, utilizando las herramientas y la organización realizadas durante este sprint.