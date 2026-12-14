# Historias de Usuario
 
> **Product Backlog de SaludOS: cada historia incluye la justificación de por qué cumple el criterio INVEST, sus criterios de aceptación, su tamaño y su prioridad.**
 
En este apartado de la Wiki se recogen las historias de usuario del proyecto. Todas han sido revisadas con el criterio **INVEST** y con Scrum. En lugar de una descripción genérica, cada historia explica, letra por letra, por qué cumple INVEST.
 
---
 
## Cómo leer esta página
 
| Elemento | Significado |
|---|---|
| **[COMPLETADA]** | La historia cumple todos sus criterios de aceptación. |
| **[PARCIAL]** | La implementación principal y sus pruebas unitarias están listas, pero falta una validación o ensayo final en entorno real. |
| **[PENDIENTE]** | La historia aún no está desarrollada (Product Backlog). |
| **Prioridad** | MUY ALTA, ALTA, MEDIA y BAJA. |
| **Tamaño** | PEQUEÑO, MEDIANO y GRANDE. |
 
### El criterio INVEST
 
| Letra | Criterio | Pregunta que debe poder responderse con «sí» |
|---|---|---|
| **I** | Independiente | ¿Se puede desarrollar y probar sin depender de otra historia concreta? |
| **N** | Negociable | ¿Describe el qué y el para qué, dejando los detalles técnicos abiertos? |
| **V** | Valiosa | ¿Aporta valor a un usuario real (paciente o supervisor)? |
| **E** | Estimable | ¿El equipo tiene información suficiente para estimar su esfuerzo? |
| **S** | Pequeña (Small) | ¿Cabe en un sprint y tiene un alcance acotado? |
| **T** | Testable | ¿Tiene criterios de aceptación medibles que cualquiera puede comprobar? |
 
---
 
## Definición del MVP y dependencias entre historias

### Alcance del Producto Mínimo Viable (MVP)
El MVP de **SaludOS** garantiza el flujo completo de seguridad y medicación básica:
1. **Acceso y vínculo seguro:** registro/inicio de sesión por rol y vinculación autorizada paciente–supervisor (HU 13, 16, 20, 22).
2. **Emergencias (SOS):** botón SOS accesible con confirmación de estado real y alternativa directa al 112, panel del supervisor y atención de alertas sin duplicados (HU 1, 2, 3, 4, 24).
3. **Medicación básica:** creación/activación de alarmas, disparo a su hora y confirmación de tomas (HU 6, 7, 8, 14, 21, 26, 27).

### Dependencias inherentes entre historias

| Historia(s) | Depende de | Motivo funcional |
|---|---|---|
| HU 2, 3, 4, 24, 39 | HU 1 | El panel, la confirmación, el control de duplicados y el push requieren la emisión del SOS. |
| HU 4, 15, 17, 18, 30, 42, 44, 47 | HU 13, 16 | El supervisor solo accede a datos, alertas o avisos tras existir un vínculo autorizado. |
| HU 14, 29, 30, 32, 44 | HU 6, 21 | Las tomas y su seguimiento dependen de tener alarmas programadas que se disparen. |
| HU 38, 39 | HU 36, 37 | Las alarmas nativas y las notificaciones push requieren servidor en la nube y app instalable. |
| HU 47 | HU 46 | El aviso por ausencia de check-in depende de la funcionalidad de check-in diario. |

### Tabla de equivalencia de IDs (Sprints 0–4 y bloques)

Para mantener la trazabilidad entre los documentos de Sprint, las revisiones RTF y el Product Backlog unificado (`1`–`47`):

| Nomenclatura anterior / bloque | IDs en `Historias-de-Usuario.md` | Alcance |
|---|---|---|
| Bloque A (Sistema de Alertas) | HU 1 – HU 4, HU 24 – HU 25, HU 33, HU 35 | SOS, panel en tiempo real, atención y duplicados |
| Bloque B (Persistencia y Alarmas) | HU 5 – HU 10, HU 21, HU 26 – HU 28 | BD, copias de seguridad, motor de alarmas y reloj |
| Bloque C (Salud y Vínculos) | HU 11 – HU 18, HU 29 – HU 32, HU 41 – HU 42 | Peso, tomas, adherencia, ficha médica y vinculación |
| Bloque D (Interfaz y Cuentas) | HU 19 – HU 20, HU 22 – HU 23, HU 34 | Pantalla inicial, registro, login y accesibilidad |
| Bloque FG / Sprint 4 (`HU-A1..D2`) | HU 36 – HU 40, HU 43 – HU 47 | Nube, app instalable, alarmas nativas, push, preferencias y check-in |

> **Nota sobre tareas técnicas de infraestructura (`36`, `37`, `40`):** Las historias 36 (Base de datos en la nube), 37 (Aplicación instalable) y 40 (Nombre y logo) corresponden a tareas técnicas/arquitectónicas habilitadoras del Sprint 4 y se mantienen numeradas en el índice para conservar las referencias cruzadas con `Sprint-4.md` y el Plan RSGR.

---
 
## Índice de historias
 
| ID | Historia | Estado | Tamaño | Prioridad |
|---|---|---|---|---|
| 1 | Botón SOS del paciente | Completada | Mediano | Muy alta |
| 2 | Panel interactivo del supervisor | Completada | Mediano | Muy alta |
| 3 | Confirmación de envío del SOS | Completada | Pequeño | Alta |
| 4 | Marcar alerta como atendida | Completada | Pequeño | Alta |
| 5 | Persistencia de la información | Completada | Mediano | Muy alta |
| 6 | Alarma a la hora programada | Completada | Grande | Muy alta |
| 7 | Activar y desactivar alarmas | Completada | Mediano | Media |
| 8 | Consultar alarmas programadas | Completada | Pequeño | Media |
| 9 | Copias de seguridad periódicas | Parcial | Pequeño | Alta |
| 10 | Advertencia de reloj desajustado | Completada | Pequeño | Alta |
| 11 | Registro de peso y estadísticas | Completada | Mediano | Media |
| 12 | Alarmas que se repiten solas | Completada | Mediano | Alta |
| 13 | Vinculación supervisor-dependiente | Completada | Mediano | Alta |
| 14 | Confirmar la toma de medicación | Completada | Mediano | Muy alta |
| 15 | Historial y gráfica de adherencia | Completada | Grande | Alta |
| 16 | Código seguro o QR de un solo uso | Completada | Mediano | Muy alta |
| 17 | Supervisor en modo lectura | Completada | Mediano | Alta |
| 18 | Varios dependientes por pestañas | Completada | Grande | Media |
| 19 | Pantalla de inicio clara | Completada | Pequeño | Media |
| 20 | Registro de perfil | Completada | Pequeño | Muy alta |
| 21 | Crear una alarma sencilla | Completada | Pequeño | Muy alta |
| 22 | Inicio de sesión seguro | Completada | Grande | Muy alta |
| 23 | Voz y alto contraste | Completada | Grande | Muy alta |
| 24 | Alerta SOS única | Completada | Pequeño | Alta |
| 25 | Solo supervisores vinculados atienden alertas | Completada | Pequeño | Muy alta |
| 26 | Nadie más modifica mis alarmas | Completada | Pequeño | Alta |
| 27 | Validación de hora, fecha y descripción | Completada | Pequeño | Media |
| 28 | Alarmas repetitivas en los días elegidos | Completada | Mediano | Alta |
| 29 | Tomas sin confirmar de las últimas 6 h | Completada | Pequeño | Alta |
| 30 | Supervisor: tomas sin confirmar de 24 h | Completada | Pequeño | Alta |
| 31 | Consultar mis datos de salud | Completada | Pequeño | Media |
| 32 | Registro de mis tomas | Completada | Pequeño | Media |
| 33 | Cancelar un SOS accidental | Pendiente | Pequeño | Media |
| 34 | Registro diario de sueño y ánimo | Pendiente | Mediano | Media |
| 35 | Historial de quién atendió cada SOS | Pendiente | Pequeño | Media |
| 36 | Base de datos en la nube | Completada | Grande | Muy alta |
| 37 | Aplicación instalable | Completada | Grande | Muy alta |
| 38 | Alarmas con pantalla bloqueada | Completada | Grande | Muy alta |
| 39 | Notificación Push del SOS | Completada | Grande | Muy alta |
| 40 | Nombre y logo de la aplicación | Completada | Pequeño | Baja |
| 41 | Modificar la ficha médica | Completada | Pequeño | Media |
| 42 | Desvincular a un supervisor | Completada | Pequeño | Alta |
| 43 | Vincularse desde el móvil | Completada | Mediano | Alta |
| 44 | Aviso de toma sin confirmar (15 min) | Completada | Mediano | Alta |
| 45 | Elegir qué notificaciones recibo | Completada | Pequeño | Baja |
| 46 | Check-in diario «Estoy bien» | Completada | Mediano | Alta |
| 47 | Aviso de check-in no realizado | Completada | Mediano | Alta |
 
---
 
## Bloque A: Sistema de Alertas y Conexión en Tiempo Real
 
### Historia 1. Botón SOS del paciente
 
**[COMPLETADA] 1. Como usuario dependiente, en una situación de emergencia quiero pulsar un botón SOS en la página web para enviar una señal de auxilio inmediata al sistema.**
 
**Descripción (justificación INVEST):**
* **Independiente:** constituye el módulo principal de auxilio y se desarrolla y prueba de forma autónoma (creación de la alerta mediante petición al backend y registro en base de datos), sin acoplarse al resto de funcionalidades de la aplicación.
* **Negociable:** fija el qué (emitir una señal de auxilio inmediata) y el para qué (solicitar ayuda en una emergencia), pero deja abierto el diseño visual del botón, su ubicación exacta en la interfaz y el protocolo de envío al servidor.
* **Valiosa:** aporta un valor crítico de seguridad, ya que permite a una persona dependiente en situación de riesgo solicitar ayuda inmediata con un solo toque desde un botón visible en todo momento.
* **Estimable:** el alcance técnico está claramente acotado entre una interfaz sencilla en la pantalla principal, la llamada asíncrona al endpoint del backend, el registro de la alerta y el control de errores de red.
* **Pequeña:** se limita a un único flujo (pulsación del botón, petición al servidor, creación del registro de alerta activa y gestión de fallo), por lo que se implementa y valida cómodamente en un sprint.
* **Testable:** se puede verificar comprobando que, tras pulsar el botón con sesión iniciada, la alerta se registra con fecha y hora y queda disponible para los supervisores vinculados, y que ante un fallo de red se activa la contingencia prevista.

**Criterios de aceptación:**
* El botón SOS debe ser visible, de un color llamativo y accesible siempre desde la pantalla principal del paciente, sin tener que entrar en otros apartados.
* Al pulsarlo con la sesión iniciada, se crea una alerta activa con su fecha y hora, que aparece en el panel de los supervisores vinculados al paciente (ver historia 2).
* Si el envío falla, se aplican los avisos de error y el botón «Llamar al 112» definidos en la historia 3.

**Tamaño:** MEDIANO (Su dificultad es moderada: la parte visual es sencilla, pero requiere implementar la petición asíncrona al backend, la persistencia de la alerta con marca temporal y el control robusto de errores de red o servidor para no dejar al paciente sin respuesta en una emergencia.)
 
**Prioridad:** MUY ALTA (Al tratarse de una aplicación orientada a la salud y al cuidado de personas dependientes, disponer de un sistema de llamada de emergencia inmediato es vital para atender situaciones críticas.)
 
---
 
### Historia 2. Panel interactivo del supervisor
 
**[COMPLETADA] 2. Como usuario supervisor, quiero ver un panel interactivo que se actualice en tiempo real para conocer el estado de las alertas de mi familiar al instante.**
 
**Descripción (justificación INVEST):**
* **Independiente:** es un módulo autónomo de monitorización que puede construirse y probarse simulando alertas en la base de datos o mediante peticiones de prueba, sin esperar a la interfaz del paciente.
* **Negociable:** define la necesidad de ver las alertas al instante y recibir aviso visual y sonoro, pero deja abierta la disposición visual del panel y la técnica de actualización automática (polling periódico, eventos del servidor o WebSockets).
* **Valiosa:** permite al supervisor detectar emergencias en cuestión de segundos e intervenir de inmediato gracias a los indicadores visuales y sonoros.
* **Estimable:** el equipo conoce las piezas implicadas (consulta filtrada por vínculos en el backend, actualización periódica del DOM sin recargar y reproducción de audio), lo que permite estimar el esfuerzo con precisión.
* **Pequeña:** se centra en una única vista de supervisión que consulta y muestra en vivo las alertas activas de los dependientes vinculados, cabiendo perfectamente en un sprint.
* **Testable:** tiene criterios objetivos y medibles (recepción en menos de 10 segundos sin recargar la página, aviso sonoro y filtrado por vínculo) que se comprueban con alertas de prueba.

**Criterios de aceptación:**
* El usuario supervisor debe recibir una notificación en el panel, en menos de 10 segundos y sin recargar la página, si algún familiar manda una alerta (con el panel abierto).
* El usuario supervisor debe ser avisado con una alarma sonora y con una interfaz visual en caso de recibir una alerta.
* El panel solo muestra alertas de los familiares dependientes vinculados a ese supervisor.

**Tamaño:** MEDIANO (Su dificultad reside en la actualización automática y fluida del panel sin recargar la página, la gestión de la reproducción sonora en el navegador y el filtrado estricto de alertas según los vínculos entre cuentas.)
 
**Prioridad:** MUY ALTA (El sistema de emergencias del paciente pierde su utilidad si no existe un panel receptor que avise al instante al supervisor, por lo que su implementación es imprescindible.)
 
---
 
### Historia 3. Confirmación de envío del SOS
 
**[COMPLETADA] 3. Como usuario dependiente, quiero recibir una confirmación cuando mi señal SOS haya sido enviada correctamente para saber que mi petición de ayuda ha sido recibida.**
 
