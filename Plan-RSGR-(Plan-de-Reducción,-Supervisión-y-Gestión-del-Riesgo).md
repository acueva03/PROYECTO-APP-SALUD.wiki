## 1. Introducción
Dado que nuestro software procesa emergencias de salud (alertas SOS), se requiere aplicar una estrategia **proactiva**. La gestión del riesgo es la actividad **prioritaria** del proyecto. Este documento establece los pasos exactos para prevenir y reaccionar ante los problemas más graves, minimizando su impacto en el paciente.

## 2. Priorización de Riesgos del Proyecto
Extrayendo los datos de la Matriz SQAS-SEI de la Fase 1, los 5 riesgos más inminentes e intolerables en los que se concentrará el equipo son:

| ID | Riesgo Priorizado | Nivel |
|---|---|---|
| **3.1** | (R01) Corte de red móvil al emitir el SOS. | **IN** |
| **3.2** | (R02) Bloqueo de concurrencia en la BBDD (SQLite). | **IN** |
| **3.3** | (R15) Error de zona horaria en la medicación. | **IN** |
| **3.4** | (R17) El supervisor no se entera de la alerta visual. | **IN** |
| **3.5** | (R04) Fuga de datos médicos cruzados. | **IN** |
| **3.6** | (R14) Subestimación del tiempo del Sprint. | **H** |
| **3.7** | (R03) Caída del hilo de alarmas. | **H** |
| **3.8** | (R09) Cierre accidental del panel del supervisor. | **H** |
| **3.9** | (R12) Pérdida de datos al reiniciar. | **H** |
| **3.10** | (R16) Falta de pruebas con usuarios reales. | **H** |
| **3.11** | (R23) Fallo de persistencia de alarmas. | **H** |
| **3.12** | (R24) Alarmas que solo suenan con la pestaña abierta. | **IN** |
| **3.13** | (R28) Reloj del dispositivo y fechas de alarmas repetitivas. | **IN** |
| **3.14** | (R29) Borrado accidental de una alarma de medicación. | **IN** |
| **3.15** | (R30) Secretos y credenciales débiles en el código. | **IN** |
| **3.16** | (R32) Confirmación en bloque de tomas. | **IN** |
| **3.17** | (R25) Sesión caducada tratada como «sin conexión». | **H** |
| **3.18** | (R26) Errores de JavaScript ocultos por `catch` genéricos. | **H** |
| **3.19** | (R27) Desajuste entre modelo y base de datos. | **H** |
| **3.20** | (R31) Datos médicos en GitHub. | **H** |

---

## 3. Reducción, Supervisión y Gestión del Riesgo

### Riesgo 3.1: Corte de red al emitir el SOS
* **3.1.1 Reducción:** Se programará en `conexion.js` un *timeout* estricto y un control de errores para evitar que el navegador se quede cargando en bucle.
* **3.1.2 Supervisión:** Se realizarán pruebas de caja negra apagando el Wi-Fi del dispositivo justo en el momento de pulsar el botón SOS.
* **3.1.3 Gestión:** Si el paquete no se entrega, se disparará un aviso de emergencia local en el móvil del paciente que diga: *"Error de conexión: LLAME AL 112"*.

### Riesgo 3.2: Bloqueo de base de datos SQLite
* **3.2.1 Reducción:** Configurar SQLAlchemy con los parámetros necesarios para permitir hilos múltiples o transicionar el entorno local a usar memoria optimizada.
* **3.2.2 Supervisión:** Revisar permanentemente la consola de Flask (`app.py`) en busca de trazas de `sqlite3.OperationalError`.
* **3.2.3 Gestión:** Si se produce el bloqueo, el bloque try-except del servidor devolverá un error HTTP 500 al cliente, lo que activará inmediatamente el protocolo de Gestión del Riesgo 3.1.

### Riesgo 3.3: Error de zona horaria en la medicación
* **3.3.1 Reducción:** En `models.py`, forzar a que todos los registros de `datetime` se guarden en formato estandarizado (UTC) usando la función `timezone.utc`.
* **3.3.2 Supervisión:** En las pruebas se modificarán manualmente las horas del servidor para forzar el disparo de alarmas en diferentes regiones.
* **3.3.3 Gestión:** Si falla el cronómetro, la aplicación incluirá una lista visible en la pantalla del paciente con su medicación del día para que pueda consultarla manualmente.

### Riesgo 3.4: El supervisor no percibe la alerta
* **3.4.1 Reducción:** Además de la animación roja y el cambio de color CSS, se añadirá en `supervisor.js` un pitido acústico (usando la API de Audio de HTML5) que suene ininterrumpidamente cuando llega una alerta.
* **3.4.2 Supervisión:** Verificar el comportamiento del panel en distintos navegadores (Chrome, Firefox, Safari) para asegurar que las políticas de auto-reproducción (autoplay) no bloqueen el sonido.
* **3.4.3 Gestión:** Si el supervisor no interactúa con la alerta en 5 minutos, el servidor Flask podría programarse para enviar automáticamente un correo electrónico de emergencia.

