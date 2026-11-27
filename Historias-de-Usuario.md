# Historias de Usuario
 
> **Product Backlog de SaludOS: cada historia incluye la justificación de por qué cumple el criterio INVEST, sus criterios de aceptación, su tamaño y su prioridad.**
 
En este apartado de la Wiki se recogen las historias de usuario del proyecto. Todas han sido revisadas con el criterio **INVEST** y con Scrum. En lugar de una descripción genérica, cada historia explica, letra por letra, por qué cumple INVEST.
 
---
 
## Cómo leer esta página
 
| Elemento | Significado |
|---|---|
| **[COMPLETADA]** | La historia cumple todos sus criterios de aceptación. |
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
| 9 | Copias de seguridad periódicas | Completada | Pequeño | Alta |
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
| 38 | Alarmas con pantalla bloqueada | Pendiente | Grande | Muy alta |
| 39 | Notificación Push del SOS | Completada | Grande | Muy alta |
| 40 | Nombre y logo de la aplicación | Completada | Pequeño | Baja |
| 41 | Modificar la ficha médica | Completada | Pequeño | Media |
| 42 | Desvincular a un supervisor | Completada | Pequeño | Alta |
| 43 | Vincularse desde el móvil | Completada | Mediano | Alta |
| 44 | Aviso de toma sin confirmar (15 min) | Completada | Mediano | Media |
| 45 | Elegir qué notificaciones recibo | Completada | Pequeño | Baja |
| 46 | Check-in diario «Estoy bien» | Completada | Mediano | Alta |
| 47 | Aviso de check-in no realizado | Completada | Mediano | Alta |
 
---
 
## Bloque A: Sistema de Alertas y Conexión en Tiempo Real
 
### Historia 1. Botón SOS del paciente
 
**[COMPLETADA] 1. Como usuario dependiente, en una situación de emergencia quiero pulsar un botón SOS en la página web para enviar una señal de auxilio inmediata al sistema.**
 
**Descripción (justificación INVEST):**
* **Independiente:** es la función de auxilio principal y se desarrolla sin depender del resto de funcionalidades de la aplicación.
* **Negociable:** fija el qué (pedir ayuda al instante) y el para qué (auxilio), pero deja abierto el diseño del botón y el modo de envío.
* **Valiosa:** permite a una persona en riesgo solicitar ayuda inmediata desde un botón accesible en todo momento.
* **Estimable:** el trabajo se reduce a una parte visual sencilla y al envío de la señal al backend con control de errores.
* **Pequeña:** se limita a un botón, una petición al servidor y la creación de una alerta, por lo que cabe en un sprint.
* **Testable:** se puede verificar que la alerta llega al panel del supervisor.
**Criterios de aceptación:**
* El botón SOS debe ser visible, de un color llamativo y accesible siempre desde la pantalla principal del paciente, sin tener que entrar en otros apartados.
* Al pulsarlo con la sesión iniciada, se crea una alerta activa con su fecha y hora, que aparece en el panel de los supervisores vinculados al paciente (ver historia 2).
* Si el envío falla, se aplican los avisos de error y el botón «Llamar al 112» definidos en la historia 3.
**Tamaño:** MEDIANO (Su mayor complejidad reside en el envío de la señal al backend y en el control de errores; sin embargo, la parte visual no es tan complicada)
 
**Prioridad:** MUY ALTA (Ya que se trata de una aplicación de salud, es vital que tenga un sistema de llamada de emergencia por si se diera una situación en la que el usuario necesita auxilio)
 
---
 
### Historia 2. Panel interactivo del supervisor
 
**[COMPLETADA] 2. Como usuario supervisor, quiero ver un panel interactivo que se actualice en tiempo real para conocer el estado de las alertas de mi familiar al instante.**
 
**Descripción (justificación INVEST):**
* **Independiente:** es un módulo autónomo de monitoreo; puede construirse y probarse simulando el envío de señales, sin esperar al resto de pantallas.
* **Negociable:** el objetivo está claro, pero la apariencia visual y la tecnología de actualización en tiempo real se pueden consensuar según las necesidades del equipo.
* **Valiosa:** permite una intervención inmediata ante emergencias gracias a las notificaciones y los indicadores sonoros.
* **Estimable:** la única parte nueva para el equipo es la actualización sin recargar, lo que permite acotar el esfuerzo.
* **Pequeña:** se centra en una única pantalla que consulta y muestra las alertas de los dependientes vinculados.
* **Testable:** tiene criterios medibles (menos de 10 segundos, sin recargar) que se comprueban enviando alertas de prueba.
**Criterios de aceptación:**
* El usuario supervisor debe recibir una notificación en el panel, en menos de 10 segundos y sin recargar la página, si algún familiar manda una alerta (con el panel abierto).
* El usuario supervisor debe ser avisado con una alarma sonora y con una interfaz visual en caso de recibir una alerta.
* El panel solo muestra alertas de los familiares dependientes vinculados a ese supervisor.
**Tamaño:** MEDIANO (La actualización automática del panel sin recargar la página es un aspecto completamente nuevo para nosotros y, además, debe estar conectada con la aplicación del familiar)
 
**Prioridad:** MUY ALTA (La historia de usuario anterior no tiene sentido sin esta segunda historia de usuario, puesto que de nada sirve mandar una alerta de emergencia si nadie la recibe. Por lo tanto, es vital su implementación)
 
---
 
### Historia 3. Confirmación de envío del SOS
 
**[COMPLETADA] 3. Como usuario dependiente, quiero recibir una confirmación cuando mi señal SOS haya sido enviada correctamente para saber que mi petición de ayuda ha sido recibida.**
 
**Descripción (justificación INVEST):**
* **Independiente:** solo define la respuesta del sistema tras activar el auxilio y no interfiere con otros componentes de la aplicación.
* **Negociable:** exige informar del resultado, pero permite adaptar la forma gráfica en que se muestra el mensaje en pantalla.
* **Valiosa:** aporta tranquilidad inmediata en un momento de crisis y evita pulsar el botón de nuevo por incertidumbre.
* **Estimable:** se limita a mostrar un mensaje en la interfaz según la respuesta del servidor.
* **Pequeña:** tiene una complejidad reducida, con solo dos casos: éxito y error.
* **Testable:** se valida directamente forzando respuestas de éxito o de error desde el servidor.
**Criterios de aceptación:**
* Si la alerta se ha enviado correctamente, la aplicación muestra el mensaje «Aviso enviado. Tu supervisor ha sido notificado.»
* Si el envío falla (sin conexión, sesión caducada o error del servidor) o tarda más de 5 segundos, la aplicación muestra un mensaje de error y el botón «Llamar al 112». Los 5 segundos se cuentan desde que se envía la alerta (si hay cuenta atrás de cancelación, desde que termina; ver historia 33).
**Tamaño:** PEQUEÑO (Su complejidad es reducida, ya que se limita a mostrar un mensaje o notificación en la interfaz del cliente al recibir la respuesta afirmativa)
 
**Prioridad:** ALTA (Esta historia de usuario es importante pues proporciona certeza e información al usuario en un momento de crisis es fundamental para confirmar que la ayuda está en camino y evitar que vuelva a accionar el botón por incertidumbre)
 
---
 
### Historia 4. Marcar alerta como atendida
 
**[COMPLETADA] 4. Como usuario supervisor, quiero poder marcar una alerta como atendida para indicar que ya he gestionado la situación.**
 
**Descripción (justificación INVEST):**
* **Independiente:** gestiona el cambio de estado de las alertas de forma autónoma, sin depender de otras funcionalidades.
* **Negociable:** fija que la alerta pase a «Atendida», pero deja abierto cómo se presenta la opción al supervisor.
* **Valiosa:** permite al supervisor cerrar la emergencia y evita el trabajo duplicado entre supervisores.
* **Estimable:** el esfuerzo es claro, ya que consiste en actualizar el estado de un registro.
* **Pequeña:** su complejidad se limita a esa actualización, por lo que se completa en pocos días.
* **Testable:** se comprueba viendo la actualización instantánea en la pantalla y en la base de datos.
**Criterios de aceptación:**
* El supervisor debe ver una opción de «Marcar como atendida» en cada alerta activa y, al pulsarla, el estado de la alerta pasa inmediatamente a «Atendida» (en pantalla y en la base de datos).
* La alerta conserva la fecha y hora en que se emitió (la fecha y hora de atención y el supervisor que la atendió se registran en la historia 35).
* Solo un supervisor vinculado al paciente puede atender la alerta (ver historia 25).
**Tamaño:** PEQUEÑO (Solo requiere modificar el estado de la alerta en el sistema)
 
**Prioridad:** ALTA (Se trata de una medida vital para coordinar la gestión de emergencias por parte del usuario supervisor, evitando así la duplicidad de trabajo entre supervisores)
 
---
 
## Bloque B: Motor de Tiempo y Persistencia de Datos
 
