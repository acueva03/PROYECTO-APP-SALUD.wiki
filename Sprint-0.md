## 1. Objetivos del Sprint 0

* **Propósito Principal:** Planificar la estructura del proyecto, configurar la infraestructura de control de versiones en GitHub, establecer las bases del entorno tecnológico y abordar los mecanismos de Conexión en Tiempo Real y Emergencias.

---

## 2. Trabajo Realizado y Logros del Sprint

### A. Planificación y Organización Ágil

* **Asignación de Roles:** Se definieron y estructuraron las responsabilidades del equipo bajo el marco Scrum (Product Owner, Scrum Master y Equipo de Desarrollo).


* **Eventos Scrum:** Se estableció la dinámica de trabajo organizando las sesiones de *Sprint Planning*, reuniones rápidas de sincronización (Daily Scrum), y las sesiones finales de *Review & Retrospective*.


### B. Infraestructura y Control de Versiones

* **Repositorio en GitHub:** Se creó y configuró el repositorio del proyecto en GitHub para gestionar el código fuente, control de versiones y trabajo colaborativo del equipo.
* **Entorno Tecnológico Base:** Se preparó la estructura inicial del proyecto utilizando Python, Flask y Visual Studio Code en el backend, junto con la plantilla base de frontend en HTML5, CSS3 y JavaScript.

### B. Infraestructura, Control de Versiones y Gestión en GitHub

* **Configuración del Repositorio Central:**
  * Se creó y configuró el repositorio remoto en GitHub para el proyecto *Asistente de Bienestar Integral*.
  * Se definieron la estructura de ramas y el flujo de trabajo colaborativo (GitFlow), aislando el código estable de las ramas de desarrollo.
  * Se incorporaron archivos esenciales de configuración, como un `.gitignore` adaptado para entornos de Python y Flask, y el archivo `README.md` con la documentación inicial del entorno tecnológico (Python, Flask, HTML5, CSS3, JavaScript).

* **Gestión de Historias de Usuario en GitHub Issues:**
  * Se redactaron y registraron las Historias de Usuario en **GitHub Issues**, desglosando los requerimientos funcionales del proyecto.
  * Se definieron los criterios de aceptación detallados para cada issue, priorizando las tareas correspondientes a la alta dificultad del Sprint 1 (mecanismos de SOS y panel en tiempo real).
  * Se etiquetaron las historias por áreas (*backend*, *frontend*, *bug*, *documentation*) y por Sprint (*Sprint-1*, *Sprint-2*, etc.) para mantener una clara trazabilidad según el orden de dificultad decreciente.

* **Organización e Integración con GitHub Projects:**
  * Se configuró un tablero de trabajo (Kanban) en **GitHub Projects** para la gestión visual de las tareas del equipo.
  * Se establecieron las columnas de estado (*Product Backlog*, *Sprint Backlog*, *In Progress*, *In Review* y *Done*) para supervisar el avance continuo durante las reuniones diarias (*Daily Scrum*).
  * Se vincularon los *issues* creados al tablero y se asignaron responsables del Equipo de Desarrollo para cada tarea.

* **Estructura Base del Código:**
  * Se definió la arquitectura del proyecto separando las carpetas del *Backend* en Python/Flask y del *Frontend* en HTML5, CSS3 y JavaScript.
  * Se configuró el entorno de desarrollo local con un entorno virtual de Python (`venv`) en Visual Studio Code para garantizar la homogeneidad entre los miembros del equipo.


### C. Historias de Usuario e Implementación Inicial (Conexión en Tiempo Real)

Durante este Sprint se han sentado las bases para las siguientes funcionalidades de alta prioridad:

* **Botón de Emergencia (SOS):** Configuración inicial para permitir que el usuario envíe una señal de auxilio inmediata desde la web hacia el servidor.


* **Panel de Supervisión:** Diseño preliminar del panel interactivo para que los supervisores conozcan el estado de las alertas en tiempo real.


* **Comunicación Servidor-Cliente:** Implementación de la infraestructura que envía peticiones web por internet al servidor de forma transparente.


* **Gestión de Recursos:** Planificación de la gestión interna de memoria para evitar bloqueos del sistema a largo plazo.

---

## 3. Próximos Pasos (Sprint 1)

Una vez consolidados el repositorio, la planificación base y el núcleo de comunicación crítica, el equipo abordará en el **Sprint 2** el **Motor de Tiempo y Persistencia de Datos**:

* Implementación del guardado permanente de datos en archivos.

* Comparación continua de horas para alertas y comprobación de puertos de red específicos.