En este apartado de la Wiki, se recogen las historias de usuario de nuestro proyecto. Cada historia de usuario cuenta con una descripción que justifica que sigue el criterio INVEST, los criterios de aceptación, el tamaño y la prioridad.

Estados: **[COMPLETADA]** cumple todos sus criterios de aceptación; **[PENDIENTE]** aún sin desarrollar (Product Backlog). Historias revisadas con INVEST y Scrum.

Escala de prioridad: MUY ALTA, ALTA, MEDIA y BAJA. Escala de tamaño: PEQUEÑO, MEDIANO y GRANDE.

## Bloque A: Sistema de Alertas y Conexión en Tiempo Real

**[COMPLETADA] 1. Como usuario dependiente, en una situación de emergencia quiero pulsar un botón SOS en la página web para enviar una señal de auxilio inmediata al sistema.**

Descripción: Esta historia de usuario hace referencia a la función principal de auxilio de nuestra aplicación, de modo que una persona en riesgo pueda solicitar ayuda inmediata gracias a un botón SOS accesible en todo momento. Se desarrolla de manera independiente al resto de funcionalidades de la aplicación. Es testable puesto que se puede verificar que la alerta se transmite al panel del supervisor.

Criterios de aceptación:
* El botón SOS debe ser visible, de un color llamativo y accesible siempre desde la pantalla principal del paciente, sin tener que entrar en otros apartados.
* Al pulsarlo con la sesión iniciada, se crea una alerta activa con su fecha y hora, que aparece en el panel de los supervisores vinculados al paciente (ver historia 2).
* Si el envío falla, se aplican los avisos de error y el botón «Llamar al 112» definidos en la historia 3.

Tamaño: MEDIANO (Su mayor complejidad reside en el envío de la señal al backend y en el control de errores; sin embargo, la parte visual no es tan complicada)

Prioridad: MUY ALTA (Ya que se trata de una aplicación de salud, es vital que tenga un sistema de llamada de emergencia por si se diera una situación en la que el usuario necesita auxilio)

***


**[COMPLETADA] 2. Como usuario supervisor, quiero ver un panel interactivo que se actualice en tiempo real para conocer el estado de las alertas de mi familiar al instante.**

Descripción: Esta historia contempla el desarrollo del monitoreo activo del supervisor como un módulo autónomo, donde la apariencia visual y la tecnología en tiempo real se pueden consensuar según las necesidades del equipo. Aporta el beneficio clave de permitir una intervención inmediata ante emergencias, con notificaciones e indicadores sonoros y permite comprobar su funcionamiento simulando el envío de señales.

Criterios de aceptación:
* El usuario supervisor debe recibir una notificación en el panel, en menos de 10 segundos y sin recargar la página, si algún familiar manda una alerta (con el panel abierto).
* El usuario supervisor debe ser avisado con una alarma sonora y con una interfaz visual en caso de recibir una alerta.
* El panel solo muestra alertas de los familiares dependientes vinculados a ese supervisor.

Tamaño: MEDIANO (La actualización automática del panel sin recargar la página es un aspecto completamente nuevo para nosotros y, además, debe estar conectada con la aplicación del familiar)

Prioridad: MUY ALTA (La historia de usuario anterior no tiene sentido sin esta segunda historia de usuario, puesto que de nada sirve mandar una alerta de emergencia si nadie la recibe. Por lo tanto, es vital su implementación)

***

**[COMPLETADA] 3. Como usuario dependiente, quiero recibir una confirmación cuando mi señal SOS haya sido enviada correctamente para saber que mi petición de ayuda ha sido recibida.**

Descripción: Esta historia define la respuesta del sistema tras activar el auxilio, permitiendo adaptar la forma gráfica en que se muestra el mensaje en pantalla. Aporta tranquilidad inmediata en momentos de crisis sin interferir con otros componentes de la aplicación y, además, se valida directamente forzando respuestas de éxito o error desde el servidor.

Criterios de aceptación:
* Si la alerta se ha enviado correctamente, la aplicación muestra el mensaje «Aviso enviado. Tu supervisor ha sido notificado.»
* Si el envío falla (sin conexión, sesión caducada o error del servidor) o tarda más de 5 segundos, la aplicación muestra un mensaje de error y el botón «Llamar al 112». Los 5 segundos se cuentan desde que se envía la alerta (si hay cuenta atrás de cancelación, desde que termina; ver historia 33).

Tamaño: PEQUEÑO (Su complejidad es reducida, ya que se limita a mostrar un mensaje o notificación en la interfaz del cliente al recibir la respuesta afirmativa)

Prioridad: ALTA (Esta historia de usuario es importante pues proporciona certeza e información al usuario en un momento de crisis es fundamental para confirmar que la ayuda está en camino y evitar que vuelva a accionar el botón por incertidumbre)

***

**[COMPLETADA] 4. Como usuario supervisor, quiero poder marcar una alerta como atendida para indicar que ya he gestionado la situación.**

Descripción: Esta historia de usuario contempla la gestión y resolución de emergencias por parte del supervisor, de manera que pueda cambiar el estado de una alerta a «Atendida» en caso de que la situación ya se haya arreglado. Gestiona el cambio de estado de las alertas de forma independiente. Evita el trabajo duplicado, limitando su complejidad a la actualización del estado de un registro, lo cual se verifica comprobando la actualización instantánea en la pantalla y en la base de datos.

Criterios de aceptación:
* El supervisor debe ver una opción de «Marcar como atendida» en cada alerta activa y, al pulsarla, el estado de la alerta pasa inmediatamente a «Atendida» (en pantalla y en la base de datos).
* La alerta conserva la fecha y hora en que se emitió (la fecha y hora de atención y el supervisor que la atendió se registran en la historia 37).
* Solo un supervisor vinculado al paciente puede atender la alerta (ver historia 25).

Tamaño: PEQUEÑO (Solo requiere modificar el estado de la alerta en el sistema)

Prioridad: ALTA (Se trata de una medida vital para coordinar la gestión de emergencias por parte del usuario supervisor, evitando así la duplicidad de trabajo entre supervisores)

***

## Bloque B: Motor de Tiempo y Persistencia de Datos

**[COMPLETADA] 5. Como usuario, quiero que la aplicación guarde toda mi información y configuración para no perder mis datos si el programa se reinicia.**

Descripción: Esta historia aborda el almacenamiento persistente del perfil y preferencias sin acoplarse a la parte visual de la interfaz. Evita que el usuario tenga que reintroducir sus datos constantemente. Asimismo, se puede probar modificando información, cerrando la app y verificando su recuperación.

Criterios de aceptación:
* Si se cierra la aplicación o se reinicia el servidor, no se deben perder los datos.
* Se debe poder modificar la información personal por si hubiera algún cambio (ver historia 15).

Tamaño: MEDIANO (La parte compleja es la creación de una base de datos que no cambie aunque la aplicación se cierre)

Prioridad: MUY ALTA (Es fundamental para que un usuario pueda utilizar la aplicación, pues en caso contrario, no se guardarían los datos personales y, además, se perdería información crucial)

***

**[COMPLETADA] 6. Como usuario, quiero que el sistema mande una alerta a la hora programada de la alarma para que me avise en el momento exacto.**

Descripción: Esta historia establece un mecanismo de tiempo que actúa mientras la aplicación está abierta para asegurar el cumplimiento de rutinas médicas o avisos importantes. Aporta un valor práctico diario mediante una lógica centrada en la activación del reloj del dispositivo, de manera que se puede verificar su correcto disparo programando un aviso a una hora concreta.

Criterios de aceptación:
* La alarma debe sonar a la hora programada con la aplicación abierta; si el navegador bloquea el sonido, la pantalla ofrece un botón para activarlo (que suene con la pantalla bloqueada o la aplicación cerrada es la historia 34).
* El aviso debe mostrarse como un mensaje visual destacado en pantalla y con sonido, y leerse en voz alta si el usuario lo tiene activado (ver historia 23).

Tamaño: GRANDE (Lo más complicado es la gestión del reloj del sistema y la activación de notificaciones/sonidos a la hora precisa)

Prioridad: MUY ALTA (Recuerda a los usuarios acciones vitales como la ingesta de medicamentos o las citas médicas, y crear alarmas (historia 16, MUY ALTA) no tendría valor si después no suenan)

***

**[COMPLETADA] 7. Como usuario, quiero poder activar y desactivar mis alarmas para decidir cuándo quiero recibir sus avisos.**