### Historia 5. Persistencia de la información
 
**[COMPLETADA] 5. Como usuario, quiero que la aplicación guarde toda mi información y configuración para no perder mis datos si el programa se reinicia.**
 
**Descripción (justificación INVEST):**
* **Independiente:** aborda el almacenamiento persistente del perfil y las preferencias sin acoplarse a la parte visual de la interfaz.
* **Negociable:** exige no perder datos, pero no impone qué tecnología de almacenamiento usar.
* **Valiosa:** evita que el usuario tenga que reintroducir sus datos constantemente.
* **Estimable:** la parte compleja, crear una base de datos que no cambie aunque la aplicación se cierre, está bien delimitada.
* **Pequeña:** se centra únicamente en guardar y recuperar la información existente.
* **Testable:** se prueba modificando información, cerrando la app y verificando que se recupera.
**Criterios de aceptación:**
* Si se cierra la aplicación o se reinicia el servidor, no se deben perder los datos.
* Se debe poder modificar la información personal por si hubiera algún cambio (ver historia 20).
**Tamaño:** MEDIANO (La parte compleja es la creación de una base de datos que no cambie aunque la aplicación se cierre)
 
**Prioridad:** MUY ALTA (Es fundamental para que un usuario pueda utilizar la aplicación, pues en caso contrario, no se guardarían los datos personales y, además, se perdería información crucial)
 
---
 
### Historia 6. Alarma a la hora programada
 
**[COMPLETADA] 6. Como usuario, quiero que el sistema mande una alerta a la hora programada de la alarma para que me avise en el momento exacto.**
 
**Descripción (justificación INVEST):**
* **Independiente:** es un mecanismo de tiempo propio que actúa mientras la aplicación está abierta, separado del resto de módulos.
* **Negociable:** fija el momento exacto del aviso, pero deja abierta la forma de presentarlo (mensaje visual, sonido, voz).
* **Valiosa:** asegura el cumplimiento de rutinas médicas o avisos importantes, con un valor práctico diario.
* **Estimable:** la lógica se centra en la gestión del reloj del dispositivo y en la activación de avisos, lo que permite estimarla.
* **Pequeña:** es la historia más grande de su bloque, pero se limita a un único flujo (disparar el aviso a la hora) y cabe en un sprint.
* **Testable:** se verifica programando un aviso a una hora concreta y comprobando que se dispara.
**Criterios de aceptación:**
* La alarma debe sonar a la hora programada con la aplicación abierta; si el navegador bloquea el sonido, la pantalla ofrece un botón para activarlo.
* El aviso debe mostrarse como un mensaje visual destacado en pantalla y con sonido, y leerse en voz alta si el usuario lo tiene activado (ver historia 23).
**Tamaño:** GRANDE (Lo más complicado es la gestión del reloj del sistema y la activación de notificaciones/sonidos a la hora precisa)
 
**Prioridad:** MUY ALTA (Recuerda a los usuarios acciones vitales como la ingesta de medicamentos o las citas médicas, y crear alarmas no tendría valor si después no suenan)
 
---
 
### Historia 7. Activar y desactivar alarmas
 
**[COMPLETADA] 7. Como usuario, quiero poder activar y desactivar mis alarmas para decidir cuándo quiero recibir sus avisos.**
 
**Descripción (justificación INVEST):**
* **Independiente:** controla el estado de las alarmas de manera aislada respecto al resto de funciones de la aplicación.
* **Negociable:** exige poder pausar y reanudar avisos, pero no impone cómo se presenta el control (interruptor, botón...).
* **Valiosa:** aporta flexibilidad, ya que el usuario pausa recordatorios sin perder la configuración previa.
* **Estimable:** el esfuerzo se concentra en actualizar y conservar el estado de cada alarma.
* **Pequeña:** se limita a cambiar un estado activa/inactiva y a mantenerlo.
* **Testable:** se comprueba cambiando una alarma y reabriendo el programa.
**Criterios de aceptación:**
* Cada alarma tiene un interruptor que indica si está activa o inactiva.
* El estado de la alarma se mantiene aunque se cierre la aplicación.
* Solo el propietario de la alarma puede cambiar su estado (ver historia 26).
**Tamaño:** MEDIANO (La parte más compleja es la actualización y conservación de la información de manera que se garantice que las alarmas no cambian aunque se cierre la aplicación)
 
**Prioridad:** MEDIA (Aporta flexibilidad y comodidad al usuario)
 
---
 
### Historia 8. Consultar alarmas programadas
 
**[COMPLETADA] 8. Como usuario, quiero poder consultar mis alarmas programadas para saber qué avisos tengo pendientes y a qué hora se producirán.**
 
**Descripción (justificación INVEST):**
* **Independiente:** es una pantalla de consulta autónoma que solo lee datos ya guardados.
* **Negociable:** pide ver las alarmas y sus horas, pero deja libre el diseño del listado.
* **Valiosa:** permite revisar los avisos programados, evitar duplicidades y mantener el control de los horarios.
* **Estimable:** consiste en leer las alarmas de cada usuario y mostrarlas.
* **Pequeña:** no añade lógica nueva, solo una lectura y su representación.
* **Testable:** basta comprobar que el listado se despliega correctamente en la interfaz.
**Criterios de aceptación:**
* La aplicación tiene un apartado de alarmas en la que aparece un listado de las alarmas del usuario.
* En ese apartado, también se debe poder activar/desactivar las alarmas como se indica en la historia de usuario anterior.
**Tamaño:** PEQUEÑO (Solo se tiene que mostrar en la interfaz las alarmas ya guardadas de cada usuario en la base de datos)
 
**Prioridad:** MEDIA (Aporta cierta organización para revisar los avisos pendientes y no duplicar ciertas alarmas)
 
---
 
### Historia 9. Copias de seguridad periódicas
 
**[COMPLETADA] 9. Como usuario, quiero que mis datos de salud, alarmas y configuración estén respaldados periódicamente para no perder mi historial médico ni mis rutinas en caso de un fallo crítico del sistema.**
 
**Descripción (justificación INVEST):**
* **Independiente:** es un servicio interno sin relación con la interfaz, por lo que se desarrolla por separado.
* **Negociable:** exige copias periódicas, pero deja abiertos aspectos como la periodicidad exacta o el lugar de almacenamiento.
* **Valiosa:** aporta seguridad y confianza al evitar la pérdida del historial médico y de las rutinas; nace para mitigar el Riesgo 3.9 (pérdida de datos).
* **Estimable:** se basa en un script de gestión de archivos cuyo esfuerzo es conocido.
* **Pequeña:** se limita a crear, rotar y restaurar copias.
* **Testable:** se verifica restaurando los datos desde una copia.
**Criterios de aceptación:**
* El sistema debe crear copias de seguridad de la información de forma automática y con una periodicidad fija, sin interrumpir el funcionamiento de la aplicación.
* El sistema limitará el almacenamiento a las últimas 20 copias para asegurar eficiencia.
* Los datos deben poder restaurarse al estado de la última copia disponible, sin pérdida ni alteración de los datos que contenía.
**Tamaño:** PEQUEÑO (Se basa en la implementación de un script interno de gestión de archivos locales).
 
**Prioridad:** ALTA (Crucial para garantizar que los pacientes no pierdan sus rutinas médicas ante cualquier caída del servidor).
 
---
 
### Historia 10. Advertencia de reloj desajustado
 
**[COMPLETADA] 10. Como usuario dependiente, quiero recibir una advertencia visual si el reloj de mi dispositivo está desajustado respecto a la hora real, para evitar que mis alarmas suenen a horas incorrectas.**
 
**Descripción (justificación INVEST):**
* **Independiente:** solo compara la hora del dispositivo con la del servidor, sin depender de otras funciones.
* **Negociable:** exige avisar del desfase, pero deja abierta la forma y el diseño del banner.
* **Valiosa:** resuelve el Riesgo 3.13 y protege la rutina médica del paciente, evitando tomas dobles u olvidadas.
* **Estimable:** consiste en una lógica matemática simple para comparar marcas de tiempo.
* **Pequeña:** únicamente compara y muestra un aviso condicional.
* **Testable:** se prueba forzando una hora incorrecta en el cliente.
**Criterios de aceptación:**
* La aplicación debe consultar periódicamente la hora oficial del servidor (zona Europe/Madrid).
* Si existe un desfase mayor a 5 minutos, debe aparecer un banner de advertencia destacado en la pantalla principal.
* El banner desaparece cuando el desfase vuelve a ser inferior a 5 minutos.
**Tamaño:** PEQUEÑO (Consiste en una lógica matemática simple para comparar timestamps y mostrar un aviso condicional).
 
**Prioridad:** ALTA (Garantiza la fiabilidad absoluta del motor de tiempo, evitando tomas dobles u olvidadas de medicamentos).
 
---
 
## Bloque C: Métricas de Salud y Enlaces Familiares
 
