## 1. Introducción
Dado que nuestro software procesa emergencias de salud (alertas SOS), se requiere aplicar una estrategia **proactiva**. La gestión del riesgo es la actividad **prioritaria** del proyecto. Este documento establece los pasos exactos para prevenir y reaccionar ante los problemas más graves, minimizando su impacto en el paciente.

## 2. Priorización de Riesgos del Proyecto
Extrayendo los datos de la Matriz SQAS-SEI de la Fase 1, los riesgos más inminentes e intolerables (**IN**) y los de nivel alto (**H**) en los que se concentrará el equipo son los siguientes. La columna *Estado* refleja la situación tras los avances de accesibilidad, pantalla del paciente, PWA e infraestructura (noviembre de 2026) y se revisa en cada Sprint Planning.
 
| ID | Riesgo Priorizado | Nivel | Estado |
|---|---|---|---|
| **3.1** | (R01) Corte de red móvil al emitir el SOS. | IN | Implementado (pantalla `/offline` con llamada directa al 112) |
| **3.2** | (R02) Bloqueo de concurrencia en la BBDD (SQLite). | IN | Implementado (migrado a PostgreSQL en producción) |
| **3.3** | (R15) Error de zona horaria en la medicación. | IN | Implementado (UTC en `models.py`) |
| **3.4** | (R17) El supervisor no se entera de la alerta visual. | IN | Implementado (push FCM en `<10s` + aviso sonoro; pendiente 3.4.3 correo) |
| **3.5** | (R04) Fuga de datos médicos cruzados. | IN | Implementado (3.5.3 corregido) |
| **3.6** | (R14) Subestimación del tiempo del Sprint. | H | Continuo (proceso del equipo) |
| **3.7** | (R03) Caída del hilo de alarmas. | H | Implementado |
| **3.8** | (R09) Cierre accidental del panel del supervisor. | H | Implementado |
| **3.9** | (R12) Pérdida de datos al reiniciar. | H | Implementado |
| **3.10** | (R16) Falta de pruebas con usuarios reales. | H | Pendiente (sesión al final) |
| **3.11** | (R23) Fallo de persistencia de alarmas. | H | Implementado |
| **3.12** | (R24) Alarmas que solo suenan con la pestaña abierta. | IN | Implementado |
| **3.13** | (R28) Reloj del dispositivo y fechas de alarmas repetitivas. | IN | Implementado |
| **3.14** | (R29) Borrado accidental de una alarma de medicación. | IN | Implementado (incluida interfaz 3.14.3) |
| **3.15** | (R30) Secretos y credenciales débiles en el código. | IN | Implementado (variables de entorno y Gunicorn) |
| **3.16** | (R32) Confirmación en bloque de tomas. | IN | Implementado |
| **3.17** | (R25) Sesión caducada tratada como «sin conexión». | H | Implementado (cookies de 30 días) |
| **3.18** | (R26) Errores de JavaScript ocultos por catch genéricos. | H | Implementado |
| **3.19** | (R27) Desajuste entre modelo y base de datos. | H | Implementado (migraciones con Alembic) |
| **3.20** | (R31) Datos médicos en GitHub. | H | Implementado |
| **3.21** | (R36) Fuerza bruta del código de vinculación. | IN | Implementado (vinculación remota por QR) |
| **3.22** | (R37) Supervisor no autorizado accede a datos de un paciente. | IN | Implementado |
| **3.23** | (R39) Incumplimiento del RGPD (datos de salud). | IN | En curso |
| **3.24** | (R40) Accesibilidad insuficiente para personas mayores. | H | Implementado en pantalla del paciente (contraste WCAG AA; faltan pruebas de 3.10) |
| **3.25** | (R41) Pérdida de datos al migrar el esquema. | H | Implementado (migraciones con Alembic) |
| **3.26** | (R42) Tests que destruyen la base de datos real. | IN | Implementado |
| **3.27** | (R43) Fallo al migrar de SQLite a PostgreSQL. | IN | Implementado (Flask en HTTPS con PostgreSQL y Alembic) |
| **3.28** | (R44) El servidor gratuito se «duerme». | IN | Parcialmente implementado (cron `/interno/tick` cada minuto; falta gestionar límite de horas) |
| **3.29** | (R45) Dependencia de servicios de terceros. | H | Implementado (soporte SQLite en local + PWA de respaldo) |
| **3.30** | (R46) Notificaciones push que no llegan o llegan tarde. | IN | Implementado (FCM operativo en `<10s` en segundo plano) |
| **3.31** | (R47) Alarmas nativas que no suenan o se retrasan. | IN | En curso (integrado en Capacitor; pendiente validación en móvil físico, HU 38) |
| **3.32** | (R48) Alarmas nativas mal programadas. | IN | Implementado (`alarmas_nativas.js` con 34 tests unitarios) |
| **3.33** | (R49) Datos médicos visibles en la pantalla de bloqueo. | H | Implementado (avisos push sin datos médicos) |
| **3.34** | (R50) Avisos o datos para quien ya no debería recibirlos. | H | Implementado (tokens FCM ligados a sesión y vínculos) |
| **3.35** | (R51) Avisos duplicados o repetidos. | H | Implementado (control de envíos en `/interno/tick`) |
| **3.36** | (R52) La tarea periódica del servidor no se ejecuta. | H | Implementado (cronjob `/interno/tick` cada minuto) |
| **3.37** | (R55) Falsa sensación de seguridad con el check-in. | H | Implementado (botón «Estoy bien» + historial 14 días como complemento al SOS) |
| **3.38** | (R56) La cuenta atrás del SOS retrasa una emergencia real. | H | Implementado (envío inmediato en `<10s`; HU 33 aplazada) |
| **3.39** | (R57) Bloqueos entre paquetes de trabajo del sprint. | H | Continuo (trabajo directo en `main` con pasos pequeños) |
| **3.40** | (R58) Curva de aprendizaje de tecnologías nuevas. | H | Continuo (proceso del equipo) |
| **3.41** | (R59) Aplicación móvil en blanco o con el SOS inutilizable. | H | Implementado (APK firmado con Capacitor + pantalla `/offline` con llamada al 112) |
| **3.42** | (R60) Usuarios de iPhone sin cobertura completa. | H | Parcialmente implementado (PWA instalable en iOS; push en segundo plano solo en Android) |
| **3.43** | (R61) Datos de salud alojados fuera de la UE o sin garantías. | H | Implementado (servidor y BD en la nube por HTTPS con secretos protegidos) |
| **3.44** | (R62) Copias de seguridad que dejan de funcionar con PostgreSQL. | H | Parcialmente implementado (`backend/backup_pg.py` y 21 tests; falta ensayo real contra PostgreSQL) |
| **3.45** | (R63) Caché de la PWA con datos antiguos. | H | Implementado (Service Worker con `CACHE_VERSION`, exclusión de `/api/*` y tests) |
 
