En este apartado de la Wiki, se recogen las historias de usuario de nuestro proyecto. Cada historia de usuario cuenta con una descripción que justifica que sigue el criterio INVEST, los criterios de aceptación, el tamaño y la prioridad.

##  Bloque A: Sistema de Alertas y Conexión en Tiempo Real

**[COMPLETADA] 1. Como usuario, en una situación de emergencia quiero pulsar un botón SOS en la página web para enviar una señal de auxilio inmediata al sistema.**

Descripción: Esta historia de usuario hace referencia a la función principal de auxilio de nuestra aplicación, de modo que una persona en riesgo pueda solicitar ayuda inmediata gracias a un botón SOS accesible en todo momento. Se desarrolla de manera independiente al resto de funcionalidades de la aplicación. Es estimable puesto que se puede verificar que la alerta se transmitan después de la cuenta atrás.

Criterios de aceptación:
* El botón SOS debe ser visible, de un color llamativo y accesible siempre. 
* Debe funcionar en todo momento.
* Hay una opción de cancelación de la alerta de SOS durante 3 segundos.

Tamaño: MEDIANO (Su mayor complejidad reside en el envío de la señal al backend y la gestión de un sistema de cancelación en 3 segundos; sin embargo, la parte visual no es tan complicada)

Prioridad: MUY ALTA (Ya que se trata de una aplicación de salud, es vital que tenga un sistema de llamada de emergencia por si se diera una situación en la que el usuario necesita auxilio)

***


**[COMPLETADA] 2. Como usuario supervisor, quiero ver un panel interactivo que se actualice en tiempo real para conocer el estado de las alertas de mi familiar al instante.**

Descripción: Esta historia contempla el desarrollo del monitoreo activo del supervisor como un módulo autónomo, donde la apariencia visual y la tecnología en tiempo real se pueden consensuar según las necesidades del equipo. Aporta el beneficio clave de permitir una intervención inmediata ante emergencias, con notificaciones e indicadores sonoros y permite comprobar su funcionamiento simulando el envío de señales.

Criterios de aceptación:
* El usuario supervisor debe recibir una notificación si algún familiar manda alguna alerta. 
* El usuario supervisor debe ser avisado con una alarma sonora y con una interfaz visual en caso de recibir una alerta.

Tamaño: MEDIANO (La utilización de la hora y fecha en tiempo real son aspectos completamente nuevos para nosotros y, además, debe estar conectado con la aplicación del familiar)

Prioridad: MUY ALTA (La historia de usuario anterior no tiene sentido sin esta segunda historia de usuario, puesto que de nada sirve mandar una alerta de emergencia si nadie la recibe. Por lo tanto, es vital su implementación)

***

**[COMPLETADA] 3. Como usuario, quiero recibir una confirmación cuando mi señal SOS haya sido enviada correctamente para saber que mi petición de ayuda ha sido recibida.**

Descripción: Esta historia define la respuesta del sistema tras activar el auxilio, permitiendo adaptar la forma gráfica en que se muestra el mensaje en pantalla. Aporta tranquilidad inmediata en momentos de crisis sin interferir con otros componentes de la aplicación y, además, se valida directamente forzando respuestas de éxito o error desde el servidor.

Criterios de aceptación:
* La aplicación debe mandar una notificación si la alerta ha sido enviada correctamente o no. 
* La aplicación debe mandar una notificación si la alerta ha sido recibida correctamente o no.

Tamaño: PEQUEÑO (Su complejidad es reducida, ya que se limita a mostrar un mensaje o notificación en la interfaz del cliente al recibir la respuesta afirmativa)

Prioridad: ALTA (Esta historia de usuario es importante pues proporciona certeza e información al usuario en un momento de crisis es fundamental para confirmar que la ayuda está en camino y evitar que vuelva a accionar el botón por incertidumbre)

***

**[COMPLETADA] 4. Como usuario supervisor, quiero poder marcar una alerta como atendida para indicar que ya he gestionado la situación.**

Descripción: Esta historia de usuario contempla la gestión y resolución de emergencias por parte del supervisor, de manera que pueda cambiar el estado de una alerta a "Atendida" en caso de que la situación ya se haya arreglado.

Esta historia gestiona el cambio de estado de las alertas de forma independiente. Evita el trabajo duplicado y genera un historial claro, limitando su complejidad a la actualización de un registro y su marca de tiempo, lo cual se verifica comprobando la actualización instantánea en la pantalla y en la base de datos.