Descripción: Esta historia controla el estado de las alarmas de manera aislada respecto al resto de funciones de la app. Aporta al usuario la flexibilidad de pausar recordatorios sin perder la configuración previa. Además, se comprueba cambiando una alarma y reabriendo el programa.

Criterios de aceptación:
* Cada alarma tiene un interruptor que indica si está activa o inactiva.
* El estado de la alarma se mantiene aunque se cierre la aplicación.
* Solo el propietario de la alarma puede cambiar su estado (ver historia 26).

Tamaño: MEDIANO (La parte más compleja es la actualización y conservación de la información de manera que se garantice que las alarmas no cambian aunque se cierre la aplicación)

Prioridad: MEDIA (Aporta flexibilidad y comodidad al usuario)

***

**[COMPLETADA] 8. Como usuario, quiero poder consultar mis alarmas programadas para saber qué avisos tengo pendientes y a qué hora se producirán.**

Descripción: Esta historia implementa una pantalla de consulta independiente. Permite al usuario revisar sus avisos programados para evitar duplicidades y mantener el control de sus horarios, basándose en una lectura de los datos guardados y cuya verificación consiste en comprobar que el listado se despliegue correctamente en la interfaz.

Criterios de aceptación:
* La aplicación tiene un apartado de alarmas en la que aparece un listado de las alarmas del usuario.
* En ese apartado, también se debe poder activar/desactivar las alarmas como se indica en la historia de usuario anterior.

Tamaño: PEQUEÑO (Solo se tiene que mostrar en la interfaz las alarmas ya guardadas de cada usuario en la base de datos)

Prioridad: MEDIA (Aporta cierta organización para revisar los avisos pendientes y no duplicar ciertas alarmas)

***

**[COMPLETADA] 18. Como usuario, quiero que mis datos de salud, alarmas y configuración estén respaldados periódicamente para no perder mi historial médico ni mis rutinas en caso de un fallo crítico del sistema.**

Descripción: Esta historia nace para mitigar el Riesgo 3.9 (Pérdida de datos) enfocándose en la resiliencia del servicio para el usuario. Cumple el criterio INVEST ya que aporta un gran valor de seguridad y confianza, es totalmente independiente de la interfaz, es estimable y su funcionalidad es verificable restaurando los datos.

Criterios de aceptación:
* El sistema debe crear copias de seguridad de la información de forma automática y con una periodicidad fija, sin interrumpir el funcionamiento de la aplicación.
* El sistema limitará el almacenamiento a las últimas 20 copias para asegurar eficiencia.
* Los datos deben poder restaurarse al estado de la última copia disponible, sin pérdida ni alteración de los datos que contenía.

Tamaño: PEQUEÑO (Se basa en la implementación de un script interno de gestión de archivos locales).

Prioridad: ALTA (Crucial para garantizar que los pacientes no pierdan sus rutinas médicas ante cualquier caída del servidor).

***

**[COMPLETADA] 19. Como usuario dependiente, quiero recibir una advertencia visual si el reloj de mi dispositivo está desajustado respecto a la hora real, para evitar que mis alarmas suenen a horas incorrectas.**

Descripción: Funcionalidad orientada a resolver el Riesgo 3.13 protegiendo la rutina médica del paciente. Cumple INVEST al ser una historia valiosa, pequeña, independiente y fácilmente testeable forzando una hora incorrecta en el cliente.

Criterios de aceptación:
* La aplicación debe consultar periódicamente la hora oficial del servidor (zona Europe/Madrid).
* Si existe un desfase mayor a 5 minutos, debe aparecer un banner de advertencia destacado en la pantalla principal.
* El banner desaparece cuando el desfase vuelve a ser inferior a 5 minutos.

Tamaño: PEQUEÑO (Consiste en una lógica matemática simple para comparar timestamps y mostrar un aviso condicional).

Prioridad: ALTA (Garantiza la fiabilidad absoluta del motor de tiempo, evitando tomas dobles u olvidadas de medicamentos).

***

## Bloque C: Métricas de Salud y Enlaces Familiares
***

**[COMPLETADA] 9. Como usuario, quiero registrar mi peso para generar estadísticas básicas sobre mi evolución.**

Descripción: Esta historia de usuario permite al usuario realizar un seguimiento de su estado de salud y observar su evolución a lo largo del tiempo. Tiene un alcance definido al centrarse en una métrica concreta, el peso, y aporta un valor directo al usuario. Además, puede desarrollarse y probarse de forma independiente, comprobando que los datos se guardan correctamente y que las estadísticas se generan a partir de ellos.
Criterios de aceptación:

* El usuario debe disponer de un apartado donde registrar diariamente su peso.
* La aplicación debe generar una gráfica de la evolución del peso a partir de los datos registrados, que consulta el supervisor vinculado en su pestaña de salud. En la pantalla del paciente solo se muestran sus datos más recientes.

Tamaño: MEDIANO (El registro de datos es relativamente sencillo, pero también es necesario almacenarlos correctamente y generar gráficas. Por tanto, requiere trabajar tanto en la interfaz como en la base de datos).

Prioridad: MEDIA (Es una funcionalidad que aporta valor al permitir al usuario conocer su evolución y realizar un seguimiento de su salud. Sin embargo, no es imprescindible para el funcionamiento de las funciones principales de la aplicación, por lo que puede desarrollarse en una fase posterior).

***

**[COMPLETADA] 10. Como usuario, quiero configurar alarmas que se repitan solas (como recordar beber agua cada 2 horas) para recibir avisos periódicos.**

Descripción: Esta historia de usuario tiene como objetivo facilitar que el usuario mantenga sus rutinas sin tener que crear constantemente nuevas alarmas. Se trata de una funcionalidad independiente que aporta un valor claro y cuyo funcionamiento puede delimitarse mediante la configuración de un intervalo de repetición. Además, permite cierta flexibilidad, ya que el usuario puede elegir la frecuencia de los avisos, y su correcto funcionamiento puede comprobarse fácilmente verificando que los avisos se generan en los momentos establecidos.

Criterios de aceptación:

* El usuario debe poder crear una alarma indicando su descripción y el intervalo de tiempo con el que desea que se repita.
* La aplicación debe generar automáticamente un aviso cada vez que se cumpla el intervalo configurado, con la aplicación abierta (con la pantalla bloqueada o la aplicación cerrada, ver historia 34).
* El usuario debe poder consultar las alarmas periódicas que ha creado.
* El usuario debe poder activar y desactivar estas alarmas para controlar cuándo desea recibir los avisos.

Tamaño: MEDIANO (Aunque crear una alarma es relativamente sencillo, su repetición automática requiere gestionar intervalos de tiempo y controlar que los avisos se generen correctamente mientras la alarma esté activa).

Prioridad: ALTA (Esta funcionalidad permite establecer rutinas y mantener hábitos saludables de forma constante, evitando que el usuario tenga que recordar manualmente cuándo debe realizar cada actividad).

***

**[COMPLETADA] 11. Como usuario supervisor, quiero vincular mi cuenta a la de un familiar dependiente para establecer un seguimiento constante de sus rutinas.**

Descripción: Esta historia de usuario permite establecer una conexión entre el supervisor y su familiar dependiente, algo fundamental para el funcionamiento de las características de seguimiento de la aplicación. Tiene un objetivo concreto y aporta valor a ambos usuarios, respetando la privacidad del dependiente, ya que solo se vincula quien recibe el código que genera el propio dependiente. Además, puede dividirse en tareas sencillas, como generar el código, validarlo y guardar la vinculación, por lo que su desarrollo y comprobación son asumibles.

Criterios de aceptación:

* El familiar dependiente debe poder generar un código de vinculación único y compartirlo con su supervisor.
* El supervisor debe poder introducir el código para solicitar la vinculación. Si el código es válido, el sistema debe guardar la vinculación y permitir al supervisor acceder a la información autorizada.
* Si el código es erróneo o ha caducado, no debe establecerse ninguna vinculación.

Tamaño: MEDIANO (Es necesario generar y validar códigos únicos, gestionar las solicitudes y almacenar correctamente las relaciones entre las cuentas en la base de datos. Aunque requiere conectar varias partes de la aplicación, su complejidad es asumible).

Prioridad: ALTA (Es una funcionalidad fundamental para el propósito de la aplicación, ya que permite conectar las cuentas de los familiares y hace posible que el supervisor reciba alertas y realice un seguimiento del dependiente. Sin esta vinculación, muchas de las funciones del supervisor no tendrían utilidad).