### Historia 11. Registro de peso y estadísticas
 
**[COMPLETADA] 11. Como usuario, quiero registrar mi peso para generar estadísticas básicas sobre mi evolución.**
 
**Descripción (justificación INVEST):**
* **Independiente:** puede desarrollarse y probarse por separado, centrándose en una única métrica.
* **Negociable:** exige registrar el peso y ver su evolución, pero deja libre el formato de las estadísticas.
* **Valiosa:** permite al usuario seguir su estado de salud y observar su evolución a lo largo del tiempo.
* **Estimable:** el alcance es definido: una sola métrica, el peso.
* **Pequeña:** al acotarse al peso, cabe en un sprint sin tocar otras métricas.
* **Testable:** se comprueba que los datos se guardan correctamente y que las estadísticas se generan a partir de ellos.
**Criterios de aceptación:**
* El usuario debe disponer de un apartado donde registrar diariamente su peso.
* La aplicación debe generar una gráfica de la evolución del peso a partir de los datos registrados, que consulta el supervisor vinculado en su pestaña de salud. En la pantalla del paciente solo se muestran sus datos más recientes.
**Tamaño:** MEDIANO (El registro de datos es relativamente sencillo, pero también es necesario almacenarlos correctamente y generar gráficas. Por tanto, requiere trabajar tanto en la interfaz como en la base de datos).
 
**Prioridad:** MEDIA (Es una funcionalidad que aporta valor al permitir al usuario conocer su evolución y realizar un seguimiento de su salud. Sin embargo, no es imprescindible para el funcionamiento de las funciones principales de la aplicación, por lo que puede desarrollarse en una fase posterior).
 
---
 
### Historia 12. Alarmas que se repiten solas
 
**[COMPLETADA] 12. Como usuario, quiero configurar alarmas que se repitan solas (como recordar beber agua cada 2 horas) para recibir avisos periódicos.**
 
**Descripción (justificación INVEST):**
* **Independiente:** es una funcionalidad autónoma sobre la creación de alarmas, sin depender de otras historias.
* **Negociable:** exige repetición automática, pero el usuario elige la frecuencia y el equipo puede ajustar los detalles de configuración.
* **Valiosa:** facilita que el usuario mantenga sus rutinas sin tener que crear alarmas nuevas constantemente.
* **Estimable:** su alcance se delimita mediante la configuración de un intervalo de repetición.
* **Pequeña:** se reduce a definir un intervalo y generar los avisos mientras la alarma esté activa.
* **Testable:** se comprueba fácilmente verificando que los avisos se generan en los momentos establecidos.
**Criterios de aceptación:**
* El usuario debe poder crear una alarma indicando su descripción y el intervalo de tiempo con el que desea que se repita.
* La aplicación debe generar automáticamente un aviso cada vez que se cumpla el intervalo configurado.
* El usuario debe poder consultar las alarmas periódicas que ha creado.
* El usuario debe poder activar y desactivar estas alarmas para controlar cuándo desea recibir los avisos.
**Tamaño:** MEDIANO (Aunque crear una alarma es relativamente sencillo, su repetición automática requiere gestionar intervalos de tiempo y controlar que los avisos se generen correctamente mientras la alarma esté activa).
 
**Prioridad:** ALTA (Esta funcionalidad permite establecer rutinas y mantener hábitos saludables de forma constante, evitando que el usuario tenga que recordar manualmente cuándo debe realizar cada actividad).
 
---
 
### Historia 13. Vinculación supervisor-dependiente
 
**[COMPLETADA] 13. Como usuario supervisor, quiero vincular mi cuenta a la de un familiar dependiente para establecer un seguimiento constante de sus rutinas.**
 
**Descripción (justificación INVEST):**
* **Independiente:** se centra en establecer la conexión entre dos cuentas, sin depender de las funciones de seguimiento que luego la usan.
* **Negociable:** exige vincular a ambos usuarios, pero deja abierta la mecánica concreta del código.
* **Valiosa:** es fundamental para el seguimiento y aporta valor a ambos usuarios, respetando la privacidad del dependiente, porque solo se vincula quien recibe el código que genera él mismo.
* **Estimable:** puede dividirse en tareas sencillas (generar el código, validarlo y guardar la vinculación), lo que permite estimarla.
* **Pequeña:** esa división en tareas concretas hace que su desarrollo sea asumible en un sprint.
* **Testable:** se comprueban los tres casos: código válido, erróneo y caducado.
**Criterios de aceptación:**
* El familiar dependiente debe poder generar un código de vinculación único y compartirlo con su supervisor.
* El supervisor debe poder introducir el código para solicitar la vinculación. Si el código es válido, el sistema debe guardar la vinculación y permitir al supervisor acceder a la información autorizada.
* Si el código es erróneo o ha caducado, no debe establecerse ninguna vinculación.
**Tamaño:** MEDIANO (Es necesario generar y validar códigos únicos, gestionar las solicitudes y almacenar correctamente las relaciones entre las cuentas en la base de datos. Aunque requiere conectar varias partes de la aplicación, su complejidad es asumible).
 
**Prioridad:** ALTA (Es una funcionalidad fundamental para el propósito de la aplicación, ya que permite conectar las cuentas de los familiares y hace posible que el supervisor reciba alertas y realice un seguimiento del dependiente).
 
---
 
### Historia 14. Confirmar la toma de medicación
 
**[COMPLETADA] 14. Como usuario dependiente, quiero poder confirmar la toma de mi medicación tras una alarma para que quede registrada.**
 
**Descripción (justificación INVEST):**
* **Independiente:** puede desarrollarse y probarse de manera independiente una vez esté disponible el sistema de alarmas.
* **Negociable:** exige confirmar y registrar la toma, pero no fija el diseño del botón ni del mensaje de confirmación.
* **Valiosa:** da al paciente y al supervisor información fiable sobre el cumplimiento del tratamiento.
* **Estimable:** responde a una necesidad concreta con un objetivo claramente delimitado: registrar si se ha tomado la medicación.
* **Pequeña:** se reduce a un botón, un registro con fecha y hora, y un mensaje de confirmación.
* **Testable:** se comprueba que el registro se guarda con su fecha y hora y que se muestra la confirmación.
**Criterios de aceptación:**
* Cuando se active una alarma de medicación, el usuario debe poder visualizar un botón para confirmar que ha tomado la medicación.
* Al pulsar el botón de confirmación, la aplicación debe registrar correctamente la toma de la medicación.
* El sistema debe guardar la fecha y la hora en la que se ha confirmado la toma.
* La aplicación debe mostrar al usuario una confirmación de que el registro se ha guardado correctamente.
**Tamaño:** MEDIANO (La interfaz de confirmación es sencilla, pero es necesario conectar esta acción con el sistema de alarmas y la base de datos para almacenar correctamente la información de cada toma).
 
**Prioridad:** MUY ALTA (Es una funcionalidad fundamental para controlar el cumplimiento de los tratamientos médicos).
 
---
 
### Historia 15. Historial y gráfica de adherencia
 
**[COMPLETADA] 15. Como usuario supervisor, quiero visualizar un historial y una gráfica de adherencia de los últimos 14 días para comprobar si se está cumpliendo correctamente con la medicación.**
 
**Descripción (justificación INVEST):**
* **Independiente:** es una vista de consulta del supervisor que solo lee los registros de tomas ya existentes.
* **Negociable:** exige historial y gráfica, pero el tipo de gráfica y el diseño pueden acordarse.
* **Valiosa:** facilita al supervisor el seguimiento del tratamiento de su familiar mediante información clara y organizada.
* **Estimable:** su alcance está definido al limitar la consulta a los últimos 14 días.
* **Pequeña:** aunque su tamaño es grande, esa limitación temporal permite dividirla en tareas concretas (consulta, cálculo de porcentajes y gráfica) que caben en un sprint.
* **Testable:** cada registro indica fecha, hora y estado, y los porcentajes se pueden comprobar contra los datos.
**Criterios de aceptación:**
* El usuario supervisor debe poder consultar el historial de medicación del familiar dependiente que tenga vinculado a su cuenta.
* El sistema debe mostrar los registros correspondientes a los últimos 14 días.
* Cada registro debe indicar la fecha, la hora y el estado de la toma (confirmada o sin confirmar).
* La aplicación debe mostrar una gráfica que represente la evolución diaria de la adherencia a la medicación.
**Tamaño:** GRANDE (Es necesario recuperar y organizar los datos históricos de la base de datos, calcular los porcentajes de adherencia y representar los resultados mediante una gráfica).
 
**Prioridad:** ALTA (Esta funcionalidad permite al supervisor realizar un seguimiento más completo del tratamiento médico de su familiar).
 
---
 
### Historia 16. Código seguro o QR de un solo uso
 
**[COMPLETADA] 16. Como usuario dependiente, quiero poder generar un código seguro o mostrar un código QR de un solo uso para que mi supervisor se vincule a mí, garantizando que nadie más acceda a mis datos.**
 