Criterios de aceptación:
* El supervisor debe ver una opción de "Marcar como atendida" y que el estado de la alerta pase inmediatamente a ser "Atendida". 
* Se debe registrar la fecha y hora de la alerta.

Tamaño: PEQUEÑO (Solo requiere modificar el estado de la alerta en el sistema y guardar el tiempo en que se realiza el cambio)

Prioridad: ALTA (Se trata de una medida vital para coordinar la gestión de emergencias por parte del usuario supervisor, evitando así la duplicidad de trabajo entre supervisores y manteneniendo un historial organizado)

***

## Bloque B: Motor de Tiempo y Persistencia de Datos

**[COMPLETADA] 5. Como usuario, quiero que la aplicación guarde toda mi información y configuración para no perder mis datos si el programa se reinicia.**

Descripción: Esta historia aborda el almacenamiento seguro del perfil y preferencias sin acoplarse a la parte visual de la interfaz. Evita que el usuario tenga que reintroducir sus datos constantemente. Asimismo, se puede probar modificando información, cerrando la app y verificando su recuperación.

Criterios de aceptación:
* Si se cierra la aplicación, no se deben perder los datos.
* Se debe poder modificar la información personal por si hubiera algún cambio.

Tamaño: MEDIANO (La parte compleja es la creación de una base de datos que no cambie aunque la aplicación se cierre)

Prioridad: MUY ALTA (Es fundamental para que un usuario pueda utilizar la aplicación, pues en caso contrario, no se guardarían los datos personales y, además, se perdería información crucial)

***

**[COMPLETADA] 6. Como usuario, quiero que el sistema mande una alerta a la hora programada de la alarma para que me avise en el momento exacto.**

Descripción: Esta historia establece un mecanismo de tiempo que actúa en segundo plano para asegurar el cumplimiento de rutinas médicas o avisos importantes. Aporta un valor práctico diario mediante una lógica centrada en la activación del reloj del dispositivo, de manera que se puede verificar su correcto disparo programando un aviso a una hora concreta.

Criterios de aceptación:
* La alarma debería debería sonar aunque la aplicación estuviera cerrada, deberá solicitar permisos al dispositivo .
* Debe ser una alarma vistosa y sonora.

Tamaño: GRANDE (Lo más complicado es la gestión del reloj del sistema y la activación de notificaciones/sonidos a la hora precisa)

Prioridad: MEDIA (Se trata de una funcionalidad importante, pues recuerda a los usuarios acciones vitales como la ingesta de medicamentos, citas médicas, ect. No obstante, no es la funcionalidad más importante)

***

**[COMPLETADA] 7. Como usuario, quiero poder activar y desactivar mis alarmas para decidir cuándo quiero recibir sus avisos.**

Descripción: Esta historia controla el estado de las alarmas de manera aislada respecto al resto de funciones de la app. Aporta al usuario la flexibilidad de pausar recordatorios sin perder la configuración previa. Además, se comprueba cambiando una alarma y reabriendo el programa.

Criterios de aceptación:
* Cada alarma tiene un interruptor que indica si está activa o inactiva.
* El estado de la alarma se mantiene aunque se cierre la aplicación.

Tamaño: MEDIO (La parte más compleja es la actualización y conservación de la información de manera que se garantice que las alarmas no cambian aunque se cierre la aplicación)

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
* El sistema debe crear copias de seguridad de la información sin interrumpir el funcionamiento de la aplicación.
* El sistema limitará el almacenamiento a las últimas 20 copias para asegurar eficiencia.
* Los datos deben poder restaurarse al estado exacto anterior al fallo.

Tamaño: PEQUEÑO (Se basa en la implementación de un script interno de gestión de archivos locales).

Prioridad: ALTA (Crucial para garantizar que los pacientes no pierdan sus rutinas médicas ante cualquier caída del servidor).

***

**[COMPLETADA] 19. Como usuario dependiente, quiero recibir una advertencia visual si el reloj de mi dispositivo está desajustado respecto a la hora real, para evitar que mis alarmas suenen a horas incorrectas.**

Descripción: Funcionalidad orientada a resolver el Riesgo 3.13 protegiendo la rutina médica del paciente. Cumple INVEST al ser una historia valiosa, pequeña, independiente y fácilmente testeable forzando una hora incorrecta en el cliente.