***

**[COMPLETADA] 12. Como usuario dependiente, quiero poder confirmar la toma de mi medicación tras una alarma para que quede registrada.**

Descripción: Esta historia de usuario responde a una necesidad concreta del usuario dependiente y tiene un objetivo claramente delimitado: registrar si una toma de medicación se ha realizado. Su implementación aporta un valor importante tanto al paciente como al supervisor, ya que permite disponer de información fiable sobre el cumplimiento del tratamiento. Además, puede desarrollarse y probarse de manera independiente una vez esté disponible el sistema de alarmas, comprobando que cada confirmación queda almacenada correctamente junto con su fecha y hora.

Criterios de aceptación:
* Cuando se active una alarma de medicación, el usuario debe poder visualizar un botón para confirmar que ha tomado la medicación.
* Al pulsar el botón de confirmación, la aplicación debe registrar correctamente la toma de la medicación.
* El sistema debe guardar la fecha y la hora en la que se ha confirmado la toma.
* La aplicación debe mostrar al usuario una confirmación de que el registro se ha guardado correctamente.
* El sistema no debe registrar una toma como confirmada si el usuario no ha realizado la acción correspondiente.

Tamaño: MEDIANO (La interfaz de confirmación es sencilla, pero es necesario conectar esta acción con el sistema de alarmas y la base de datos para almacenar correctamente la información de cada toma, incluyendo su fecha y hora).

Prioridad: MUY ALTA (Es una funcionalidad fundamental para controlar el cumplimiento de los tratamientos médicos. Además, proporciona la información necesaria para que posteriormente el supervisor pueda consultar si el usuario está siguiendo correctamente su medicación).

***

**[COMPLETADA] 13. Como usuario supervisor, quiero visualizar un historial y una gráfica de adherencia de los últimos 14 días para comprobar si se está cumpliendo correctamente con la medicación.**

Descripción: Esta historia de usuario busca facilitar al supervisor el seguimiento del tratamiento médico de su familiar mediante información clara y organizada. Su alcance está definido al limitar la consulta a los últimos 14 días, lo que permite estimar el trabajo necesario y dividirlo en tareas concretas, como recuperar los registros, calcular los porcentajes y generar la gráfica. Además, aporta un valor directo al supervisor, ya que podrá identificar posibles problemas de adherencia, y su resultado será verificable comparando la información representada con los registros almacenados. Esta historia depende de que previamente se hayan implementado las confirmaciones de medicación (historia 12), por lo que ambas funcionalidades deberán coordinarse.

Criterios de aceptación:
* El usuario supervisor debe poder consultar el historial de medicación del familiar dependiente que tenga vinculado a su cuenta.
* El sistema debe mostrar los registros correspondientes a los últimos 14 días.
* Cada registro debe indicar la fecha, la hora y el estado de la toma (confirmada o sin confirmar).
* La aplicación debe mostrar una gráfica que represente la evolución diaria de la adherencia a la medicación.

Tamaño: GRANDE (Es necesario recuperar y organizar los datos históricos de la base de datos, calcular los porcentajes de adherencia y representar los resultados mediante una gráfica. Además, toda esta información debe estar conectada con los registros de medicación del usuario dependiente).

Prioridad: ALTA (Esta funcionalidad permite al supervisor realizar un seguimiento más completo del tratamiento médico de su familiar. Gracias al historial y a la representación gráfica, podrá detectar posibles irregularidades y conocer la evolución de la adherencia a la medicación).

***
**[COMPLETADA] 20. Como usuario dependiente, quiero poder generar un código seguro o mostrar un código QR de un solo uso para que mi supervisor se vincule a mí, garantizando que nadie más acceda a mis datos.**

Descripción: Expande la historia original de vinculación (historia 11) detallando los requisitos de privacidad (Riesgo 3.15). Cumple INVEST porque su valor reside en blindar la información del usuario, es independiente y testeable forzando ataques de adivinación.

Criterios de aceptación:
* El código generado debe tener 8 caracteres y omitir letras ambiguas (O/0, I/1) para facilitar su lectura.
* El código y el QR deben caducar automáticamente a los 10 minutos y ser válidos para una sola vinculación.
* Si una persona introduce un código erróneo 5 veces seguidas, se bloqueará temporalmente su capacidad de intentar vincularse, pudiendo volver a intentarlo cuando termine el bloqueo.

Tamaño: MEDIANO (Implica generación aleatoria segura de códigos, control asíncrono de tiempos, integración visual de un QR y lógica anti-fuerza bruta).

Prioridad: MUY ALTA (Protege la privacidad médica, un requisito legal y funcional indispensable en aplicaciones de salud).

***

**[COMPLETADA] 21. Como usuario, quiero que mi supervisor solo pueda consultar mis gráficas y datos de salud en modo lectura, sin capacidad para modificarlos, para evitar que mi historial se altere por accidente.**

Descripción: Refuerza la privacidad médica definiendo un límite de permisos claro para el rol del supervisor. Cumple INVEST al ser un incremento concreto, testeable a nivel de backend y muy valioso para la integridad de los datos.

Criterios de aceptación:
* El supervisor dispondrá de una pestaña específica de "Salud" del familiar.
* Solo podrá visualizar las gráficas de peso y adherencia, además de alergias y grupo sanguíneo.
* Solo podrá consultar los datos de los familiares vinculados a su cuenta.
* El sistema bloqueará cualquier intento de modificación de peso o métricas que provenga de una cuenta de supervisor.

Tamaño: MEDIANO (Requiere estructurar reglas de autorización cruzadas en el servidor y construir vistas aisladas con la librería Chart.js).

Prioridad: ALTA (Previene la corrupción de datos médicos por interacciones no autorizadas).

***

**[COMPLETADA] 22. Como usuario supervisor, quiero vincular y gestionar a varios familiares dependientes a la vez, organizándolos por pestañas en mi panel para supervisarlos simultáneamente de forma cómoda.**

Descripción: Contempla la gestión multipaciente por parte del supervisor, permitiéndole enlazar y administrar a varios familiares dependientes desde un panel unificado para realizar un seguimiento simultáneo y eficiente. Asimismo, aporta un alto valor práctico al centralizar el cuidado de varias personas a la vez. Su alcance está acotado a la adición y gestión de vinculaciones, lo que permite evaluar el esfuerzo necesario para completarla dentro de un Sprint y validar su comportamiento verificando la correcta visualización e integración de los perfiles asociados en el sistema.

Criterios de aceptación:
* Un supervisor puede vincular a más de un familiar dependiente (cada uno con su propio código, ver historia 20).
* El panel debe mostrar pestañas o elementos de navegación separados por cada paciente vinculado.
* Si cualquier paciente emite un SOS (aunque no sea el de la pestaña actualmente activa), el panel debe hacer sonar la alarma y mostrar un aviso global ineludible.

Tamaño: GRANDE (Afecta transversalmente a la arquitectura de la base de datos, las consultas a la API y la renderización dinámica de componentes visuales en el panel del supervisor).

Prioridad: MEDIA (La aplicación ya era plenamente funcional para el seguimiento 1-a-1; la multigestión amplía su utilidad a quien cuida de varias personas, pero no era imprescindible para las funciones principales).

***

## Bloque D: Interfaz Visual Básica, Perfiles y Alertas
***

**[COMPLETADA] 14. Como usuario, quiero visualizar una pantalla de inicio clara para entender rápidamente el diseño general y cómo usar la aplicación.**

Descripción: Esta historia de usuario busca facilitar la navegación por la aplicación mediante una interfaz sencilla e intuitiva. Tiene un alcance concreto, ya que se centra en la creación de una pantalla de inicio con accesos directos a las diferentes secciones, y aporta un valor inmediato al usuario al permitirle comprender rápidamente cómo utilizar la aplicación. Además, es una funcionalidad independiente, fácil de estimar y cuyo resultado puede comprobarse verificando que los botones permiten acceder correctamente a las distintas partes de la aplicación.

Criterios de aceptación:
* El panel de inicio debe ser visual y permitir al usuario acceder a las diferentes partes de la aplicación mediante botones directos.
* La pantalla de inicio debe mantener una estructura fija: los accesos y la disposición son siempre los mismos, y lo único que cambia es la información personal del usuario con la sesión iniciada (como su nombre).
* La interfaz debe ser clara, intuitiva y adaptarse correctamente a los distintos tamaños de pantalla.