**Descripción (justificación INVEST):**
* **Independiente:** solo regula la respuesta visual y la gestión de errores tras accionar el auxilio, por lo que puede desarrollarse y probarse de forma aislada simulando respuestas de éxito, error o retardo del servidor.
* **Negociable:** exige informar con claridad del resultado del envío y ofrecer una alternativa ante fallo, pero deja abierto el estilo visual del mensaje y del botón de llamada de emergencia.
* **Valiosa:** aporta tranquilidad inmediata al paciente en un momento de crisis, evita pulsaciones repetidas por incertidumbre y ofrece una vía directa al 112 si no hay conectividad.
* **Estimable:** el trabajo está completamente acotado a manejar los estados de la promesa de envío (éxito, error HTTP/red y timeout de 5 segundos) y actualizar la interfaz.
* **Pequeña:** tiene una complejidad muy reducida, limitada a dos desenlaces claros (confirmación o contingencia con acceso telefónico al 112).
* **Testable:** se valida directamente forzando respuestas de éxito, errores del servidor, cortes de red o latencias superiores a 5 segundos.

**Criterios de aceptación:**
* Se distinguen tres estados del aviso: **registrado en servidor**, **notificación entregada** (al menos un dispositivo/canal ha recibido el aviso) y **atendido** (el supervisor marca la alerta).
* Si la alerta queda registrada en servidor y existe entrega confirmada, la aplicación muestra la confirmación correspondiente al paciente; si queda registrada sin confirmación de entrega (por ejemplo, sin dispositivos activos), informa con honestidad del estado pendiente de entrega y mantiene visible el botón «Llamar al 112».
* Si el envío falla (sin conexión, sesión caducada o error del servidor) o tarda más de 5 segundos, la aplicación muestra un mensaje de error y el botón «Llamar al 112». Los 5 segundos se cuentan desde que se envía la alerta (si hay cuenta atrás de cancelación, desde que termina; ver historia 33).

**Tamaño:** PEQUEÑO (Su dificultad es baja, ya que se limita a evaluar el resultado y el tiempo de respuesta de la petición al servidor para mostrar el aviso de confirmación o la alternativa de llamada al 112 en la interfaz.)
 
**Prioridad:** ALTA (Proporcionar certeza al usuario en una situación de crisis es fundamental para reducir la angustia, evitar reintentos innecesarios y garantizar una salida segura si falla la conexión.)
 
---
 
### Historia 4. Marcar alerta como atendida
 
**[COMPLETADA] 4. Como usuario supervisor, quiero poder marcar una alerta como atendida para indicar que ya he gestionado la situación.**
 
**Descripción (justificación INVEST):**
* **Independiente:** gestiona únicamente la transición de estado de una alerta existente en la base de datos y su reflejo en pantalla, pudiendo probarse con alertas de prueba sin depender de otros módulos.
* **Negociable:** fija que la alerta pase a estado «Atendida» conservando su marca temporal original, pero deja abierto el diseño del botón o control de cierre en la tarjeta de alerta.
* **Valiosa:** permite al supervisor cerrar formalmente la emergencia, silenciar la alarma en curso y evitar que otros supervisores dupliquen esfuerzos sobre un incidente ya resuelto.
* **Estimable:** el esfuerzo es predecible y acotado: un botón en la interfaz, una petición de actualización al backend y el cambio de estado en base de datos.
* **Pequeña:** se limita a una única operación de actualización de estado sobre el registro de alerta, por lo que se completa rápidamente dentro de un sprint.
* **Testable:** se comprueba pulsando la opción sobre una alerta activa y verificando que su estado cambia inmediatamente en la interfaz y en la base de datos, conservando la fecha y hora de emisión.

**Criterios de aceptación:**
* El supervisor debe ver una opción de «Marcar como atendida» en cada alerta activa y, al pulsarla, el estado de la alerta pasa inmediatamente a «Atendida» (en pantalla y en la base de datos).
* La alerta conserva la fecha y hora en que se emitió (la fecha y hora de atención y el supervisor que la atendió se registran en la historia 35).
* Solo un supervisor vinculado al paciente puede atender la alerta (ver historia 25).

**Tamaño:** PEQUEÑO (Su dificultad es baja porque solo implica añadir un control de acción en el panel y un endpoint que actualice el estado de la alerta en la base de datos.)
 
**Prioridad:** ALTA (Es una medida esencial para coordinar la gestión de emergencias y evitar duplicidad de actuaciones cuando hay más de un supervisor pendiente.)
 
---
 
## Bloque B: Motor de Tiempo y Persistencia de Datos
 
### Historia 5. Persistencia de la información
 
**[COMPLETADA] 5. Como usuario dependiente o supervisor, quiero que la aplicación guarde toda mi información y configuración para no perder mis datos si el programa se reinicia.**
 
**Descripción (justificación INVEST):**
* **Independiente:** aborda la capa de almacenamiento persistente de usuarios, alarmas y preferencias de forma desacoplada de la interfaz gráfica, pudiendo verificarse mediante pruebas de base de datos y API.
* **Negociable:** exige garantizar que no se pierdan datos tras cierres o reinicios, pero deja abierta la elección del motor de base de datos, el ORM y la estructura interna de tablas.
* **Valiosa:** evita que el usuario pierda su historial, configuración y alarmas médicas cada vez que cierra la aplicación o se reinicia el servidor.
* **Estimable:** la complejidad está bien definida en torno al diseño del esquema relacional, la inicialización de tablas y la lectura/escritura transaccional.
* **Pequeña:** se centra únicamente en asegurar el guardado y la recuperación persistente de las entidades del sistema, con un alcance asumible en un sprint.
* **Testable:** se verifica creando o modificando datos, reiniciando el servidor o la aplicación y comprobando que toda la información se recupera intacta.

**Criterios de aceptación:**
* Si se cierra la aplicación o se reinicia el servidor, no se deben perder los datos.
* Se debe poder modificar la información personal por si hubiera algún cambio (ver historia 20).

**Tamaño:** MEDIANO (Su dificultad es moderada, ya que requiere diseñar el esquema relacional de la base de datos, gestionar las conexiones y asegurar la integridad transaccional de los datos ante reinicios.)
 
**Prioridad:** MUY ALTA (Sin persistencia real la aplicación sería inutilizable en el día a día, pues se perderían perfiles, configuraciones y recordatorios médicos críticos.)
 
---
 
### Historia 6. Alarma a la hora programada
 
**[COMPLETADA] 6. Como usuario, quiero que el sistema mande una alerta a la hora programada de la alarma para que me avise en el momento exacto.**
 
**Descripción (justificación INVEST):**
* **Independiente:** constituye un motor de comprobación temporal propio en el cliente mientras la aplicación está abierta, que puede probarse con alarmas simuladas sin depender de otros módulos.
* **Negociable:** fija el disparo puntual del aviso a la hora programada, pero deja abierta la forma visual del aviso, el sonido utilizado y el mecanismo de comprobación del reloj.
* **Valiosa:** garantiza que el usuario reciba a tiempo recordatorios vitales como la toma de medicación o citas médicas, dando sentido práctico a la creación de alarmas.
* **Estimable:** las tareas técnicas están identificadas (comprobación periódica de la hora, control de duplicados en el minuto, reproducción de audio con manejo de bloqueo del navegador y aviso visual/oral).
* **Pequeña:** aunque es de tamaño grande por la gestión de tiempo real y audio en navegador, se acota a un único flujo (disparar una alarma activa a su hora) que cabe en un sprint.
* **Testable:** se verifica programando una alarma para el minuto siguiente y comprobando que se dispara el aviso visual, el sonido (o el botón de activación si el navegador lo bloquea) y la lectura en voz alta si está activa.

**Criterios de aceptación:**
* La alarma debe sonar a la hora programada con la aplicación abierta; si el navegador bloquea el sonido, la pantalla ofrece un botón para activarlo.
* El aviso debe mostrarse como un mensaje visual destacado en pantalla y con sonido, y leerse en voz alta si el usuario lo tiene activado (ver historia 23).

**Tamaño:** GRANDE (Su dificultad es alta porque implica sincronizar un motor de tiempo en el cliente sin disparar avisos duplicados, sortear las políticas de reproducción automática de audio de los navegadores y coordinar aviso visual, sonoro y síntesis de voz.)
 
**Prioridad:** MUY ALTA (Es el núcleo funcional de los recordatorios médicos: crear alarmas carecería de valor si el sistema no avisase en el momento exacto.)
 
---
 
### Historia 7. Activar y desactivar alarmas
 
**[COMPLETADA] 7. Como usuario, quiero poder activar y desactivar mis alarmas para decidir cuándo quiero recibir sus avisos.**
 
**Descripción (justificación INVEST):**
* **Independiente:** gestiona únicamente el estado booleano de activación de cada alarma existente, pudiendo desarrollarse y probarse de forma aislada sobre el listado de alarmas.
* **Negociable:** exige permitir pausar y reanudar alarmas sin borrarlas, pero deja libre el tipo de control visual (interruptor, botón o casilla) y los detalles de la petición de actualización.
* **Valiosa:** aporta comodidad y control al usuario, permitiéndole pausar temporalmente recordatorios sin perder su configuración ni tener que crearlos de nuevo.
* **Estimable:** el esfuerzo es claro y se reparte entre el control interactivo en la interfaz, la petición de actualización parcial al servidor, el control de propiedad y la persistencia en base de datos.
* **Pequeña:** se limita a conmutar el estado activa/inactiva de una alarma y reflejarlo de manera persistente, por lo que entra holgadamente en un sprint.
* **Testable:** se comprueba cambiando el estado de una alarma, recargando o reabriendo la aplicación y verificando que conserva el estado elegido y que otro usuario no puede alterarlo.

**Criterios de aceptación:**
* Cada alarma tiene un interruptor que indica si está activa o inactiva.
* El estado de la alarma se mantiene aunque se cierre la aplicación.
* Solo el propietario de la alarma puede cambiar su estado (ver historia 26).

**Tamaño:** MEDIANO (Su dificultad es moderada, ya que requiere conectar el interruptor de la interfaz con un endpoint específico en el backend, verificar la propiedad del registro y garantizar que el estado persiste entre sesiones.)
 
**Prioridad:** MEDIA (Aporta flexibilidad y comodidad en la gestión diaria de rutinas, aunque no bloquea el funcionamiento básico de creación y disparo de alarmas.)
 
---
 
### Historia 8. Consultar alarmas programadas
 
**[COMPLETADA] 8. Como usuario, quiero poder consultar mis alarmas programadas para saber qué avisos tengo pendientes y a qué hora se producirán.**
 
**Descripción (justificación INVEST):**
* **Independiente:** es una vista de solo lectura sobre las alarmas almacenadas del usuario, por lo que se construye y prueba con datos existentes o de prueba sin interferir en otras pantallas.
* **Negociable:** exige mostrar las alarmas del usuario con su hora y estado, pero deja abierto el diseño de tarjetas o listado y su ordenación visual.
* **Valiosa:** permite al usuario revisar de un vistazo sus recordatorios programados, comprobar cuáles están activos y evitar crear avisos duplicados.
* **Estimable:** consiste en una consulta filtrada por usuario en el backend y su renderizado en el apartado correspondiente de la interfaz.
* **Pequeña:** no introduce lógica temporal compleja, solo lectura y presentación ordenada de registros existentes.
* **Testable:** se verifica comprobando que todas las alarmas del usuario autenticado se listan correctamente con su título, hora y estado, sin mostrar alarmas de terceros.

**Criterios de aceptación:**
* La aplicación tiene un apartado de alarmas en la que aparece un listado de las alarmas del usuario.
* En ese apartado, también se debe poder activar/desactivar las alarmas como se indica en la historia de usuario anterior.

**Tamaño:** PEQUEÑO (Su dificultad es baja, ya que consiste únicamente en consultar las alarmas del usuario en la base de datos y renderizarlas en un listado claro dentro de la interfaz.)
 
**Prioridad:** MEDIA (Mejora la organización diaria y ayuda a evitar duplicidades, complementando las funciones principales de creación y aviso.)
 
---
 
### Historia 9. Copias de seguridad periódicas
 
**[PARCIAL] 9. Como usuario, quiero que mis datos de salud, alarmas y configuración estén respaldados periódicamente para no perder mi historial médico ni mis rutinas en caso de un fallo crítico del sistema.**
 
> **Nota de estado (`[PARCIAL]`):** El script `backend/backup_pg.py` (`pg_dump --format=custom`, recuentos `.recuentos.json`, `pg_restore --list`, rotación `--conservar` y restauración en transacción única) y sus 21 pruebas unitarias (`backend/tests/test_backup_pg.py`) ya están implementados. Únicamente queda pendiente ejecutar el ensayo real de copia y restauración contra una base de datos PostgreSQL.
 
**Descripción (justificación INVEST):**
* **Independiente:** es un proceso interno de respaldo sobre la base de datos que opera al margen de la interfaz de usuario y se ejecuta y prueba de forma autónoma.
* **Negociable:** exige generar copias automáticas con rotación y capacidad de restauración, dejando abiertos el formato del script, la carpeta de destino y la programación exacta.
* **Valiosa:** protege la continuidad del historial médico y las rutinas del paciente frente a fallos críticos o corrupción de datos (mitigación del Riesgo 3.9).
* **Estimable:** el alcance está perfectamente acotado a un script de copia consistente, rotación de archivos antiguos y comando de restauración.
* **Pequeña:** se limita a crear, rotar hasta un máximo de 20 copias y restaurar la última copia disponible, por lo que cabe en un sprint.
* **Testable:** se comprueba ejecutando la copia con datos cargados, alterando o eliminando la base de datos y verificando que la restauración recupera el estado exacto.

**Criterios de aceptación:**
* El sistema debe crear copias de seguridad de la información de forma automática y con una periodicidad fija, sin interrumpir el funcionamiento de la aplicación.
* El sistema limitará el almacenamiento a las últimas 20 copias para asegurar eficiencia.
* Los datos deben poder restaurarse al estado de la última copia disponible, sin pérdida ni alteración de los datos que contenía.