---
 
## 3. Reducción, Supervisión y Gestión del Riesgo
 
### Riesgo 3.1: Corte de red al emitir el SOS
* **3.1.1 Reducción:** Se programará en `conexion.js` un *timeout* estricto y un control de errores para evitar que el navegador se quede cargando en bucle. Además, el Service Worker de la PWA intercepta los fallos de navegación y ofrece la pantalla `/offline` con botón destacado para llamar al 112.
* **3.1.2 Supervisión:** Se realizarán pruebas de caja negra apagando el Wi-Fi / activando modo avión en el dispositivo justo en el momento de pulsar el botón SOS.
* **3.1.3 Gestión:** Si el paquete no se entrega, se disparará un aviso de emergencia local en el móvil del paciente que diga: *"Error de conexión: LLAME AL 112"* con enlace directo `tel:112`.

### Riesgo 3.2: Bloqueo de base de datos SQLite
* **3.2.1 Reducción:** Activar `PRAGMA journal_mode=WAL` y un `busy_timeout` en cada conexión, mantener las transacciones cortas y reintentar ante `database is locked`.
* **3.2.2 Supervisión:** **Señal:** registros `sqlite3.OperationalError` en el log del servidor y resultado del test de concurrencia en GitHub Actions. **Umbral:** 0 errores de bloqueo sin resolver en el test multihilo (`/api/alarmas` y confirmación de tomas). **Responsable:** Equipo de Desarrollo / CI.
* **3.2.3 Gestión:** Si se produce un bloqueo puntual en producción, se reintenta la transacción dentro del `busy_timeout`; si persiste, el servidor devuelve HTTP 503/500 con aviso claro al cliente y, en caso de afectar a un SOS, activa inmediatamente el protocolo de Gestión del Riesgo 3.1 (aviso «LLAME AL 112»).

### Riesgo 3.3: Error de zona horaria en la medicación
* **3.3.1 Reducción:** En `models.py`, forzar a que los registros de `datetime` de eventos reales se guarden en formato estandarizado (UTC) usando la función `timezone.utc`. La hora programada de una alarma se guarda como hora local + zona (Europe/Madrid).
* **3.3.2 Supervisión:** En las pruebas se modificarán manualmente las horas del servidor para forzar el disparo de alarmas en diferentes regiones.
* **3.3.3 Gestión:** Si falla el cronómetro, la aplicación incluirá una lista visible en la pantalla del paciente con su medicación del día para que pueda consultarla manualmente.

### Riesgo 3.4: El supervisor no percibe la alerta
* **3.4.1 Reducción:** Además de la animación roja y el cambio de color CSS, se añadirá en `supervisor.js` un pitido acústico (usando la API de Audio de HTML5) que suene ininterrumpidamente cuando llega una alerta.
* **3.4.2 Supervisión:** Verificar el comportamiento del panel en distintos navegadores (Chrome, Firefox, Safari) para asegurar que las políticas de auto-reproducción (autoplay) no bloqueen el sonido.
* **3.4.3 Gestión:** Si el supervisor no interactúa con la alerta en 5 minutos, el servidor Flask podría programarse para enviar automáticamente un correo electrónico de emergencia.

### Riesgo 3.5: Fuga de datos médicos cruzados
* **3.5.1 Reducción:** Se eliminarán los IDs temporales (`USER_ID`) incrustados en el código y se implementará autenticación segura mediante `Flask-Session` para identificar unívocamente a cada paciente.
* **3.5.2 Supervisión:** Antes de subir cualquier modificación relacionada con la gestión de usuarios al repositorio compartido de GitHub, será obligatoria una revisión conjunta del código por parte de un segundo miembro del equipo para asegurar que no se ha quedado ningún ID fijo sin borrar.
* **3.5.3 Gestión:** Si se detecta una fuga en producción, se aislará el servidor inmediatamente (apagándolo o bloqueando el acceso) **sin borrar la base de datos**: purgarla destruiría los datos de los pacientes y contradiría el protocolo de copias de seguridad del riesgo 3.9. Después se restaurará la última copia sana de la BD, se cambiará la `SECRET_KEY` (lo que invalida todas las sesiones abiertas) y se aplicará el protocolo de brechas del riesgo 3.23.3 (notificación a la AEPD en un máximo de 72 horas y comunicación sin dilación indebida a las personas afectadas si existe alto riesgo). Se desplegará una versión parcheada una vez corregida la causa.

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
* **3.10.1 Reducción:** El equipo agendará sesiones de prueba de la interfaz con usuarios que representen a la tercera edad para garantizar que el tamaño, contraste y flujo del botón SOS y las alarmas son adecuados.
* **3.10.2 Supervisión:** **Señal:** resultados de las sesiones de prueba con usuarios mayores (tasa de éxito sin ayuda, tiempo por tarea y número de errores) más cuestionario breve de usabilidad. **Umbral:** ≥ 80 % de éxito sin ayuda en pulsar SOS y confirmar toma, y 0 errores bloqueantes en SOS. **Responsable:** Equipo de Desarrollo (sesión programada para el **05/12/2026**, cierre de validación del Sprint 4).
* **3.10.3 Gestión:** Si algún usuario no logra completar el flujo crítico (SOS o confirmación de toma), se corrige el diseño en el mismo sprint ajustando las variables CSS centrales y simplificando los textos antes de la entrega.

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
* **3.13.2 Supervisión:** Los tests de `siguiente_fecha()` y `primera_fecha_valida()` (cambio de día, fin de semana, alarma de domingo a lunes y cambio de hora de octubre) están en `test_p5.py` (clase `TestFechas`), y los de la zona horaria en `test_reloj.py`. También se probará cambiando manualmente la hora del móvil.
* **3.13.3 Gestión:** Si la hora del navegador y la del servidor (cabecera `Date` de la respuesta) difieren más de 5 minutos, aparecerá un banner «La hora de tu móvil no coincide, revisa fecha y hora» y se avisará al supervisor.