Tamaño: PEQUEÑO (La pantalla de inicio consiste principalmente en organizar visualmente los elementos y crear accesos directos a las diferentes secciones. No requiere una lógica compleja ni una conexión específica con la base de datos).

Prioridad: MEDIA (Es importante para facilitar la navegación y mejorar la experiencia del usuario, pero no es imprescindible para el funcionamiento de las características principales, como el envío de alertas SOS o la gestión de alarmas).

***

**[COMPLETADA] 15. Como usuario, quiero registrar mi perfil con datos básicos (nombre, edad, peso y tipo de cuenta) para disponer de un registro propio en el sistema.**

Descripción: Esta historia de usuario permite que cada persona disponga de un perfil propio dentro de la aplicación, facilitando la personalización de sus funcionalidades. Su alcance está claramente definido al centrarse en un conjunto concreto de datos personales y aporta un valor fundamental para identificar a los usuarios y diferenciar sus permisos. Además, es una funcionalidad estimable y comprobable, ya que se puede verificar que los datos se almacenan correctamente, se mantienen al cerrar la aplicación y pueden actualizarse posteriormente.

Criterios de aceptación:
* Al acceder por primera vez a la aplicación, el usuario debe poder introducir sus datos básicos mediante un formulario.
* La información del perfil debe guardarse en la base de datos y mantenerse disponible aunque se cierre o reinicie la aplicación.
* El usuario debe poder consultar y actualizar sus datos personales.

Tamaño: PEQUEÑO (El registro de un perfil requiere un formulario sencillo y el almacenamiento de los datos en la base de datos. Además, el modelo de usuarios ya está preparado, por lo que su implementación no presenta una complejidad elevada).

Prioridad: MUY ALTA (Es una funcionalidad esencial para identificar a cada usuario y personalizar la aplicación según su tipo de cuenta. Además, constituye la base para otras funcionalidades, como la creación de alarmas, el registro de métricas y la vinculación entre supervisores y dependientes).

***

**[COMPLETADA] 16. Como usuario, quiero crear una alarma sencilla especificando la hora y una descripción para definir mis primeros recordatorios diarios.**

Descripción: Esta historia de usuario cubre una necesidad básica de la aplicación y constituye una funcionalidad independiente, con un alcance muy concreto: permitir crear una alarma indicando únicamente una hora y una descripción. Su utilidad para el usuario es inmediata, ya que le permite organizar sus actividades y recordatorios diarios. Además, es una historia sencilla de estimar y desarrollar, cuyos resultados pueden comprobarse verificando que los datos introducidos se guardan correctamente y aparecen en el listado de alarmas.

Criterios de aceptación:
* El usuario debe poder acceder a un apartado desde el que crear nuevas alarmas.
* La aplicación debe permitir introducir una hora y una descripción para cada alarma.
* Las alarmas creadas deben quedar guardadas en la base de datos y aparecer en el listado de alarmas del usuario.

Tamaño: PEQUEÑO (Se trata de una funcionalidad relativamente sencilla, ya que consiste en introducir dos datos, validarlos y almacenarlos en la base de datos. Además, el modelo de datos necesario para gestionar las alarmas ya está preparado).

Prioridad: MUY ALTA (La creación de alarmas constituye una de las funciones principales de la aplicación, ya que permite al usuario organizar sus actividades y establecer recordatorios personalizados. También sirve como base para funcionalidades posteriores, como las alarmas de medicación y los avisos periódicos).

***

**[COMPLETADA] 17. Como usuario, quiero iniciar sesión de forma segura utilizando una contraseña para asegurar que mi perfil y mis datos médicos son privados y no se cruzan con los de otros pacientes.**

Descripción: Esta historia de usuario responde a una necesidad imprescindible para garantizar la privacidad de los usuarios y proteger sus datos personales y médicos. Su objetivo está claramente definido: permitir el acceso a cada cuenta mediante credenciales personales y limitar la información visible según los permisos correspondientes. Aunque requiere varios elementos técnicos, puede dividirse en tareas más pequeñas, como la validación de credenciales, la gestión de sesiones y el control de permisos. Además, su correcto funcionamiento puede comprobarse mediante pruebas de acceso con credenciales válidas e incorrectas y verificando que los usuarios no pueden consultar datos ajenos.

Criterios de aceptación:
* La aplicación debe disponer de una pantalla de inicio de sesión en la que el usuario pueda introducir su identificador de cuenta y contraseña.
* El sistema debe comprobar que las credenciales introducidas son correctas antes de permitir el acceso.
* Las contraseñas deben almacenarse de forma segura mediante un sistema de hash y cada usuario debe poder acceder únicamente a la información que le corresponde según su cuenta y sus permisos.
* Una persona sin la sesión iniciada no puede acceder a las pantallas ni a los datos privados de la aplicación y es redirigida a la pantalla de inicio de sesión.

Tamaño: GRANDE (La implementación de un sistema de autenticación requiere gestionar las credenciales, validar las contraseñas, mantener las sesiones de los usuarios y establecer controles de acceso. Además, es necesario adaptar las diferentes funcionalidades de la aplicación para que trabajen con el usuario que ha iniciado sesión, en lugar de utilizar identificadores fijados directamente en el código).

Prioridad: MUY ALTA (Es una funcionalidad imprescindible para garantizar la privacidad y seguridad de los datos personales y médicos de los usuarios. Sin un sistema de autenticación, cualquier persona podría acceder a información que no le corresponde y la aplicación no podría ofrecer un servicio de seguimiento personalizado de forma segura).

***

**[COMPLETADA] 23. Como usuario dependiente con dificultades de visión, quiero que los avisos de mis alarmas se lean en voz alta y tener un modo de alto contraste para poder utilizar la aplicación de forma autónoma.**

Descripción: Esta historia da respuesta al requisito de accesibilidad para personas mayores o con dificultades visuales. Cumple el criterio INVEST: es independiente al articularse mediante variables CSS modulares y APIs nativas del navegador; aporta un valor indispensable de inclusión y autonomía personal para el colectivo de pacientes dependientes; es estimable; y es totalmente testeable mediante lectores de pantalla, auditorías automáticas de accesibilidad con axe-core (WCAG 2.2 AA) y mediciones de contraste de color. Al abarcar voz, contraste, tamaño de letra y accesibilidad por teclado/lector de pantalla, es la historia más amplia del Bloque D, y en una futura iteración podría dividirse en «ajustes visuales» y «lectura en voz alta».

Criterios de aceptación:
* La interfaz dispone de un panel desplegable de «Ajustes de letra, contraste y voz» que permite seleccionar entre tamaño de letra normal, grande (125 %) o muy grande (150 %), activar el modo de alto contraste, activar la lectura en voz alta de los avisos y desactivar animaciones.
* Las preferencias de accesibilidad del usuario se guardan de forma persistente en el dispositivo del paciente (`localStorage`) y se restablecen automáticamente en posteriores visitas.
* Al activarse cualquier aviso de alarma o recordatorio, el sistema lo lee en voz alta mediante síntesis de voz (`speechSynthesis`) en español y a velocidad moderada, atenuando temporalmente el volumen de la alarma sonora mientras habla para que el mensaje sea comprensible. Se incluye además un botón interactivo para releer el aviso en voz alta a petición del usuario.
* El contraste de color satisface las pautas WCAG 2.2 AA y la auditoría automática con axe-core arroja 0 fallos de accesibilidad. Valores medidos: bordes de campos 4,76:1 sobre blanco (mínimo exigido 3:1); botón SOS 4,98:1 en modo normal y 9,6:1 en alto contraste (texto negro sobre blanco 21:1).
* Los elementos interactivos y botones táctiles poseen unas dimensiones mínimas de 44×44 px, garantizando su pulsación táctil sin dificultad y evitando el desplazamiento (scroll) horizontal en pantallas móviles estrechas incluso con el tamaño de letra al 150 %.
* Se definen dos regiones `aria-live` (educada y urgente) permanentes en el DOM, y los avisos de alarma emplean el patrón de accesibilidad `alertdialog` asignando el foco automáticamente al primer botón de acción.

Tamaño: GRANDE (Conlleva integrar la Web Speech API con gestión de volúmenes de audio, atributos ARIA, reestructuración accesible de estilos CSS, persistencia en cliente y una auditoría de accesibilidad sobre todas las pantallas).

