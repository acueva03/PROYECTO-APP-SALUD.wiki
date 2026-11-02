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

### Riesgo 3.7: Fallo del sistema de comprobación de alarmas
* **3.7.1 Reducción:** Las alarmas se comprueban en el navegador del paciente (`comprobarAlarmas` en `conexion.js`, cada segundo), sin depender de un proceso en segundo plano del servidor. Si el aviso no llega al servidor, `registrarSonada` reintenta hasta 10 veces.
* **3.7.2 Supervisión:** El panel del supervisor muestra los recordatorios sin confirmar y los marca en rojo cuando llevan 15 minutos o más. Además, el equipo prueba las alarmas en cada Sprint.
* **3.7.3 Gestión:** Si la alarma no sonó (por ejemplo, la página estaba cerrada), al volver a abrirla `cargarTomasPendientes` recupera las tomas pendientes de las últimas 6 horas y las muestra como "perdida: era el…".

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

### Riesgo 3.12: Alarmas que solo suenan con la pestaña abierta
* **3.12.1 Reducción:** Se mostrará junto al botón de sonido un aviso fijo: «Mantén esta pantalla abierta y con el volumen subido». Se usará la *Screen Wake Lock API* (`navigator.wakeLock.request('screen')`) para que el móvil no apague la pantalla mientras la página esté visible, y se volverá a pedir al recuperar la visibilidad (`visibilitychange`). Al volver a primer plano, `comprobarAlarmas()` ya marca las alarmas atrasadas como «perdida».
* **3.12.2 Supervisión:** Pruebas en un móvil real: bloquear la pantalla, minimizar el navegador y cambiar de aplicación con una alarma programada a los 2 minutos. Se anotará si suena, cuándo, y qué ve el paciente al volver.
* **3.12.3 Gestión:** Como una alarma que nunca sonó no crea `RegistroToma`, el servidor no la ve. Se añadirá una consulta que detecte alarmas activas cuya hora pasó hace más de 15 minutos sin `ultima_vez_sono`, y el panel del supervisor las mostrará como «sin confirmar» para que pueda llamar al paciente.

### Riesgo 3.13: Reloj del dispositivo y fechas de alarmas repetitivas
* **3.13.1 Reducción:** El servidor dejará de fiarse por completo de la fecha del navegador: en `alarma_sonada` rechazará una `fecha_local` que difiera más de un día de su propia fecha. Se fijará la zona horaria del servidor (`zoneinfo`, Europe/Madrid) en lugar de depender del sistema. El paciente verá en pantalla la fecha y hora de su dispositivo.
* **3.13.2 Supervisión:** Se añadirán tests en `test_app.py` para `siguiente_fecha()` y `primera_fecha_valida()` con cambio de día, fin de semana, alarma de domingo a lunes y el cambio de hora de octubre. También se probará cambiando manualmente la hora del móvil.
* **3.13.3 Gestión:** Si la hora del navegador y la del servidor (cabecera `Date` de la respuesta) difieren más de 5 minutos, aparecerá un banner «La hora de tu móvil no coincide, revisa fecha y hora» y se avisará al supervisor.

### Riesgo 3.14: Borrado accidental de una alarma de medicación
* **3.14.1 Reducción:** El `confirm()` del navegador se sustituirá por un diálogo propio con botones grandes y el nombre y la dosis en el texto («Vas a eliminar la alarma de Paracetamol 500 mg»). Para alarmas con dosis, «Desactivar» será la acción destacada y «Eliminar» quedará en segundo plano. En el servidor se pasará a **borrado lógico** (columna `eliminada`), de modo que se pueda recuperar. La columna se añadirá en `models.py` y en `actualizar_columnas()` en el mismo cambio (ver 3.19).
* **3.14.2 Supervisión:** Prueba con usuarios de la tercera edad (ligada al riesgo 3.10) pidiéndoles eliminar y recuperar una alarma. Un test comprobará que un usuario no puede borrar la alarma de otro (debe dar 403).
* **3.14.3 Gestión:** Cuando el paciente elimine una alarma de medicación, el supervisor verá en su panel «Alarma X eliminada por el paciente» y podrá restaurarla desde la papelera.

### Riesgo 3.15: Secretos y credenciales débiles en el código
* **3.15.1 Reducción:** `SECRET_KEY` se leerá de una variable de entorno (`os.environ`) y el fichero `.env` irá en `.gitignore`. Se activarán `SESSION_COOKIE_SAMESITE = 'Lax'` y, en producción, `SESSION_COOKIE_SECURE`. El login limitará los intentos (por ejemplo, 5 fallos y espera de 1 minuto). La contraseña `1234` quedará documentada como solo para pruebas y se cambiará antes de cualquier despliegue.
* **3.15.2 Supervisión:** Antes de cada *merge* se buscará con `git grep -i "secret\|password"` que no quede ninguna clave en el código, y un segundo miembro revisará el cambio (igual que en 3.5.2). Se probará que tras 5 fallos el login se bloquea.
* **3.15.3 Gestión:** Si se sospecha que la clave se ha filtrado, se cambia: eso invalida todas las sesiones abiertas. Después se renuevan las contraseñas y se limpia el historial de Git.