**Tamaño:** PEQUEÑO (Su dificultad es baja: se resuelve mediante un script interno que realiza copias consistentes de la base de datos local, rota las más antiguas y permite restaurar con seguridad.)
 
**Prioridad:** ALTA (Es crucial para garantizar que los pacientes no pierdan sus rutinas médicas ni su historial ante caídas del servidor o errores humanos.)
 
---
 
### Historia 10. Advertencia de reloj desajustado
 
**[COMPLETADA] 10. Como usuario dependiente, quiero recibir una advertencia visual si el reloj de mi dispositivo está desajustado respecto a la hora real, para evitar que mis alarmas suenen a horas incorrectas.**
 
**Descripción (justificación INVEST):**
* **Independiente:** se basa únicamente en comparar la hora del dispositivo cliente con la hora oficial devuelta por el servidor, sin acoplarse a la lógica interna de las alarmas.
* **Negociable:** fija la detección de desfases relevantes y la muestra de un aviso visual, pero deja abierto el diseño del banner y la frecuencia exacta de comprobación.
* **Valiosa:** mitiga el Riesgo 3.13 y protege la adherencia médica del paciente, evitando que una hora mal configurada en el móvil provoque tomas adelantadas, dobles u olvidadas.
* **Estimable:** el esfuerzo es fácil de acotar: un endpoint ligero que devuelva la hora oficial en zona `Europe/Madrid` y una comparación periódica en el frontend.
* **Pequeña:** se limita a consultar un timestamp, calcular la diferencia absoluta y mostrar u ocultar un banner condicional.
* **Testable:** se verifica simulando un desfase superior e inferior a 5 minutos entre cliente y servidor y comprobando la aparición y desaparición del aviso.

**Criterios de aceptación:**
* La aplicación debe consultar periódicamente la hora oficial del servidor (zona Europe/Madrid).
* Si existe un desfase mayor a 5 minutos, debe aparecer un banner de advertencia destacado en la pantalla principal.
* El banner desaparece cuando el desfase vuelve a ser inferior a 5 minutos.

**Tamaño:** PEQUEÑO (Su dificultad es baja: requiere un endpoint sencillo de hora del servidor y una comparación aritmética de marcas temporales en el cliente para mostrar u ocultar el aviso.)
 
**Prioridad:** ALTA (Asegura la fiabilidad del motor de tiempo en el dispositivo del paciente, previniendo errores graves en los horarios de medicación.)
 
---
 
## Bloque C: Métricas de Salud y Enlaces Familiares
 
### Historia 11. Registro de peso y estadísticas
 
**[COMPLETADA] 11. Como usuario dependiente, quiero registrar mi peso para generar estadísticas básicas sobre mi evolución.**
 
**Descripción (justificación INVEST):**
* **Independiente:** se centra en una única métrica de salud (peso) con su propio flujo de guardado y consulta, sin depender de otras métricas ni funcionalidades.
* **Negociable:** exige poder registrar el peso y consultar su evolución gráfica, pero deja abierto el tipo de gráfico, la librería empleada y la disposición visual.
* **Valiosa:** permite al paciente mantener actualizado su peso y facilita al supervisor seguir su evolución clínica a lo largo del tiempo.
* **Estimable:** el alcance está bien definido: formulario de registro, validación numérica, persistencia histórica y generación de gráfica.
* **Pequeña:** al limitarse exclusivamente al peso, su desarrollo completo (backend, persistencia y gráfica) cabe en un sprint.
* **Testable:** se comprueba registrando varios pesos en fechas distintas, verificando su persistencia y comprobando que la gráfica refleja los valores guardados.

**Criterios de aceptación:**
* El usuario debe disponer de un apartado donde registrar diariamente su peso.
* La aplicación debe generar una gráfica de la evolución del peso a partir de los datos registrados, que consulta el supervisor vinculado en su pestaña de salud. En la pantalla del paciente solo se muestran sus datos más recientes.

**Tamaño:** MEDIANO (Su dificultad es moderada porque combina la interfaz de registro y validación en el paciente, el almacenamiento histórico en base de datos y la generación de gráficas evolutivas en la vista del supervisor.)
 
**Prioridad:** MEDIA (Aporta valor añadido para el seguimiento de la salud, pero no es imprescindible para el núcleo de emergencias y alarmas de medicación.)
 
---
 
### Historia 12. Alarmas que se repiten solas
 
**[COMPLETADA] 12. Como usuario dependiente, quiero configurar alarmas que se repitan automáticamente de forma diaria o en días concretos de la semana para recibir avisos periódicos sin recrearlos.**
 
**Descripción (justificación INVEST):**
* **Independiente:** amplía el modelo de alarmas con un patrón de repetición diaria o por días de la semana, pudiendo probarse de forma autónoma sobre el motor de avisos.
* **Negociable:** fija la capacidad de programar avisos repetitivos por días sin recrearlos manualmente (los intervalos arbitrarios por horas, como «cada 2 horas», quedan fuera del alcance actual como mejora futura).
* **Valiosa:** facilita la constancia en pautas médicas diarias o semanales sin obligar al usuario a programar una alarma nueva tras cada aviso.
* **Estimable:** el esfuerzo se concentra en los selectores de repetición del formulario, el almacenamiento de los días (`dias_semana`) y el cálculo del siguiente disparo mientras la alarma siga activa.
* **Pequeña:** se limita a gestionar la repetición automática (una sola vez, diaria o días concretos de la semana) dentro de la lógica ya conocida de recordatorios.
* **Testable:** se verifica creando una alarma diaria o por días de la semana, comprobando que aparece listada, que se reprograma tras sonar y que deja de dispararse al desactivarla.

**Criterios de aceptación:**
* El usuario debe poder crear una alarma indicando su descripción, hora y patrón de repetición (una vez, todos los días o días concretos de la semana).
* La aplicación debe reprogramar automáticamente el siguiente aviso conforme al patrón configurado mientras la alarma siga activa.
* El usuario debe poder consultar, activar y desactivar estas alarmas para controlar cuándo desea recibir los avisos.
* *(Alcance acordado tras RTF)*: la repetición por intervalos arbitrarios de horas dentro del mismo día no forma parte de esta versión y se contempla como mejora futura.

**Tamaño:** MEDIANO (Su dificultad es moderada: además del formulario y la persistencia del patrón de repetición, requiere calcular y controlar los sucesivos disparos sin solapamientos mientras la alarma permanezca activa.)
 
**Prioridad:** ALTA (Es clave para sostener rutinas médicas e hidratación diaria de forma cómoda, evitando olvidos por tener que reprogramar avisos manualmente.)
 
---
 
### Historia 13. Vinculación supervisor-dependiente
 
**[COMPLETADA] 13. Como usuario supervisor, quiero vincular mi cuenta a la de un familiar dependiente para establecer un seguimiento constante de sus rutinas.**
 
**Descripción (justificación INVEST):**
* **Independiente:** establece exclusivamente la relación entre dos cuentas existentes mediante código de vinculación, sin depender de las vistas de salud o alertas que luego consumen ese vínculo.
* **Negociable:** exige que la vinculación parta de un código generado por el dependiente y validado por el supervisor, pero deja abierta la presentación del código y los mensajes de interfaz.
* **Valiosa:** hace posible el seguimiento familiar respetando en todo momento la privacidad del paciente, ya que nadie puede supervisarle sin su autorización expresa.
* **Estimable:** el trabajo se divide en tareas claras y conocidas: generación y almacenamiento del código, validación en servidor, creación de la relación en base de datos y manejo de errores.
* **Pequeña:** se limita al flujo de creación y canje del código de vinculación entre ambas cuentas, por lo que cabe en un sprint.
* **Testable:** se comprueba probando los tres escenarios: código válido (crea vínculo), código inexistente (rechaza) y código caducado (rechaza sin vincular).

**Criterios de aceptación:**
* El familiar dependiente debe poder generar un código de vinculación único y compartirlo con su supervisor.
* El supervisor debe poder introducir el código para solicitar la vinculación. Si el código es válido, el sistema debe guardar la vinculación y permitir al supervisor acceder a la información autorizada.
* Si el código es erróneo o ha caducado, no debe establecerse ninguna vinculación.

**Tamaño:** MEDIANO (Su dificultad es moderada porque conecta dos roles distintos a través de endpoints dedicados, requiere gestionar la tabla relacional entre cuentas y validar estados de vigencia del código en base de datos.)
 
**Prioridad:** ALTA (Es una pieza estructural para el propósito colaborativo de la app, ya que habilita que el supervisor reciba alertas y supervise rutinas.)
 
---
 
### Historia 14. Confirmar la toma de medicación
 
**[COMPLETADA] 14. Como usuario dependiente, quiero poder confirmar la toma de mi medicación tras una alarma para que quede registrada.**
 
**Descripción (justificación INVEST):**
* **Independiente:** gestiona el registro de confirmación asociado a una alarma disparada, pudiendo desarrollarse y probarse de forma autónoma mediante endpoints y eventos de prueba.
* **Negociable:** exige ofrecer un botón de confirmación tras la alarma y guardar la fecha y hora de la toma, pero deja abierto el diseño del aviso y la ventana para deshacer una pulsación accidental.
* **Valiosa:** proporciona al paciente y al supervisor un registro fiable de qué medicación se ha tomado realmente y cuándo se ha confirmado.
* **Estimable:** el alcance está bien delimitado entre el botón de acción en el aviso, el endpoint de registro de toma en el backend y el mensaje de confirmación en pantalla.
* **Pequeña:** se limita a registrar la confirmación de una toma con su marca temporal y mostrar el feedback al usuario, cabiendo en un sprint.
* **Testable:** se comprueba confirmando una toma al saltar una alarma y verificando en base de datos que se guarda con fecha, hora y estado confirmado.

**Criterios de aceptación:**
* Cuando se active una alarma de medicación, el usuario debe poder visualizar un botón para confirmar que ha tomado la medicación.
* Al pulsar el botón de confirmación, la aplicación debe registrar correctamente la toma de la medicación.
* El sistema debe guardar la fecha y la hora en la que se ha confirmado la toma.
* La aplicación debe mostrar al usuario una confirmación de que el registro se ha guardado correctamente.

**Tamaño:** MEDIANO (Su dificultad es moderada: aunque el botón es sencillo, exige enlazar el evento de alarma en el frontend con el modelo de tomas en base de datos, garantizando que cada toma quede asociada correctamente sin duplicados.)
 
**Prioridad:** MUY ALTA (Es fundamental para controlar la adherencia real al tratamiento médico, que constituye uno de los objetivos centrales de SaludOS.)
 
---
 
### Historia 15. Historial y gráfica de adherencia
 
**[COMPLETADA] 15. Como usuario supervisor, quiero visualizar un historial y una gráfica de adherencia de los últimos 14 días para comprobar si se está cumpliendo correctamente con la medicación.**
 
**Descripción (justificación INVEST):**
* **Independiente:** es una pantalla de análisis y consulta del supervisor que lee registros de tomas existentes o de prueba, sin alterar el flujo de confirmación del paciente.
* **Negociable:** exige mostrar el historial detallado y una gráfica de adherencia de los últimos 14 días, pero deja abiertos el tipo de gráfico, la librería visual y el formato exacto de la tabla.
* **Valiosa:** ofrece al supervisor una visión clara y rápida del cumplimiento del tratamiento de su familiar para detectar patrones de tomas sin confirmar.
* **Estimable:** el equipo conoce las tareas implicadas: consulta filtrada a 14 días, cálculo de porcentajes diarios de adherencia, control de acceso por vínculo y renderizado gráfico.
* **Pequeña:** se acota a una ventana de 14 días y a una vista de solo lectura (divisible en listado histórico y gráfica evolutiva si se amplía).
* **Testable:** se comprueba verificando que cada registro muestra fecha, hora y estado, que el porcentaje diario coincide con la fórmula definida y que solo se ven datos de 14 días.

**Criterios de aceptación:**
* El usuario supervisor debe poder consultar el historial de medicación del familiar dependiente que tenga vinculado a su cuenta.
* El sistema debe mostrar los registros correspondientes a los últimos 14 días.
* Cada registro debe indicar la fecha, la hora y el estado de la toma (confirmada o sin confirmar).
* La adherencia diaria se calcula con la fórmula: $\text{Adherencia (\%)} = \frac{\text{Tomas confirmadas en el día}}{\text{Total de tomas programadas cuya hora ya venció ese día}} \times 100$ (incluyendo como no confirmadas las tomas pendientes e incidencias de alarma no sonada `ALARMA_NO_SONO`, y excluyendo tomas futuras cuya hora aún no ha llegado; si el denominador es 0, no se penaliza el día).
* La aplicación debe mostrar una gráfica que represente la evolución diaria de la adherencia a la medicación.

**Tamaño:** GRANDE (Su dificultad es alta porque exige agregar y cruzar registros históricos de los últimos 14 días en el backend, calcular porcentajes diarios consistentes y representarlos en una gráfica interactiva protegida por control de vínculos.)
 
**Prioridad:** ALTA (Permite al supervisor realizar un seguimiento completo y visual del tratamiento médico de su familiar.)
 
---
 
### Historia 16. Código seguro o QR de un solo uso
 
**[COMPLETADA] 16. Como usuario dependiente, quiero poder generar un código seguro o mostrar un código QR de un solo uso para que mi supervisor se vincule a mí, garantizando que nadie más acceda a mis datos.**
 
**Descripción (justificación INVEST):**
* **Independiente:** encapsula la lógica criptográfica, la caducidad y la protección anti-fuerza bruta en el módulo de códigos de vinculación, pudiendo probarse con tests unitarios y de integración propios.
* **Negociable:** fija los requisitos de seguridad (un solo uso, caducidad y bloqueo por intentos), pero deja abierto el formato visual de presentación del código escrito y del QR.
* **Valiosa:** blinda la privacidad médica del paciente frente a accesos no autorizados o intentos de adivinación (mitigación del Riesgo 3.15).
* **Estimable:** las piezas técnicas están bien definidas: generación aleatoria sin caracteres ambiguos, expiración a los 10 minutos, generación de imagen QR y contador de intentos fallidos.
* **Pequeña:** se acota exclusivamente a la generación, expiración y protección de un código de un solo uso, cabiendo en un sprint.
* **Testable:** se verifica comprobando la longitud y alfabeto del código, la invalidez tras un primer uso o tras 10 minutos, y el bloqueo temporal tras 5 intentos erróneos seguidos.