Prioridad: MUY ALTA (La accesibilidad es indispensable para que los pacientes de edad avanzada o con deterioro visual puedan utilizar la plataforma de forma segura y sin asistencia continua).

***

## Bloque E: Privacidad y Fiabilidad de las Rutinas
***

**[COMPLETADA] 24. Como usuario supervisor, quiero que, si mi familiar pulsa el botón SOS varias veces seguidas, me aparezca una única alerta, para no confundirme ni saturarme sobre cuántas emergencias hay realmente.**

Descripción: Esta historia evita que los nervios de una persona en apuros llenen el panel del supervisor de avisos repetidos de la misma emergencia. Es independiente del resto de funcionalidades, aporta claridad al supervisor en un momento crítico, es pequeña y estimable, y se verifica pulsando el botón SOS dos veces seguidas y comprobando cuántas alertas aparecen.

Criterios de aceptación:
* Mientras una alerta SOS siga sin atender, nuevas pulsaciones del botón no generan alertas adicionales en el panel del supervisor.
* El paciente recibe igualmente la confirmación de que su petición de ayuda ha sido enviada.

Tamaño: PEQUEÑO (Solo hay que comprobar si ya existe una alerta activa del paciente antes de crear otra).

Prioridad: ALTA (En una emergencia, un panel con avisos duplicados puede hacer perder tiempo o hacer pensar al supervisor que hay varios problemas distintos).

***

**[COMPLETADA] 25. Como usuario dependiente, quiero que solo mis supervisores vinculados puedan marcar mis alertas SOS como atendidas, para que nadie ajeno pueda dar por cerrada mi petición de ayuda.**

Descripción: Esta historia protege la integridad de las emergencias: una alerta solo debe poder cerrarla quien realmente se encarga de cuidar al paciente. Es independiente, aporta una garantía de seguridad al paciente, es pequeña y estimable, y se verifica intentando atender una alerta con una cuenta que no está vinculada al paciente.

Criterios de aceptación:
* Solo un supervisor vinculado al paciente puede marcar como atendida una alerta de ese paciente.
* Un supervisor que no esté vinculado al paciente no puede atender sus alertas, y la alerta sigue activa.
* El propio paciente tampoco puede marcar su alerta como atendida.
* Una persona que no ha iniciado sesión no puede atender ninguna alerta.

Tamaño: PEQUEÑO (Se trata de comprobar el rol y el vínculo del usuario antes de cambiar el estado de la alerta).

Prioridad: MUY ALTA (Si cualquiera pudiera cerrar una alerta SOS, una emergencia real podría quedar sin atender).

***

**[COMPLETADA] 26. Como usuario dependiente, quiero que nadie más pueda desactivar ni borrar mis alarmas de medicación, para que mis recordatorios solo cambien cuando yo lo decida.**

Descripción: Esta historia protege las rutinas médicas del paciente frente a cambios hechos desde otra cuenta. Es independiente, aporta confianza en que los recordatorios de medicación son fiables, es pequeña y estimable, y se verifica iniciando sesión con otra cuenta e intentando modificar una alarma ajena.

Criterios de aceptación:
* Un usuario solo puede activar, desactivar o eliminar sus propias alarmas.
* Si alguien intenta modificar la alarma de otra persona, la operación se rechaza y la alarma sigue igual.
* Una persona que no ha iniciado sesión no puede tocar ninguna alarma.

Tamaño: PEQUEÑO (Consiste en comprobar que la alarma pertenece al usuario que realiza la acción).

Prioridad: ALTA (Una alarma de medicación desactivada por error o por otra persona puede suponer una toma olvidada).

***

**[COMPLETADA] 27. Como usuario dependiente, quiero que la aplicación me avise si intento crear una alarma con una hora o una fecha imposible, o sin descripción, para no guardar un recordatorio que nunca sonaría o que no sabría para qué era.**

Descripción: Esta historia evita que el paciente crea tener un recordatorio activo cuando en realidad no es válido. Es independiente, aporta tranquilidad al usuario, es pequeña y estimable, y se verifica intentando crear alarmas con datos incorrectos y comprobando que se rechazan.

Criterios de aceptación:
* La aplicación rechaza horas que no existen (por ejemplo, 24:00 o 25:99) y las que no tienen el formato correcto.
* La aplicación rechaza fechas inexistentes (por ejemplo, el 30 de febrero) y fechas ya pasadas (se admite hasta el día anterior para evitar problemas por la zona horaria).
* La aplicación rechaza alarmas sin descripción, o con una descripción formada solo por espacios.
* Las horas válidas, desde las 00:00 hasta las 23:59, se aceptan sin problema.

Tamaño: PEQUEÑO (Consiste en validar los datos antes de guardar la alarma y mostrar el mensaje de error).

Prioridad: MEDIA (Es una ayuda importante, pero el usuario ya ve el resultado en el listado de alarmas).

***

**[COMPLETADA] 28. Como usuario dependiente, quiero que mis alarmas repetitivas suenen solo en los días que he elegido, incluso si las empiezo en fin de semana o cambia la hora del reloj, para no recibir avisos en días que no corresponden.**

Descripción: Esta historia garantiza que las alarmas de medicación recurrentes (por ejemplo, de lunes a viernes) respeten el calendario del usuario. Es independiente, aporta fiabilidad en las rutinas diarias, es estimable y se verifica creando alarmas que empiezan en sábado o domingo y comprobando la fecha de su primer aviso.

Criterios de aceptación:
* Una alarma de lunes a viernes que se empieza a configurar en sábado o domingo suena por primera vez el lunes.
* Una alarma de lunes a viernes que ya ha sonado un viernes pasa al lunes siguiente.
* Una alarma sin días concretos elegidos suena todos los días.
* Los cambios de hora (horario de verano e invierno) no hacen que ninguna alarma se salte un día ni suene dos veces en el mismo día.

Tamaño: MEDIANO (Hay que calcular correctamente la siguiente fecha en muchos casos distintos: fines de semana, cambio de semana y cambio de horario).

Prioridad: ALTA (Una alarma de medicación en un día incorrecto, o que no suena el día que debe, afecta directamente al tratamiento).

***

**[COMPLETADA] 29. Como usuario dependiente, quiero ver al volver a abrir la aplicación las tomas de las últimas 6 horas que dejé sin confirmar, para poder tomar o confirmar una medicación que se me pasó.**

Descripción: Esta historia cubre el caso en que el paciente no estaba delante del móvil cuando sonó la alarma. Es independiente, aporta una segunda oportunidad de cumplir el tratamiento, es pequeña y estimable, y se verifica dejando una toma sin confirmar y volviendo a abrir la aplicación.

Criterios de aceptación:
* Al abrir la aplicación aparecen las tomas sin confirmar de las últimas 6 horas.
* Las tomas más antiguas de 6 horas no se muestran.
* Las tomas ya confirmadas no aparecen en la lista de pendientes.

Tamaño: PEQUEÑO (Consiste en consultar las tomas sin confirmar dentro de una ventana de tiempo y mostrarlas).

Prioridad: ALTA (Permite recuperar a tiempo una medicación olvidada, que es la razón de ser de la aplicación).

***

**[COMPLETADA] 30. Como usuario supervisor, quiero ver los recordatorios de medicación que mi familiar ha dejado sin confirmar en las últimas 24 horas, para poder llamarle si se le ha olvidado una toma.**

Descripción: Esta historia amplía el seguimiento del supervisor a un día completo, de modo que pueda detectar olvidos aunque no estuviera pendiente del panel en el momento. Depende de las confirmaciones de medicación (historia 12), es estimable y se verifica creando tomas sin confirmar de distinta antigüedad.

Criterios de aceptación:
* El panel del supervisor muestra los recordatorios sin confirmar de las últimas 24 horas de los familiares que tiene vinculados.
* Los recordatorios más antiguos de 24 horas y los ya confirmados no aparecen.
* Un supervisor sin pacientes vinculados no ve ningún recordatorio.

Tamaño: PEQUEÑO (Es una consulta sobre los registros de toma ya existentes, filtrada por pacientes vinculados y por tiempo).

Prioridad: ALTA (Es la herramienta con la que el supervisor puede reaccionar a una medicación olvidada).

***

**[COMPLETADA] 31. Como usuario dependiente, quiero consultar mis datos de salud (edad, peso, altura, IMC, grupo sanguíneo, alergias y medicación) en un solo apartado, para tenerlos siempre a mano.**