### Riesgo 3.16: Confirmación en bloque de tomas
* **3.16.1 Reducción:** Cada aviso tendrá sus propios botones «Ya lo hice» y «Posponer», en una lista, en lugar de una sola frase unida con « · ». El aviso mostrará también la dosis, que ya se guarda en la alarma.
* **3.16.2 Supervisión:** Prueba con dos alarmas a la misma hora: al confirmar una, la otra debe seguir `PENDIENTE` en la BD y en el panel del supervisor. Test sobre `/api/tomas/<id>/confirmar`.
* **3.16.3 Gestión:** Tras confirmar habrá un botón «Deshacer» durante un minuto que devuelve la toma a `PENDIENTE`. El supervisor ya ve la hora real de confirmación (`confirmada_en`) para detectar confirmaciones sospechosas.

### Riesgo 3.17: Sesión caducada tratada como «sin conexión»
* **3.17.1 Reducción:** En `conexion.js`, cualquier respuesta 401 mostrará el banner «Tu sesión ha caducado, pulsa para entrar de nuevo» y redirigirá a `/login`, en vez de marcar «Sin conexión con el servidor». En el login se usará `session.permanent = True` con una duración larga (`PERMANENT_SESSION_LIFETIME`, por ejemplo 30 días) para que el paciente no tenga que entrar cada día.
* **3.17.2 Supervisión:** Pruebas borrando la cookie de sesión y reiniciando el servidor con otra clave, comprobando que aparece el mensaje correcto y no el de conexión.
* **3.17.3 Gestión:** Al volver a entrar, `cargarTomasPendientes()` ya muestra las tomas pendientes de las últimas 6 horas, y el supervisor ve las de las últimas 24 horas.

### Riesgo 3.18: Errores de JavaScript ocultos por catch genéricos
* **3.18.1 Reducción:** Ningún `catch` quedará vacío ni genérico: todos harán `console.error(error)` y distinguirán fallo de red (`TypeError` de `fetch` o `AbortError`) de error de código. El cuerpo de cada petición se construirá fuera del `try` de red. Se añadirá `window.addEventListener('error', ...)` con un aviso visible. Además, el botón SOS pasará a su propio archivo (`sos.js`) para que un fallo en las alarmas nunca pueda afectarlo.
* **3.18.2 Supervisión:** ESLint con la regla `no-undef` en cada cambio (habría detectado `inputTitulo`) y una lista de prueba manual antes de subir: crear alarma (una vez, diaria y por días), eliminarla, y pulsar SOS.
* **3.18.3 Gestión:** Si falla en uso real, el mensaje debe decir qué ha fallado y el paciente debe poder seguir usando el SOS, que ya no depende del resto de la pantalla.

### Riesgo 3.19: Desajuste entre modelo y base de datos
* **3.19.1 Reducción:** Regla de equipo: toda columna nueva se añade en `models.py` y en `actualizar_columnas()` **en el mismo commit**. A medio plazo se adoptará *Flask-Migrate* (Alembic), que genera las migraciones a partir de los modelos. Antes de cualquier cambio de esquema se ejecutará `python backup_bd.py` (medida 3.9.1).
* **3.19.2 Supervisión:** Un test creará una alarma por días (`POST /api/alarmas` con `repeticion: 'dias'`) y comprobará el 201 y que `GET /api/mis-alarmas` devuelve los días. Al arrancar, una función `comprobar_esquema()` comparará las columnas del modelo con las de la BD y avisará por consola de las que falten.
* **3.19.3 Gestión:** Si un cambio de esquema rompe el arranque, se restaura la última copia con `python backup_bd.py --restaurar` y se revierte el cambio hasta corregirlo.

### Riesgo 3.20: Datos médicos en GitHub
* **3.20.1 Reducción:** `.gitignore` con `*.db`, `backups/`, `*.antes_de_restaurar` y `.env`. Los datos de prueba se regenerarán con `seed.py`, sin subir la base de datos.
* **3.20.2 Supervisión:** En cada revisión de código se comprobará `git ls-files | grep -E "\.db|backups"`, que no debe devolver nada. Se valorará un *pre-commit hook* que rechace archivos `.db`.
* **3.20.3 Gestión:** Si se sube un `.db` con datos reales, se elimina del historial (`git rm --cached` y, si hace falta, `git filter-repo`), se cambian la `SECRET_KEY` y las contraseñas, y se avisa a las personas afectadas.
---

## 4. Planificación Temporal
* Revisión en cada **Sprint Planning** para recalcular probabilidades.
* Revisión en cada **Sprint Retrospective** para evaluar si los planes de contingencia fueron eficaces.

## 5. Resumen
La gestión proactiva nos permite identificar que la mayor vulnerabilidad de la app no está en el diseño visual, sino en la solidez de las comunicaciones en red y el backend. Estas medidas de reducción y contención aseguran que la plataforma ofrezca un entorno confiable para el paciente.