**Criterios de aceptación:**
* El código generado debe tener 8 caracteres y omitir letras ambiguas (O/0, I/1) para facilitar su lectura.
* El código y el QR deben caducar automáticamente a los 10 minutos y ser válidos para una sola vinculación.
* Si una persona introduce un código erróneo 5 veces seguidas, se bloqueará temporalmente su capacidad de intentar vincularse, pudiendo volver a intentarlo cuando termine el bloqueo.

**Tamaño:** MEDIANO (Su dificultad es moderada: implica generación segura de códigos, control temporal de expiración, generación de códigos QR en el servidor y lógica de bloqueo temporal frente a ataques de fuerza bruta.)
 
**Prioridad:** MUY ALTA (Protege la privacidad de los datos médicos sensibles, un requisito funcional y de seguridad indispensable en aplicaciones de salud.)
 
---
 
### Historia 17. Supervisor en modo lectura
 
**[COMPLETADA] 17. Como usuario dependiente, quiero que mi supervisor solo pueda consultar mis gráficas y datos de salud en modo lectura, sin capacidad para modificarlos, para evitar que mi historial se altere por accidente.**
 
**Descripción (justificación INVEST):**
* **Independiente:** define una política de autorización y una vista de solo consulta que pueden implementarse y probarse de forma autónoma mediante peticiones autenticadas con rol supervisor.
* **Negociable:** fija la restricción estricta de solo lectura para el supervisor sobre los datos médicos, pero deja abierta la distribución visual de la pestaña de salud y la forma de presentar las gráficas.
* **Valiosa:** protege la integridad clínica del historial del paciente y refuerza la confianza al impedir alteraciones accidentales o no autorizadas por parte de terceros.
* **Estimable:** el trabajo está acotado a construir la vista de consulta aislada y aplicar reglas de autorización por rol y vínculo en los endpoints de lectura y escritura.
* **Pequeña:** se limita a una pestaña de solo lectura y a la verificación de permisos de rechazo ante escrituras del supervisor, por lo que cabe en un sprint.
* **Testable:** se comprueba verificando que el supervisor ve solo los datos permitidos de sus dependientes vinculados y que el backend rechaza con error cualquier intento de modificación desde su sesión.

**Criterios de aceptación:**
* El supervisor dispondrá de una pestaña específica de "Salud" del familiar.
* Solo podrá visualizar las gráficas de peso y adherencia, además de alergias y grupo sanguíneo.
* Solo podrá consultar los datos de los familiares vinculados a su cuenta.
* El sistema bloqueará cualquier intento de modificación de peso o métricas que provenga de una cuenta de supervisor.

**Tamaño:** MEDIANO (Su dificultad es moderada: exige aplicar reglas de autorización cruzadas por rol y vínculo en el servidor para bloquear escrituras, además de construir la vista de consulta con las gráficas de salud.)
 
**Prioridad:** ALTA (Previene la corrupción o alteración accidental de datos médicos sensibles por interacciones no autorizadas.)
 
---
 
### Historia 18. Varios dependientes por pestañas
 
**[COMPLETADA] 18. Como usuario supervisor, quiero vincular y gestionar a varios familiares dependientes a la vez, organizándolos por pestañas en mi panel para supervisarlos simultáneamente de forma cómoda.**
 
**Descripción (justificación INVEST):**
* **Independiente:** amplía la relación de supervisión a múltiples dependientes manteniendo intacto el funcionamiento para un único familiar, y se prueba creando varios vínculos de prueba.
* **Negociable:** exige poder supervisar a varios pacientes en un mismo panel con separación clara por cada uno, dejando abierta la forma concreta de navegación (pestañas, selector o tarjetas).
* **Valiosa:** multiplica la utilidad de la aplicación para cuidadores o familiares que atienden a más de una persona dependiente a la vez.
* **Estimable:** el equipo conoce su impacto transversal en la relación muchos a muchos de la base de datos, las consultas de la API filtradas por paciente seleccionado y el renderizado dinámico en el panel.
* **Pequeña:** aunque es de tamaño grande por afectar a varias capas, se acota a la gestión multipaciente dentro del panel del supervisor y cabe en un sprint.
* **Testable:** se verifica vinculando dos o más pacientes a un mismo supervisor, cambiando entre sus pestañas y comprobando que un SOS de cualquiera de ellos dispara el aviso global.

**Criterios de aceptación:**
* Un supervisor puede vincular a más de un familiar dependiente (cada uno con su propio código, ver historia 16).
* El panel debe mostrar pestañas o elementos de navegación separados por cada paciente vinculado.
* Si cualquier paciente emite un SOS, el panel debe hacer sonar la alarma y mostrar un aviso global ineludible.

**Tamaño:** GRANDE (Su dificultad es alta porque afecta transversalmente al modelo de datos N:M, a los endpoints del supervisor, a la recarga dinámica de vistas por paciente activo y al aviso global de emergencias.)
 
**Prioridad:** MEDIA (Aporta gran valor a cuidadores con varios familiares a cargo, aunque la aplicación ya cubría el caso principal de seguimiento uno a uno.)
 
---
 
## Bloque D: Interfaz Visual Básica, Perfiles y Alertas
 
### Historia 19. Pantalla de inicio clara
 
**[COMPLETADA] 19. Como usuario, quiero visualizar una pantalla de inicio clara para entender rápidamente el diseño general y cómo usar la aplicación.**
 
**Descripción (justificación INVEST):**
* **Independiente:** se centra en la estructura visual y de navegación de la pantalla principal, pudiendo maquetarse y probarse sin depender de la lógica interna de los módulos de negocio.
* **Negociable:** pide una interfaz clara, intuitiva y adaptable a distintos tamaños de pantalla, pero deja abierta la distribución exacta de bloques, colores y textos de acceso.
* **Valiosa:** reduce la curva de aprendizaje desde el primer uso, algo esencial para usuarios mayores o poco habituados a herramientas digitales.
* **Estimable:** consiste en diseñar la plantilla base, organizar los accesos directos principales y aplicar reglas de diseño adaptable (*responsive*).
* **Pequeña:** tiene un alcance muy concreto, limitado a la estructura visual de la pantalla de inicio.
* **Testable:** se comprueba verificando que todos los accesos directos conducen a su apartado, que la estructura se mantiene coherente y que se adapta sin desbordamientos a móvil y escritorio.

**Criterios de aceptación:**
* El panel de inicio debe ser visual y permitir al usuario acceder a las diferentes partes de la aplicación mediante botones directos.
* La pantalla de inicio debe mantener una estructura fija, cambiando solo la información personal.
* La interfaz debe ser clara, intuitiva y adaptarse a los distintos tamaños de pantalla.

**Tamaño:** PEQUEÑO (Su dificultad es baja: consiste en maquetar una plantilla ordenada, estructurar los accesos directos y ajustar el diseño adaptable a distintas resoluciones.)
 
**Prioridad:** MEDIA (Es importante para ofrecer una buena experiencia desde el primer momento, aunque no condiciona el funcionamiento interno de la lógica de salud.)
 
---
 
### Historia 20. Registro de perfil
 
**[COMPLETADA] 20. Como usuario dependiente o supervisor, quiero registrar mi perfil con datos básicos (nombre, edad, peso y tipo de cuenta) para disponer de un registro propio en el sistema.**
 
**Descripción (justificación INVEST):**
* **Independiente:** gestiona el alta inicial y edición básica del perfil del usuario como un flujo propio de formulario y persistencia, sin depender de otras pantallas de la app.
* **Negociable:** fija los datos básicos necesarios para identificar al usuario y su rol, pero deja abierto el diseño del formulario y los campos opcionales adicionales.
* **Valiosa:** permite a cada persona contar con su propio espacio personalizado y diferenciar desde el inicio si actúa como dependiente o como supervisor.
* **Estimable:** el alcance está bien definido en un formulario de registro, validaciones de entrada básicas y almacenamiento en el modelo de usuario.
* **Pequeña:** se limita a recoger, guardar, consultar y actualizar los datos básicos del perfil, por lo que cabe fácilmente en un sprint.
* **Testable:** se comprueba completando el formulario con datos válidos e inválidos, verificando el guardado en base de datos y comprobando su posterior consulta y actualización.

**Criterios de aceptación:**
* Al acceder por primera vez, el usuario debe poder introducir sus datos básicos mediante un formulario.
* La información debe guardarse en la base de datos.
* El usuario debe poder consultar y actualizar sus datos personales.

**Tamaño:** PEQUEÑO (Su dificultad es baja, ya que se reduce a un formulario estándar con validaciones básicas y operaciones simples de alta y actualización en base de datos.)
 
**Prioridad:** MUY ALTA (Es esencial para identificar a cada usuario, asignar su rol de dependiente o supervisor y personalizar el resto de la aplicación.)
 
---
 
### Historia 21. Crear una alarma sencilla
 
**[COMPLETADA] 21. Como usuario, quiero crear una alarma sencilla especificando la hora y una descripción para definir mis primeros recordatorios diarios.**
 
**Descripción (justificación INVEST):**
* **Independiente:** cubre únicamente el alta de un recordatorio básico con hora y descripción, pudiendo desarrollarse y probarse de forma autónoma sobre el formulario y el endpoint de creación.
* **Negociable:** exige introducir al menos una hora y una descripción para crear el aviso, pero deja abierto el diseño del selector horario y la presentación de la confirmación.
* **Valiosa:** ofrece al usuario la utilidad inmediata de registrar sus primeros recordatorios diarios y sienta la base para la gestión de rutinas.
* **Estimable:** consiste en recoger dos campos principales, validarlos en cliente y servidor y persistir el registro en la tabla de alarmas.
* **Pequeña:** excluye repeticiones y reglas complejas, limitándose a crear y guardar una alarma sencilla.
* **Testable:** se comprueba creando una alarma con hora y descripción válidas y verificando que se guarda en base de datos y aparece en el listado.

**Criterios de aceptación:**
* El usuario debe poder acceder a un apartado desde el que crear nuevas alarmas.
* La aplicación debe permitir introducir una hora y una descripción.
* Las alarmas creadas deben quedar guardadas y aparecer en el listado.

**Tamaño:** PEQUEÑO (Su dificultad es baja: se limita a un formulario simple con validación básica de entrada y una inserción directa en la base de datos.)
 
**Prioridad:** MUY ALTA (Es una de las funciones centrales de la aplicación para organizar rutinas diarias y la base sobre la que operan los avisos médicos.)
 
---
 
### Historia 22. Inicio de sesión seguro
 
**[COMPLETADA] 22. Como usuario, quiero iniciar sesión de forma segura utilizando una contraseña para asegurar que mi perfil y mis datos médicos son privados y no se cruzan con los de otros pacientes.**
 
**Descripción (justificación INVEST):**
* **Independiente:** el módulo de autenticación y gestión de sesiones se desarrolla y prueba por separado verificando rutas públicas, protegidas y credenciales, sin depender de las pantallas de negocio.
* **Negociable:** exige acceso autenticado con contraseña segura y aislamiento entre cuentas, pero deja abiertos los detalles del formulario, el algoritmo de hash y el mecanismo de sesión.
* **Valiosa:** protege la privacidad de la información médica y evita cualquier cruce o acceso indebido entre distintos usuarios.
* **Estimable:** sus piezas técnicas son conocidas por el equipo: hash seguro de contraseñas, validación de credenciales, firma de cookies de sesión y redirección o rechazo ante accesos sin sesión.
* **Pequeña:** aunque es de tamaño grande por su impacto transversal en la seguridad, se acota al flujo completo de autenticación y protección de acceso, cabiendo en un sprint.
* **Testable:** se comprueba probando inicios de sesión con credenciales válidas e inválidas, verificando que las contraseñas no se almacenan en texto plano y comprobando la redirección o rechazo sin sesión activa.

**Criterios de aceptación:**
* Pantalla de inicio de sesión con identificador y contraseña.
* Validación de credenciales antes del acceso.
* Contraseñas almacenadas de forma segura (hash) y acceso limitado según permisos.
* Redirección a inicio de sesión si no se está autenticado.

**Tamaño:** GRANDE (Su dificultad es alta porque abarca el almacenamiento seguro mediante hash, la gestión de sesiones firmadas con clave secreta, la protección de todas las rutas privadas y las pruebas de seguridad entre cuentas.)
 
**Prioridad:** MUY ALTA (Es un requisito imprescindible de seguridad y privacidad para evitar accesos no autorizados o cruces de datos médicos.)
 
---
 
### Historia 23. Voz y alto contraste
 
**[COMPLETADA] 23. Como usuario dependiente con dificultades de visión, quiero que los avisos de mis alarmas se lean en voz alta y tener un modo de alto contraste para poder utilizar la aplicación de forma autónoma.**
 
**Descripción (justificación INVEST):**
* **Independiente:** implementa un panel transversal de accesibilidad y síntesis de voz que aplica estilos y preferencias sobre cualquier vista sin modificar la lógica de negocio de los módulos.
* **Negociable:** fija la necesidad de lectura en voz alta, alto contraste y ampliación de texto, pero deja abiertos los niveles concretos de escalado, el diseño del panel y los detalles técnicos de la voz.
* **Valiosa:** resulta indispensable para la inclusión real de personas mayores o con baja visión, permitiéndoles usar la aplicación con autonomía y seguridad.
* **Estimable:** el equipo conoce las tareas necesarias: panel de ajustes, persistencia local de preferencias, hoja de estilos de alto contraste, atributos ARIA, tamaños mínimos táctiles y síntesis de voz.
* **Pequeña:** aunque es de tamaño grande por afectar a toda la interfaz y requerir auditoría de accesibilidad, se acota a un único panel de ajustes y sus reglas globales, cabiendo en un sprint.
* **Testable:** se verifica midiendo el contraste conforme a WCAG 2.2 AA, comprobando el tamaño mínimo de los botones (44x44 px), probando la persistencia tras recargar y verificando la lectura en voz alta al saltar una alarma.