Descripción: Esta historia reúne en una sola pantalla la información de salud básica del paciente. Es independiente, aporta comodidad y utilidad en una visita médica o ante una emergencia, es pequeña y estimable, y se verifica comparando lo que muestra la aplicación con los datos guardados.

Criterios de aceptación:
* El apartado "Mi salud" muestra los datos del usuario y, si no hay un dato, muestra un guion en su lugar.
* El IMC se calcula correctamente a partir del peso y la altura.
* Solo el propio paciente puede ver este apartado; un supervisor no accede a él desde la pantalla del paciente (la vista del supervisor es la de la historia 21).
* Una persona que no ha iniciado sesión no puede ver estos datos.

Tamaño: PEQUEÑO (Consiste en leer los datos del usuario y de su ficha médica, y calcular el IMC).

Prioridad: MEDIA (Es útil, pero no es imprescindible para el funcionamiento de las funciones principales).

***

**[COMPLETADA] 32. Como usuario dependiente, quiero consultar el registro de mis tomas de medicación de los últimos días, para saber qué he tomado y qué no.**

Descripción: Esta historia permite al paciente revisar su propio cumplimiento del tratamiento. Es independiente, aporta autonomía y control, es pequeña y estimable, y se verifica registrando tomas en distintos días y comprobando cuáles aparecen en el registro.

Criterios de aceptación:
* El registro muestra, por defecto, las tomas de los últimos 30 días, con su fecha, hora, medicamento y si fue confirmada o no.
* Las tomas más antiguas del periodo consultado no aparecen.
* La aplicación sigue funcionando si se pide un periodo no válido, usando el valor por defecto.

Tamaño: PEQUEÑO (Es una consulta de los registros de toma del propio usuario, filtrada por fechas).

Prioridad: MEDIA (Complementa la gráfica de adherencia, pero no es imprescindible para el uso diario).

***

## Bloque F: Nuevas historias del Product Backlog

Salen de lo que las historias 1, 2, 4, 6 y 9 pedían pero aún no está desarrollado. Cada una queda como **[PENDIENTE]**.

***

**[PENDIENTE] 33. Como usuario dependiente, quiero poder cancelar un SOS que he pulsado sin querer durante los 3 segundos siguientes, para no alarmar a mi supervisor por error.**

Descripción: Sale de la historia 1, donde figuraba como criterio sin llegar a desarrollarse. Es **independiente** (el botón SOS ya existe y solo se le añade una cuenta atrás), **valiosa** (evita falsas alarmas), **pequeña** y **estimable**, y **testable** (se pulsa SOS, se cancela y se comprueba que el supervisor no recibe nada).

Criterios de aceptación:
* Al pulsar SOS aparece una cuenta atrás de 3 segundos con un botón grande «Cancelar».
* Si el paciente pulsa «Cancelar» antes de que termine, no se envía ninguna alerta y se le confirma que se ha cancelado.
* Si no cancela, la alerta se envía al terminar la cuenta atrás, sin ningún retraso adicional, y a partir de ese momento se aplican los avisos de la historia 3 (los 5 segundos de espera máxima se cuentan desde el envío).
* La cuenta atrás se lee en voz alta si el paciente tiene la voz activada (ver historia 23).

Tamaño: PEQUEÑO (Consiste en una cuenta atrás y un botón de cancelar en el botón SOS que ya existe)

Prioridad: MEDIA (Evita falsas alarmas, pero añade 3 segundos de espera a un SOS real, por lo que no es más importante que la fiabilidad del envío)

***

**[PENDIENTE] 34. Como usuario dependiente, quiero que mis alarmas suenen aunque la pantalla esté bloqueada o la aplicación cerrada, para no olvidar una toma de medicación.**

Descripción: Sale de la historia 6 y resuelve el riesgo 3.12, el principal punto a mejorar de las Reviews de los Sprints 2 y 3. Es **valiosa** y **testable** con los criterios de abajo. Depende de que la aplicación esté instalada en el móvil (historia 39) y de que el servidor esté siempre disponible (historia 38), por lo que no es del todo **independiente**, y se puede dividir en tareas de menos de 2 días (programar los avisos, tocar la notificación y permisos).

Criterios de aceptación:
* Con una alarma programada a las HH:MM y el móvil bloqueado, la notificación suena y vibra a las HH:MM (con un margen de ±1 minuto).
* Lo mismo ocurre con la aplicación cerrada y después de reiniciar el móvil.
* Al tocar la notificación se abre el aviso con «Ya lo hice» y «Posponer 10 minutos», y la toma queda registrada igual que ahora.
* Si el usuario no ha concedido el permiso de notificaciones, la aplicación se lo explica y muestra el estado «Notificaciones desactivadas».

Tamaño: GRANDE (Hay que programar los avisos en el sistema del móvil para los tres tipos de repetición, reprogramarlos al crear, pausar o eliminar una alarma y probarlos en móviles distintos)

Prioridad: MUY ALTA (Una alarma de medicación que no suena porque el móvil está bloqueado es una toma olvidada, que es justo lo que la aplicación debe evitar)

***

**[PENDIENTE] 35. Como usuario dependiente, quiero registrar cada día mis horas de sueño y mi estado de ánimo, y recibir un recordatorio diario, para conocer mi evolución.**

Descripción: Sale de la historia 9, que pedía tres métricas y solo tiene desarrollado el peso. El modelo `HealthMetric` ya existe, pero no hay pantalla ni servicio para registrarlas. Es **valiosa**, **estimable** y **testable** (se registran valores y se comprueba la gráfica y el recordatorio).

Criterios de aceptación:
* El paciente puede registrar cada día sus horas de sueño (entre 0 y 24) y su estado de ánimo (en una escala fija de 1 a 5), y modificarlos durante ese mismo día.
* La aplicación muestra una gráfica de los últimos 14 días con ambas métricas.
* El paciente recibe un recordatorio diario, a una hora configurable, para registrar sus métricas (necesita las notificaciones de la historia 34).
* El supervisor solo puede consultar estas métricas en modo lectura, dentro de la pestaña de salud de la historia 21, que se ampliará con ellas.

Tamaño: MEDIANO (Hay que crear el servicio y la pantalla de registro, las gráficas y el recordatorio diario)

Prioridad: MEDIA (Aporta valor para conocer la evolución, pero no es imprescindible para las funciones principales)

***

**[PENDIENTE] 36. Como usuario supervisor, quiero recibir una notificación en mi móvil cuando mi familiar pulse SOS, aunque la aplicación esté cerrada, para poder actuar de inmediato.**

Descripción: Sale de la historia 2: hoy el panel solo avisa con su pestaña abierta (el README lo advierte) y las Reviews de los Sprints 2 y 3 piden notificaciones. Es **valiosa** al máximo y **testable** midiendo el tiempo de llegada. Depende de la aplicación móvil (historia 39) y de un servidor accesible desde internet (historia 38).

Criterios de aceptación:
* Cuando un familiar vinculado pulsa SOS, el supervisor recibe una notificación en su móvil en menos de 10 segundos, con la aplicación cerrada y la pantalla bloqueada.
* La notificación suena y vibra con prioridad alta y, al tocarla, abre el panel con la alerta.
* Si el paciente pulsa SOS varias veces seguidas, el supervisor recibe una sola notificación (ver historia 24).
* Un supervisor que no está vinculado al paciente no recibe ninguna notificación (ver historia 25).
* La notificación solo muestra el nombre del paciente, sin datos médicos, porque se ve con el móvil bloqueado.

Tamaño: GRANDE (Hay que registrar el móvil de cada usuario, enviar la notificación desde el servidor y probarla con la aplicación cerrada en móviles reales)

Prioridad: MUY ALTA (Hoy un SOS pasa desapercibido si el supervisor no tiene el panel abierto, que es el mayor punto débil de la aplicación)

***

**[PENDIENTE] 37. Como usuario supervisor, quiero ver quién y cuándo ha atendido cada alerta SOS, para coordinarme con otros supervisores y tener un historial.**

Descripción: Sale de la historia 4: hoy la alerta solo guarda cuándo se emitió y el panel solo muestra las alertas activas. Es **valiosa** cuando un paciente tiene varios supervisores, **pequeña** y **testable** (se atiende una alerta y se comprueba el registro).

Criterios de aceptación:
* Al marcar una alerta como atendida se guarda la fecha y hora y qué supervisor la atendió.
* El supervisor puede consultar las alertas atendidas de sus pacientes de los últimos 30 días, con su fecha de emisión, su fecha de atención y quién la atendió.
* Un supervisor solo ve las alertas de sus propios pacientes, igual que en la historia 25.

