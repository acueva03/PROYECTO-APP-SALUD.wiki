# Plan de Reducción, Supervisión y Gestión del Riesgo (RSGR)

## 1. Introducción
Dado que nuestro software procesa emergencias de salud (alertas SOS), se requiere aplicar una estrategia **proactiva**. La gestión del riesgo es la actividad **prioritaria** del proyecto. Este documento establece los pasos exactos para prevenir y reaccionar ante los problemas más graves, minimizando su impacto en el paciente.

## 2. Priorización de Riesgos del Proyecto
Extrayendo los datos de la Matriz SQAS-SEI de la Fase 1, los 5 riesgos más inminentes e intolerables en los que se concentrará el equipo son:

| ID | Riesgo Priorizado | Nivel |
|---|---|---|
| **3.1** | (R01) Corte de red móvil al emitir el SOS. | **IN** |
| **3.2** | (R02) Bloqueo de concurrencia en la BBDD (SQLite). | **IN** |
| **3.3** | (R15) Error de zona horaria en la medicación. | **IN** |
| **3.4** | (R18) El supervisor no se entera de la alerta visual. | **IN** |
| **3.5** | (R14) Subestimación del tiempo del Sprint. | **H** |

---

## 3. Reducción, Supervisión y Gestión del Riesgo

### Riesgo 3.1: Corte de red al emitir el SOS
* **3.1.1 Reducción:** Se programará en `conexion.js` un *timeout* estricto y un control de errores (bloque `try-catch`) para evitar que el navegador se quede cargando en bucle.
* **3.1.2 Supervisión:** Se realizarán pruebas de caja negra apagando el Wi-Fi del dispositivo justo en el momento de pulsar el botón SOS.
* **3.1.3 Gestión:** Si el paquete no se entrega, se disparará un aviso de emergencia local en el móvil del paciente que diga: *"Error de conexión: LLAME AL 112"*.

### Riesgo 3.2: Bloqueo de base de datos SQLite
* **3.2.1 Reducción:** Configurar SQLAlchemy con los parámetros necesarios para permitir hilos múltiples o transicionar el entorno local a usar memoria optimizada.
* **3.2.2 Supervisión:** Revisar permanentemente la consola de Flask (`app.py`) en busca de trazas de `sqlite3.OperationalError`.
* **3.2.3 Gestión:** Si se produce el bloqueo, el bloque try-except del servidor devolverá un error HTTP 500 al cliente, lo que activará inmediatamente el protocolo de Gestión del Riesgo 3.1.

### Riesgo 3.3: Error de zona horaria en la medicación
* **3.3.1 Reducción:** En `models.py`, forzar a que todos los registros de `datetime` se guarden en formato estandarizado (UTC) usando la función `timezone.utc`.
* **3.3.2 Supervisión:** En las pruebas unitarias del Sprint 2, se modificarán manualmente las horas del servidor para forzar el disparo de alarmas en diferentes regiones.
* **3.3.3 Gestión:** Si falla el cronómetro, la aplicación incluirá una lista visible en la pantalla del paciente con su medicación del día para que pueda consultarla manualmente.

### Riesgo 3.4: El supervisor no percibe la alerta
* **3.4.1 Reducción:** Además de la animación roja y el cambio de color CSS, se añadirá en `supervisor.js` un pitido acústico (usando la API de Audio de HTML5) que suene ininterrumpidamente cuando llega una alerta.
* **3.4.2 Supervisión:** Verificar el comportamiento del panel en distintos navegadores (Chrome, Firefox, Safari) para asegurar que las políticas de auto-reproducción (autoplay) no bloqueen el sonido.
* **3.4.3 Gestión:** Si el supervisor no interactúa con la alerta en 5 minutos, el servidor Flask podría programarse para enviar automáticamente un correo electrónico de emergencia.

### Riesgo 3.5: Subestimación del tiempo de desarrollo
* **3.5.1 Reducción:** Uso estricto del campo "Tamaño/Estimación" en el tablero de GitHub Projects, dividiendo las historias épicas en tareas de máximo 2 días.
* **3.5.2 Supervisión:** Evaluación rápida diaria (Daily Standup) para comprobar si alguien se ha atascado más de 24h en una misma tarea.
* **3.5.3 Gestión:** Si no llegamos a la fecha de entrega, aplicaremos "timeboxing": cortaremos el desarrollo de nuevas funciones y presentaremos al profesor una versión estable con las funciones críticas garantizadas.

---

## 4. Planificación Temporal
* Revisión en cada **Sprint Planning** para recalcular probabilidades.
* Revisión en cada **Sprint Retrospective** para evaluar si los planes de contingencia fueron eficaces.

## 5. Resumen
La gestión proactiva nos permite identificar que la mayor vulnerabilidad de la app no está en el diseño visual, sino en la solidez de las comunicaciones en red y el backend. Estas medidas de reducción y contención aseguran que la plataforma ofrezca un entorno confiable para el paciente.