**Descripción (justificación INVEST):**
* **Independiente:** amplía la vinculación (historia 13) con los requisitos de privacidad del Riesgo 3.15, y se desarrolla como un módulo propio de generación y validación de códigos.
* **Negociable:** fija la garantía de privacidad, pero deja abierto si se presenta como código escrito o como QR.
* **Valiosa:** blinda la información médica del usuario para que nadie ajeno acceda a ella.
* **Estimable:** sus componentes (generación aleatoria, caducidad, QR y límite de intentos) son conocidos.
* **Pequeña:** se acota a generar, caducar y proteger un único código.
* **Testable:** se verifica forzando ataques de adivinación y comprobando el bloqueo y la caducidad.
**Criterios de aceptación:**
* El código generado debe tener 8 caracteres y omitir letras ambiguas (O/0, I/1) para facilitar su lectura.
* El código y el QR deben caducar automáticamente a los 10 minutos y ser válidos para una sola vinculación.
* Si una persona introduce un código erróneo 5 veces seguidas, se bloqueará temporalmente su capacidad de intentar vincularse, pudiendo volver a intentarlo cuando termine el bloqueo.
**Tamaño:** MEDIANO (Implica generación aleatoria segura de códigos, control asíncrono de tiempos, integración visual de un QR y lógica anti-fuerza bruta).
 
**Prioridad:** MUY ALTA (Protege la privacidad médica, un requisito legal y funcional indispensable en aplicaciones de salud).
 
---
 
### Historia 17. Supervisor en modo lectura
 
**[COMPLETADA] 17. Como usuario, quiero que mi supervisor solo pueda consultar mis gráficas y datos de salud en modo lectura, sin capacidad para modificarlos, para evitar que mi historial se altere por accidente.**
 
**Descripción (justificación INVEST):**
* **Independiente:** define un límite de permisos para el rol del supervisor, que se aplica sin alterar otras funcionalidades.
* **Negociable:** fija el modo lectura, pero deja abierta la distribución de las vistas y los datos concretos mostrados.
* **Valiosa:** refuerza la privacidad médica y protege la integridad de los datos del paciente.
* **Estimable:** requiere reglas de autorización en el servidor y vistas aisladas con Chart.js, un trabajo conocido.
* **Pequeña:** es un incremento concreto, limitado a una pestaña de consulta y a bloquear las escrituras del supervisor.
* **Testable:** puede comprobarse a nivel de backend intentando modificar datos con una cuenta de supervisor.
**Criterios de aceptación:**
* El supervisor dispondrá de una pestaña específica de "Salud" del familiar.
* Solo podrá visualizar las gráficas de peso y adherencia, además de alergias y grupo sanguíneo.
* Solo podrá consultar los datos de los familiares vinculados a su cuenta.
* El sistema bloqueará cualquier intento de modificación de peso o métricas que provenga de una cuenta de supervisor.
**Tamaño:** MEDIANO (Requiere estructurar reglas de autorización cruzadas en el servidor y construir vistas aisladas con la librería Chart.js).
 
**Prioridad:** ALTA (Previene la corrupción de datos médicos por interacciones no autorizadas).
 
---
 
### Historia 18. Varios dependientes por pestañas
 
**[COMPLETADA] 18. Como usuario supervisor, quiero vincular y gestionar a varios familiares dependientes a la vez, organizándolos por pestañas en mi panel para supervisarlos simultáneamente de forma cómoda.**
 
**Descripción (justificación INVEST):**
* **Independiente:** amplía la vinculación 1 a 1 ya existente sin que esta deje de funcionar.
* **Negociable:** exige gestionar varios pacientes en un panel unificado, pero deja abierta la organización visual (pestañas u otros elementos de navegación).
* **Valiosa:** amplía la utilidad a quien cuida de varias personas a la vez.
* **Estimable:** se conoce su impacto en la base de datos, la API y la renderización dinámica.
* **Pequeña:** aunque es grande, se acota a un único panel multipaciente, que cabe en un sprint.
* **Testable:** se comprueba con varios pacientes vinculados y con un SOS de cualquiera de ellos.
**Criterios de aceptación:**
* Un supervisor puede vincular a más de un familiar dependiente (cada uno con su propio código, ver historia 16).
* El panel debe mostrar pestañas o elementos de navegación separados por cada paciente vinculado.
* Si cualquier paciente emite un SOS, el panel debe hacer sonar la alarma y mostrar un aviso global ineludible.
**Tamaño:** GRANDE (Afecta transversalmente a la arquitectura de la base de datos, las consultas a la API y la renderización dinámica de componentes visuales).
 
**Prioridad:** MEDIA (La multigestión amplía la utilidad a quien cuida de varias personas, pero la aplicación ya era funcional para el seguimiento 1-a-1).
 
---
 
## Bloque D: Interfaz Visual Básica, Perfiles y Alertas
 
### Historia 19. Pantalla de inicio clara
 
**[COMPLETADA] 19. Como usuario, quiero visualizar una pantalla de inicio clara para entender rápidamente el diseño general y cómo usar la aplicación.**
 
**Descripción (justificación INVEST):**
* **Independiente:** es una pantalla de navegación que se construye sin depender de la lógica de otras funciones.
* **Negociable:** pide una interfaz clara, pero deja libre la distribución y el diseño de los elementos.
* **Valiosa:** facilita la navegación y aporta un valor inmediato en la experiencia de uso.
* **Estimable:** consiste principalmente en organizar visualmente los elementos.
* **Pequeña:** tiene un alcance concreto, limitado a una única pantalla.
* **Testable:** se comprueba que los botones llevan a cada apartado, que la estructura se mantiene y que se adapta a distintos tamaños de pantalla.
**Criterios de aceptación:**
* El panel de inicio debe ser visual y permitir al usuario acceder a las diferentes partes de la aplicación mediante botones directos.
* La pantalla de inicio debe mantener una estructura fija, cambiando solo la información personal.
* La interfaz debe ser clara, intuitiva y adaptarse a los distintos tamaños de pantalla.
**Tamaño:** PEQUEÑO (Consiste principalmente en organizar visualmente los elementos).
 
**Prioridad:** MEDIA (Importante para la experiencia del usuario, pero no imprescindible para funciones principales).
 
---
 
### Historia 20. Registro de perfil
 
**[COMPLETADA] 20. Como usuario, quiero registrar mi perfil con datos básicos (nombre, edad, peso y tipo de cuenta) para disponer de un registro propio en el sistema.**
 
**Descripción (justificación INVEST):**
* **Independiente:** el perfil propio puede crearse sin depender de otras funcionalidades.
* **Negociable:** fija los datos básicos, pero permite ajustar los campos del formulario.
* **Valiosa:** da a cada persona un perfil propio y facilita la personalización de la aplicación.
* **Estimable:** es un formulario sencillo con almacenamiento básico.
* **Pequeña:** se limita a un formulario, su guardado y su consulta.
* **Testable:** se comprueba que los datos se guardan, se consultan y se actualizan.
**Criterios de aceptación:**
* Al acceder por primera vez, el usuario debe poder introducir sus datos básicos mediante un formulario.
* La información debe guardarse en la base de datos.
* El usuario debe poder consultar y actualizar sus datos personales.
**Tamaño:** PEQUEÑO (Formulario sencillo y almacenamiento básico).
 
**Prioridad:** MUY ALTA (Esencial para identificar al usuario y personalizar la app).
 
---
 
### Historia 21. Crear una alarma sencilla
 
**[COMPLETADA] 21. Como usuario, quiero crear una alarma sencilla especificando la hora y una descripción para definir mis primeros recordatorios diarios.**
 
**Descripción (justificación INVEST):**
* **Independiente:** cubre una necesidad básica con un alcance muy concreto, sin depender de otras funcionalidades.
* **Negociable:** exige hora y descripción, pero el diseño del formulario es libre.
* **Valiosa:** es la base para organizar actividades y para las funcionalidades posteriores de alarmas.
* **Estimable:** consiste en introducir dos datos, validarlos y almacenarlos.
* **Pequeña:** solo cubre la alarma más simple, sin repeticiones.
* **Testable:** se comprueba que la alarma se guarda y aparece en el listado.
**Criterios de aceptación:**
* El usuario debe poder acceder a un apartado desde el que crear nuevas alarmas.
* La aplicación debe permitir introducir una hora y una descripción.
* Las alarmas creadas deben quedar guardadas y aparecer en el listado.
**Tamaño:** PEQUEÑO (Introducir dos datos, validarlos y almacenarlos).
 
**Prioridad:** MUY ALTA (Función principal para organizar actividades y base para funcionalidades posteriores).
 
---
 
### Historia 22. Inicio de sesión seguro
 