### Riesgo 3.14: Borrado accidental de una alarma de medicación
* **3.14.1 Reducción:** El `confirm()` del navegador se sustituirá por un diálogo propio con botones grandes y el nombre y la dosis en el texto («Vas a eliminar la alarma de Paracetamol 500 mg»). Para alarmas con dosis, «Desactivar» será la acción destacada y «Eliminar» quedará en segundo plano. En el servidor se pasará a **borrado lógico** (columna `eliminada`), de modo que se pueda recuperar. La columna se añadirá en `models.py` y en `actualizar_columnas()` en el mismo cambio (ver 3.19).
* **3.14.2 Supervisión:** Prueba con usuarios de la tercera edad (ligada al riesgo 3.10) pidiéndoles eliminar y recuperar una alarma. Un test comprobará que un usuario no puede borrar la alarma de otro (debe dar 403); ya existe en `test_p5.py` (`test_alarma_ajena_403`).
* **3.14.3 Gestión:** Cuando el paciente elimine una alarma de medicación, el supervisor verá en su panel «Alarma X eliminada por el paciente» y, como excepción explícita recogida en la historia 26, podrá restaurarla desde la papelera; al hacerlo, se notificará al paciente de que la alarma ha sido restaurada por su supervisor.

### Riesgo 3.15: Secretos y credenciales débiles en el código
* **3.15.1 Reducción:** `SECRET_KEY` se leerá de una variable de entorno (`os.environ`) y el fichero `.env` irá en `.gitignore` (ya incluido). Se activarán `SESSION_COOKIE_SAMESITE = 'Lax'` y, en producción, `SESSION_COOKIE_SECURE`. El login limitará los intentos (por ejemplo, 5 fallos y espera de 1 minuto). La contraseña `1234` quedará documentada como solo para pruebas (`seed.py`) y se cambiará antes de cualquier despliegue.
* **3.15.2 Supervisión:** Antes de cada *merge* se buscará con `git grep -i "secret\|password"` que no quede ninguna clave en el código, y un segundo miembro revisará el cambio (igual que en 3.5.2). Se probará que tras 5 fallos el login se bloquea.
* **3.15.3 Gestión:** Si se sospecha que la clave se ha filtrado, se cambia: eso invalida todas las sesiones abiertas. Después se renuevan las contraseñas y se limpia el historial de Git.

### Riesgo 3.16: Confirmación en bloque de tomas
* **3.16.1 Reducción:** Cada aviso tendrá sus propios botones «Ya lo hice» y «Posponer», en una lista, en lugar de una sola frase unida con « · ». El aviso mostrará también la dosis, que ya se guarda en la alarma.
* **3.16.2 Supervisión:** Prueba con dos alarmas a la misma hora: al confirmar una, la otra debe seguir `PENDIENTE` en la BD y en el panel del supervisor; asimismo, debe poder detectarse visual y sonoramente. Test sobre `/api/tomas/<id>/confirmar`. Ya existe en `test_p5.py` un test de dos alarmas a la misma hora que comprueba que se crean dos tomas distintas.
* **3.16.3 Gestión:** Tras confirmar habrá un botón «Deshacer» durante un minuto que devuelve la toma a `PENDIENTE`. El supervisor ya ve la hora real de confirmación (`confirmada_en`) para detectar confirmaciones sospechosas.

### Riesgo 3.17: Sesión caducada tratada como «sin conexión»
* **3.17.1 Reducción:** En `conexion.js`, cualquier respuesta 401 mostrará el banner «Tu sesión ha caducado, pulsa para entrar de nuevo» y redirigirá a `/login`, en vez de marcar «Sin conexión con el servidor». En el login se usará `session.permanent = True` con una duración larga (`PERMANENT_SESSION_LIFETIME`, por ejemplo 30 días) para que el paciente no tenga que entrar cada día.
* **3.17.2 Supervisión:** Pruebas borrando la cookie de sesión y reiniciando el servidor con otra clave, comprobando que aparece el mensaje correcto y no el de conexión.
* **3.17.3 Gestión:** Al volver a entrar, `cargarTomasPendientes()` ya muestra las tomas pendientes de las últimas 6 horas, y el supervisor ve las de las últimas 24 horas.

### Riesgo 3.18: Errores de JavaScript ocultos por catch genéricos
* **3.18.1 Reducción:** Ningún `catch` quedará vacío ni genérico: todos harán `console.error(error)` y distinguirán fallo de red (`TypeError` de `fetch` o `AbortError`) de error de código. El cuerpo de cada petición se construirá fuera del `try` de red. Se añadirá `window.addEventListener('error', ...)` con un aviso visible. Además, el botón SOS pasará a su propio archivo (`sos.js`) para que un fallo en las alarmas nunca pueda afectarlo.
* **3.18.2 Supervisión:** ESLint (`eslint.config.js`) con la regla `no-undef` como error se ejecuta en cada *push* mediante GitHub Actions (habría detectado `inputTitulo`). La regla `no-empty` está como aviso y pasará a error cuando se eliminen los `catch` vacíos. Además, se usa la lista de prueba manual (`doc/PRUEBAS_MANUALES.md`) antes de cada entrega: crear alarma (una vez, diaria y por días), eliminarla, y pulsar SOS.
* **3.18.3 Gestión:** Si falla en uso real, el mensaje debe decir qué ha fallado y el paciente debe poder seguir usando el SOS, que ya no depende del resto de la pantalla.