Criterios de aceptación:
* La aplicación debe consultar periódicamente la hora oficial del servidor (zona Europe/Madrid).
* Si existe un desfase mayor a 5 minutos, debe aparecer un banner de advertencia destacado en la pantalla principal.

Tamaño: PEQUEÑO (Consiste en una lógica matemática simple para comparar timestamps y mostrar un aviso condicional).

Prioridad: ALTA (Garantiza la fiabilidad absoluta del motor de tiempo, evitando tomas dobles u olvidadas de medicamentos).

***

## Bloque C: Métricas de Salud y Enlaces Familiares
***

**[COMPLETADA] 9. Como usuario, quiero registrar métricas diarias (como mi peso, horas de sueño y estado de ánimo) para generar estadísticas básicas sobre mi evolución.**

Descripción: Esta historia de usuario permite al usuario realizar un seguimiento de su estado de salud y observar su evolución a lo largo del tiempo. Tiene un alcance definido al centrarse en tres métricas concretas y aporta un valor directo al usuario. Además, puede desarrollarse y probarse de forma independiente, comprobando que los datos se guardan correctamente y que las estadísticas se generan a partir de ellos.

Criterios de aceptación:

* El usuario debe disponer de un apartado donde registrar y modificar diariamente su peso, horas de sueño y estado de ánimo.
* La aplicación debe generar estadísticas visuales a partir de los datos registrados.
* El sistema debe mostrar una notificación diaria para recordar al usuario que registre sus métricas.

Tamaño: MEDIANO (El registro de datos es relativamente sencillo, pero también es necesario almacenarlos correctamente, generar gráficas y configurar las notificaciones recordatorias. Por tanto, requiere trabajar tanto en la interfaz como en la base de datos).

Prioridad: MEDIA (Es una funcionalidad que aporta valor al permitir al usuario conocer su evolución y realizar un seguimiento de su salud. Sin embargo, no es imprescindible para el funcionamiento de las funciones principales de la aplicación, por lo que puede desarrollarse en una fase posterior).

***

**[COMPLETADA] 10. Como usuario, quiero configurar alertas que se repitan solas (como recordar beber agua cada 2 horas) para recibir avisos periódicos.**

Descripción: Esta historia de usuario tiene como objetivo facilitar que el usuario mantenga sus rutinas sin tener que crear constantemente nuevos recordatorios. Se trata de una funcionalidad independiente que aporta un valor claro y cuyo funcionamiento puede delimitarse mediante la configuración de un intervalo de repetición. Además, permite cierta flexibilidad, ya que el usuario puede elegir la frecuencia de los avisos, y su correcto funcionamiento puede comprobarse fácilmente verificando que las notificaciones se generan en los momentos establecidos.

Criterios de aceptación:

* El usuario debe poder crear una alerta indicando su descripción y el intervalo de tiempo con el que desea que se repita.
* La aplicación debe generar automáticamente un aviso cada vez que se cumpla el intervalo configurado.
* El usuario debe poder consultar las alertas periódicas que ha creado.
* El usuario debe poder activar y desactivar estas alertas para controlar cuándo desea recibir los avisos.

Tamaño: MEDIANO (Aunque crear una alerta es relativamente sencillo, su repetición automática requiere gestionar intervalos de tiempo y controlar que los avisos se generen correctamente mientras la alerta esté activa).

Prioridad: ALTA (Esta funcionalidad permite establecer rutinas y mantener hábitos saludables de forma constante, evitando que el usuario tenga que recordar manualmente cuándo debe realizar cada actividad).

***

**[COMPLETADA] 11. Como usuario supervisor, quiero vincular mi cuenta a la de un familiar dependiente para establecer un seguimiento constante de sus rutinas.**

Descripción: Esta historia de usuario permite establecer una conexión entre el supervisor y su familiar dependiente, algo fundamental para el funcionamiento de las características de seguimiento de la aplicación. Tiene un objetivo concreto y aporta valor a ambos usuarios, respetando la privacidad del dependiente mediante su autorización. Además, puede dividirse en tareas sencillas, como generar una solicitud, aceptarla o rechazarla y guardar la vinculación, por lo que su desarrollo y comprobación son asumibles.

Criterios de aceptación:

* El usuario supervisor debe poder generar una solicitud de vinculación mediante un código único que pueda compartir con su familiar.
* El familiar dependiente debe poder aceptar o rechazar la solicitud recibida.
* Si el familiar acepta la solicitud, el sistema debe guardar la vinculación y permitir al supervisor acceder a la información autorizada. Si la rechaza, no debe establecerse ninguna vinculación.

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

Descripción: Esta historia de usuario busca facilitar al supervisor el seguimiento del tratamiento médico de su familiar mediante información clara y organizada. Su alcance está definido al limitar la consulta a los últimos 14 días, lo que permite estimar el trabajo necesario y dividirlo en tareas concretas, como recuperar los registros, calcular los porcentajes y generar la gráfica. Además, aporta un valor directo al supervisor, ya que podrá identificar posibles problemas de adherencia, y su resultado será verificable comparando la información representada con los registros almacenados. Esta historia depende de que previamente se hayan implementado las confirmaciones de medicación, por lo que ambas funcionalidades deberán coordinarse.

Criterios de aceptación:
* El usuario supervisor debe poder consultar el historial de medicación del familiar dependiente que tenga vinculado a su cuenta.
* El sistema debe mostrar los registros correspondientes a los últimos 14 días.
* Cada registro debe indicar la fecha, la hora y el estado de la toma (confirmada o sin confirmar).
* La aplicación debe mostrar una gráfica que represente la evolución diaria de la adherencia a la medicación.

Tamaño: GRANDE (Es necesario recuperar y organizar los datos históricos de la base de datos, calcular los porcentajes de adherencia y representar los resultados mediante una gráfica. Además, toda esta información debe estar conectada con los registros de medicación del usuario dependiente).

Prioridad: ALTA (Esta funcionalidad permite al supervisor realizar un seguimiento más completo del tratamiento médico de su familiar. Gracias al historial y a la representación gráfica, podrá detectar posibles irregularidades y conocer la evolución de la adherencia a la medicación).

***
**[COMPLETADA] 20. Como usuario dependiente, quiero poder generar un código seguro o mostrar un código QR de un solo uso para que mi supervisor se vincule a mí, garantizando que nadie más acceda a mis datos.**

Descripción: Expande la historia original de vinculación detallando los requisitos de privacidad (Riesgo 3.15). Cumple INVEST porque su valor reside en blindar la información del usuario, es independiente y testeable forzando ataques de adivinación.

Criterios de aceptación:
* El código generado debe tener 8 caracteres y omitir letras ambiguas (O/0, I/1) para facilitar su lectura.
* El código y el QR deben caducar automáticamente a los 10 minutos y ser válidos para una sola vinculación.
* Si una persona introduce un código erróneo 5 veces seguidas, se bloqueará temporalmente su capacidad de intentar vincularse.

Tamaño: MEDIANO (Implica criptografía de datos, control asíncrono de tiempos, integración visual de un QR y lógica anti-fuerza bruta).

Prioridad: MUY ALTA (Protege la privacidad médica, un requisito legal y funcional indispensable en aplicaciones de salud).

***

**[COMPLETADA] 21. Como usuario, quiero que mi supervisor solo pueda consultar mis gráficas y datos de salud en modo lectura, sin capacidad para modificarlos, para evitar que mi historial se altere por accidente.**

Descripción: Refuerza la privacidad médica definiendo un límite de permisos claro para el rol del supervisor. Cumple INVEST al ser un incremento concreto, testeable a nivel de backend y muy valioso para la integridad de los datos.

Criterios de aceptación:
* El supervisor dispondrá de una pestaña específica de "Salud" del familiar.
* Solo podrá visualizar las gráficas de peso y adherencia, además de alergias y grupo sanguíneo.
* El sistema bloqueará cualquier intento de modificación de peso o métricas que provenga de una cuenta de supervisor.

Tamaño: MEDIANO (Requiere estructurar reglas de autorización cruzadas en el servidor y construir vistas aisladas con la librería Chart.js).

Prioridad: ALTA (Previene la corrupción de datos médicos por interacciones no autorizadas).

***

**[COMPLETADA] 22. Como usuario supervisor, quiero vincular y gestionar a varios familiares dependientes a la vez, organizándolos por pestañas en mi panel para supervisarlos simultáneamente de forma cómoda.**