**[COMPLETADA] 22. Como usuario, quiero iniciar sesión de forma segura utilizando una contraseña para asegurar que mi perfil y mis datos médicos son privados y no se cruzan con los de otros pacientes.**
 
**Descripción (justificación INVEST):**
* **Independiente:** la autenticación es un módulo propio sobre el que se apoyan las demás funciones, pero que se desarrolla y prueba por separado.
* **Negociable:** exige acceso privado, pero deja abiertos los detalles del formulario y de la gestión de sesiones.
* **Valiosa:** responde a una necesidad imprescindible para garantizar la privacidad y proteger los datos personales.
* **Estimable:** se conocen sus piezas: validación de credenciales, hash de contraseñas y sesiones.
* **Pequeña:** aunque es grande, se limita a un único flujo (iniciar sesión y proteger el acceso) y cabe en un sprint.
* **Testable:** se comprueba con credenciales correctas e incorrectas y con accesos sin sesión.
**Criterios de aceptación:**
* Pantalla de inicio de sesión con identificador y contraseña.
* Validación de credenciales antes del acceso.
* Contraseñas almacenadas de forma segura (hash) y acceso limitado según permisos.
* Redirección a inicio de sesión si no se está autenticado.
**Tamaño:** GRANDE (Implementación completa de autenticación y gestión de sesiones).
 
**Prioridad:** MUY ALTA (Imprescindible para seguridad y privacidad).
 
---
 
### Historia 23. Voz y alto contraste
 
**[COMPLETADA] 23. Como usuario dependiente con dificultades de visión, quiero que los avisos de mis alarmas se lean en voz alta y tener un modo de alto contraste para poder utilizar la aplicación de forma autónoma.**
 
**Descripción (justificación INVEST):**
* **Independiente:** responde al requisito de accesibilidad con un panel de ajustes propio que se aplica sobre cualquier pantalla.
* **Negociable:** fija la lectura en voz alta y el alto contraste, pero deja abiertos los niveles de letra y el diseño del panel.
* **Valiosa:** aporta un valor indispensable de inclusión, ya que permite usar la aplicación de forma autónoma a personas con baja visión.
* **Estimable:** se conocen las piezas necesarias (síntesis de voz, ARIA, CSS accesible, persistencia y auditoría).
* **Pequeña:** aunque es grande, se concentra en un único panel de ajustes y cabe en un sprint.
* **Testable:** el contraste (WCAG 2.2 AA) y el tamaño de los botones (44x44 px) son medibles con herramientas de auditoría.
**Criterios de aceptación:**
* Panel desplegable de «Ajustes de letra, contraste y voz» (letra normal, grande 125%, muy grande 150%, alto contraste, lectura de voz, desactivar animaciones).
* Preferencias guardadas persistentemente en `localStorage`.
* Síntesis de voz para leer avisos en alto atenuando el sonido de la alarma.
* Contraste de color satisface WCAG 2.2 AA. Botones de acción mínimos de 44x44px.
**Tamaño:** GRANDE (Integrar Web Speech API, ARIA, CSS accesible, persistencia y auditoría de accesibilidad).
 
**Prioridad:** MUY ALTA (Accesibilidad indispensable para pacientes de edad avanzada o con deterioro visual).
 
---
 
## Bloque E: Privacidad y Fiabilidad de las Rutinas
 
### Historia 24. Alerta SOS única
 
**[COMPLETADA] 24. Como usuario supervisor, quiero que, si mi familiar pulsa el botón SOS varias veces seguidas, me aparezca una única alerta, para no confundirme ni saturarme sobre cuántas emergencias hay realmente.**
 
**Descripción (justificación INVEST):**
* **Independiente:** es una regla sobre la creación de alertas que no depende de otras funcionalidades.
* **Negociable:** exige una única alerta, pero no impone cómo se detecta la repetición.
* **Valiosa:** evita que los nervios del paciente llenen el panel de avisos repetidos y confundan al supervisor.
* **Estimable:** consiste en comprobar si ya existe una alerta activa.
* **Pequeña:** es una única comprobación antes de crear la alerta.
* **Testable:** se pulsa varias veces el botón y se verifica que solo existe una alerta activa.
**Criterios de aceptación:**
* Mientras una alerta SOS siga sin atender, nuevas pulsaciones no generan alertas adicionales.
* El paciente recibe confirmación de que su petición ha sido enviada.
**Tamaño:** PEQUEÑO (Comprobar si existe alerta activa).
 
**Prioridad:** ALTA (Aporta claridad crítica).
 
---
 
### Historia 25. Solo supervisores vinculados atienden alertas
 
**[COMPLETADA] 25. Como usuario dependiente, quiero que solo mis supervisores vinculados puedan marcar mis alertas SOS como atendidas, para que nadie ajeno pueda dar por cerrada mi petición de ayuda.**
 
**Descripción (justificación INVEST):**
* **Independiente:** es una regla de permisos que se comprueba en el servidor sin alterar el resto del flujo de alertas.
* **Negociable:** exige restringir quién atiende, pero no impone cómo se implementa la comprobación.
* **Valiosa:** protege la integridad de las emergencias para que ninguna petición de ayuda se cierre por error.
* **Estimable:** el trabajo es claro: comprobar el rol y el vínculo antes de cambiar el estado.
* **Pequeña:** se reduce a una verificación previa al cambio de estado.
* **Testable:** se prueba con un supervisor no vinculado, con el propio paciente y sin sesión.
**Criterios de aceptación:**
* Solo un supervisor vinculado puede marcar como atendida la alerta.
* Supervisor no vinculado, el propio paciente o persona sin sesión no pueden atenderla.
**Tamaño:** PEQUEÑO (Comprobar rol y vínculo antes de cambiar estado).
 
**Prioridad:** MUY ALTA (Evita que emergencias reales queden sin atender).
 
---
 
### Historia 26. Nadie más modifica mis alarmas
 
**[COMPLETADA] 26. Como usuario dependiente, quiero que nadie más pueda desactivar ni borrar mis alarmas de medicación, para que mis recordatorios solo cambien cuando yo lo decida.**
 
**Descripción (justificación INVEST):**
* **Independiente:** es una regla de propiedad sobre las alarmas que no condiciona otras historias.
* **Negociable:** exige que solo el dueño las modifique, pero deja abierta la forma de rechazar los intentos ajenos.
* **Valiosa:** protege las rutinas médicas frente a cambios externos.
* **Estimable:** consiste en comprobar la propiedad de la alarma antes de cada cambio.
* **Pequeña:** una única comprobación aplicada a las operaciones de modificación.
* **Testable:** se intenta modificar la alarma de otro usuario y se verifica el rechazo.
**Criterios de aceptación:**
* Un usuario solo puede modificar sus propias alarmas.
* Intentos ajenos son rechazados.
**Tamaño:** PEQUEÑO (Comprobar propiedad de la alarma).
 
**Prioridad:** ALTA (Evita tomas olvidadas por error de terceros).
 
---
 
### Historia 27. Validación de hora, fecha y descripción
 
**[COMPLETADA] 27. Como usuario dependiente, quiero que la aplicación me avise si intento crear una alarma con una hora o una fecha imposible, o sin descripción.**
 
**Descripción (justificación INVEST):**
* **Independiente:** valida los datos de entrada de la alarma sin depender de otras funcionalidades.
* **Negociable:** exige avisar del error, pero deja abierta la redacción y la presentación de los mensajes.
* **Valiosa:** evita crear recordatorios no válidos que luego no sonarían o no se entenderían.
* **Estimable:** son tres reglas de validación conocidas.
* **Pequeña:** se reduce a validar datos y manejar errores.
* **Testable:** cada regla se comprueba con entradas inválidas concretas.
**Criterios de aceptación:**
* Rechazar horas inexistentes/mal formato.
* Rechazar fechas inexistentes o pasadas (se admite día anterior).
* Rechazar alarmas sin descripción.
**Tamaño:** PEQUEÑO (Validación de datos y manejo de errores).
 
**Prioridad:** MEDIA (Ayuda al usuario).
 
---
 
### Historia 28. Alarmas repetitivas en los días elegidos
 
**[COMPLETADA] 28. Como usuario dependiente, quiero que mis alarmas repetitivas suenen solo en los días que he elegido, incluso si las empiezo en fin de semana o cambia la hora del reloj.**
 
**Descripción (justificación INVEST):**
* **Independiente:** afecta únicamente al cálculo de la próxima fecha de una alarma recurrente.
* **Negociable:** fija que se respete el calendario del usuario, pero no el algoritmo de cálculo.
* **Valiosa:** garantiza que las alarmas recurrentes respeten el calendario y no se salten ni dupliquen tomas.
* **Estimable:** los casos conflictivos (fines de semana y cambios de hora) están identificados, de modo que se puede estimar el cálculo de fechas.
* **Pequeña:** se limita a calcular correctamente la siguiente fecha de una alarma.
* **Testable:** se comprueba con casos concretos, como una alarma de L-V iniciada en domingo o un cambio de horario.
**Criterios de aceptación:**
* Alarma de L-V iniciada en S-D suena primero el lunes.
* Cambios de horario verano/invierno no saltan días ni duplican avisos.
**Tamaño:** MEDIANO (Cálculo complejo de fechas).
 