### Riesgo 3.19: Desajuste entre modelo y base de datos
* **3.19.1 Reducción:** Regla de equipo: toda columna nueva se añade en `models.py` y en `actualizar_columnas()` **en el mismo commit**. Se ha evaluado *Flask-Migrate* (Alembic) y, por el tamaño del proyecto y el uso de SQLite, no se adopta de momento; se reconsiderará si el esquema crece (en el Sprint 4 se adopta al migrar a PostgreSQL, ver riesgo 3.27). Antes de cualquier cambio de esquema se ejecutará `python backup_bd.py` (medida 3.9.1).
* **3.19.2 Supervisión:** Al arrancar, la función `comprobar_esquema()` (`esquema.py`) compara las tablas y columnas del modelo con las de la BD y detiene el arranque con un mensaje claro si falta alguna. Los tests de `test_esquema.py` comprueban que detecta una columna que falta. Un test adicional crea una alarma por días (`POST /api/alarmas` con `repeticion: 'dias'`) y comprueba el 201 y que `GET /api/mis-alarmas` devuelve los días.
* **3.19.3 Gestión:** Si un cambio de esquema rompe el arranque, se restaura la última copia con `python backup_bd.py --restaurar` y se revierte el cambio hasta corregirlo.

### Riesgo 3.20: Datos médicos en GitHub
* **3.20.1 Reducción:** `.gitignore` con `*.db`, `backups/`, `*.db.antes_de_restaurar`, `.env`, `node_modules/` y similares. Los datos de prueba se regenerarán con `seed.py`, sin subir la base de datos.
* **3.20.2 Supervisión:** Un *pre-commit hook* (`.githooks/pre-commit`) rechaza automáticamente los commits que incluyan archivos `.db`, `.sqlite`, `.env` o `backups/`. Cada miembro lo activa una vez con `git config core.hooksPath .githooks`. Además, en cada revisión de código se comprobará `git ls-files | grep -E "\.db|backups"`, que no debe devolver nada.
* **3.20.3 Gestión:** Si se sube un `.db` con datos reales, se elimina del historial (`git rm --cached` y, si hace falta, `git filter-repo`), se cambian la `SECRET_KEY` y las contraseñas, y se avisa a las personas afectadas.

### Riesgo 3.21: Fuerza bruta del código de vinculación
* **3.21.1 Reducción:** El código de vinculación tiene 8 caracteres generados con `secrets.choice` y sin caracteres ambiguos (0/O, 1/I), caduca a los 10 minutos y es de un solo uso. En la base de datos solo se guarda su hash (SHA-256), nunca el código. El canje limita los fallos (5 cada 10 minutos por cuenta e IP) y devuelve siempre un mensaje de error genérico, sin indicar si el código no existió, caducó o ya se usó.
* **3.21.2 Supervisión:** Tests en `test_vinculos.py` de caducidad, de un solo uso y de bloqueo tras 5 fallos. Revisión periódica de la tabla de intentos fallidos para detectar patrones sospechosos.
* **3.21.3 Gestión:** Si se detecta un ataque, se invalidan todos los códigos activos, se regeneran los necesarios y se avisa al paciente afectado de los supervisores que tiene vinculados.

### Riesgo 3.22: Supervisor no autorizado accede a datos de un paciente
* **3.22.1 Reducción:** Principio de diseño: crear una cuenta de supervisor no da acceso a ningún dato. El acceso solo existe mediante un vínculo autorizado por el paciente. Cada endpoint de supervisor comprobará, mediante un único helper reutilizable (`paciente_supervisado_o_403`), que el paciente consultado pertenece a los dependientes de ese supervisor. Los vínculos pueden revocarse por ambas partes y quedan registrados en un historial con fecha y acción.
* **3.22.2 Supervisión:** **Señal:** ejecución en CI de tests de autorización (`test_atender_alerta_permisos` en `test_p5.py` y `test_supervisor_nuevo_no_ve_ningun_dato` en `test_registro.py`) y revisión de cada endpoint nuevo. **Umbral:** 100 % de respuestas `403` ante accesos sin vínculo válido. **Responsable:** Equipo de Desarrollo / CI.
* **3.22.3 Gestión:** Si se detecta un acceso indebido, se deshabilita o parchea de inmediato el endpoint afectado, se revoca el vínculo y las sesiones activas de la cuenta implicada, se conserva el historial de vínculos como evidencia y, si hubo exposición real de datos de salud, se activa el protocolo de brechas del riesgo 3.23.3.

### Riesgo 3.23: Incumplimiento del RGPD (datos de salud)
* **3.23.1 Reducción:** Los datos de salud son categoría especial (art. 9 RGPD). Su tratamiento se apoya en el consentimiento explícito del paciente (art. 6.1.a y art. 9.2.a RGPD), con minimización de datos (solo los estrictamente necesarios para SOS, alarmas y ficha médica), contraseñas cifradas (hash), vínculo autorizado por el paciente y revocable en cualquier momento, historial de vínculos y plazo de retención definido (conservación mientras la cuenta esté activa y supresión tras la baja o solicitud del titular). No se suben datos reales al repositorio (riesgo 3.20).
* **3.23.2 Supervisión:** **Señal:** lista de revisión de privacidad y permisos antes de cada entrega. **Umbral:** 100 % de endpoints de salud restringidos al titular y sus supervisores vinculados, y política de privacidad/consentimiento visible en el registro. **Responsable:** Equipo de Desarrollo.
* **3.23.3 Gestión:** Ante una brecha de seguridad se aplica el protocolo del riesgo 3.5.3 (aislar, restaurar copia sana, rotar `SECRET_KEY`), diferenciando las comunicaciones legales: **notificación a la AEPD en un máximo de 72 horas** desde que se tenga constancia (art. 33 RGPD) y **comunicación sin dilación indebida a las personas afectadas** cuando la brecha entrañe un alto riesgo para sus derechos y libertades (art. 34 RGPD). Las solicitudes de ejercicio de derechos (acceso, rectificación, supresión y revocación del vínculo) se atenderán mediante procedimiento documentado en un plazo máximo de 1 mes.