Descripción: Contempla la gestión multipaciente por parte del supervisor, permitiéndole enlazar y administrar a varios familiares dependientes desde un panel unificado para realizar un seguimiento simultáneo y eficiente. Asimismo, aporta un alto valor práctico al centralizar el cuidado de varias personas a la vez. Su alcance está acotado a la adición y gestión de vinculaciones, lo que permite evaluar el esfuerzo necesario para completarla dentro de un Sprint y validar su comportamiento verificando la correcta visualización e integración de los perfiles asociados en el sistema.

Criterios de aceptación:
* El panel debe mostrar pestañas o elementos de navegación separados por cada paciente vinculado.
* Si cualquier paciente emite un SOS (aunque no sea el de la pestaña actualmente activa), el panel debe hacer sonar la alarma y mostrar un aviso global ineludible.

Tamaño: GRANDE (Afecta transversalmente a la arquitectura de la base de datos, las consultas a la API y la renderización dinámica de componentes visuales en el panel del supervisor).

Prioridad: MEDIA (Actualmente la aplicación es plenamente funcional para el seguimiento 1-a-1; la multigestión es el siguiente paso evolutivo).

***

## Bloque D: Interfaz Visual Básica, Perfiles y Alertas
***

**[COMPLETADA] 14. Como usuario, quiero visualizar una pantalla de inicio clara y estática para entender rápidamente el diseño general y cómo usar la aplicación.**

Descripción: Esta historia de usuario busca facilitar la navegación por la aplicación mediante una interfaz sencilla e intuitiva. Tiene un alcance concreto, ya que se centra en la creación de una pantalla de inicio con accesos directos a las diferentes secciones, y aporta un valor inmediato al usuario al permitirle comprender rápidamente cómo utilizar la aplicación. Además, es una funcionalidad independiente, fácil de estimar y cuyo resultado puede comprobarse verificando que los botones permiten acceder correctamente a las distintas partes de la aplicación.

Criterios de aceptación:
* El panel de inicio debe ser visual y permitir al usuario acceder a las diferentes partes de la aplicación mediante botones directos.
* La pantalla de inicio debe mantener una estructura fija, sin cambios dinámicos en su contenido principal.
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

Tamaño: GRANDE (La implementación de un sistema de autenticación requiere gestionar las credenciales, validar las contraseñas, mantener las sesiones de los usuarios y establecer controles de acceso. Además, es necesario adaptar las diferentes funcionalidades de la aplicación para que trabajen con el usuario que ha iniciado sesión, en lugar de utilizar identificadores fijados directamente en el código).

Prioridad: MUY ALTA (Es una funcionalidad imprescindible para garantizar la privacidad y seguridad de los datos personales y médicos de los usuarios. Sin un sistema de autenticación, cualquier persona podría acceder a información que no le corresponde y la aplicación no podría ofrecer un servicio de seguimiento personalizado de forma segura).

***

**[COMPLETADA] 23. Como usuario dependiente con dificultades de visión, quiero que los avisos de mis alarmas se lean en voz alta y tener un modo de alto contraste para poder utilizar la aplicación de forma autónoma.**

Descripción: Esta historia da respuesta al requisito de accesibilidad para personas mayores o con dificultades visuales (mitigación del Riesgo 3.25). Cumple rigurosamente el criterio INVEST: es independiente al articularse mediante variables CSS modulares y APIs nativas del navegador; aporta un valor indispensable de inclusión y autonomía personal para el colectivo de pacientes dependientes; es estimable y su tamaño es abordable dentro del ciclo de desarrollo; y es totalmente testeable mediante lectores de pantalla, auditorías automáticas de accesibilidad con axe-core (WCAG 2.2 AA) y mediciones de contraste de color.