**Criterios de aceptación:**
* Panel desplegable de «Ajustes de letra, contraste y voz» con opciones de tamaño de texto (normal, grande 125 %, muy grande 150 %), alto contraste, lectura en voz alta y reducción de animaciones.
* Las preferencias se conservan entre sesiones del usuario sin requerir reconfiguración en cada acceso.
* La lectura en voz alta del aviso atenúa el sonido de la alarma para garantizar que el mensaje se entienda.
* El contraste de color cumple WCAG 2.2 AA y los botones de acción tienen un tamaño táctil mínimo de 44×44 px.

**Tamaño:** GRANDE (Su dificultad es alta porque exige diseñar estilos globales conformes a WCAG 2.2 AA, integrar síntesis de voz coordinada con el audio de alarma, añadir atributos ARIA, persistir preferencias y auditar toda la interfaz.)
 
**Prioridad:** MUY ALTA (La accesibilidad visual y auditiva es indispensable para que pacientes de edad avanzada o con deterioro visual puedan utilizar la app sin ayuda.)
 
---
 
## Bloque E: Privacidad y Fiabilidad de las Rutinas
 
### Historia 24. Alerta SOS única
 
**[COMPLETADA] 24. Como usuario supervisor, quiero que, si mi familiar pulsa el botón SOS varias veces seguidas, me aparezca una única alerta, para no confundirme ni saturarme sobre cuántas emergencias hay realmente.**
 
**Descripción (justificación INVEST):**
* **Independiente:** define una regla de idempotencia en la creación de alertas en el backend, pudiendo desarrollarse y probarse mediante peticiones consecutivas sin depender de cambios visuales complejos.
* **Negociable:** exige que no se acumulen alertas duplicadas mientras exista una sin atender, pero deja abierta la forma en que el servidor detecta la duplicidad y el mensaje devuelto al paciente.
* **Valiosa:** evita que el nerviosismo del paciente llene el panel del supervisor con decenas de avisos repetidos, manteniendo la claridad sobre cuántas emergencias reales hay activas.
* **Estimable:** el esfuerzo está perfectamente delimitado: consultar si ya existe una alerta pendiente del mismo paciente antes de insertar una nueva y devolver confirmación al cliente.
* **Pequeña:** se reduce a una comprobación previa en el endpoint de creación de alerta, por lo que es una tarea muy acotada.
* **Testable:** se comprueba enviando múltiples pulsaciones SOS consecutivas antes de atender la primera y verificando que en base de datos y en el panel solo existe una alerta activa, recibiendo el paciente confirmación.

**Criterios de aceptación:**
* Mientras una alerta SOS siga sin atender para un paciente, las pulsaciones adicionales del botón SOS no deben generar nuevos registros de alerta (el estado se mantiene **registrado en servidor** / pendiente de atención).
* El paciente debe recibir igualmente confirmación honesta del estado del aviso (registrado / entrega confirmada o pendiente de entrega, sin duplicar alertas) y mantener acceso al botón «Llamar al 112» si no hay confirmación de entrega o escalado.
* Una vez atendida la alerta activa, una nueva pulsación del botón SOS sí debe poder generar una nueva alerta.

**Tamaño:** PEQUEÑO (Su dificultad es baja, ya que consiste únicamente en comprobar en el backend si existe una alerta activa sin atender para ese paciente antes de crear un nuevo registro.)
 
**Prioridad:** ALTA (Aporta claridad crítica en momentos de emergencia al evitar saturación visual y confusión en el panel del supervisor.)
 
---
 
### Historia 25. Solo supervisores vinculados atienden alertas
 
**[COMPLETADA] 25. Como usuario dependiente, quiero que solo mis supervisores vinculados puedan marcar mis alertas SOS como atendidas, para que nadie ajeno pueda dar por cerrada mi petición de ayuda.**
 
**Descripción (justificación INVEST):**
* **Independiente:** es una regla de control de acceso aplicada directamente sobre el endpoint de atención de alertas, comprobable mediante tests de autorización sin alterar otras funciones.
* **Negociable:** exige restringir el cierre de alertas únicamente a supervisores vinculados al paciente afectado, pero deja abierta la forma interna de validar el vínculo y los códigos de error HTTP devueltos.
* **Valiosa:** protege la seguridad del paciente evitando que un usuario ajeno o una pulsación accidental del propio paciente cierre una emergencia real sin haber recibido ayuda.
* **Estimable:** el trabajo es claro y acotado: validar sesión activa, comprobar rol de supervisor y verificar la existencia del vínculo con el emisor de la alerta antes de actualizar su estado.
* **Pequeña:** se limita a una validación de permisos previa al cambio de estado de la alerta, cabiendo sobradamente en un sprint.
* **Testable:** se verifica intentando atender una alerta desde un supervisor vinculado (permitido), desde un supervisor no vinculado (rechazado), desde el propio paciente (rechazado) y sin sesión (rechazado).

**Criterios de aceptación:**
* Solo un usuario con rol supervisor que esté activamente vinculado al paciente puede marcar como atendida su alerta SOS.
* Cualquier intento realizado por un supervisor no vinculado, por el propio paciente o por una petición sin sesión debe ser rechazado por el servidor (código 401/403) sin modificar la alerta.

**Tamaño:** PEQUEÑO (Su dificultad es baja: se reduce a añadir una comprobación de sesión, rol y vínculo en el endpoint encargado de marcar la alerta como atendida.)
 
**Prioridad:** MUY ALTA (Es una medida crítica de seguridad para garantizar que ninguna petición de auxilio real pueda cerrarse indebidamente.)
 
---
 
### Historia 26. Nadie más modifica mis alarmas
 
**[COMPLETADA] 26. Como usuario dependiente, quiero que nadie más pueda desactivar ni borrar mis alarmas de medicación, para que mis recordatorios solo cambien cuando yo lo decida.**
 
**Descripción (justificación INVEST):**
* **Independiente:** aplica una comprobación de propiedad en las operaciones de modificación, activación y borrado de alarmas, pudiendo probarse de forma autónoma con dos cuentas distintas en los tests.
* **Negociable:** fija el principio de que solo el propietario puede alterar sus alarmas (con la única excepción explícita de que un supervisor vinculado pueda restaurar una alarma eliminada por error, notificando al paciente), pero deja abierto cómo se estructuran los decoradores o comprobaciones de autorización en el backend.
* **Valiosa:** protege la continuidad del tratamiento médico del paciente frente a cambios accidentales o no autorizados por parte de terceros, permitiendo a la vez recuperar alarmas borradas por descuido.
* **Estimable:** consiste en verificar que el identificador del usuario autenticado coincide con el propietario de la alarma en cada ruta de edición, conmutación o eliminación, y restringir la restauración al propietario o a un supervisor vinculado con aviso al paciente.
* **Pequeña:** es una regla de autorización uniforme aplicada a un conjunto acotado de endpoints de alarmas.
* **Testable:** se comprueba intentando editar, activar/desactivar o eliminar la alarma de un usuario desde la sesión de otro usuario (incluso un supervisor vinculado) y verificando el rechazo, así como comprobando que un supervisor vinculado puede restaurar una alarma eliminada lógicamente generando aviso al paciente.

**Criterios de aceptación:**
* Únicamente el usuario propietario de la alarma puede modificarla, activarla, desactivarla o eliminarla.
* Cualquier intento de edición, activación, desactivación o borrado por parte de otro usuario (incluido un supervisor vinculado) o sin sesión debe ser rechazado sin alterar la alarma.
* **Excepción explícita de seguridad clínica (RSGR 3.14):** un supervisor vinculado puede **restaurar** una alarma de medicación que el paciente haya eliminado (borrado lógico), quedando registrado el cambio y mostrando un aviso visible al paciente de que la alarma ha sido restaurada por su supervisor.

**Tamaño:** PEQUEÑO (Su dificultad es baja, ya que consiste en validar la propiedad de la alarma frente al usuario de la sesión en los endpoints de modificación y borrado.)
 
**Prioridad:** ALTA (Evita que recordatorios médicos esenciales desaparezcan o queden desactivados por errores o acciones de terceros.)
 
---
 
### Historia 27. Validación de hora, fecha y descripción
 
**[COMPLETADA] 27. Como usuario dependiente, quiero que la aplicación me avise si intento crear una alarma con una hora o una fecha imposible, o sin descripción, para evitar configurar recordatorios erróneos que no funcionen como espero.**
 
**Descripción (justificación INVEST):**
* **Independiente:** valida únicamente los datos de entrada al crear o editar una alarma, pudiendo probarse de forma aislada con casos límite en backend y frontend.
* **Negociable:** exige rechazar horas inválidas, fechas imposibles o pasadas y descripciones vacías mostrando un aviso claro, pero deja abierta la redacción exacta de los mensajes de error.
* **Valiosa:** evita que el paciente cree recordatorios defectuosos que nunca llegarían a sonar o cuyo motivo no se entendería al mostrarse el aviso.
* **Estimable:** el trabajo está completamente acotado a tres reglas de validación bien conocidas en el módulo de validaciones y su reflejo visual en el formulario.
* **Pequeña:** se limita a validar los campos del formulario de alarmas y devolver mensajes de error comprensibles, cabiendo sin problema en un sprint.
* **Testable:** cada regla se comprueba enviando horas inexistentes (ej. 25:99), fechas imposibles o pasadas y descripciones vacías o solo con espacios, verificando el rechazo y el mensaje de aviso.

**Criterios de aceptación:**
* El sistema debe rechazar horas con formato incorrecto o valores inexistentes (fuera de 00:00–23:59) mostrando un mensaje de error claro.
* El sistema debe rechazar fechas inexistentes en el calendario o anteriores al día permitido (se admite el día anterior por margen de zona horaria).
* El sistema debe rechazar alarmas sin descripción o compuestas únicamente por espacios en blanco, sin guardar el registro en la base de datos.

**Tamaño:** PEQUEÑO (Su dificultad es baja, pues se limita a validar los datos de fecha, hora y texto en el formulario y el servidor, mostrando errores claros al usuario.)
 
**Prioridad:** MEDIA (Previene errores humanos al configurar recordatorios y mejora la fiabilidad de los datos introducidos, sin bloquear el flujo principal cuando los datos son válidos.)
 
---
 
### Historia 28. Alarmas repetitivas en los días elegidos
 
**[COMPLETADA] 28. Como usuario dependiente, quiero que mis alarmas repetitivas suenen solo en los días que he elegido, incluso si las empiezo en fin de semana o cambia la hora del reloj.**
 
**Descripción (justificación INVEST):**
* **Independiente:** se centra exclusivamente en la lógica de programación y cálculo del siguiente disparo de las alarmas recurrentes por días de la semana, pudiendo probarse con fechas simuladas.
* **Negociable:** fija el respeto estricto a los días seleccionados y a los cambios horarios estacionales, pero deja abierto el algoritmo de cálculo y el formato de almacenamiento de los días.
* **Valiosa:** garantiza que las pautas médicas de días concretos (por ejemplo, de lunes a viernes) se cumplan con exactitud sin saltarse días ni duplicar tomas en cambios de hora.
* **Estimable:** los casos complejos están identificados (inicio en fin de semana para alarmas entre semana, cruce de mes/año y cambios de horario verano/invierno), permitiendo estimar con precisión.
* **Pequeña:** se acota a calcular correctamente la próxima fecha válida de una alarma repetitiva y validar sus casos límite.
* **Testable:** se comprueba programando una alarma de lunes a viernes en sábado o domingo (debe saltar el lunes) y simulando cambios de horario de verano e invierno.

**Criterios de aceptación:**
* Una alarma configurada para sonar de lunes a viernes que se cree o active en sábado o domingo debe programar su primer aviso para el lunes siguiente.
* Ante cambios de horario estacionales (verano/invierno), la alarma debe seguir sonando a la hora local configurada en los días elegidos, sin saltarse días ni duplicar avisos.
* La alarma nunca debe dispararse en días de la semana que el usuario no haya seleccionado.

**Tamaño:** MEDIANO (Su dificultad es moderada debido a los casos límite del calendario: cálculo de la siguiente fecha válida por día de la semana, saltos de fin de semana y manejo correcto de los cambios de horario verano/invierno.)
 
**Prioridad:** ALTA (Afecta directamente a la precisión del tratamiento médico cuando una pauta solo debe tomarse determinados días de la semana.)
 
---
 
### Historia 29. Tomas sin confirmar de las últimas 6 horas
 
**[COMPLETADA] 29. Como usuario dependiente, quiero ver al volver a abrir la aplicación las tomas de las últimas 6 horas que dejé sin confirmar, para poder tomar o confirmar una medicación que se me pasó.**
 
**Descripción (justificación INVEST):**
* **Independiente:** es una consulta filtrada temporalmente sobre las tomas pendientes del paciente que se muestra al abrir su pantalla principal, sin depender de otras vistas.
* **Negociable:** exige mostrar las tomas sin confirmar dentro de la ventana de 6 horas y permitir confirmarlas desde ahí, pero deja abierta la presentación visual del bloque.
* **Valiosa:** resuelve el escenario habitual en que el paciente no tenía el móvil delante al sonar la alarma, dándole la oportunidad de consultar y confirmar una toma pendiente reciente (sin inducir a confusión).
* **Estimable:** el trabajo se resume en una consulta SQL/ORM filtrada por ventana de 6 horas y estado pendiente, más la lista interactiva en la interfaz del paciente.
* **Pequeña:** el filtro temporal de 6 horas acota perfectamente el alcance a un único endpoint de consulta y su bloque visual.
* **Testable:** se comprueba creando tomas sin confirmar dentro y fuera de la ventana de 6 horas, así como tomas ya confirmadas, verificando que solo aparecen las pendientes recientes.