### Riesgo 3.24: Accesibilidad insuficiente para personas mayores
* **3.24.1 Reducción:** Se añadirá un panel de «Ajustes de visualización» con tamaño de letra, alto contraste, modo oscuro y opción de reducir animaciones (aprovechando las variables CSS de `base.css`). El aviso de alarma se leerá en voz alta (`speechSynthesis`), se usarán regiones `aria-live` y etiquetas en todos los campos, los estados no dependerán solo del color y los botones pequeños tendrán un tamaño táctil mínimo de 44×44 px.
* **3.24.2 Supervisión:** **Señal:** auditorías Lighthouse y axe DevTools antes y después de los cambios, junto con las sesiones con usuarios mayores (riesgo 3.10). **Umbral:** 0 violaciones críticas en axe-core y botón SOS operable sin ayuda. **Responsable:** Equipo de Desarrollo.
* **3.24.3 Gestión:** Cualquier fallo grave de accesibilidad que bloquee el botón SOS o el aviso de alarma **se corrige de inmediato en el mismo sprint** (nunca se aplaza). Los fallos menores no bloqueantes se planifican en el siguiente sprint. Los ajustes de tamaño y contraste se aplican rápidamente modificando las variables CSS centrales.

### Riesgo 3.25: Pérdida de datos al migrar el esquema
* **3.25.1 Reducción:** Antes de cualquier cambio de esquema se hace una copia con `python backup_bd.py`. Las columnas nuevas se añaden con `ALTER TABLE ... ADD COLUMN` desde `actualizar_columnas()`, que nunca borra tablas ni columnas existentes (en el Sprint 4 pasarán a añadirse con migraciones de Flask-Migrate, ver riesgo 3.27).
* **3.25.2 Supervisión:** Se comprueba el tamaño y la fecha de modificación de `app_salud.db` antes y después de cada cambio de esquema. Al arrancar, `comprobar_esquema()` detiene la aplicación si el esquema no coincide con los modelos.
* **3.25.3 Gestión:** Si una migración daña los datos, se detiene la aplicación, se restaura la última copia (`python backup_bd.py --restaurar`) y se revierte el cambio hasta corregirlo.

### Riesgo 3.26: Tests que destruyen la base de datos real
* **3.26.1 Reducción:** Los tests fijan `DATABASE_URL` en `sqlite:///:memory:` **antes** de importar `app`, de modo que nunca tocan `app_salud.db`. Los tests nuevos heredan de `BaseTest` (`base_tests.py`), que se niega a arrancar si la base de datos no es la de memoria.
* **3.26.2 Supervisión:** Los tests se ejecutan en GitHub Actions en cada *push*, con una base de datos en memoria. Antes de ejecutarlos en local se hace una copia con `python backup_bd.py`, y después se comprueba que el tamaño y la fecha de `app_salud.db` no han cambiado.
* **3.26.3 Gestión:** Si un test destruye la base de datos, se restaura la última copia con `python backup_bd.py --restaurar` y se corrige el test antes de volver a ejecutarlo.

### Riesgo 3.27: Fallo al migrar de SQLite a PostgreSQL
* **3.27.1 Reducción:** Se normalizará la URL de la base (`postgres://` a `postgresql://`), se aplicará `check_same_thread` solo con SQLite y se sustituirá el SQL no portable (`DEFAULT 0` por `DEFAULT FALSE`, `activa = 1` por `activa = TRUE`). Las columnas nuevas pasarán a añadirse con migraciones de Flask-Migrate (Alembic) en lugar de `actualizar_columnas()`. Antes de migrar se hará una copia con `python backup_bd.py`, y el script `migrar_sqlite_a_postgres.py` copiará las tablas en orden de dependencias y reajustará las secuencias de los `id`.
* **3.27.2 Supervisión:** El script compara el número de filas de cada tabla (origen y destino) y termina con error y `ROLLBACK` si no coinciden. Se probará con una copia de la base de cada miembro y con `seed.py`, y la integración continua ejecutará los tests con SQLite en memoria y con PostgreSQL.
* **3.27.3 Gestión:** Si la migración falla, se sigue trabajando con la base SQLite anterior, que no se borra, y se rehace la migración tras corregir la causa. Si se dañan datos, se restaura la última copia (riesgo 3.44).

### Riesgo 3.28: El servidor gratuito se «duerme»
* **3.28.1 Reducción:** Se creará una ruta `GET /salud` que comprueba la base de datos y responde `{"ok": true}`, y el cron externo de la tarea periódica (riesgo 3.36) la llamará cada minuto para que el servicio no se duerma. Si no es suficiente, el equipo valorará un plan de pago mínimo.
* **3.28.2 Supervisión:** Cada Sprint se medirá el tiempo de la primera petición tras un rato sin tráfico y el tiempo que tarda el aviso de un SOS en llegar al supervisor, que debe ser inferior a 10 segundos.
* **3.28.3 Gestión:** Si el servidor no responde, a los 5 segundos el paciente ve el error y el botón «Llamar al 112» (riesgo 3.1.3), y el equipo reinicia o despierta el servicio.