Criterios de aceptación:
* La interfaz dispone de un panel desplegable de «Ajustes de letra, contraste y voz» que permite seleccionar entre tamaño de letra normal, grande (125 %) o muy grande (150 %), activar modo de alto contraste, activar la lectura en voz alta de los avisos y desactivar animaciones.
* Las preferencias de accesibilidad del usuario se guardan de forma persistente en el dispositivo del paciente (`localStorage`) y se restablecen automáticamente en posteriores visitas.
* Al activarse cualquier aviso de alarma o recordatorio, el sistema lo lee en voz alta mediante síntesis de voz (`speechSynthesis`) en español y a velocidad moderada, atenuando temporalmente el volumen de la alarma sonora mientras habla para que el mensaje sea comprensible. Se incluye además un botón interactivo para releer el aviso en voz alta a petición del usuario.
* El contraste de color satisface las pautas WCAG 2.2 AA: los bordes de campos tienen un ratio de 4,76:1 sobre blanco (frente al mínimo exigido de 3:1), el botón SOS cuenta con 4,98:1 en modo normal y 9,6:1 en alto contraste (con texto negro sobre blanco 21:1), y la auditoría automática con axe-core arroja 0 fallos de accesibilidad.
* Los elementos interactivos y botones táctiles poseen unas dimensiones mínimas de 44×44 px, garantizando su pulsación táctil sin dificultad y evitando el desplazamiento (scroll) horizontal en pantallas móviles estrechas incluso con el tamaño de letra al 150 %.
* Se definen dos regiones `aria-live` (educada y urgente) permanentes en el DOM, y los avisos de alarma emplean el patrón de accesibilidad `alertdialog` asignando el foco automáticamente al primer botón de acción.

Tamaño: MEDIANO (Conlleva integrar la Web Speech API con gestión de volúmenes de audio, atributos ARIA, reestructuración accesible de estilos CSS y persistencia en cliente).

Prioridad: MUY ALTA (La accesibilidad es indispensable para que los pacientes de edad avanzada o con deterioro visual puedan utilizar la plataforma de forma segura y sin asistencia continua).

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

**[COMPLETADA] 27. Como usuario dependiente, quiero que la aplicación me avise si intento crear una alarma con una hora o una fecha imposible, para no guardar un recordatorio que nunca sonaría.**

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
* El cambio de hora de octubre no hace que ninguna alarma se salte un día ni suene dos veces en el mismo día.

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
* Solo el propio paciente puede ver este apartado; un supervisor no accede a él desde la pantalla del paciente.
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

## Bloque F: Seguridad, Resiliencia y Mitigación de Riesgos en la Pantalla del Paciente
***

**[COMPLETADA] 33. Como usuario dependiente, quiero que la pantalla de mi móvil no se apague sola mientras uso la app y recibir avisos claros para mantenerla activa, para asegurarme de que mis alarmas de medicación suenan a su hora.**

Descripción: Esta historia mitiga la limitación técnica de los dispositivos móviles por la cual las aplicaciones web en pestañas inactivas o con pantalla bloqueada sufren estrangulamiento (*throttling*) de temporizadores y silenciamiento de audio (mitigación del Riesgo 3.12). Cumple el criterio INVEST al ser independiente del servidor, de altísimo valor para evitar que un paciente omita una toma vital, estimable mediante el uso de la *Screen Wake Lock API*, acotada en tamaño y testeable comprobando la retención de pantalla activa y el refresco inmediato de alarmas al cambiar la visibilidad de la pestaña (`visibilitychange`).

Criterios de aceptación:
* La pantalla del paciente presenta un aviso visible y fijo: «Mantén esta pantalla abierta y con el volumen subido», que permanece accesible en todo momento para recordar las condiciones de funcionamiento del sonido en navegadores móviles.
* La aplicación solicita mantener la pantalla encendida mediante la *Screen Wake Lock API* (`navigator.wakeLock.request('screen')`) de forma automática mientras la página esté visible en primer plano.
* Si el navegador no soporta dicha API o el sistema operativo no la permite (por ejemplo, en conexiones HTTP locales sin HTTPS o por ahorro de energía), se informa de la limitación al usuario sin entorpecer el uso ordinario de la pantalla.
* Al recuperar la visibilidad o volver a la pestaña (`visibilitychange`), la aplicación renueva la solicitud de pantalla encendida y ejecuta `comprobarAlarmas()` de inmediato, procesando cualquier alarma atrasada sin esperar a que transcurra el intervalo del temporizador en segundo plano.

Tamaño: PEQUEÑO (Requiere integrar la API nativa de bloqueo de pantalla, gestionar el evento `visibilitychange` y disponer el banner permanente en la interfaz).

Prioridad: MUY ALTA (Si la pantalla entra en reposo o el navegador suspende la ejecución, el paciente no escucharía su medicación, generando un riesgo médico inaceptable).

***