**Prioridad:** ALTA (Afecta directamente al tratamiento).
 
---
 
### Historia 29. Tomas sin confirmar de las últimas 6 horas
 
**[COMPLETADA] 29. Como usuario dependiente, quiero ver al volver a abrir la aplicación las tomas de las últimas 6 horas que dejé sin confirmar, para poder tomar o confirmar una medicación que se me pasó.**
 
**Descripción (justificación INVEST):**
* **Independiente:** es una consulta sobre los registros de toma que se desarrolla sin depender de otras pantallas.
* **Negociable:** exige mostrar las tomas pendientes, pero deja abierta la forma de presentarlas.
* **Valiosa:** cubre el caso en que el paciente no estaba delante del móvil y le permite recuperar una medicación olvidada.
* **Estimable:** se trata de una consulta filtrada por tiempo.
* **Pequeña:** el filtro de 6 horas acota el alcance a una única lista.
* **Testable:** se comprueba con tomas dentro y fuera de las 6 horas y con tomas ya confirmadas.
**Criterios de aceptación:**
* Mostrar tomas sin confirmar de las últimas 6 horas al abrir la app.
* Tomas más antiguas o ya confirmadas no aparecen.
**Tamaño:** PEQUEÑO (Consulta filtrada por tiempo).
 
**Prioridad:** ALTA (Permite recuperar medicación olvidada).
 
---
 
### Historia 30. Supervisor: tomas sin confirmar de 24 horas
 
**[COMPLETADA] 30. Como usuario supervisor, quiero ver los recordatorios de medicación que mi familiar ha dejado sin confirmar en las últimas 24 horas, para poder llamarle si se le ha olvidado una toma.**
 
**Descripción (justificación INVEST):**
* **Independiente:** es una consulta de lectura sobre los registros de toma, separada del resto del panel.
* **Negociable:** exige mostrar los olvidos de las últimas 24 horas, pero no fija su presentación.
* **Valiosa:** amplía el seguimiento del supervisor para detectar olvidos y reaccionar a tiempo.
* **Estimable:** consiste en una consulta sobre registros de toma de los familiares vinculados.
* **Pequeña:** el filtro de 24 horas acota el alcance.
* **Testable:** se comprueba con tomas dentro y fuera de la ventana y con tomas confirmadas.
**Criterios de aceptación:**
* Panel muestra recordatorios sin confirmar de las últimas 24 horas de familiares vinculados.
* Tomas más antiguas o confirmadas no aparecen.
**Tamaño:** PEQUEÑO (Consulta sobre registros de toma).
 
**Prioridad:** ALTA (Permite reaccionar a una medicación olvidada).
 
---
 
### Historia 31. Consultar mis datos de salud
 
**[COMPLETADA] 31. Como usuario dependiente, quiero consultar mis datos de salud (edad, peso, altura, IMC, grupo sanguíneo, alergias y medicación) en un solo apartado, para tenerlos siempre a mano.**
 
**Descripción (justificación INVEST):**
* **Independiente:** reúne información ya guardada en una sola pantalla de lectura.
* **Negociable:** fija los datos que se muestran, pero no su disposición.
* **Valiosa:** permite al paciente tener siempre a mano su información de salud básica.
* **Estimable:** solo requiere leer datos y calcular el IMC.
* **Pequeña:** es una pantalla de consulta sin edición.
* **Testable:** se comprueba el cálculo del IMC, los datos vacíos y la visibilidad solo para el propio paciente.
**Criterios de aceptación:**
* Mostrar datos o guion si están vacíos.
* IMC calculado correctamente.
* Solo visible para el propio paciente (supervisor accede a través de la historia 17).
**Tamaño:** PEQUEÑO (Lectura y cálculo de IMC).
 
**Prioridad:** MEDIA (Útil, no imprescindible).
 
---
 
### Historia 32. Registro de mis tomas
 
**[COMPLETADA] 32. Como usuario dependiente, quiero consultar el registro de mis tomas de medicación de los últimos días, para saber qué he tomado y qué no.**
 
**Descripción (justificación INVEST):**
* **Independiente:** es una consulta sobre los registros de toma ya guardados.
* **Negociable:** exige ver el historial, pero deja abierto el formato del listado.
* **Valiosa:** permite al paciente revisar el cumplimiento de su tratamiento.
* **Estimable:** se trata de una consulta filtrada por fechas.
* **Pequeña:** se limita a un listado con un periodo por defecto.
* **Testable:** se comprueba el periodo por defecto de 30 días y el manejo de periodos no válidos.
**Criterios de aceptación:**
* Registro por defecto de los últimos 30 días (fecha, hora, medicamento, confirmación).
* Manejo de periodos no válidos usando valor por defecto.
**Tamaño:** PEQUEÑO (Consulta filtrada por fechas).
 
**Prioridad:** MEDIA (Complementa gráfica de adherencia).
 
---
 
## Bloque F y G Unificados: Funciones Avanzadas, Integración Móvil y Servidor
 
> Se han unificado las historias de usuario redundantes o evolucionadas entre los sprints para mantener la coherencia del Backlog, renumerando los elementos del 33 al 47.
 
---
 
### Historia 33. Cancelar un SOS accidental
 
**[PENDIENTE] 33. Como usuario dependiente, quiero poder cancelar un SOS que he pulsado sin querer durante los 3 segundos siguientes, para no alarmar a mi supervisor por error.**
 
**Descripción (justificación INVEST):**
* **Independiente:** sale de la historia 1 y se desarrolla como una capa previa al envío, sin alterar el resto del flujo.
* **Negociable:** fija la ventana de cancelación, pero deja abierto el diseño de la cuenta atrás.
* **Valiosa:** evita falsas alarmas al supervisor.
* **Estimable:** el trabajo se reduce a una cuenta atrás y un botón.
* **Pequeña:** es un cambio acotado en la pantalla del paciente.
* **Testable:** se comprueba cancelando y sin cancelar, y verificando en cada caso si se envía la alerta.
**Criterios de aceptación:**
* Al pulsar SOS aparece una cuenta atrás de 3 segundos con un botón grande «Cancelar».
* Si cancela, no se envía alerta.
* Si no cancela, la alerta se envía al terminar la cuenta atrás y aplican avisos de la historia 3.
* Cuenta atrás leída en voz alta (historia 23).
**Tamaño:** PEQUEÑO (Cuenta atrás y botón).
 
**Prioridad:** MEDIA (Evita falsas alarmas).
 
---
 
### Historia 34. Registro diario de sueño y ánimo
 
**[PENDIENTE] 34. Como usuario dependiente, quiero registrar cada día mis horas de sueño y mi estado de ánimo, y recibir un recordatorio diario, para conocer mi evolución.**
 
**Descripción (justificación INVEST):**
* **Independiente:** se apoya en un modelo de datos propio (métricas de salud) y no depende de otras historias pendientes.
* **Negociable:** fija qué se registra, pero deja abiertos el diseño de las pantallas y de las gráficas.
* **Valiosa:** amplía la monitorización del paciente y permite conocer su evolución.
* **Estimable:** se conocen sus piezas: servicio, pantalla, gráfica y recordatorio.
* **Pequeña:** se acota a dos métricas con una gráfica de 14 días.
* **Testable:** los rangos (sueño de 0 a 24, ánimo de 1 a 5) y la edición del mismo día son comprobables.
**Criterios de aceptación:**
* Registro de horas de sueño (0-24) y estado de ánimo (1-5), modificables el mismo día.
* Gráfica de últimos 14 días.
* Recordatorio diario a hora configurable.
* Supervisor solo consulta en modo lectura.
**Tamaño:** MEDIANO (Servicio, pantalla, gráficas y recordatorio).
 
**Prioridad:** MEDIA (Aporta valor, no imprescindible).
 
---
 
### Historia 35. Historial de quién atendió cada SOS
 
**[PENDIENTE] 35. Como usuario supervisor, quiero ver quién y cuándo ha atendido cada alerta SOS, para coordinarme con otros supervisores y tener un historial.**
 
**Descripción (justificación INVEST):**
* **Independiente:** amplía el cierre de alertas (historia 4) con un registro adicional, sin cambiar su comportamiento.
* **Negociable:** exige guardar quién y cuándo, pero deja abierta la forma de mostrar el historial.
* **Valiosa:** facilita la coordinación entre varios supervisores y deja constancia de cada atención.
* **Estimable:** consiste en guardar datos al atender y mostrar una lista.
* **Pequeña:** se limita a un registro y una consulta de 30 días.
* **Testable:** se comprueba que se guardan fecha, hora y supervisor, y que solo se ven pacientes vinculados.
**Criterios de aceptación:**
* Guardar fecha, hora y supervisor que atendió al marcar alerta.
* Consulta de alertas atendidas en los últimos 30 días.
* Visibilidad limitada a pacientes vinculados.
**Tamaño:** PEQUEÑO (Guardar datos y mostrar lista).
 
