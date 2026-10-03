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

        * Como usuario en situación de emergencia, quiero pulsar un botón SOS en la página web para enviar una señal de auxilio inmediata al sistema.

        * Como usuario supervisor, quiero ver un panel interactivo que se actualice en tiempo real para conocer el estado de las alertas de mi familiar al instante.

       * Como usuario, quiero que mis acciones en la página web se envíen por internet al servidor de forma transparente para ejecutar órdenes a distancia.

       * Como usuario, quiero que la aplicación gestione bien sus recursos internos de memoria para que el sistema no se quede bloqueado a largo plazo.

      (Notas para los desarrolladores, no son Historias de Usuario)
      * Como desarrollador, quiero tener la estructura visual (HTML/CSS) del Botón SOS y del Panel del Supervisor separada de la lógica para poder avanzar en el diseño sin depender de Python.

      * Como desarrollador, quiero tener un servidor básico en Flask funcionando para que sirva de puente entre la interfaz web y el motor interno.

  2. #### Bloque B: Motor de Tiempo y Persistencia de Datos

      * Como usuario, quiero que la aplicación guarde toda mi información y configuración en archivos permanentes para no perder mis datos si el programa se reinicia.

     * Como usuario, quiero que el sistema compare continuamente la hora actual con mis alarmas para que me avise en el momento exacto.

     * Como usuario, quiero que la plataforma pueda recibir mis peticiones web en un puerto de red específico para que la aplicación responda a mis clics.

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