### Riesgo 3.29: Dependencia de servicios de terceros
* **3.29.1 Reducción:** Antes de elegir proveedor se comprobarán las condiciones vigentes de los planes gratuitos. Las variables de entorno y los pasos de despliegue se documentarán en el README, las credenciales se guardarán en el gestor de contraseñas del equipo y el código seguirá admitiendo SQLite en local mediante `DATABASE_URL`, para poder cambiar de proveedor.
* **3.29.2 Supervisión:** En cada Sprint Planning se revisarán el estado y las condiciones de los servicios usados (hosting, base de datos, Firebase y cron).
* **3.29.3 Gestión:** Si un servicio cae o cambia sus condiciones, se desplegará en el proveedor alternativo (por ejemplo, Supabase con Railway o Fly.io) usando la última copia de seguridad (riesgo 3.44). Mientras tanto, las alarmas nativas y el botón «Llamar al 112» siguen funcionando.

### Riesgo 3.30: Notificaciones push que no llegan o llegan tarde
* **3.30.1 Reducción:** El aviso del SOS se enviará con prioridad alta y en un canal (`sos`) de importancia máxima, con sonido y vibración, y desde un hilo para que el SOS no espere a Firebase. Antes de pedir el permiso de notificaciones (Android 13+) se mostrará una explicación y, si está denegado, el estado visible «Notificaciones desactivadas». Los tokens inválidos se borrarán automáticamente de la tabla de dispositivos.
* **3.30.2 Supervisión:** Se probará en móviles reales, con la aplicación cerrada y la pantalla bloqueada, en al menos 2 modelos distintos, midiendo que el aviso llega en menos de 10 segundos. Los tests simulan Firebase y comprueban que se envía un aviso por cada supervisor vinculado.
* **3.30.3 Gestión:** Se distinguen explícitamente tres estados del SOS: **registrado en servidor** (alerta guardada como `ACTIVA`), **notificación entregada** (acuse/envío confirmado a al menos un dispositivo o canal) y **atendido** (el supervisor pulsa «Marcar como atendida»). Si el envío push falla o no hay dispositivos registrados, el SOS queda **registrado en servidor**, se muestra un estado honesto al paciente (sin afirmar que el supervisor ya ha sido notificado) con acceso directo a «Llamar al 112», y se activa el escalado por canal alternativo (panel web con sonido, correo de emergencia del riesgo 3.4.3 cuando esté disponible).

### Riesgo 3.31: Alarmas nativas que no suenan o se retrasan
* **3.31.1 Reducción:** Se programarán las alarmas como notificaciones locales del sistema (funcionan con la pantalla bloqueada, la aplicación cerrada y sin internet), en un canal (`alarmas`) de importancia máxima con sonido y vibración. Se pedirán con una explicación clara el permiso de notificaciones y, en Android 12 o superior, el de alarmas exactas, y se solicitará el permiso para reprogramarlas al reiniciar el móvil.
* **3.31.2 Supervisión:** Se probará una alarma a los 2 minutos con la pantalla bloqueada, la aplicación cerrada y en segundo plano, con el ahorro de batería activado y tras reiniciar el móvil, en al menos 2 modelos. Los resultados se anotarán en `doc/Riesgo-3.12-Notificaciones-locales.md`.
* **3.31.3 Gestión:** Si una alarma no suena, siguen vigentes las medidas de los riesgos 3.7.3 (tomas pendientes de las últimas 6 horas) y 3.12.3 (el supervisor ve las alarmas sin sonar a los 15 minutos).

### Riesgo 3.32: Alarmas nativas mal programadas
* **3.32.1 Reducción:** Python numera los días desde el lunes = 0 y Capacitor desde el domingo = 1, por lo que se usará una única función de conversión (`((diaPython + 1) % 7) + 1`). `sincronizarAlarmas()` cancelará y volverá a programar todas las alarmas cada vez que se cree, pause, elimine o restaure una alarma y cuando suene, con un identificador estable por alarma. Con la aplicación nativa se desactivará el sonido web para que no se duplique con la notificación local.
* **3.32.2 Supervisión:** Se probarán los tres tipos de alarma (una vez, diaria y días elegidos) en todos los días de la semana y en el cambio de hora, comparando con `siguiente_fecha()` (riesgo 3.13.2).
* **3.32.3 Gestión:** Si una alarma suena un día incorrecto o duplicada, se corrige y, al abrir la aplicación, la sincronización completa deja las alarmas coherentes con las del servidor. Mientras tanto, el supervisor ve las tomas sin confirmar.

### Riesgo 3.33: Datos médicos visibles en la pantalla de bloqueo
* **3.33.1 Reducción:** Regla de equipo (minimización RGPD, art. 5.1.c y art. 9): ninguna notificación incluirá datos médicos (medicamento, dosis o diagnóstico), solo el nombre del paciente y el tipo de aviso («Aviso de María»). El detalle se ve al abrir la aplicación con la sesión iniciada, cuya base jurídica es el consentimiento explícito (art. 6.1.a y 9.2.a RGPD) con retención limitada a la vigencia de la cuenta.
* **3.33.2 Supervisión:** Un segundo miembro revisará los textos de cada notificación nueva en `notificaciones.py` y los tests comprobarán que el título y el cuerpo no contienen campos médicos.
* **3.33.3 Gestión:** Si una notificación expone datos médicos, se corrige el texto y se despliega de inmediato; si hubo datos reales expuestos, se aplica el protocolo del riesgo 3.23.3.

### Riesgo 3.34: Avisos o datos para quien ya no debería recibirlos
* **3.34.1 Reducción:** Al cerrar sesión se llamará a `DELETE /api/dispositivos` para borrar el token del móvil, y si un móvil cambia de cuenta su token se reasigna al nuevo usuario. Al desvincular a un supervisor se revoca su acceso a los datos y a las alertas, y cada envío consulta los vínculos vigentes del paciente.
* **3.34.2 Supervisión:** Tests de que un supervisor no vinculado o desvinculado no recibe avisos ni ve datos, y de que tras cerrar sesión desaparece el token del móvil.
* **3.34.3 Gestión:** Si un aviso llega a la persona equivocada, se borra el token, se revoca el vínculo, se cambia la contraseña de la cuenta implicada y se avisa al paciente (como en el riesgo 3.22.3).