**Prioridad:** MEDIA (Mejora coordinación).
 
---
 
### Historia 36. Base de datos en la nube
 
**[COMPLETADA] 36. Como usuario/paciente, quiero que mis alarmas, alertas y datos estén guardados en una base de datos en un servidor en la nube siempre disponible, para no perderlos si cambio de dispositivo y asegurar que mis avisos lleguen siempre.**
 
**Descripción (justificación INVEST):**
* **Independiente:** migra el almacenamiento y despliega el servidor sin depender de las funcionalidades de la interfaz, y es la base sobre la que se apoyan otras historias.
* **Negociable:** fija el objetivo (datos en un servidor siempre disponible), mientras que el proveedor y la configuración concretos se pueden decidir.
* **Valiosa:** asegura la persistencia y la disponibilidad global de la información y permite cambiar de dispositivo sin perder datos.
* **Estimable:** se conocen sus tareas: base de datos, despliegue, migraciones y HTTPS.
* **Pequeña:** aunque es grande, se limita a un único cambio de infraestructura que cabe en un sprint.
* **Testable:** se verifica la sincronización de la sesión iniciando sesión desde distintos dispositivos.
**Criterios de aceptación:**
- Un usuario puede iniciar sesión con la misma cuenta desde distintos dispositivos y ver la misma información sincronizada en tiempo real.
- El servicio está accesible sin encendido manual, se recupera tras reinicio del servidor y la comunicación viaja cifrada (HTTPS).
- Al crear, editar o eliminar una alarma o dato, el cambio se procesa y persiste en el servidor central.
**Tamaño:** GRANDE (Requiere configurar base de datos, desplegar servidor, migraciones y asegurar acceso HTTPS).
 
**Prioridad:** MUY ALTA (Es la base estructural imprescindible para notificaciones móviles y fiabilidad).
 
---
 
### Historia 37. Aplicación instalable
 
**[COMPLETADA] 37. Como usuario/paciente, quiero instalar la aplicación en mi móvil y abrirla desde un icono a pantalla completa como una app más, para tenerla siempre a mano y usarla sin depender del navegador.**
 
**Descripción (justificación INVEST):**
* **Independiente:** envuelve la web existente en una aplicación instalable sin reescribir el resto de funciones.
* **Negociable:** exige poder instalarla desde un icono, pero admite varias vías (APK con Capacitor o PWA).
* **Valiosa:** mejora radicalmente la accesibilidad y la experiencia de uso en el móvil, y es la base para las notificaciones.
* **Estimable:** se conocen sus piezas: adaptación de la interfaz, Capacitor, Service Worker, manifiesto y pantalla sin conexión.
* **Pequeña:** aunque es grande, se limita a empaquetar y a instalar la aplicación, y cabe en un sprint.
* **Testable:** se comprueba realizando la instalación en un dispositivo móvil y abriendo el icono.
**Criterios de aceptación:**
- La aplicación se puede instalar en móviles mediante APK o guardando la PWA instalable y se abre desde un icono propio.
- El icono abre la aplicación a pantalla completa en modo independiente (*standalone*), manteniendo sesión iniciada (cookies persistentes de 30 días).
- Se conservan funciones (SOS, alarmas, panel) y accesibilidad de historia 23, adaptado a interfaz móvil.
- Si falla la conexión a internet al navegar, el Service Worker sirve la pantalla de contingencia `/offline` con botón de reintento y acceso telefónico directo al 112.
- Las llamadas a `/api/*` (datos de salud, SOS) se excluyen de la caché para garantizar información médica en vivo.
**Tamaño:** GRANDE (Adaptar interfaz, compilar con Capacitor, implementar Service Worker, manifest y offline).
 
**Prioridad:** MUY ALTA (Experiencia de usuario móvil indispensable y base para notificaciones).
 
---
 
### Historia 38. Alarmas con pantalla bloqueada
 
**[PENDIENTE] 38. Como paciente, quiero que mis alarmas de medicación suenen y vibren aunque tenga la pantalla bloqueada o la aplicación cerrada, para no olvidar nunca una toma.**
 
**Descripción (justificación INVEST):**
* **Independiente:** usa notificaciones locales del sistema operativo, de modo que se desarrolla sin depender de otras historias de avisos; solo requiere la aplicación móvil (historia 37).
* **Negociable:** fija que la alarma suene con la app cerrada, pero deja abiertos el sonido, la vibración y las opciones de la notificación.
* **Valiosa:** soluciona el riesgo crítico de depender de tener la web abierta, sin lo cual los avisos no son fiables.
* **Estimable:** se conocen sus tareas: plugin, permisos, programación y reprogramación de alarmas.
* **Pequeña:** aunque es grande, se limita a programar las alarmas existentes en el sistema, y cabe en un sprint.
* **Testable:** se comprueba con una alarma programada, el móvil bloqueado y tras reiniciarlo.
**Criterios de aceptación:**
- Con alarma programada, al llegar la hora el aviso suena y vibra ininterrumpidamente (notificación local nativa) incluso con pantalla bloqueada o app cerrada.
- Al tocar la notificación se abre el aviso con opciones como «Ya lo hice» y «Posponer», registrando la toma.
- Reprogramación automática ante reinicios del móvil o cambios en la alarma.
**Tamaño:** GRANDE (Requiere desarrollo específico en Capacitor para permisos de batería y notificaciones nativas).
 
**Prioridad:** MUY ALTA (Supera el mayor riesgo de diseño: sin esto los avisos no son fiables).
 
---
 
### Historia 39. Notificación Push del SOS
 
**[COMPLETADA] 39. Como supervisor, quiero recibir una notificación Push inmediata en mi móvil cuando mi familiar pulse SOS, aunque yo tenga la app cerrada, para poder actuar de urgencia.**
 
**Descripción (justificación INVEST):**
* **Independiente:** implementa el sistema de notificaciones Push (Firebase/FCM) como un módulo propio que se activa desde el SOS sin alterarlo.
* **Negociable:** fija que el aviso llegue con la app cerrada, pero deja abiertos el texto y la presentación de la notificación.
* **Valiosa:** garantiza que el aviso llegue en segundo plano y no dependa de estar mirando el panel, lo que es clave para la seguridad.
* **Estimable:** se conocen sus piezas: Firebase, tokens de dispositivo y backend de envío.
* **Pequeña:** aunque es grande, se limita a un único tipo de aviso (el SOS) y cabe en un sprint.
* **Testable:** se mide el tiempo (menos de 10 segundos) con un móvil real, con la app cerrada o bloqueada.
**Criterios de aceptación:**
- Cuando el paciente pulsa SOS, el servidor reenvía la alerta vía Firebase y el móvil del supervisor recibe la notificación Push en menos de 10 segundos, con app cerrada o bloqueada.
- Notificación con sonido de prioridad alta que abre el panel al tocarla, mostrando solo el nombre (por privacidad en bloqueo).
- Solo recibe notificación el supervisor vinculado (y solo 1 vez por alerta, historia 24).
**Tamaño:** GRANDE (Involucra Firebase Cloud Messaging, tokens y backend).
 
**Prioridad:** MUY ALTA (Resuelve la mayor debilidad del sistema original para emergencias).
 
---
 
### Historia 40. Nombre y logo de la aplicación
 
**[COMPLETADA] 40. Como usuario, quiero ver el nombre y el logo de la aplicación en sus pantallas y en su icono, para reconocerla fácilmente y confiar en ella.**
 
**Descripción (justificación INVEST):**
* **Independiente:** da identidad visual a la aplicación sin depender de ninguna funcionalidad.
* **Negociable:** exige mostrar nombre y logo, pero la elección del diseño queda abierta.
* **Valiosa:** permite al usuario reconocer la aplicación y confiar en ella.
* **Estimable:** consiste en elegir y colocar recursos visuales.
* **Pequeña:** se limita a aplicar la marca en las pantallas y en los iconos.
* **Testable:** se comprueba que nombre y logo aparecen en cada pantalla y que se respetan los contrastes.
**Criterios de aceptación:**
* Nombre y logo aparecen en inicio de sesión, pantalla de inicio e icono de app (historia 37).
* Respetan contrastes (historia 23).
* Incluye iconos adaptativos (*maskable*) y diversas resoluciones para PWA y app móvil.
**Tamaño:** PEQUEÑO (Elegir y colocar recursos visuales).
 
**Prioridad:** BAJA (Mejora imagen, no funcionalidad).
 
---
 
### Historia 41. Modificar la ficha médica
 