**Criterios de aceptación:**
* Al abrir la aplicación, el paciente debe ver un listado destacado con las tomas de medicación de las últimas 6 horas que sigan sin confirmar.
* Las tomas ya confirmadas o con más de 6 horas de antigüedad no deben aparecer en este apartado.
* El paciente debe poder confirmar directamente cualquiera de esas tomas pendientes desde el listado, desapareciendo al quedar registrada.

**Tamaño:** PEQUEÑO (Su dificultad es baja: requiere una consulta filtrada por rango horario en el backend y mostrar la lista con el botón de confirmación en la pantalla del paciente.)
 
**Prioridad:** ALTA (Permite al paciente detectar y recuperar tomas de medicación recientes que se le hayan pasado por alto.)
 
---
 
### Historia 30. Supervisor: tomas sin confirmar de 24 horas
 
**[COMPLETADA] 30. Como usuario supervisor, quiero ver los recordatorios de medicación que mi familiar ha dejado sin confirmar en las últimas 24 horas, para poder llamarle y comprobar si ha realizado la toma.**
 
**Descripción (justificación INVEST):**
* **Independiente:** es una consulta de solo lectura sobre los registros de toma de los dependientes vinculados al supervisor, separada de la lógica de alertas SOS y modificable sin afectar al paciente.
* **Negociable:** fija la ventana de 24 horas para detectar tomas sin confirmar de familiares vinculados, pero deja abierto el diseño del listado dentro del panel del supervisor.
* **Valiosa:** amplía la capacidad preventiva del supervisor para detectar tomas sin confirmar prolongadas y contactar con su familiar a tiempo.
* **Estimable:** consiste en una consulta filtrada por vínculo y ventana temporal de 24 horas en el backend y su representación en el panel del supervisor.
* **Pequeña:** se limita a recuperar y mostrar los registros pendientes de las últimas 24 horas, cabiendo holgadamente en un sprint.
* **Testable:** se verifica con tomas pendientes de menos de 24 horas, de más de 24 horas y tomas confirmadas, además de comprobar que no se muestran datos de pacientes no vinculados.

**Criterios de aceptación:**
* El panel del supervisor debe mostrar los recordatorios de medicación sin confirmar de las últimas 24 horas pertenecientes a sus familiares dependientes vinculados.
* Las tomas ya confirmadas o anteriores a las últimas 24 horas no deben mostrarse en este listado.
* Un supervisor nunca debe poder ver tomas sin confirmar de pacientes que no estén vinculados a su cuenta.

**Tamaño:** PEQUEÑO (Su dificultad es baja, ya que consiste en una consulta filtrada por vínculo y ventana de 24 horas en el servidor junto con su listado en el panel del supervisor.)
 
**Prioridad:** ALTA (Permite al supervisor reaccionar a tiempo ante tomas sin confirmar antes de que afecten al tratamiento del familiar.)
 
---
 
### Historia 31. Consultar mis datos de salud
 
**[COMPLETADA] 31. Como usuario dependiente, quiero consultar mis datos de salud (edad, peso, altura, IMC, grupo sanguíneo, alergias y medicación) en un solo apartado, para tenerlos siempre a mano.**
 
**Descripción (justificación INVEST):**
* **Independiente:** agrupa en una vista de solo lectura los datos ya almacenados del perfil del usuario y su ficha médica, sin depender de las pantallas de edición o seguimiento externo.
* **Negociable:** fija el conjunto de datos clínicos básicos y el cálculo del IMC que deben mostrarse, pero deja abierta la distribución visual y el estilo de las tarjetas.
* **Valiosa:** permite al paciente tener reunida en un único lugar su información médica esencial para consultarla rápidamente ante una cita o urgencia.
* **Estimable:** requiere únicamente leer los campos del usuario y su ficha médica, calcular el IMC cuando existan peso y altura válidos y mostrar un marcador por defecto cuando falte algún dato.
* **Pequeña:** es una pantalla de consulta sin lógica de escritura ni flujos complejos, fácilmente completable en un sprint.
* **Testable:** se comprueba verificando el cálculo exacto del IMC, la visualización de guiones o texto por defecto en campos vacíos y la restricción de acceso frente a otros usuarios.

**Criterios de aceptación:**
* El apartado debe mostrar edad, peso, altura, IMC, grupo sanguíneo, alergias y medicación del paciente en una misma vista.
* Si alguno de los campos está vacío, se debe mostrar un guion o indicador claro sin errores de visualización; el IMC debe calcularse automáticamente de forma correcta cuando haya peso y altura válidos.
* Esta pantalla de consulta personal es accesible únicamente para el propio paciente autenticado (el supervisor consulta la información autorizada a través de la historia 17).

**Tamaño:** PEQUEÑO (Su dificultad es baja: se limita a recuperar los datos del usuario y su ficha médica, calcular el IMC en función de peso y altura y presentarlos en pantalla.)
 
**Prioridad:** MEDIA (Resulta muy útil para tener la información médica centralizada, aunque no es crítica para las emergencias ni los avisos diarios.)
 
---
 
### Historia 32. Registro de mis tomas
 
**[COMPLETADA] 32. Como usuario dependiente, quiero consultar el registro de mis tomas de medicación de los últimos días, para saber qué he tomado y qué no.**
 
**Descripción (justificación INVEST):**
* **Independiente:** es una consulta histórica de solo lectura sobre las tomas del propio paciente, que puede desarrollarse y probarse con registros de prueba sin depender de las gráficas del supervisor.
* **Negociable:** exige mostrar el historial reciente con un periodo por defecto de 30 días y los datos básicos de cada toma, pero deja abierto el diseño del listado y los posibles filtros de días.
* **Valiosa:** permite al propio paciente revisar su cumplimiento reciente, resolver dudas sobre si ya realizó una toma y ganar autonomía en su tratamiento.
* **Estimable:** consiste en un endpoint filtrado por usuario y rango de fechas (con respaldo por defecto ante parámetros inválidos) y su representación ordenada en la interfaz.
* **Pequeña:** se limita a una consulta filtrada por fechas y un listado claro, con un alcance reducido y predecible.
* **Testable:** se comprueba verificando el rango por defecto de 30 días, la visualización de fecha, hora, medicamento y estado de confirmación, y la tolerancia ante periodos inválidos.

**Criterios de aceptación:**
* El sistema debe mostrar por defecto el registro de tomas de los últimos 30 días indicando fecha, hora, medicamento o título de la alarma y estado de confirmación.
* Si se solicita un periodo no válido (valores negativos, no numéricos o fuera de rango), el sistema debe manejarlo sin fallar aplicando el valor por defecto de 30 días.
* Cada usuario solo puede consultar su propio registro de tomas.

**Tamaño:** PEQUEÑO (Su dificultad es baja, ya que consiste en una consulta filtrada por rango de fechas en la base de datos con validación de parámetros y su visualización en lista.)
 
**Prioridad:** MEDIA (Complementa el control de adherencia desde la perspectiva del paciente, aportando claridad sobre tomas pasadas sin ser bloqueante.)
 
---
 
## Bloque F y G: Funciones Avanzadas, Integración Móvil y Servidor

---
 
### Historia 33. Cancelar un SOS accidental
 
**[PENDIENTE] 33. Como usuario dependiente, quiero poder cancelar un SOS que he pulsado sin querer durante los 3 segundos siguientes, para no alarmar a mi supervisor por error.**
 
**Descripción (justificación INVEST):**
* **Independiente:** añade una capa previa de confirmación temporal en la acción del botón SOS sin alterar la estructura del backend de alertas, pudiendo probarse en la interfaz con envío simulado.
* **Negociable:** fija la ventana de cancelación de 3 segundos y la lectura en voz alta si está activada, pero deja abierto el diseño de la cuenta atrás y del botón de cancelación.
* **Valiosa:** evita falsas alarmas y sustos innecesarios al supervisor cuando un paciente con poca destreza o baja visión pulsa el botón SOS accidentalmente.
* **Estimable:** el alcance está acotado a un temporizador de 3 segundos en el cliente, un botón grande de cancelación, la integración con la síntesis de voz y el disparo real de la petición solo al agotar la cuenta atrás.
* **Pequeña:** se limita a un cambio localizado en la lógica de pulsación del botón SOS del paciente, cabiendo cómodamente en un sprint.
* **Testable:** se comprueba pulsando SOS y cancelando antes de 3 segundos (no debe enviarse ninguna alerta) y dejando agotar los 3 segundos (debe enviarse la alerta y aplicarse los avisos de confirmación).

**Criterios de aceptación:**
* Al pulsar el botón SOS debe aparecer de inmediato una cuenta atrás de 3 segundos acompañada de un botón grande y accesible de «Cancelar».
* Si el usuario pulsa «Cancelar» dentro de esos 3 segundos, el envío se aborta por completo y no se crea ninguna alerta ni se avisa al supervisor.
* Si transcurren los 3 segundos sin cancelar, la alerta se envía automáticamente aplicándose la confirmación y el control de errores de la historia 3.
* Si el usuario tiene activada la lectura en voz alta (historia 23), la cuenta atrás debe anunciarse por voz.

**Tamaño:** PEQUEÑO (Su dificultad es baja, pues se reduce a implementar un temporizador de 3 segundos en el cliente con opción de abortar la petición antes de que se ejecute el envío al servidor.)
 
**Prioridad:** MEDIA (Mejora la experiencia de uso y reduce falsas alarmas, aunque no impide el funcionamiento esencial del botón de emergencia.)
 
---
 
### Historia 34. Registro diario de sueño y ánimo
 
**[PENDIENTE] 34. Como usuario dependiente, quiero registrar cada día mis horas de sueño y mi estado de ánimo, y recibir un recordatorio diario, para conocer mi evolución.**
 
**Descripción (justificación INVEST):**
* **Independiente:** se apoya en un módulo propio de métricas diarias de bienestar, pudiendo desarrollarse y probarse de forma autónoma sin interferir en alarmas médicas ni alertas SOS.
* **Negociable:** fija los datos diarios a registrar (horas de sueño y ánimo), la ventana de 14 días en gráfica y el recordatorio diario, pero deja abiertos el diseño del formulario, las escalas visuales y el formato de la gráfica.
* **Valiosa:** amplía el seguimiento integral del bienestar del paciente permitiendo detectar cambios de descanso o ánimo relevantes tanto para él como para su supervisor.
* **Estimable:** se conocen todas las piezas implicadas: validación de rangos y edición en el mismo día, almacenamiento diario en base de datos, gráfica de 14 días, vista de solo lectura para el supervisor y recordatorio diario configurable.
* **Pequeña:** se acota a dos métricas diarias concretas y una visualización de 14 días (divisible en dos entregas: registro + gráfica, y recordatorio diario si se requiere).
* **Testable:** se comprueba validando los rangos permitidos (0–24 h de sueño y ánimo 1–5), la actualización en el mismo día, la gráfica de 14 días y el acceso de solo lectura del supervisor.

**Criterios de aceptación:**
* El paciente debe poder registrar sus horas de sueño (entre 0 y 24) y su estado de ánimo (escala de 1 a 5), pudiendo modificar el registro durante el mismo día sin duplicar entradas.
* La aplicación debe mostrar una gráfica con la evolución de los últimos 14 días.
* El usuario debe poder configurar un recordatorio diario a una hora elegida para realizar este registro.
* El supervisor vinculado solo puede consultar estas métricas y su gráfica en modo lectura, sin capacidad de modificación.

**Tamaño:** MEDIANO (Su dificultad es moderada, ya que abarca endpoints de registro diario con validación de rangos, persistencia sin duplicados por día, generación de gráficas de 14 días, permisos de solo lectura y configuración de un recordatorio.)
 
**Prioridad:** MEDIA (Aporta valor añadido para el seguimiento holístico de la salud, pero no es imprescindible frente a emergencias y medicación.)
 
---
 
### Historia 35. Historial de quién atendió cada SOS
 
**[PENDIENTE] 35. Como usuario supervisor, quiero ver quién y cuándo ha atendido cada alerta SOS, para coordinarme con otros supervisores y tener un historial.**
 
**Descripción (justificación INVEST):**
* **Independiente:** amplía el registro de cierre de alertas con la trazabilidad del supervisor y la hora de atención, pudiendo probarse con alertas cerradas de prueba sin alterar el flujo de emisión.
* **Negociable:** exige registrar quién atendió cada alerta y cuándo, y consultar el historial reciente, pero deja abierto el diseño visual de la lista de historial en el panel.
* **Valiosa:** mejora la coordinación entre múltiples supervisores de un mismo paciente y deja constancia auditable de cada emergencia atendida.
* **Estimable:** el alcance está claro: añadir los campos de usuario y fecha/hora de atención al cerrar una alerta, exponer la consulta de los últimos 30 días filtrada por vínculo y mostrar la lista en pantalla.
* **Pequeña:** se limita a almacenar dos datos adicionales al atender una alerta y mostrar un listado filtrado de 30 días, cabiendo en un sprint.
* **Testable:** se comprueba atendiendo una alerta desde un supervisor concreto y verificando que quedan guardados su identificador y marca temporal, y que el historial solo muestra pacientes vinculados.

**Criterios de aceptación:**
* Al marcar una alerta SOS como atendida, el sistema debe registrar también la fecha y hora de atención y el supervisor que la atendió.
* El supervisor debe poder consultar el historial de alertas atendidas de los últimos 30 días viendo quién y cuándo atendió cada una.
* La visibilidad del historial debe estar estrictamente limitada a los pacientes vinculados al supervisor autenticado.

**Tamaño:** PEQUEÑO (Su dificultad es baja: implica añadir dos campos al registro de atención de la alerta y crear una consulta de los últimos 30 días filtrada por vínculos.)
 
**Prioridad:** MEDIA (Mejora la trazabilidad y coordinación entre cuidadores, aunque la atención inmediata ya queda cubierta con el cierre de alertas.)
 