### Riesgo 3.35: Avisos duplicados o repetidos
* **3.35.1 Reducción:** Una tabla de avisos enviados (único por tipo y clave) con las funciones `ya_avisado` y `marcar_avisado` evitará repetir un aviso. La tarea periódica la llamará un cron externo y el servidor arrancará con un solo proceso (`--workers 1`), en lugar de usar un planificador interno que duplicaría los avisos con varios procesos.
* **3.35.2 Supervisión:** Tests de idempotencia: una toma sin confirmar genera un único aviso y otra toma genera otro distinto. El log de envíos (solo tipo e id) se revisará en cada Sprint.
* **3.35.3 Gestión:** Si el supervisor recibe avisos repetidos, se desactiva el envío del tipo afectado mientras se corrige. Los avisos del SOS no se desactivan nunca.

### Riesgo 3.36: La tarea periódica del servidor no se ejecuta
* **3.36.1 Reducción:** Un endpoint `POST /interno/tick`, protegido con un token en la cabecera `X-Cron-Token`, ejecutará las comprobaciones (tomas sin confirmar, alarmas sin sonar y check-in no realizado). Lo llamará cada minuto un cron externo gratuito (cron-job.org o un Cron Job de Render), que además mantiene despierto el servicio (riesgo 3.28).
* **3.36.2 Supervisión:** Se registrará con logging cada ejecución y se comprobará que no pasan más de 5 minutos sin ejecutarse. El token no se subirá al repositorio (riesgo 3.15).
* **3.36.3 Gestión:** Si la tarea no se ejecuta, el panel del supervisor sigue mostrando las tomas sin confirmar y las alarmas sin sonar al abrirlo (riesgos 3.7.2 y 3.12.3), y el equipo lanza la tarea a mano mientras se repara el cron.

### Riesgo 3.37: Falsa sensación de seguridad con el check-in
* **3.37.1 Reducción:** El check-in se presentará siempre como un complemento y no como un sustituto del SOS ni de la confirmación de tomas. El panel del supervisor mostrará su estado junto a las tomas y las alertas. Se registrará un solo «Estoy bien» al día, con su hora y un estado de ánimo opcional.
* **3.37.2 Supervisión:** En las sesiones con usuarios (riesgo 3.10) se comprobará si pacientes y supervisores interpretan bien el check-in, y se revisará si se pulsa por costumbre, siempre a la misma hora y sin variar el estado de ánimo.
* **3.37.3 Gestión:** Si se detecta un uso rutinario, se ajusta el diseño (por ejemplo, haciendo obligatorio el estado de ánimo). Ante cualquier duda, el supervisor llamará al paciente, y seguirá recibiendo los avisos de tomas sin confirmar.

### Riesgo 3.38: La cuenta atrás del SOS retrasa una emergencia real
* **3.38.1 Reducción:** La cuenta atrás será de solo 3 segundos, con un botón «Cancelar» grande y lectura en voz alta si el paciente la tiene activada. Si no se cancela, la alerta se envía al terminar sin ningún retraso adicional, y el SOS no dependerá de nada más de la pantalla (riesgo 3.18).
* **3.38.2 Supervisión:** En las pruebas con usuarios de la tercera edad (riesgo 3.10) se comprobará si entienden la cuenta atrás y si pueden cancelar o dejarla pasar, midiendo el tiempo desde que pulsan hasta que la alerta aparece en el panel.
* **3.38.3 Gestión:** Si la cuenta atrás retrasa o confunde, se reduce su duración o se elimina, volviendo al envío inmediato.

### Riesgo 3.39: Bloqueos entre paquetes de trabajo del sprint
* **3.39.1 Reducción:** Los contratos entre paquetes se acuerdan el primer día y no se cambian sin avisar (URL pública y base PostgreSQL y proyecto móvil el día 3, y funciones de notificación primero como *stub*). Siguiendo la política acordada en las retrospectivas de los Sprints 3 y 4, **no se crean ramas nuevas: todo el equipo trabaja directamente sobre la rama `main`** mediante cambios pequeños, en archivos separados siempre que sea posible (cambios mínimos en `app.py` y `conexion.js`, un único responsable para `AndroidManifest.xml` y `build.gradle`), ejecutando los tests antes de subir y con revisión cruzada por otro miembro del equipo.
* **3.39.2 Supervisión:** Daily con 3 frases por persona (qué hice, qué haré y qué me bloquea) y revisión de los hitos de los días 3, 5, 7 y 9. Si algo se retrasa, se avisa ese mismo día.
* **3.39.3 Gestión:** Quien dependa de un paquete retrasado trabaja con *stubs*, con tests de servidor o con la URL local, y las tareas pequeñas se pasan a quien vaya más desahogado. Si aun así no se llega, se aplica el recorte de funciones del riesgo 3.6.3.

### Riesgo 3.40: Curva de aprendizaje de tecnologías nuevas
* **3.40.1 Reducción:** Las tareas se dividen en bloques de 3 a 10 horas con una explicación paso a paso, se documenta cada tecnología nueva en el README o la wiki y se reutiliza el código existente (Capacitor carga la web ya desplegada en lugar de reescribir la aplicación).
* **3.40.2 Supervisión:** En el Daily se comprobará si alguien lleva más de 24 horas atascado (riesgo 3.6.2), y se estimarán las tareas con Planning Poker en el Sprint Planning.
* **3.40.3 Gestión:** Se pide ayuda a otro miembro del equipo o al profesor y se reparten las tareas pequeñas. Si no se llega, se prioriza lo crítico (SOS, alarmas y avisos al supervisor) sobre lo accesorio (check-in y PWA).