**[COMPLETADA] 34. Como usuario supervisor, quiero que el sistema me alerte si una alarma de mi familiar no ha sonado en su móvil tras 15 minutos, para poder contactar con él y prevenir un olvido de medicación.**

Descripción: Esta historia actúa como contingencia proactiva del Riesgo 3.12 (medida 3.12.3) cuando el paciente tiene el móvil apagado, el navegador cerrado o no dispone de conexión en ese instante. Cumple el criterio INVEST al aportar una red de seguridad autónoma para el cuidador, ser independiente del dispositivo del paciente, estimable en una consulta SQL en backend y verificable mediante pruebas automáticas con alarmas pasadas sin registro de confirmación ni sonada.

Criterios de aceptación:
* El servidor identifica las alarmas activas programadas cuya hora de ejecución haya pasado hace más de 15 minutos sin que conste registro de toma o registro de aviso sonado (`ultima_vez_sono`).
* En el panel del supervisor, el endpoint de recordatorios supervisados (`/api/mis-tomas-supervisadas`) incluye estas alarmas marcadas con el atributo `sin_sonar: true`, visualizándose con el texto explícito «(no ha sonado en su móvil)».
* Solo el supervisor legítimamente vinculado al paciente puede visualizar este aviso sobre las alarmas que no sonaron.
* Las alarmas desactivadas voluntariamente o eliminadas no generan alertas falsas de alarma no sonada.

Tamaño: PEQUEÑO (Consiste en la función auxiliar `alarmas_sin_sonar_de()` en el backend conectada al endpoint de tomas supervisadas con filtro de vinculación y ventana temporal).

Prioridad: ALTA (Permite al supervisor reaccionar rápidamente ante cualquier anomalía técnica o descuido en el dispositivo de su familiar antes de que el retraso en la toma sea crítico).

***

**[COMPLETADA] 35. Como usuario dependiente, quiero que al pulsar eliminar en una alarma se muestre un diálogo claro y adaptado que priorice desactivarla, y disponer de una opción de deshacer y una papelera de 30 días, para no perder recordatorios de medicación por una pulsación accidental.**

Descripción: Esta historia protege al paciente frente a la pérdida involuntaria de sus pautas médicas al manipular la interfaz (mitigación del Riesgo 3.14). Cumple con INVEST: es independiente de otras funciones, proporciona tranquilidad y seguridad física a personas mayores que puedan pulsar por error, es estimable al implementarse mediante borrado lógico en base de datos y diálogo modal accesible, y es testeable mediante pruebas unitarias de persistencia, permisos de restauración y comprobación de límites temporales.

Criterios de aceptación:
* Al pulsar «Eliminar», se abre un diálogo modal accesible (`<dialog>`) propio de la aplicación que indica el título y la dosis de la alarma («Vas a eliminar la alarma de Sintrom 4 mg»).
* En alarmas que contienen dosis (medicamentos), el botón prioritario y con foco automático es «Desactivar», quedando la opción «Eliminar» en segundo plano para disuadir de borrados destructivos.
* La eliminación en base de datos se realiza mediante borrado lógico (columnas `eliminada = True` y `eliminada_en`), de forma que la alarma deja de sonar y de listarse entre las activas, pero no se borra físicamente de la base de datos.
* Tras eliminar la alarma, la interfaz muestra un aviso con el botón «Deshacer» activo durante 30 segundos para recuperarla inmediatamente.
* Se proporciona una papelera de «Alarmas eliminadas» donde el paciente puede consultar sus recordatorios borrados en los últimos 30 días y recuperarlos con un clic mediante `POST /api/alarmas/<id>/restaurar`, recalculando la siguiente fecha de activación si la hora ya pasó.
* El supervisor vinculado también tiene acceso a las alarmas eliminadas de su paciente en `/api/supervisor/pacientes/<id>/medicacion` y dispone de autorización para restaurarlas si su familiar las borró por error.

Tamaño: MEDIANO (Abarca migración de columnas en `models.py` y `actualizar_columnas()`, endpoints de borrado lógico, papelera y restauración, y control accesible de diálogos con foco en cliente).

Prioridad: MUY ALTA (El borrado por error de una alarma de medicación continuada puede ocasionar la interrupción imprevista de un tratamiento médico esencial).

***