Tamaño: PEQUEÑO (Hay que guardar dos datos más al atender la alerta y mostrar una lista de consulta)

Prioridad: MEDIA (Mejora la coordinación entre supervisores, pero no afecta a la seguridad del paciente)

***

## Bloque G: Infraestructura, identidad y control del usuario

Salen de los cambios previstos para el siguiente sprint (base de datos en servidor, app móvil, logo y nombre) y de huecos detectados en la revisión de las historias anteriores. Cada una queda como **[PENDIENTE]**.

***

**[PENDIENTE] 38. Como usuario, quiero que mis datos y alertas estén en un servidor siempre disponible, para poder usar la aplicación desde cualquier dispositivo sin que nadie tenga que encender nada manualmente.**

Descripción: Hoy la aplicación depende de un servidor que hay que encender a mano y de una base de datos local, por lo que un SOS no llegaría si ese ordenador está apagado. Esta historia lleva el servicio y la base de datos a un servidor accesible desde internet. Aporta un gran valor de **fiabilidad**, es **estimable** y **testable** (se accede con la misma cuenta desde dos dispositivos y se reinicia el servidor). Es prerrequisito de las historias 34 y 36, por lo que no es del todo **independiente**, y se puede dividir en tareas más pequeñas (migrar la base de datos, desplegar el servidor y configurar el acceso seguro).

Criterios de aceptación:
* Un usuario puede iniciar sesión con la misma cuenta desde dos dispositivos distintos y ver los mismos datos, alarmas y alertas.
* El servicio está accesible sin que ningún miembro del equipo lo encienda manualmente y se recupera por sí solo tras un reinicio del servidor.
* Toda la comunicación entre la aplicación y el servidor viaja cifrada (HTTPS).
* Las copias de seguridad de la historia 18 siguen funcionando con la nueva base de datos.

Tamaño: GRANDE (Hay que migrar la base de datos local a una base de datos de servidor, desplegar la aplicación, asegurar el acceso y volver a comprobar las funciones críticas, como el SOS y las alarmas)

Prioridad: MUY ALTA (Sin un servidor siempre disponible, las alertas SOS y los avisos no son fiables y no se pueden desarrollar las notificaciones)

***

**[PENDIENTE] 39. Como usuario, quiero instalar la aplicación en mi móvil y abrirla como una app más, para tenerla siempre a mano.**

Descripción: Sale del paso de aplicación solo web a aplicación móvil funcional en todo momento. Es **valiosa** para pacientes y supervisores, **estimable** y **testeable** (se instala en un móvil y se comprueban sus funciones principales). Depende de la historia 38 y es la base de las historias 34 y 36, por lo que no es del todo **independiente**.

Criterios de aceptación:
* La aplicación se puede instalar en los móviles de prueba del equipo y se abre desde un icono propio, sin pasar por el navegador.
* Con la sesión iniciada, el usuario puede usar el botón SOS, las alarmas, la confirmación de tomas y el panel del supervisor con las mismas funciones que en la versión web.
* La sesión se mantiene al cerrar y volver a abrir la aplicación.
* La aplicación mantiene las opciones de accesibilidad de la historia 23 y un diseño adaptado a pantallas pequeñas.

Tamaño: GRANDE (Hay que adaptar la interfaz web a una aplicación móvil, gestionar la sesión y probarla en móviles reales)

Prioridad: MUY ALTA (Sin la aplicación móvil no se pueden entregar las notificaciones con la pantalla bloqueada de las historias 34 y 36)

***

**[PENDIENTE] 40. Como usuario, quiero ver el nombre y el logo de la aplicación en sus pantallas y en su icono, para reconocerla fácilmente y confiar en ella.**

Descripción: Da identidad visual a la aplicación al elegir un nombre y un logo. Es **independiente** (no cambia ninguna funcionalidad), aporta reconocimiento y confianza, es **pequeña**, **estimable** y **testable** (se revisan las pantallas y el icono).

Criterios de aceptación:
* El nombre de la aplicación aparece en la pantalla de inicio de sesión y en la pantalla de inicio.
* El logo aparece en la cabecera de la aplicación y como icono de la aplicación instalada (historia 39).
* El logo y el nombre respetan los contrastes de la historia 23, también en el modo de alto contraste.

Tamaño: PEQUEÑO (Consiste en elegir el nombre y el logo y colocarlos en las pantallas ya existentes)

Prioridad: BAJA (Mejora la imagen de la aplicación, pero no afecta a ninguna función ni a la seguridad)

***

**[COMPLETADA] 41. Como usuario dependiente, quiero modificar mis datos de la ficha médica desde una pantalla específica, para que la pantalla principal solo muestre mis datos y no se edite nada por error.**

Descripción: Separa la consulta de los datos de salud (historia 31) de su edición. Es **independiente** (reorganiza pantallas ya existentes), aporta claridad y evita cambios accidentales, es **pequeña**, **estimable** y **testable** (se modifica un dato y se comprueba en la pantalla principal).

Criterios de aceptación:
* Bajo los datos médicos de la pantalla principal del paciente hay un botón «Modificar datos de la ficha médica» que abre una pantalla específica.
* En esa pantalla se pueden modificar los datos de la ficha médica (altura, grupo sanguíneo y alergias) y el peso (ver historia 9).
* Al guardar, la pantalla principal muestra los datos actualizados y el IMC recalculado.
* Un supervisor no puede acceder a esta pantalla.

Tamaño: PEQUEÑO (Consiste en mover a una pantalla nueva formularios que ya existen y conectar el botón)

Prioridad: MEDIA (Mejora la claridad y reduce errores, pero la funcionalidad de editar ya existe)

***

**[COMPLETADA] 42. Como usuario dependiente, quiero poder desvincular a un supervisor, para decidir quién puede ver mis datos y recibir mis alertas.**

Descripción: Completa el control de la privacidad de las historias 20 y 21: hoy un dependiente puede vincular a un supervisor, pero no hay una historia que le permita retirar ese acceso. Es **independiente**, aporta control y confianza, es **estimable** y **testable** (se desvincula a un supervisor y se comprueba que ya no ve nada).

Criterios de aceptación:
* El paciente puede consultar la lista de supervisores vinculados a su cuenta.
* El paciente puede desvincular a un supervisor tras una confirmación previa.
* Tras desvincularlo, el supervisor deja de ver sus datos (historias 13, 21 y 30) y de recibir sus alertas (historias 2 y 36), y su pestaña desaparece del panel (historia 22).
* Para volver a vincularse, el supervisor necesita un código nuevo (historia 20).

Tamaño: PEQUEÑO (Consiste en eliminar la relación entre las dos cuentas y comprobar que los permisos ya existentes dejan de aplicarse)

Prioridad: ALTA (Es un derecho básico de privacidad en una aplicación con datos médicos y permite corregir una vinculación hecha por error)

***
**[COMPLETADA] 43. Como paciente, quiero que mis alarmas y mis datos estén guardados en un servidor, para no perderlos si cambio de móvil o de ordenador.**

Descripción: Esta historia de usuario aborda la necesidad de migrar el almacenamiento de información a una base de datos universal en la nube (PostgreSQL). Su objetivo es asegurar la persistencia y disponibilidad de la información independientemente del dispositivo. Es testable verificando la sincronización de la sesión entre distintos equipos al iniciar sesión.

Criterios de aceptación:
- El paciente debe acceder con su cuenta a la aplicación web o móvil.
- Al crear, editar o eliminar una alarma de medicación, el cambio se procesa en la base de datos del servidor.
- Los datos y alarmas guardados son accesibles y se muestran de forma idéntica al iniciar sesión en cualquier otro terminal diferente.

Tamaño: GRANDE (Requiere configurar la base de datos PostgreSQL, desplegar el servidor Flask en la nube mediante HTTPS y ajustar las migraciones con Alembic)

Prioridad: ALTA (Es la base estructural para que el sistema funcione en internet de forma global y no dependa del ordenador de cada persona)

***

**[COMPLETADA] 44. Como supervisor, quiero vincularme con mi familiar desde mi propio móvil, para no depender de estar delante del mismo ordenador.**

Descripción: Esta historia de usuario facilita la conexión entre las cuentas del paciente y del supervisor utilizando la cámara del dispositivo móvil para escanear un código QR. Permite la vinculación remota sin requerir que ambos compartan la misma red local. Es testable emparejando dos dispositivos distintos geográficamente separados.