### Riesgo 3.41: Aplicación móvil en blanco o con el SOS inutilizable
* **3.41.1 Reducción:** La aplicación web y móvil incorpora una pantalla propia (`/offline`, servida por el Service Worker precacheado) cuando no pueda conectar con el servidor, manteniendo visible y funcional el botón «Llamar al 112» (enlace directo `tel:112`) sin requerir datos móviles. En el APK se declarará el permiso de cámara, con un plugin nativo de escaneo como alternativa si la cámara del `WebView` falla.
* **3.41.2 Supervisión:** Pruebas en al menos 2 modelos de móvil (instalar, iniciar sesión, SOS, QR, botón atrás, modo avión y cierre y reapertura), que se anotarán en las secciones 1 y 6 de `doc/PRUEBAS_MANUALES.md`.
* **3.41.3 Gestión:** Si la aplicación falla, el paciente usa el navegador o la PWA y llama al 112. Como la aplicación carga la web desplegada, la mayoría de las correcciones se publican en el servidor sin recompilar el APK.

### Riesgo 3.42: Usuarios de iPhone sin cobertura completa
* **3.42.1 Reducción:** La aplicación nativa es solo para Android, así que se ofrece la PWA instalable como alternativa funcional para quien no pueda instalar el APK (usuarios de iPhone con Safari). Se añade soporte para modo pantalla completa (`apple-mobile-web-app-capable`), iconos táctiles e interfaz autónoma. En el README se documentará que en iPhone no hay avisos push en segundo plano con la aplicación cerrada y se recomendará Android al supervisor que los necesite.
* **3.42.2 Supervisión:** Prueba manual de la PWA en Safari de un iPhone, comprobación de la pantalla `/offline` y revisión con la auditoría de Lighthouse PWA. Se preguntará a los usuarios de prueba qué móviles utilizan.
* **3.42.3 Gestión:** Dado que en iPhone no hay push en segundo plano con la app cerrada, al registrar un SOS se mantiene la distinción entre **registrado en servidor**, **notificación entregada** y **atendido**. No se dependerá solo de que el supervisor tenga el panel abierto: si no existe otro canal con entrega confirmada (por ejemplo, otro supervisor con Android o correo de emergencia del riesgo 3.4.3 una vez implementado), el sistema informará al paciente de que el aviso está registrado pero pendiente de entrega y priorizará la llamada directa al 112. En un sprint posterior se valorará una aplicación iOS con Capacitor.

### Riesgo 3.43: Datos de salud alojados fuera de la UE o sin garantías
* **3.43.1 Reducción:** El servidor y la base de datos en la nube se crearán en una región de la Unión Europea (Frankfurt) y se comprobarán las condiciones del proveedor (contrato de encargado del tratamiento conforme al art. 28 RGPD, ubicación en el EEE, retención y copias). El tratamiento se ampara en el consentimiento explícito del paciente (art. 6.1.a y 9.2.a RGPD), con procedimiento de ejercicio de derechos (acceso, rectificación y supresión). Las copias de seguridad se guardarán fuera del repositorio y las notificaciones no incluirán datos médicos (riesgo 3.33).
* **3.43.2 Supervisión:** Antes de cada entrega se comprobará con la lista de revisión del riesgo 3.23.2 que la región y el proveedor siguen siendo los acordados y que solo accede al servidor el equipo.
* **3.43.3 Gestión:** Si se descubre que los datos están alojados fuera de la UE o sin garantías, se migran a una región de la UE y, si hubo exposición de datos, se aplica el protocolo del riesgo 3.23.3.

### Riesgo 3.44: Copias de seguridad que dejan de funcionar con PostgreSQL
* **3.44.1 Reducción:** Implementado `backend/backup_pg.py`, que realiza copias con `pg_dump --format=custom`, guarda recuentos en `.recuentos.json`, verifica la legibilidad con `pg_restore --list`, aplica rotación (`--conservar`) y permite restaurar en transacción única (`--restaurar` / `--forzar`) comprobando el recuento de filas por tabla (documentado en `Despliegue.md` y `README.md`).
* **3.44.2 Supervisión:** **Señal:** ejecución de `backend/tests/test_backup_pg.py` (21 tests unitarios simulados en verde) y prueba manual de copia y restauración en `PRUEBAS_MANUALES.md`. **Umbral:** 0 fallos en tests unitarios y ensayo real de ida y vuelta sobre PostgreSQL ejecutado con éxito (actualmente `TestIdaYVueltaConPostgreSQL` pendiente de ejecución contra instancia PostgreSQL real). **Responsable:** Equipo de Desarrollo.
* **3.44.3 Gestión:** Si una copia está vacía o dañada, se usa la anterior o la copia automática del proveedor y se restaura con `pg_restore`. Después se pide a los supervisores que verifiquen el estado de sus dependientes (como en 3.9.3).

### Riesgo 3.45: Caché de la PWA con datos antiguos
* **3.45.1 Reducción:** El *Service Worker* (`frontend/static/sw.js`) solo guarda en caché los archivos estáticos (`/static/*`) y la pantalla `/offline`. **Nunca cachea rutas `/api/*` ni llamadas no-GET**, asegurando que datos de salud y botón SOS siempre viajen en vivo. La caché está versionada (`CACHE_VERSION = 'app-salud-v1'`) y en el evento `activate` se eliminan automáticamente las versiones obsoletas.
* **3.45.2 Supervisión:** Verificado mediante tests automatizados en `backend/test_pwa.py` (`test_service_worker_servido_desde_raiz_con_cabeceras`), la sección 6 de `doc/PRUEBAS_MANUALES.md` y la auditoría de Lighthouse PWA.
* **3.45.3 Gestión:** Si se detectan assets obsoletos en clientes, se incrementa `CACHE_VERSION` en `sw.js` y se despliega: al activarse el nuevo worker, todos los clientes purgan su almacenamiento local automáticamente.

 
## 4. Planificación Temporal
* Revisión en cada **Sprint Planning** para recalcular probabilidades.
* Revisión en cada **Sprint Retrospective** para evaluar si los planes de contingencia fueron eficaces.


## 5. Resumen
La gestión proactiva nos permite identificar que la mayor vulnerabilidad de la app no está en el diseño visual, sino en la solidez de las comunicaciones en red y el backend. Estas medidas de reducción y contención aseguran que la plataforma ofrezca un entorno confiable para el paciente.