**[COMPLETADA] 36. Como usuario dependiente, quiero que los medicamentos que coincidan a la misma hora se muestren en avisos separados con su dosis y poder deshacer una confirmación durante un minuto, para no confirmar por error tomas que no he realizado.**

Descripción: Esta historia erradica el peligro de confirmaciones en bloque donde un solo clic validaba indebidamente varios medicamentos programados al unísono (mitigación del Riesgo 3.16). Cumple con INVEST al estar acotada e independiente, proveer fidelidad y fiabilidad absoluta al registro de tomas médicas, ser estimable en el control de estados del servidor y validarse con pruebas automáticas donde confirmar un fármaco mantiene en estado `PENDIENTE` al concurrente.

Criterios de aceptación:
* Cuando coinciden dos o más alarmas a la misma hora, la pantalla genera avisos visuales independientes para cada medicamento, mostrando en cada uno el nombre del fármaco y su dosis correspondiente.
* Cada aviso cuenta con sus propios botones individuales de «Ya lo hice» y «Posponer 10 minutos». Confirmar o posponer una toma no afecta en modo alguno a los demás avisos activos.
* Al pulsar «Ya lo hice», solo la toma correspondiente pasa a estado `CONFIRMADA`, mientras que cualquier otra toma de esa misma hora continúa como `PENDIENTE` en la base de datos y en el panel del supervisor.
* Al confirmar una toma, el aviso muestra durante 1 minuto la opción «✔ Hecho: [nombre] · Deshacer».
* Si el paciente pulsa «Deshacer» dentro del margen establecido (hasta 90 segundos con tolerancia de red en `/api/tomas/<id>/deshacer`), la toma regresa a estado `PENDIENTE` y el aviso vuelve a exhibirse en pantalla.

Tamaño: MEDIANO (Requiere estructurar la generación individual de elementos de aviso en `conexion.js`, el endpoint `/api/tomas/<id>/deshacer` con validación de expiración y comprobación de permisos de usuario).

Prioridad: ALTA (Garantiza que el historial clínico y las estadísticas de adherencia reflejen con total exactitud la medicación realmente ingerida por el paciente).

***

**[COMPLETADA] 37. Como usuario dependiente, quiero que el botón SOS funcione de forma totalmente aislada de los fallos del resto de la pantalla y me indique la causa exacta si no hay conexión con acceso directo al 112, para no quedar desprotegido ante una emergencia.**

Descripción: Esta historia asegura la máxima disponibilidad, fiabilidad y tolerancia a fallos del botón de auxilio de emergencia (mitigación del Riesgo 3.18). Cumple rigurosamente el criterio INVEST: es completamente independiente al aislarse en un archivo dedicado (`sos.js`) sin acoplamiento con la lógica de alarmas ni de métricas; aporta el valor supremo de auxilio vital de la aplicación; es estimable al focalizarse en la gestión de errores HTTP y de red; y es testeable forzando caídas de red, sesiones expiradas y errores no controlados en JavaScript.

Criterios de aceptación:
* El módulo del botón SOS se independiza en un archivo propio (`sos.js`) que no depende de ningún otro script y se carga en primer lugar en la plantilla del paciente.
* Si el envío de auxilio falla, la interfaz diagnostica e informa al paciente del motivo exacto: fallo de conexión a internet, caducidad de sesión de usuario o error del servidor, evitando diagnósticos erróneos genéricos.
* Ante cualquier fallo de envío o desconexión, la pantalla despliega de forma inmediata y destacada un botón «📞 Llamar al 112» con llamada telefónica directa (`tel:112`).
* Se implementa un manejador global de excepciones (`window.addEventListener('error', ...)`) en `errores.js` que, si detecta un fallo no capturado de JavaScript en cualquier parte de la página, muestra un aviso visible informando al paciente de que el botón SOS continúa 100 % operativo.
* Ningún bloque `catch` del código cliente queda vacío ni silencia errores; todos los errores se imprimen en consola con `console.error` distinguiendo caídas de red de errores de código, y la regla `no-empty` de ESLint está configurada como error obligatorio.

Tamaño: MEDIANO (Comprende la separación y carga prioritaria de `sos.js`, la captura de errores globales en `errores.js`, y la configuración estricta de análisis estático en ESLint).

Prioridad: MUY ALTA (El botón SOS es el componente crítico de supervivencia de la plataforma y no puede verse condicionado por errores o excepciones imprevistas en otros módulos).

***