---
 
### Historia 36. Base de datos en la nube *(Tarea técnica / infraestructura)*
 
**[COMPLETADA] 36. Como usuario dependiente o supervisor, quiero que mis alarmas, alertas y datos estén guardados en una base de datos en un servidor en la nube siempre disponible, para no perderlos si cambio de dispositivo y asegurar que mis avisos lleguen siempre.**
 
**Descripción (justificación INVEST):**
* **Independiente:** migra el despliegue y la capa de almacenamiento hacia un entorno en la nube siempre disponible sin depender de cambios en las pantallas funcionales, pudiendo validarse con pruebas de conexión y despliegue.
* **Negociable:** fija el objetivo (disponibilidad continua, sincronización entre dispositivos y comunicación cifrada), mientras que el proveedor en la nube, el motor de base de datos y la configuración de despliegue quedan abiertos al equipo.
* **Valiosa:** asegura que la aplicación funcione de forma ininterrumpida sin encender un servidor local y permite al usuario cambiar de dispositivo conservando todos sus datos.
* **Estimable:** se conocen sus tareas técnicas: compatibilidad con base de datos en la nube, actualización automática de esquema/columnas, despliegue del servidor web y acceso HTTPS.
* **Pequeña:** aunque es de tamaño grande por implicar infraestructura y despliegue, se acota a poner en producción el backend y su base de datos persistente dentro de un sprint.
* **Testable:** se verifica accediendo a la URL pública por HTTPS desde distintos dispositivos con la misma cuenta y comprobando que los cambios realizados en uno persisten y se reflejan en el otro tras reiniciar.

**Criterios de aceptación:**
- Un usuario puede iniciar sesión con la misma cuenta desde distintos dispositivos y ver la misma información sincronizada en tiempo real.
- El servicio está accesible sin encendido manual, se recupera tras reinicio del servidor y la comunicación viaja cifrada (HTTPS).
- Al crear, editar o eliminar una alarma o dato, el cambio se procesa y persiste en el servidor central.

**Tamaño:** GRANDE (Su dificultad es alta porque implica migrar el almacenamiento a producción, asegurar cambios de esquema sin pérdida de datos, desplegar el servicio web y garantizar tráfico cifrado HTTPS y disponibilidad continua.)
 
**Prioridad:** MUY ALTA (Es la base estructural imprescindible para que la aplicación sea utilizable en movilidad real y soporte notificaciones y acceso multiusuario.)
 
---
 
### Historia 37. Aplicación instalable *(Tarea técnica / infraestructura)*
 
**[COMPLETADA] 37. Como usuario dependiente o supervisor, quiero instalar la aplicación en mi móvil y abrirla desde un icono a pantalla completa como una app más, para tenerla siempre a mano y usarla sin depender del navegador.**
 
**Descripción (justificación INVEST):**
* **Independiente:** empaqueta la aplicación web existente como aplicación instalable (PWA y contenedor móvil) sin reescribir la lógica de negocio del backend ni de las pantallas.
* **Negociable:** exige poder instalarla en el móvil y abrirla a pantalla completa con icono propio y manejo offline seguro, dejando abiertas las tecnologías concretas de empaquetado (PWA, Capacitor o ambas).
* **Valiosa:** mejora de forma decisiva la accesibilidad cotidiana en el móvil, evita que el paciente dependa del navegador y sienta la base para integraciones nativas.
* **Estimable:** el equipo conoce las piezas implicadas: manifiesto instalable, política de caché segura para salud, página sin conexión con acceso al 112, adaptación móvil y empaquetado para Android.
* **Pequeña:** se limita a adaptar y empaquetar la aplicación existente como app instalable (divisible en variante instalable web y paquete nativo), cabiendo en un sprint.
* **Testable:** se comprueba instalando la app en un dispositivo móvil, abriéndola en modo independiente, verificando la sesión persistente, probando la pantalla sin conexión y comprobando que los datos médicos no se sirven desde caché obsoleta.

**Criterios de aceptación:**
- La aplicación se puede instalar en móviles y abrirse desde un icono propio en la pantalla de inicio.
- El icono abre la aplicación a pantalla completa en modo independiente (*standalone*), manteniendo la sesión iniciada entre accesos.
- Se conservan las funciones principales (SOS, alarmas, panel) y la accesibilidad de la historia 23, adaptadas a interfaz móvil.
- Si falla la conexión a internet al navegar, se muestra una pantalla de contingencia sin conexión con botón de reintento y acceso telefónico directo al 112.
- Los datos de salud y emergencias (SOS) nunca se sirven desde caché obsoleta para garantizar información médica en vivo.

**Tamaño:** GRANDE (Su dificultad es alta porque requiere adaptar la interfaz a móvil, definir reglas estrictas de no-caché para datos médicos, crear la vista sin conexión y preparar el empaquetado instalable.)
 
**Prioridad:** MUY ALTA (Ofrece una experiencia móvil accesible e inmediata y habilita el soporte posterior para notificaciones y capacidades nativas.)
 
---
 
### Historia 38. Alarmas con pantalla bloqueada
 
**[PENDIENTE] 38. Como paciente, quiero que mis alarmas de medicación suenen y vibren aunque tenga la pantalla bloqueada o la aplicación cerrada, para no olvidar nunca una toma.**
 
**Descripción (justificación INVEST):**
* **Independiente:** traslada la programación de recordatorios al sistema de notificaciones locales del sistema operativo móvil como un módulo propio, pudiendo probarse con alarmas programadas sobre el entorno móvil sin alterar el backend web.
* **Negociable:** fija que el aviso suene y vibre con la pantalla bloqueada o la app cerrada permitiendo confirmar o posponer, pero deja abiertos el tono, el patrón de vibración y los plugins nativos usados.
* **Valiosa:** resuelve el mayor riesgo de fiabilidad de la versión web (depender de tener la aplicación abierta en primer plano), asegurando que el paciente nunca pierda una toma por bloquear el teléfono.
* **Estimable:** se conocen las tareas necesarias: integración de notificaciones locales nativas, gestión de permisos de alarmas exactas y optimización de batería en Android, acciones rápidas y reprogramación tras reinicio.
* **Pequeña:** aunque es de tamaño grande por las particularidades nativas del sistema operativo, se acota exclusivamente a programar y gestionar las alarmas locales en el dispositivo móvil.
* **Testable:** se comprueba programando una alarma, cerrando la app y bloqueando la pantalla (y tras reiniciar el móvil), verificando que suena, vibra y permite confirmar o posponer la toma.

**Criterios de aceptación:**
- Con alarma programada, al llegar la hora el aviso suena y vibra ininterrumpidamente (notificación local nativa) incluso con pantalla bloqueada o app cerrada.
- Al tocar la notificación se abre el aviso con opciones como «Ya lo hice» y «Posponer», registrando la toma.
- Reprogramación automática ante reinicios del móvil o cambios en la alarma.

**Tamaño:** GRANDE (Su dificultad es alta porque exige desarrollo nativo en Capacitor/Android, gestión de permisos críticos de alarmas exactas y exención de batería, además de sincronización ante cambios o reinicios del dispositivo.)
 
**Prioridad:** MUY ALTA (Supera la principal limitación técnica de las alarmas en navegador, garantizando la fiabilidad real de los recordatorios médicos.)
 
---
 
### Historia 39. Notificación Push del SOS
 
**[COMPLETADA] 39. Como supervisor, quiero recibir una notificación Push inmediata en mi móvil cuando mi familiar pulse SOS, aunque yo tenga la app cerrada, para poder actuar de urgencia.**
 
**Descripción (justificación INVEST):**
* **Independiente:** implementa el servicio de mensajería Push y el registro de tokens de dispositivo como un módulo desacoplado que se invoca al emitir una alerta SOS, pudiendo probarse con envíos simulados o credenciales de prueba.
* **Negociable:** fija el envío inmediato en segundo plano únicamente a supervisores vinculados y respetando la privacidad en pantalla bloqueada, dejando abierta la estructura interna del payload y la plataforma de envío.
* **Valiosa:** garantiza que el supervisor reciba el aviso de emergencia aunque no tenga el panel abierto ni el móvil desbloqueado, reduciendo drásticamente el tiempo de reacción.
* **Estimable:** el equipo conoce todas las piezas implicadas: registro y limpieza de tokens por dispositivo, integración con un servicio de mensajería push, envío asíncrono desde el backend y apertura directa del panel.
* **Pequeña:** aunque es de tamaño grande por integrar infraestructura externa de mensajería móvil, se acota al envío Push de alertas SOS y la gestión de tokens, cabiendo en un sprint.
* **Testable:** se comprueba midiendo que la notificación llega en menos de 10 segundos a un dispositivo vinculado con la app cerrada, una sola vez por alerta y sin mostrar datos clínicos sensibles en bloqueo.

**Criterios de aceptación:**
- Se distinguen los estados **registrado en servidor**, **notificación entregada** y **atendido**; cuando el paciente pulsa SOS, el servidor envía el aviso push y el móvil del supervisor vinculado recibe la notificación en menos de 10 segundos, con la app cerrada o bloqueada.
- Notificación con sonido de prioridad alta que abre el panel al tocarla, mostrando solo el nombre del paciente (por privacidad en pantalla bloqueada).
- Solo recibe notificación el supervisor vinculado (y solo 1 vez por alerta, historia 24); si no hay dispositivos válidos o falla la entrega, el estado no se da por entregado y se mantiene visible el recurso de llamada al 112.

**Tamaño:** GRANDE (Su dificultad es alta porque involucra integrar un servicio externo de mensajería push, gestionar el ciclo de vida y reasignación de tokens de dispositivo, envío asíncrono tolerante a fallos y canales de prioridad alta en móvil.)
 
**Prioridad:** MUY ALTA (Resuelve la mayor vulnerabilidad del sistema original en emergencias, asegurando que el supervisor sea avisado esté donde esté.)
 
---
 
### Historia 40. Nombre y logo de la aplicación *(Tarea técnica / identidad visual)*
 
**[COMPLETADA] 40. Como usuario dependiente o supervisor, quiero ver el nombre y el logo de la aplicación en sus pantallas y en su icono, para reconocerla fácilmente y confiar en ella.**
 
**Descripción (justificación INVEST):**
* **Independiente:** aplica la identidad visual y los recursos gráficos de marca sobre las plantillas y el manifiesto de la aplicación sin depender ni alterar ninguna lógica de negocio.
* **Negociable:** exige mostrar de forma coherente el nombre y el logo con contraste accesible y soporte para iconos adaptativos, pero deja abierta la línea gráfica y las dimensiones concretas de cada recurso.
* **Valiosa:** facilita que los usuarios identifiquen rápidamente la aplicación en su teléfono, transmite profesionalidad y refuerza la confianza en una herramienta de salud.
* **Estimable:** el esfuerzo se reduce a diseñar o integrar el logotipo vectorial/PNG, generar las resoluciones requeridas por PWA y Android y enlazarlas en plantillas y manifiesto.
* **Pequeña:** se limita a incorporar recursos gráficos estáticos en las vistas principales y en la configuración de iconos, por lo que se completa rápidamente.
* **Testable:** se comprueba inspeccionando el inicio de sesión, la pantalla principal, la instalación como PWA/app y verificando el contraste conforme a los criterios de accesibilidad.

**Criterios de aceptación:**
* El nombre «SaludOS» y su logotipo deben mostrarse de forma visible y consistente en el inicio de sesión, la pantalla principal y el icono de la aplicación instalada (historia 37).
* Los colores y contrastes del logotipo y del nombre sobre el fondo deben respetar los niveles de accesibilidad definidos en la historia 23.
* El paquete de recursos debe incluir iconos en las resoluciones estándar y en formato adaptativo (*maskable*) para PWA y Android.

**Tamaño:** PEQUEÑO (Su dificultad es baja, ya que consiste únicamente en integrar los recursos gráficos del logotipo y las variantes de icono en las plantillas HTML, el manifiesto web y el proyecto móvil.)
 
**Prioridad:** BAJA (Aporta identidad visual, reconocimiento y confianza, pero no afecta a ninguna funcionalidad crítica de salud ni de emergencias.)
 
---
 
### Historia 41. Modificar la ficha médica
 
**[COMPLETADA] 41. Como usuario dependiente, quiero modificar mis datos de la ficha médica desde una pantalla específica, para que la pantalla principal solo muestre mis datos y no se edite nada por error.**
 
**Descripción (justificación INVEST):**
* **Independiente:** separa el formulario de edición de datos médicos en una ruta y pantalla dedicadas, manteniendo intacta la lógica de consulta y sin depender de nuevas funcionalidades.
* **Negociable:** fija la separación entre consulta y edición mediante un acceso directo desde la pantalla principal, pero deja abierto el diseño del formulario y la distribución de los campos.
* **Valiosa:** evita modificaciones accidentales de datos clínicos sensibles (como alergias o grupo sanguíneo) por toques involuntarios en la pantalla principal.
* **Estimable:** el trabajo está acotado a crear la vista de edición, enlazarla con el botón correspondiente y conectar el guardado con el endpoint de actualización existente.
* **Pequeña:** se limita a aislar el formulario de edición de ficha médica en una pantalla propia y verificar el control de acceso por rol.
* **Testable:** se comprueba accediendo desde «Modificar datos», editando y guardando los campos médicos, verificando la actualización en la pantalla principal y comprobando que el supervisor no puede acceder.

**Criterios de aceptación:**
* La pantalla principal del paciente debe incluir un botón «Modificar datos» que abra una pantalla específica de edición de la ficha médica (historia 31).
* Desde esa pantalla el paciente debe poder modificar su altura, grupo sanguíneo, alergias y peso (ver historia 11), guardando los cambios en el servidor.
* Al guardar y volver, la pantalla principal debe reflejar inmediatamente los datos actualizados.
* Los usuarios con rol supervisor no deben poder acceder a esta pantalla ni invocar sus operaciones de edición.

