# Resumen del Sprint 1: Proyecto Asistente de Bienestar Integral

**Asignatura:** Ingeniería del Software I

**Proyecto:** Asistente de Bienestar Integral

**Metodología:** Scrum (5 Sprints de 2 semanas, con un enfoque de dificultad decreciente)

---

## 1. Visión General y Stack Tecnológico

* **Propósito del Sistema:** La plataforma está concebida para supervisar la salud, administrar hábitos diarios y conectar a familiares dependientes con sus supervisores.


* **Tecnologías Seleccionadas:**
* **Backend:** Python con el *framework* Flask para la gestión de la lógica, cuentas y datos del servidor.


* **Frontend:** HTML5, CSS3 y JavaScript para ofrecer una interfaz visual interactiva y accesible desde cualquier navegador.


* **Entorno de Desarrollo:** Visual Studio Code como editor principal.





---

## 2. Objetivos del Sprint 1

* **Estrategia Ágil:** Siguiendo la metodología de dificultad decreciente, este primer Sprint se centra en abordar los mayores retos técnicos de comunicación antes de pasar a módulos más sencillos.


* **Propósito Principal:** Planificar la estructura del proyecto, configurar la infraestructura de control de versiones en GitHub, establecer las bases del entorno tecnológico y abordar los mecanismos de **Conexión en Tiempo Real y Emergencias**.



---

## 3. Trabajo Realizado y Logros del Sprint

### A. Planificación y Organización Ágil

* **Asignación de Roles:** Se definieron y estructuraron las responsabilidades del equipo bajo el marco Scrum (Product Owner, Scrum Master y Equipo de Desarrollo).


* **Eventos Scrum:** Se estableció la dinámica de trabajo organizando las sesiones de *Sprint Planning*, reuniones rápidas de sincronización (*Daily Scrum*), y las sesiones finales de *Review & Retrospective*.



### B. Infraestructura y Control de Versiones

* **Repositorio en GitHub:** Se creó y configuró el repositorio del proyecto en GitHub para gestionar el código fuente, control de versiones y trabajo colaborativo del equipo.
* **Entorno Tecnológico Base:** Se preparó la estructura inicial del proyecto utilizando Python, Flask y Visual Studio Code en el backend, junto con la plantilla base de frontend en HTML5, CSS3 y JavaScript.



### C. Historias de Usuario e Implementación Inicial (Conexión en Tiempo Real)

Durante este Sprint se han sentado las bases para las siguientes funcionalidades de alta prioridad:

* **Botón de Emergencia (SOS):** Configuración inicial para permitir que el usuario envíe una señal de auxilio inmediata desde la web hacia el servidor.


* **Panel de Supervisión:** Diseño preliminar del panel interactivo para que los supervisores conozcan el estado de las alertas en tiempo real.


* **Comunicación Servidor-Cliente:** Implementación de la infraestructura que envía peticiones web por internet al servidor de forma transparente.


* **Gestión de Recursos:** Planificación de la gestión interna de memoria para evitar bloqueos del sistema a largo plazo.



---

## 4. Próximos Pasos (Sprint 2)

Una vez consolidados el repositorio, la planificación base y el núcleo de comunicación crítica, el equipo abordará en el **Sprint 2** el **Motor de Tiempo y Persistencia de Datos**:

* Implementación del guardado permanente de datos en archivos.


* Comparación continua de horas para alertas y comprobación de puertos de red específicos.