**[COMPLETADA] 41. Como usuario dependiente, quiero modificar mis datos de la ficha médica desde una pantalla específica, para que la pantalla principal solo muestre mis datos y no se edite nada por error.**
 
**Descripción (justificación INVEST):**
* **Independiente:** separa la consulta de la edición de datos sin cambiar el resto de pantallas.
* **Negociable:** exige una pantalla específica de edición, pero deja libre su diseño.
* **Valiosa:** aporta claridad y evita cambios accidentales en los datos de salud.
* **Estimable:** consiste en mover formularios y conectar un botón.
* **Pequeña:** el cambio está acotado a una pantalla y un botón.
* **Testable:** se comprueba que se puede modificar, que se actualiza la pantalla principal y que el supervisor no accede.
**Criterios de aceptación:**
* Botón «Modificar datos» en pantalla principal abre pantalla específica (historia 31).
* Se pueden modificar altura, sangre, alergias y peso (ver historia 11).
* Al guardar, pantalla principal muestra datos actualizados.
* Supervisor no accede a esta pantalla.
**Tamaño:** PEQUEÑO (Mover formularios y conectar botón).
 
**Prioridad:** MEDIA (Mejora claridad).
 
---
 
### Historia 42. Desvincular a un supervisor
 
**[COMPLETADA] 42. Como usuario dependiente, quiero poder desvincular a un supervisor, para decidir quién puede ver mis datos y recibir mis alertas.**
 
**Descripción (justificación INVEST):**
* **Independiente:** completa el control de la privacidad eliminando una relación ya existente, sin depender de otras funciones nuevas.
* **Negociable:** exige poder desvincular, pero deja abierta la presentación de la lista y de la confirmación.
* **Valiosa:** da al paciente control sobre quién ve sus datos y recibe sus alertas.
* **Estimable:** consiste en eliminar la relación y verificar los permisos resultantes.
* **Pequeña:** es una única operación sobre el vínculo.
* **Testable:** se comprueba que el supervisor desvinculado pierde datos, alertas y pestaña, y que necesita un código nuevo para volver.
**Criterios de aceptación:**
* Consulta de lista de supervisores vinculados y opción de desvincular tras confirmación.
* Supervisor desvinculado deja de ver datos (historias 15, 17 y 30), recibir alertas (historias 2 y 39) y pierde la pestaña en su panel (historia 18).
* Para volver a vincularse, necesita un código nuevo (historia 16).
**Tamaño:** PEQUEÑO (Eliminar relación y verificar permisos).
 
**Prioridad:** ALTA (Derecho básico de privacidad).
 
---
 
### Historia 43. Vincularse desde el móvil
 
**[COMPLETADA] 43. Como supervisor, quiero vincularme con mi familiar desde mi propio móvil, para no depender de estar delante del mismo ordenador.**
 
**Descripción (justificación INVEST):**
* **Independiente:** se apoya en el código de vinculación ya existente y solo añade el escaneo con la cámara como vía de entrada.
* **Negociable:** exige vincularse desde el propio móvil, y admite escanear el QR o introducir el código a mano.
* **Valiosa:** permite vincular a distancia, sin depender de estar delante del mismo ordenador.
* **Estimable:** se conocen sus piezas: permisos de cámara y lógica de backend.
* **Pequeña:** se limita a la captura del código y a su envío al sistema.
* **Testable:** se comprueba escaneando el QR del paciente entre dos móviles.
**Criterios de aceptación:**
- Paciente muestra QR/credenciales.
- Escaneo con cámara o ingreso manual envía petición al sistema.
- Cuentas vinculadas permanentemente en servidor central.
**Tamaño:** MEDIANO (Integrar permisos de cámara y lógica backend).
 
**Prioridad:** ALTA (Flexibilidad para usuarios).
 
---
 
### Historia 44. Aviso de toma sin confirmar (15 minutos)
 
**[COMPLETADA] 44. Como supervisor, quiero que me avisen si una toma lleva 15 minutos sin confirmar, para poder llamar a mi familiar.**
 
**Descripción (justificación INVEST):**
* **Independiente:** es una monitorización automática que evalúa las tomas mediante una tarea periódica, sin alterar el flujo de alarmas.
* **Negociable:** fija el aviso a los 15 minutos, pero deja abiertos el texto y la forma del aviso.
* **Valiosa:** alerta ante posibles olvidos y permite al supervisor llamar al familiar a tiempo.
* **Estimable:** se conocen sus piezas: tarea periódica y conexión con las notificaciones Push.
* **Pequeña:** se limita a un único tipo de aviso con una condición temporal.
* **Testable:** se comprueba con una toma sin confirmar a los 15 minutos y verificando que llega un único aviso.
**Criterios de aceptación:**
- Paciente con alarma programada cuya hora ha pasado.
- Cronjob del servidor detecta más de 15 min sin confirmación.
- Envío automático de alerta Push al supervisor informando del olvido.
**Tamaño:** MEDIANO (Cronjob y conexión a Push).
 
**Prioridad:** MEDIA (Capa de seguridad pasiva útil).
 
---
 
### Historia 45. Elegir qué notificaciones recibo
 
**[COMPLETADA] 45. Como usuario, quiero elegir qué notificaciones recibo (menos las de SOS), para no sentirme saturado.**
 
**Descripción (justificación INVEST):**
* **Independiente:** es un panel de preferencias que filtra el envío sin modificar cómo se generan los avisos.
* **Negociable:** exige poder elegir, pero deja abiertos el diseño y el tipo de controles.
* **Valiosa:** evita la saturación del usuario y mantiene siempre activas las alertas críticas.
* **Estimable:** consiste en unos controles en la interfaz y un filtro en el servidor.
* **Pequeña:** se reduce a guardar preferencias y consultarlas antes de enviar.
* **Testable:** se comprueba que las notificaciones desactivadas no se envían y que el SOS no puede apagarse.
**Criterios de aceptación:**
- Acceso a configuración en perfil para desactivar notificaciones opcionales (se guarda en servidor).
- Sistema deja de enviar desactivadas.
- Notificaciones SOS siempre activas sin poder apagarse.
**Tamaño:** PEQUEÑO (Controles frontend y filtro backend).
 
**Prioridad:** BAJA (Mejora UX sin afectar función base).
 
---
 
### Historia 46. Check-in diario «Estoy bien»
 
**[COMPLETADA] 46. Como paciente, quiero pulsar «Estoy bien» una vez al día, para que mi familiar sepa que todo va bien sin tener que llamarme.**
 
**Descripción (justificación INVEST):**
* **Independiente:** el check-in diario es una función propia con su modelo de datos, que no depende de otras funcionalidades.
* **Negociable:** fija el gesto diario de confirmar que se está bien, pero deja abiertos el diseño del botón y de la vista del supervisor.
* **Valiosa:** aporta tranquilidad al supervisor y un registro de actividad, y es proactiva porque no exige que el paciente pulse el SOS.
* **Estimable:** sus tres partes (interfaz del paciente, modelo de base de datos y vista del supervisor) son conocidas.
* **Pequeña:** se limita a un botón, un registro diario y su visualización.
* **Testable:** se comprueba que el evento se registra, que aparece en el historial de 14 días y que el supervisor lo ve sin recargar.
**Criterios de aceptación:**
- Paciente accede al panel y pulsa botón «Estoy bien».
- Evento registrado en historial visual (14 días).
- Estado actualizado instantáneamente para supervisor sin recargar página.
**Tamaño:** MEDIANO (Interfaz paciente, modelo BBDD y visor supervisor).
 
**Prioridad:** ALTA (Funcionalidad proactiva que previene emergencias silenciosas).
 
---
 
### Historia 47. Aviso de check-in no realizado
 
**[COMPLETADA] 47. Como supervisor, quiero que me avisen si mi familiar no hace su check-in antes de su hora límite, para comprobar que está bien.**
 
**Descripción (justificación INVEST):**
* **Independiente:** es la monitorización automática del check-in, que se desarrolla sobre la tarea periódica y las notificaciones Push sin cambiar la historia 46.
* **Negociable:** fija el aviso al superar la hora límite, pero deja abiertos el texto y el momento exacto de la comprobación.
* **Valiosa:** detecta lo que el SOS no puede (una caída, un desmayo o no poder pulsar) avisando si hay silencio.
* **Estimable:** consiste en una evaluación periódica y un disparo de notificación Push.
* **Pequeña:** se limita a una comprobación diaria por paciente y a un único aviso.
* **Testable:** se comprueba con una hora límite superada sin registro «Estoy bien» y verificando que llega el aviso.
**Criterios de aceptación:**
- Paciente tiene hora límite diaria para Check-in.
- Cronjob detecta hora superada sin registro «Estoy bien».
- Envío automático de alerta Push al supervisor.
**Tamaño:** MEDIANO (Evaluación cronjob y disparo Push).
 
**Prioridad:** ALTA (Cierra ciclo del Check-in dando valor preventivo automático).
 