### Riesgo 3.5: Fuga de datos médicos cruzados
* **3.5.1 Reducción:** Se eliminarán los IDs temporales (`USER_ID`) incrustados en el código y se implementará autenticación segura mediante `Flask-Session` para identificar unívocamente a cada paciente.
* **3.5.2 Supervisión:** Antes de subir cualquier modificación relacionada con la gestión de usuarios al repositorio compartido de GitHub, será obligatoria una revisión conjunta del código por parte de un segundo miembro del equipo para asegurar que no se ha quedado ningún ID fijo sin borrar.
* **3.5.3 Gestión:** Si se detecta una fuga en producción, se detendrá el servidor inmediatamente, se purgará la base de datos para proteger la privacidad y se restaurará una versión segura parchada.

### Riesgo 3.6: Subestimación del tiempo de desarrollo
* **3.6.1 Reducción:** Uso estricto del campo "Tamaño/Estimación" en el tablero de GitHub Projects, dividiendo las historias en tareas de máximo 2 días.
* **3.6.2 Supervisión:** Evaluación rápida diaria para comprobar si alguien se ha atascado más de 24h en una misma tarea.
* **3.6.3 Gestión:** Si no llegamos a la fecha de entrega, cortaremos el desarrollo de nuevas funciones y presentaremos al profesor una versión estable con las funciones críticas garantizadas.

### Riesgo 3.7: Caída del hilo de alarmas
* **3.7.1 Reducción:** Se envolverá el contenido del bucle `while True` en `app.py` dentro de un bloque `try-except` global para asegurar que el fallo en una alarma no destruya todo el proceso en segundo plano.
* **3.7.2 Supervisión:** Se implementará una ruta interna oculta (`/api/health`) para que el sistema compruebe periódicamente si el subproceso sigue activo.
* **3.7.3 Gestión:** Si el hilo se cae, el servidor registrará un error crítico y reiniciará automáticamente el proceso en la siguiente petición que reciba de cualquier cliente.

### Riesgo 3.8: Cierre accidental del panel del supervisor
* **3.8.1 Reducción:** Se programará un evento JavaScript (`window.onbeforeunload`) en la vista del supervisor que lance un diálogo de confirmación ("¿Seguro que quieres abandonar la página?") antes de permitir el cierre de la pestaña.
* **3.8.2 Supervisión:** El equipo realizará pruebas de usabilidad provocando clics erróneos durante las fases de validación del frontend.
* **3.8.3 Gestión:** Si el supervisor cierra la ventana y vuelve a entrar, el servidor Flask recargará instantáneamente desde SQLite todas las alertas cuyo estado sea "ACTIVA", evitando cualquier pérdida de avisos.

### Riesgo 3.9: Pérdida de datos al reiniciar
* **3.9.1 Reducción:** Se establecerá un protocolo para realizar copias de seguridad de `app_salud.db` antes de ejecutar cualquier despliegue o reinicio del entorno de producción.
* **3.9.2 Supervisión:** Comprobación del tamaño y la fecha de modificación del archivo de base de datos antes de aplicar cambios estructurales.
* **3.9.3 Gestión:** En caso de borrado accidental, se restaurará el último archivo `.db` válido y se solicitará a los supervisores que verifiquen el estado actual de sus dependientes.

### Riesgo 3.10: Falta de pruebas con usuarios reales
* **3.10.1 Reducción:** El equipo agendará sesiones de prueba de la interfaz con usuarios que representen a la tercera edad para garantizar que el tamaño y contraste del botón SOS son adecuados.
* **3.10.2 Supervisión:** Recopilación sistemática de retroalimentación de usabilidad mediante cuestionarios verbales rápidos tras cada simulación.
* **3.10.3 Gestión:** Si la interfaz resulta incomprensible, se priorizará un rediseño de emergencia modificando las variables CSS centrales para adaptar la visualización inmediatamente.

### Riesgo 3.11: Fallo de persistencia de alarmas
* **3.11.1 Reducción:** Todo guardado de alarmas exigirá una confirmación estricta de `db.session.commit()` antes de devolver un mensaje de éxito al frontend.
* **3.11.2 Supervisión:** En las pruebas locales, se reiniciará intencionadamente el servidor para verificar que las alarmas programadas se recuperan al volver a iniciar la aplicación.
* **3.11.3 Gestión:** Si un fallo de persistencia ocurre en vivo, la interfaz indicará un error advirtiendo al usuario que su alarma no se guardó y debe volver a configurarla.
---

## 4. Planificación Temporal
* Revisión en cada **Sprint Planning** para recalcular probabilidades.
* Revisión en cada **Sprint Retrospective** para evaluar si los planes de contingencia fueron eficaces.

## 5. Resumen
La gestión proactiva nos permite identificar que la mayor vulnerabilidad de la app no está en el diseño visual, sino en la solidez de las comunicaciones en red y el backend. Estas medidas de reducción y contención aseguran que la plataforma ofrezca un entorno confiable para el paciente.