**Tamaño:** PEQUEÑO (Su dificultad es baja: consiste en separar el formulario de edición en una plantilla dedicada, conectarlo al endpoint de actualización ya existente y restringir su acceso al propio paciente.)
 
**Prioridad:** MEDIA (Mejora la claridad de la interfaz y previene ediciones accidentales de datos médicos, sin bloquear el registro básico.)
 
---
 
### Historia 42. Desvincular a un supervisor
 
**[COMPLETADA] 42. Como usuario dependiente, quiero poder desvincular a un supervisor, para decidir quién puede ver mis datos y recibir mis alertas.**
 
**Descripción (justificación INVEST):**
* **Independiente:** gestiona la eliminación de un vínculo existente entre paciente y supervisor, pudiendo probarse de forma autónoma mediante la consulta de supervisores vinculados y el endpoint de desvinculación.
* **Negociable:** exige permitir al paciente revocar el acceso de un supervisor previa confirmación, dejando abierto el diseño de la lista y del diálogo de confirmación.
* **Valiosa:** garantiza la soberanía y privacidad del paciente sobre sus datos de salud, permitiéndole retirar permisos en cualquier momento si cambia de cuidador o ya no desea compartirlos.
* **Estimable:** consiste en listar los supervisores vinculados, pedir confirmación en la interfaz, eliminar la relación en la base de datos y comprobar que los permisos revocados surten efecto inmediato.
* **Pequeña:** se limita a una única operación de borrado de vínculo con confirmación previa, cabiendo fácilmente en un sprint.
* **Testable:** se comprueba desvinculando a un supervisor y verificando que deja de ver datos de salud e historial, deja de recibir alertas SOS o Push, pierde la pestaña del paciente y necesita un código nuevo para volver a vincularse.

**Criterios de aceptación:**
* El paciente debe poder consultar el listado de supervisores actualmente vinculados y disponer de una opción para desvincular a cualquiera de ellos tras una confirmación explícita.
* Al completarse la desvinculación, el supervisor pierde de inmediato el acceso a los datos e historiales del paciente (historias 15, 17 y 30), deja de recibir sus alertas (historias 2 y 39), pierde la capacidad de restaurar alarmas eliminadas (historia 26) y la pestaña correspondiente desaparece de su panel (historia 18).
* Si el supervisor desvinculado desea volver a seguir al paciente, deberá realizar una nueva vinculación con un código válido (historia 16).

**Tamaño:** PEQUEÑO (Su dificultad es baja: implica listar los vínculos activos, confirmar la acción en la interfaz y eliminar la fila correspondiente de la tabla relacional en base de datos, propagándose el bloqueo automáticamente.)
 
**Prioridad:** ALTA (Constituye un derecho básico de privacidad y control de acceso sobre datos médicos personales.)
 
---
 
### Historia 43. Vincularse desde el móvil
 
**[COMPLETADA] 43. Como supervisor, quiero vincularme con mi familiar desde mi propio móvil, para no depender de estar delante del mismo ordenador.**
 
**Descripción (justificación INVEST):**
* **Independiente:** habilita la captura del código de vinculación desde el dispositivo móvil del supervisor (mediante cámara o entrada manual) conectándose al endpoint de vinculación existente, sin alterar la lógica del paciente.
* **Negociable:** fija la capacidad de vincularse en remoto o desde el móvil propio ofreciendo escaneo QR y entrada manual, pero deja abierta la librería de lectura QR y el diseño de la pantalla de vinculación.
* **Valiosa:** aporta comodidad y flexibilidad real, permitiendo establecer la supervisión familiar a distancia o en cualquier lugar sin compartir un mismo ordenador.
* **Estimable:** se conocen las piezas técnicas: gestión de permisos de cámara en navegador/móvil, decodificación de QR o envío manual del código y validación en el backend.
* **Pequeña:** se limita a la interfaz móvil de lectura/ingreso del código y su envío al servidor, por lo que cabe en un sprint.
* **Testable:** se comprueba entre dos dispositivos móviles escaneando el QR generado por el paciente e introduciendo el código manualmente, verificando en ambos casos que la vinculación queda guardada.

**Criterios de aceptación:**
- El paciente debe poder mostrar en su dispositivo el código QR y el código alfanumérico de vinculación.
- El supervisor debe poder escanear dicho QR con la cámara de su móvil o introducir el código manualmente para enviar la solicitud de vinculación al sistema.
- Si el código es válido, ambas cuentas quedan vinculadas de forma permanente en el servidor central hasta que se decida desvincularlas.

**Tamaño:** MEDIANO (Su dificultad es moderada porque requiere gestionar permisos de cámara en dispositivos móviles, integrar un lector de códigos QR fiable con alternativa manual y conectar con el flujo de validación del backend.)
 
**Prioridad:** ALTA (Aporta una flexibilidad operativa esencial para que familiares que no conviven o usan su propio móvil puedan vincularse sin fricciones.)
 
---
 
### Historia 44. Aviso de toma sin confirmar (15 minutos)
 
**[COMPLETADA] 44. Como supervisor, quiero que me avisen si una toma lleva 15 minutos sin confirmar, para poder llamar a mi familiar.**
 
**Descripción (justificación INVEST):**
* **Independiente:** se ejecuta como una evaluación periódica en el backend sobre las tomas pendientes existentes y dispara la notificación Push mediante el módulo de notificaciones, pudiendo probarse invocando la tarea periódica en tests.
* **Negociable:** fija el umbral de 15 minutos sin confirmación para avisar al supervisor una única vez por toma, pero deja abierta la frecuencia exacta de la comprobación periódica y el texto concreto del aviso.
* **Valiosa:** ofrece una red de seguridad proactiva que alerta al supervisor ante una toma sin confirmar prolongada para que pueda llamar y comprobar si el familiar necesita ayuda.
* **Estimable:** sus piezas están definidas: evaluación periódica protegida, consulta de tomas pendientes con más de 15 minutos, control de idempotencia para no repetir avisos y envío Push respetando preferencias.
* **Pequeña:** se limita a evaluar una única condición temporal sobre las tomas pendientes y emitir un aviso único, cabiendo en un sprint.
* **Testable:** se comprueba creando una toma pendiente con más de 15 minutos de antigüedad, ejecutando la evaluación periódica dos veces seguidas y verificando que se envía exactamente una notificación Push a los supervisores vinculados.

**Criterios de aceptación:**
- Cuando un paciente tenga una toma pendiente generada por una alarma cuya hora haya pasado hace 15 minutos o más sin ser confirmada, el sistema debe detectarla en su evaluación periódica.
- El servidor debe enviar automáticamente una única notificación Push a los supervisores vinculados informando de la toma sin confirmar (control de idempotencia para evitar avisos repetidos).
- El aviso debe respetar las preferencias de notificación configuradas por cada supervisor (historia 45).

**Tamaño:** MEDIANO (Su dificultad es moderada: requiere implementar la evaluación periódica protegida en el servidor, calcular desfases temporales en UTC, garantizar idempotencia para no duplicar avisos y conectar con el envío Push.)
 
**Prioridad:** ALTA (Detectar a los 15 minutos que una toma crítica sigue sin confirmar protege directamente la salud del paciente, por lo que tiene la misma prioridad que el check-in diario de las historias 46 y 47.)
 
---
 
### Historia 45. Elegir qué notificaciones recibo
 
**[COMPLETADA] 45. Como usuario dependiente o supervisor, quiero elegir qué notificaciones recibo (menos las de SOS), para no sentirme saturado.**
 
**Descripción (justificación INVEST):**
* **Independiente:** introduce un módulo propio de preferencias de notificación por usuario que filtra los envíos opcionales sin modificar la lógica que genera cada evento.
* **Negociable:** fija la capacidad de activar o desactivar avisos opcionales manteniendo el SOS siempre activo, pero deja abiertos el diseño de los controles y la organización de la pantalla de perfil.
* **Valiosa:** evita la fatiga por exceso de notificaciones y permite personalizar la experiencia, blindando al mismo tiempo la recepción obligatoria de emergencias SOS.
* **Estimable:** consiste en guardar las preferencias booleanas por tipo de aviso en base de datos, exponer endpoints de consulta/actualización, renderizar los interruptores en el perfil y consultar la preferencia antes de enviar.
* **Pequeña:** se reduce a almacenar y comprobar un filtro por tipo de notificación, con una regla fija de protección para el SOS.
* **Testable:** se comprueba desactivando un tipo de notificación opcional y verificando que deja de enviarse, e intentando desactivar el SOS tanto en la interfaz como vía API para verificar que permanece siempre activo.

**Criterios de aceptación:**
- El usuario debe poder acceder a una sección de configuración en su perfil para activar o desactivar los tipos de notificaciones opcionales, guardándose los cambios en el servidor.
- El sistema debe consultar estas preferencias antes de enviar avisos opcionales y omitir el envío si el usuario los ha desactivado.
- Las notificaciones de emergencia SOS deben permanecer siempre activas e inmutables, sin posibilidad de desactivarse ni desde la interfaz ni mediante peticiones directas a la API.

**Tamaño:** PEQUEÑO (Su dificultad es baja: requiere una tabla sencilla de preferencias por usuario y tipo, controles en la interfaz de perfil y una comprobación previa en el servicio de envío de notificaciones.)
 
**Prioridad:** BAJA (Mejora la comodidad y personalización de la experiencia de usuario, sin afectar al funcionamiento esencial de la aplicación.)
 
---
 
### Historia 46. Check-in diario «Estoy bien»
 
**[COMPLETADA] 46. Como paciente, quiero pulsar «Estoy bien» una vez al día, para que mi familiar sepa que todo va bien sin tener que llamarme.**
 
**Descripción (justificación INVEST):**
* **Independiente:** constituye un flujo completo y autónomo de confirmación diaria de bienestar con su propio modelo de datos, blueprint de API y vistas en paciente y supervisor, sin depender de alarmas ni SOS.
* **Negociable:** fija el gesto diario único («Estoy bien») y su consulta de los últimos 14 días por parte del supervisor, dejando abierta la inclusión opcional del estado de ánimo y el diseño del botón e historial.
* **Valiosa:** aporta tranquilidad cotidiana al supervisor de forma no intrusiva y permite al paciente comunicar su estado con un solo toque, sin esperar a que ocurra una emergencia.
* **Estimable:** el equipo conoce sus tres componentes: interfaz del paciente (con idempotencia diaria y estado de ánimo opcional), modelo de base de datos con restricción única por día y vista actualizada para el supervisor.
* **Pequeña:** se limita a un registro diario por paciente, su botón de confirmación y la consulta de 14 días en el panel del supervisor, cabiendo en un sprint.
* **Testable:** se comprueba pulsando «Estoy bien» (y verificando que una segunda pulsación el mismo día no duplica el registro), comprobando su aparición en el historial de 14 días y verificando la actualización en el panel del supervisor sin recargar.

**Criterios de aceptación:**
- El paciente debe disponer en su panel de un botón claro de «Estoy bien» para confirmar su estado una vez al día (pudiendo indicar opcionalmente su estado de ánimo), siendo la operación idempotente si se pulsa más de una vez en el mismo día.
- El check-in diario debe quedar registrado en base de datos por fecha (zona Europe/Madrid) y mostrarse en el historial visual de los últimos 14 días.
- El supervisor vinculado debe ver el estado actualizado del check-in del día de su familiar en su panel de forma automática sin necesidad de recargar la página.

**Tamaño:** MEDIANO (Su dificultad es moderada, ya que abarca la interfaz interactiva del paciente, un blueprint y modelo de base de datos con restricción de unicidad diaria por usuario y la actualización en el panel del supervisor.)
 
**Prioridad:** ALTA (Es una funcionalidad preventiva proactiva que ofrece tranquilidad diaria y ayuda a detectar posibles incidencias silenciosas.)
 
---
 
### Historia 47. Aviso de check-in no realizado
 
**[COMPLETADA] 47. Como supervisor, quiero que me avisen si mi familiar no hace su check-in antes de su hora límite, para comprobar que está bien.**
 
**Descripción (justificación INVEST):**
* **Independiente:** implementa la supervisión automática del vencimiento de la hora límite mediante la evaluación periódica del servidor y el envío Push, pudiendo probarse invocando la función de comprobación sin modificar el flujo manual del check-in.
* **Negociable:** fija el envío de un aviso cuando se supera la hora límite sin check-in registrado, pero deja abiertos el rango horario configurable, el texto del aviso y la frecuencia exacta de la evaluación periódica.
* **Valiosa:** cubre el escenario crítico en que el paciente no puede pulsar el botón SOS (por caída, desmayo o indisposición), alertando al supervisor por ausencia de señal diaria.
* **Estimable:** el trabajo está delimitado en consultar la configuración horaria de cada paciente activo, comprobar si falta el check-in de hoy tras superar su hora límite, garantizar un único aviso diario y disparar el Push.
* **Pequeña:** se acota a una evaluación diaria por paciente y al disparo de un único aviso idempotente, por lo que cabe en un sprint.
* **Testable:** se comprueba configurando una hora límite ya superada sin registro «Estoy bien» en el día actual, ejecutando la comprobación periódica dos veces y verificando que se envía una sola notificación Push al supervisor vinculado.

**Criterios de aceptación:**
- El paciente debe poder tener configurada una hora límite diaria para realizar su check-in (con un valor por defecto si no la ha modificado).
- La evaluación periódica del servidor debe detectar cuando se ha superado la hora límite del día actual (hora de Madrid) sin que exista un registro «Estoy bien» del paciente.
- El sistema debe enviar automáticamente una única notificación Push por día a los supervisores vinculados informando de que el check-in no se ha realizado, respetando sus preferencias.

**Tamaño:** MEDIANO (Su dificultad es moderada: requiere cruzar la configuración horaria de cada paciente con la hora oficial de Madrid en la evaluación periódica, controlar la idempotencia diaria por paciente y disparar el aviso Push.)
 
**Prioridad:** ALTA (Cierra el ciclo preventivo del check-in diario aportando una detección automática ante situaciones en las que el paciente no puede pedir ayuda.)