Criterios de aceptación:
- El paciente debe mostrar su código QR o tener sus credenciales disponibles en pantalla.
- Al escanear el código QR con la cámara del móvil o ingresar el código manualmente, se envía la petición de emparejamiento al sistema.
- Ambas cuentas quedan vinculadas de forma permanente en el servidor central.

Tamaño: MEDIANO (Implica integrar los permisos de cámara en el móvil y gestionar la lógica de emparejamiento en el backend)

Prioridad: ALTA (Aporta mucha flexibilidad a los usuarios y elimina el problema del sprint anterior de tener que usar la misma red wifi local)

***

**[COMPLETADA] 45. Como paciente, quiero abrir la aplicación desde un icono en mi móvil, para usarla sin buscarla en el navegador.**

Descripción: Esta historia de usuario dota a la aplicación web de capacidades instalables, creando una app Android con Capacitor y una PWA de respaldo. Busca mejorar la accesibilidad para el paciente, permitiendo un acceso directo desde la pantalla de inicio y manteniendo la sesión activa. Es testable realizando la instalación en un dispositivo móvil Android.

Criterios de aceptación:
- El usuario debe acceder al sistema desde su teléfono móvil.
- Al instalar el APK nativo o guardar la PWA desde el navegador, se genera un acceso directo.
- El icono creado en la pantalla de inicio abre la aplicación a pantalla completa, embebiendo la web desplegada y manteniendo la sesión abierta mediante cookies persistentes (30 días).

Tamaño: MEDIANO (Requiere configurar Capacitor, compilar el APK para Android e implementar un Service Worker para la PWA)

Prioridad: ALTA (Mejora radicalmente la accesibilidad y la experiencia de usuario haciéndola sentir como una aplicación móvil real)

***

**[COMPLETADA] 46. Como paciente, quiero que mis alarmas de medicación suenen con la pantalla bloqueada, para no olvidar ninguna toma.**

Descripción: Esta historia de usuario soluciona una de las dependencias técnicas más críticas: asegurar que los avisos de medicación funcionen en segundo plano utilizando notificaciones locales del sistema operativo. Es testable programando una alarma y apagando la pantalla del dispositivo.

Criterios de aceptación:
- La aplicación debe tener programada la hora exacta para la toma de una medicación.
- Al llegar la hora, aunque el teléfono del paciente tenga la pantalla bloqueada o la app cerrada, el aviso se dispara en segundo plano.
- El sistema operativo lanza una notificación local nativa que emite sonido y vibra de forma ininterrumpida.

Tamaño: GRANDE (Lidiar con los permisos de Android y las restricciones de batería para lanzar alarmas exactas requiere bastante desarrollo específico en Capacitor)

Prioridad: MUY ALTA (Supera el mayor riesgo de diseño previo; sin esto, los avisos dependen de tener el navegador abierto, lo que hace inútil la alarma)

***

**[COMPLETADA] 47. Como supervisor, quiero recibir una notificación cuando mi familiar pulse SOS, aunque tenga la app cerrada, para poder actuar de inmediato.**

Descripción: Esta historia de usuario implementa el sistema de notificaciones Push vía Firebase (FCM) para alertas críticas de emergencia. Garantiza que el supervisor reciba el aviso de forma inmediata independientemente del estado de su teléfono. Es testable enviando una señal de SOS y verificando la recepción en el móvil bloqueado del supervisor.

Criterios de aceptación:
- El paciente debe pulsar el botón de emergencia SOS en su aplicación.
- El sistema envía la alerta al servidor, el cual la procesa y reenvía vía Firebase.
- El dispositivo móvil del supervisor recibe una notificación Push inmediata (menos de 10 segundos), independientemente de si la app está cerrada o en segundo plano.

Tamaño: GRANDE (Involucra la configuración de Firebase Cloud Messaging, la gestión de tokens en el backend y pruebas exhaustivas en dispositivos físicos)

Prioridad: MUY ALTA (Las alertas de emergencia son críticas; un retraso o fallo aquí al tener la app cerrada invalida el propósito de seguridad)

***

**[COMPLETADA] 48. Como supervisor, quiero que me avisen si una toma lleva 15 minutos sin confirmar, para poder llamar a mi familiar.**

Descripción: Esta historia de usuario establece un sistema de monitorización pasiva que evalúa continuamente el cumplimiento de las tomas mediante un cronjob interno. Sirve para alertar al supervisor ante posibles olvidos o problemas. Es testable dejando pasar el tiempo límite de una alarma programada.

Criterios de aceptación:
- El paciente debe tener una alarma de medicación programada cuya hora ya ha pasado.
- El sistema evalúa internamente (endpoint /interno/tick cada minuto) que han transcurrido más de 15 minutos sin confirmación de la toma.
- Se envía automáticamente una alerta Push al dispositivo del supervisor informando del olvido.

Tamaño: MEDIANO (Implica crear el cronjob de evaluación de tiempos en el backend y conectarlo al sistema de notificaciones Push)

Prioridad: MEDIA (Añade una capa de seguridad pasiva muy útil, pero no es tan inminente como la pulsación directa del botón SOS)

***

**[COMPLETADA] 49. Como usuario, quiero elegir qué notificaciones recibo (menos las de SOS), para no sentirme saturado.**

Descripción: Esta historia de usuario añade un panel de preferencias para gestionar el volumen de avisos. Asegura una experiencia de usuario menos intrusiva, blindando siempre las alertas críticas para que no puedan apagarse por error. Es testable modificando las opciones en la configuración de la cuenta.

Criterios de aceptación:
- El usuario debe acceder al apartado de configuración de su perfil en la aplicación.
- Al desactivar ciertas notificaciones opcionales mediante los controles, las preferencias se guardan en el servidor.
- El sistema deja de enviar las notificaciones desactivadas, garantizando siempre que las notificaciones de SOS permanezcan activas y no se puedan apagar.

Tamaño: PEQUEÑO (Solo requiere añadir los controles en el frontend y un filtro en el backend antes de enviar el aviso)

Prioridad: BAJA (Mejora la calidad de vida del usuario y evita molestias, pero la app funciona correctamente sin esta configuración inicial)

***

**[COMPLETADA] 50. Como paciente, quiero pulsar «Estoy bien» una vez al día, para que mi familiar sepa que todo va bien sin tener que llamarme.**

Descripción: Esta historia de usuario introduce una mecánica de "Check-in" diario preventivo en el panel del paciente. Permite al paciente transmitir tranquilidad de forma rápida y sencilla, registrando un historial de actividad. Es testable pulsando la acción en el panel principal y visualizando el cambio en la cuenta del supervisor.

Criterios de aceptación:
- El paciente debe entrar al panel principal de su aplicación.
- Al pulsar el botón específico de la tarjeta «Estoy bien» o Check-in, la acción se envía al servidor.
- Se registra el evento en un historial visual (últimos 14 días) y el estado se actualiza instantáneamente para el supervisor sin necesidad de recargar la página.

Tamaño: MEDIANO (Requiere crear la interfaz de la tarjeta para el paciente, el modelo en la base de datos y el visor del historial para el supervisor)

Prioridad: ALTA (Es una funcionalidad proactiva muy valiosa que aporta tranquilidad extra y previene emergencias silenciosas)

***

**[COMPLETADA] 51. Como supervisor, quiero que me avisen si mi familiar no hace su check-in antes de su hora límite, para comprobar que está bien.**

Descripción: Esta historia de usuario complementa la función del Check-in diario actuando como un sistema de monitorización pasiva. Avisa proactivamente al supervisor si se supera un horario determinado sin noticias del paciente. Es testable configurando una hora límite cercana y esperando a que el sistema la evalúe.

Criterios de aceptación:
- El paciente debe tener configurada una hora límite diaria para hacer el Check-in.
- El cronjob del servidor detecta que se ha superado dicha hora y comprueba que no existe registro del evento «Estoy bien».
- El sistema envía automáticamente una notificación alertando al supervisor de la omisión para que pueda comprobar que su familiar está bien.

Tamaño: MEDIANO (Implica añadir la evaluación del Check-in en el endpoint del cronjob y disparar las alertas Push si se supera la hora)

Prioridad: ALTA (Cierra el ciclo del Check-in, dándole verdadero valor al avisar de forma automática si el paciente queda incapacitado para avisar)

***