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
* La alerta conserva la fecha y hora en que se emitió (la fecha y hora de atención y el supervisor que la atendió se registran en la historia 35).
* Solo un supervisor vinculado al paciente puede atender la alerta (ver historia 25).

Tamaño: PEQUEÑO (Solo requiere modificar el estado de la alerta en el sistema)

Prioridad: ALTA (Se trata de una medida vital para coordinar la gestión de emergencias por parte del usuario supervisor, evitando así la duplicidad de trabajo entre supervisores)

***

## Bloque B: Motor de Tiempo y Persistencia de Datos

**[COMPLETADA] 5. Como usuario, quiero que la aplicación guarde toda mi información y configuración para no perder mis datos si el programa se reinicia.**

Descripción: Esta historia aborda el almacenamiento persistente del perfil y preferencias sin acoplarse a la parte visual de la interfaz. Evita que el usuario tenga que reintroducir sus datos constantemente. Asimismo, se puede probar modificando información, cerrando la app y verificando su recuperación.

Criterios de aceptación:
* Si se cierra la aplicación o se reinicia el servidor, no se deben perder los datos.
* Se debe poder modificar la información personal por si hubiera algún cambio (ver historia 20).

Tamaño: MEDIANO (La parte compleja es la creación de una base de datos que no cambie aunque la aplicación se cierre)

Prioridad: MUY ALTA (Es fundamental para que un usuario pueda utilizar la aplicación, pues en caso contrario, no se guardarían los datos personales y, además, se perdería información crucial)

***

**[COMPLETADA] 6. Como usuario, quiero que el sistema mande una alerta a la hora programada de la alarma para que me avise en el momento exacto.**

Descripción: Esta historia establece un mecanismo de tiempo que actúa mientras la aplicación está abierta para asegurar el cumplimiento de rutinas médicas o avisos importantes. Aporta un valor práctico diario mediante una lógica centrada en la activación del reloj del dispositivo, de manera que se puede verificar su correcto disparo programando un aviso a una hora concreta.

Criterios de aceptación:
* La alarma debe sonar a la hora programada con la aplicación abierta; si el navegador bloquea el sonido, la pantalla ofrece un botón para activarlo.
* El aviso debe mostrarse como un mensaje visual destacado en pantalla y con sonido, y leerse en voz alta si el usuario lo tiene activado (ver historia 23).

Tamaño: GRANDE (Lo más complicado es la gestión del reloj del sistema y la activación de notificaciones/sonidos a la hora precisa)

Prioridad: MUY ALTA (Recuerda a los usuarios acciones vitales como la ingesta de medicamentos o las citas médicas, y crear alarmas no tendría valor si después no suenan)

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

**[COMPLETADA] 9. Como usuario, quiero que mis datos de salud, alarmas y configuración estén respaldados periódicamente para no perder mi historial médico ni mis rutinas en caso de un fallo crítico del sistema.**

Descripción: Esta historia nace para mitigar el Riesgo 3.9 (Pérdida de datos) enfocándose en la resiliencia del servicio para el usuario. Cumple el criterio INVEST ya que aporta un gran valor de seguridad y confianza, es totalmente independiente de la interfaz, es estimable y su funcionalidad es verificable restaurando los datos.

Criterios de aceptación:
* El sistema debe crear copias de seguridad de la información de forma automática y con una periodicidad fija, sin interrumpir el funcionamiento de la aplicación.
* El sistema limitará el almacenamiento a las últimas 20 copias para asegurar eficiencia.
* Los datos deben poder restaurarse al estado de la última copia disponible, sin pérdida ni alteración de los datos que contenía.

Tamaño: PEQUEÑO (Se basa en la implementación de un script interno de gestión de archivos locales).

Prioridad: ALTA (Crucial para garantizar que los pacientes no pierdan sus rutinas médicas ante cualquier caída del servidor).

***

**[COMPLETADA] 10. Como usuario dependiente, quiero recibir una advertencia visual si el reloj de mi dispositivo está desajustado respecto a la hora real, para evitar que mis alarmas suenen a horas incorrectas.**

Descripción: Funcionalidad orientada a resolver el Riesgo 3.13 protegiendo la rutina médica del paciente. Cumple INVEST al ser una historia valiosa, pequeña, independiente y fácilmente testeable forzando una hora incorrecta en el cliente.

Criterios de aceptación:
* La aplicación debe consultar periódicamente la hora oficial del servidor (zona Europe/Madrid).
* Si existe un desfase mayor a 5 minutos, debe aparecer un banner de advertencia destacado en la pantalla principal.
* El banner desaparece cuando el desfase vuelve a ser inferior a 5 minutos.

Tamaño: PEQUEÑO (Consiste en una lógica matemática simple para comparar timestamps y mostrar un aviso condicional).

Prioridad: ALTA (Garantiza la fiabilidad absoluta del motor de tiempo, evitando tomas dobles u olvidadas de medicamentos).

***

## Bloque C: Métricas de Salud y Enlaces Familiares

**[COMPLETADA] 11. Como usuario, quiero registrar mi peso para generar estadísticas básicas sobre mi evolución.**

Descripción: Esta historia de usuario permite al usuario realizar un seguimiento de su estado de salud y observar su evolución a lo largo del tiempo. Tiene un alcance definido al centrarse en una métrica concreta, el peso, y aporta un valor directo al usuario. Además, puede desarrollarse y probarse de forma independiente, comprobando que los datos se guardan correctamente y que las estadísticas se generan a partir de ellos.

Criterios de aceptación:
* El usuario debe disponer de un apartado donde registrar diariamente su peso.
* La aplicación debe generar una gráfica de la evolución del peso a partir de los datos registrados, que consulta el supervisor vinculado en su pestaña de salud. En la pantalla del paciente solo se muestran sus datos más recientes.

Tamaño: MEDIANO (El registro de datos es relativamente sencillo, pero también es necesario almacenarlos correctamente y generar gráficas. Por tanto, requiere trabajar tanto en la interfaz como en la base de datos).

Prioridad: MEDIA (Es una funcionalidad que aporta valor al permitir al usuario conocer su evolución y realizar un seguimiento de su salud. Sin embargo, no es imprescindible para el funcionamiento de las funciones principales de la aplicación, por lo que puede desarrollarse en una fase posterior).

***

**[COMPLETADA] 12. Como usuario, quiero configurar alarmas que se repitan solas (como recordar beber agua cada 2 horas) para recibir avisos periódicos.**

Descripción: Esta historia de usuario tiene como objetivo facilitar que el usuario mantenga sus rutinas sin tener que crear constantemente nuevas alarmas. Se trata de una funcionalidad independiente que aporta un valor claro y cuyo funcionamiento puede delimitarse mediante la configuración de un intervalo de repetición. Además, permite cierta flexibilidad, ya que el usuario puede elegir la frecuencia de los avisos, y su correcto funcionamiento puede comprobarse fácilmente verificando que los avisos se generan en los momentos establecidos.

Criterios de aceptación:
* El usuario debe poder crear una alarma indicando su descripción y el intervalo de tiempo con el que desea que se repita.
* La aplicación debe generar automáticamente un aviso cada vez que se cumpla el intervalo configurado.
* El usuario debe poder consultar las alarmas periódicas que ha creado.
* El usuario debe poder activar y desactivar estas alarmas para controlar cuándo desea recibir los avisos.

Tamaño: MEDIANO (Aunque crear una alarma es relativamente sencillo, su repetición automática requiere gestionar intervalos de tiempo y controlar que los avisos se generen correctamente mientras la alarma esté activa).

Prioridad: ALTA (Esta funcionalidad permite establecer rutinas y mantener hábitos saludables de forma constante, evitando que el usuario tenga que recordar manualmente cuándo debe realizar cada actividad).

***

**[COMPLETADA] 13. Como usuario supervisor, quiero vincular mi cuenta a la de un familiar dependiente para establecer un seguimiento constante de sus rutinas.**

Descripción: Esta historia de usuario permite establecer una conexión entre el supervisor y su familiar dependiente, algo fundamental para el funcionamiento de las características de seguimiento de la aplicación. Tiene un objetivo concreto y aporta valor a ambos usuarios, respetando la privacidad del dependiente, ya que solo se vincula quien recibe el código que genera el propio dependiente. Además, puede dividirse en tareas sencillas, como generar el código, validarlo y guardar la vinculación, por lo que su desarrollo y comprobación son asumibles.

Criterios de aceptación:
* El familiar dependiente debe poder generar un código de vinculación único y compartirlo con su supervisor.
* El supervisor debe poder introducir el código para solicitar la vinculación. Si el código es válido, el sistema debe guardar la vinculación y permitir al supervisor acceder a la información autorizada.
* Si el código es erróneo o ha caducado, no debe establecerse ninguna vinculación.

Tamaño: MEDIANO (Es necesario generar y validar códigos únicos, gestionar las solicitudes y almacenar correctamente las relaciones entre las cuentas en la base de datos. Aunque requiere conectar varias partes de la aplicación, su complejidad es asumible).

Prioridad: ALTA (Es una funcionalidad fundamental para el propósito de la aplicación, ya que permite conectar las cuentas de los familiares y hace posible que el supervisor reciba alertas y realice un seguimiento del dependiente).

***

**[COMPLETADA] 14. Como usuario dependiente, quiero poder confirmar la toma de mi medicación tras una alarma para que quede registrada.**

Descripción: Esta historia de usuario responde a una necesidad concreta del usuario dependiente y tiene un objetivo claramente delimitado: registrar si una toma de medicación se ha realizado. Su implementación aporta un valor importante tanto al paciente como al supervisor, ya que permite disponer de información fiable sobre el cumplimiento del tratamiento. Además, puede desarrollarse y probarse de manera independiente una vez esté disponible el sistema de alarmas.

Criterios de aceptación:
* Cuando se active una alarma de medicación, el usuario debe poder visualizar un botón para confirmar que ha tomado la medicación.
* Al pulsar el botón de confirmación, la aplicación debe registrar correctamente la toma de la medicación.
* El sistema debe guardar la fecha y la hora en la que se ha confirmado la toma.
* La aplicación debe mostrar al usuario una confirmación de que el registro se ha guardado correctamente.

Tamaño: MEDIANO (La interfaz de confirmación es sencilla, pero es necesario conectar esta acción con el sistema de alarmas y la base de datos para almacenar correctamente la información de cada toma).

Prioridad: MUY ALTA (Es una funcionalidad fundamental para controlar el cumplimiento de los tratamientos médicos).

***

**[COMPLETADA] 15. Como usuario supervisor, quiero visualizar un historial y una gráfica de adherencia de los últimos 14 días para comprobar si se está cumpliendo correctamente con la medicación.**

Descripción: Esta historia de usuario busca facilitar al supervisor el seguimiento del tratamiento médico de su familiar mediante información clara y organizada. Su alcance está definido al limitar la consulta a los últimos 14 días, lo que permite estimar el trabajo necesario y dividirlo en tareas concretas.

Criterios de aceptación:
* El usuario supervisor debe poder consultar el historial de medicación del familiar dependiente que tenga vinculado a su cuenta.
* El sistema debe mostrar los registros correspondientes a los últimos 14 días.
* Cada registro debe indicar la fecha, la hora y el estado de la toma (confirmada o sin confirmar).
* La aplicación debe mostrar una gráfica que represente la evolución diaria de la adherencia a la medicación.

Tamaño: GRANDE (Es necesario recuperar y organizar los datos históricos de la base de datos, calcular los porcentajes de adherencia y representar los resultados mediante una gráfica).

Prioridad: ALTA (Esta funcionalidad permite al supervisor realizar un seguimiento más completo del tratamiento médico de su familiar).

***

**[COMPLETADA] 16. Como usuario dependiente, quiero poder generar un código seguro o mostrar un código QR de un solo uso para que mi supervisor se vincule a mí, garantizando que nadie más acceda a mis datos.**

Descripción: Expande la historia original de vinculación (historia 13) detallando los requisitos de privacidad (Riesgo 3.15). Cumple INVEST porque su valor reside en blindar la información del usuario, es independiente y testeable forzando ataques de adivinación.

Criterios de aceptación:
* El código generado debe tener 8 caracteres y omitir letras ambiguas (O/0, I/1) para facilitar su lectura.
* El código y el QR deben caducar automáticamente a los 10 minutos y ser válidos para una sola vinculación.
* Si una persona introduce un código erróneo 5 veces seguidas, se bloqueará temporalmente su capacidad de intentar vincularse, pudiendo volver a intentarlo cuando termine el bloqueo.

Tamaño: MEDIANO (Implica generación aleatoria segura de códigos, control asíncrono de tiempos, integración visual de un QR y lógica anti-fuerza bruta).

Prioridad: MUY ALTA (Protege la privacidad médica, un requisito legal y funcional indispensable en aplicaciones de salud).

***

**[COMPLETADA] 17. Como usuario, quiero que mi supervisor solo pueda consultar mis gráficas y datos de salud en modo lectura, sin capacidad para modificarlos, para evitar que mi historial se altere por accidente.**

Descripción: Refuerza la privacidad médica definiendo un límite de permisos claro para el rol del supervisor. Cumple INVEST al ser un incremento concreto, testeable a nivel de backend y muy valioso para la integridad de los datos.

Criterios de aceptación:
* El supervisor dispondrá de una pestaña específica de "Salud" del familiar.
* Solo podrá visualizar las gráficas de peso y adherencia, además de alergias y grupo sanguíneo.
* Solo podrá consultar los datos de los familiares vinculados a su cuenta.
* El sistema bloqueará cualquier intento de modificación de peso o métricas que provenga de una cuenta de supervisor.

Tamaño: MEDIANO (Requiere estructurar reglas de autorización cruzadas en el servidor y construir vistas aisladas con la librería Chart.js).

Prioridad: ALTA (Previene la corrupción de datos médicos por interacciones no autorizadas).

***

**[COMPLETADA] 18. Como usuario supervisor, quiero vincular y gestionar a varios familiares dependientes a la vez, organizándolos por pestañas en mi panel para supervisarlos simultáneamente de forma cómoda.**

Descripción: Contempla la gestión multipaciente por parte del supervisor, permitiéndole enlazar y administrar a varios familiares dependientes desde un panel unificado.

Criterios de aceptación:
* Un supervisor puede vincular a más de un familiar dependiente (cada uno con su propio código, ver historia 16).
* El panel debe mostrar pestañas o elementos de navegación separados por cada paciente vinculado.
* Si cualquier paciente emite un SOS, el panel debe hacer sonar la alarma y mostrar un aviso global ineludible.

Tamaño: GRANDE (Afecta transversalmente a la arquitectura de la base de datos, las consultas a la API y la renderización dinámica de componentes visuales).

Prioridad: MEDIA (La multigestión amplía la utilidad a quien cuida de varias personas, pero la aplicación ya era funcional para el seguimiento 1-a-1).

***

## Bloque D: Interfaz Visual Básica, Perfiles y Alertas

**[COMPLETADA] 19. Como usuario, quiero visualizar una pantalla de inicio clara para entender rápidamente el diseño general y cómo usar la aplicación.**

Descripción: Busca facilitar la navegación por la aplicación mediante una interfaz sencilla e intuitiva. Tiene un alcance concreto y aporta un valor inmediato al usuario.

Criterios de aceptación:
* El panel de inicio debe ser visual y permitir al usuario acceder a las diferentes partes de la aplicación mediante botones directos.
* La pantalla de inicio debe mantener una estructura fija, cambiando solo la información personal.
* La interfaz debe ser clara, intuitiva y adaptarse a los distintos tamaños de pantalla.

Tamaño: PEQUEÑO (Consiste principalmente en organizar visualmente los elementos).

Prioridad: MEDIA (Importante para la experiencia del usuario, pero no imprescindible para funciones principales).

***

**[COMPLETADA] 20. Como usuario, quiero registrar mi perfil con datos básicos (nombre, edad, peso y tipo de cuenta) para disponer de un registro propio en el sistema.**

Descripción: Permite que cada persona disponga de un perfil propio dentro de la aplicación, facilitando la personalización. 

Criterios de aceptación:
* Al acceder por primera vez, el usuario debe poder introducir sus datos básicos mediante un formulario.
* La información debe guardarse en la base de datos.
* El usuario debe poder consultar y actualizar sus datos personales.

Tamaño: PEQUEÑO (Formulario sencillo y almacenamiento básico).

Prioridad: MUY ALTA (Esencial para identificar al usuario y personalizar la app).

***

**[COMPLETADA] 21. Como usuario, quiero crear una alarma sencilla especificando la hora y una descripción para definir mis primeros recordatorios diarios.**

Descripción: Cubre una necesidad básica y constituye una funcionalidad independiente con un alcance muy concreto.

Criterios de aceptación:
* El usuario debe poder acceder a un apartado desde el que crear nuevas alarmas.
* La aplicación debe permitir introducir una hora y una descripción.
* Las alarmas creadas deben quedar guardadas y aparecer en el listado.

Tamaño: PEQUEÑO (Introducir dos datos, validarlos y almacenarlos).

Prioridad: MUY ALTA (Función principal para organizar actividades y base para funcionalidades posteriores).

***

**[COMPLETADA] 22. Como usuario, quiero iniciar sesión de forma segura utilizando una contraseña para asegurar que mi perfil y mis datos médicos son privados y no se cruzan con los de otros pacientes.**

Descripción: Responde a una necesidad imprescindible para garantizar la privacidad y proteger los datos personales.

Criterios de aceptación:
* Pantalla de inicio de sesión con identificador y contraseña.
* Validación de credenciales antes del acceso.
* Contraseñas almacenadas de forma segura (hash) y acceso limitado según permisos.
* Redirección a inicio de sesión si no se está autenticado.

Tamaño: GRANDE (Implementación completa de autenticación y gestión de sesiones).

Prioridad: MUY ALTA (Imprescindible para seguridad y privacidad).

***

**[COMPLETADA] 23. Como usuario dependiente con dificultades de visión, quiero que los avisos de mis alarmas se lean en voz alta y tener un modo de alto contraste para poder utilizar la aplicación de forma autónoma.**

Descripción: Da respuesta al requisito de accesibilidad. Cumple INVEST: es independiente, aporta un valor indispensable de inclusión, es estimable y testeable.

Criterios de aceptación:
* Panel desplegable de «Ajustes de letra, contraste y voz» (letra normal, grande 125%, muy grande 150%, alto contraste, lectura de voz, desactivar animaciones).
* Preferencias guardadas persistentemente en `localStorage`.
* Síntesis de voz para leer avisos en alto atenuando el sonido de la alarma.
* Contraste de color satisface WCAG 2.2 AA. Botones de acción mínimos de 44x44px.

Tamaño: GRANDE (Integrar Web Speech API, ARIA, CSS accesible, persistencia y auditoría de accesibilidad).

Prioridad: MUY ALTA (Accesibilidad indispensable para pacientes de edad avanzada o con deterioro visual).

***

## Bloque E: Privacidad y Fiabilidad de las Rutinas

**[COMPLETADA] 24. Como usuario supervisor, quiero que, si mi familiar pulsa el botón SOS varias veces seguidas, me aparezca una única alerta, para no confundirme ni saturarme sobre cuántas emergencias hay realmente.**

Descripción: Evita que los nervios llenen el panel de avisos repetidos. Es independiente, pequeña y estimable.

Criterios de aceptación:
* Mientras una alerta SOS siga sin atender, nuevas pulsaciones no generan alertas adicionales.
* El paciente recibe confirmación de que su petición ha sido enviada.

Tamaño: PEQUEÑO (Comprobar si existe alerta activa).

Prioridad: ALTA (Aporta claridad crítica).

***

**[COMPLETADA] 25. Como usuario dependiente, quiero que solo mis supervisores vinculados puedan marcar mis alertas SOS como atendidas, para que nadie ajeno pueda dar por cerrada mi petición de ayuda.**

Descripción: Protege la integridad de las emergencias. Es independiente, pequeña y estimable.

Criterios de aceptación:
* Solo un supervisor vinculado puede marcar como atendida la alerta.
* Supervisor no vinculado, el propio paciente o persona sin sesión no pueden atenderla.

Tamaño: PEQUEÑO (Comprobar rol y vínculo antes de cambiar estado).

Prioridad: MUY ALTA (Evita que emergencias reales queden sin atender).

***

**[COMPLETADA] 26. Como usuario dependiente, quiero que nadie más pueda desactivar ni borrar mis alarmas de medicación, para que mis recordatorios solo cambien cuando yo lo decida.**

Descripción: Protege las rutinas médicas frente a cambios externos. 

Criterios de aceptación:
* Un usuario solo puede modificar sus propias alarmas.
* Intentos ajenos son rechazados.

Tamaño: PEQUEÑO (Comprobar propiedad de la alarma).

Prioridad: ALTA (Evita tomas olvidadas por error de terceros).

***

**[COMPLETADA] 27. Como usuario dependiente, quiero que la aplicación me avise si intento crear una alarma con una hora o una fecha imposible, o sin descripción.**

Descripción: Evita crear recordatorios no válidos.

Criterios de aceptación:
* Rechazar horas inexistentes/mal formato.
* Rechazar fechas inexistentes o pasadas (se admite día anterior).
* Rechazar alarmas sin descripción.

Tamaño: PEQUEÑO (Validación de datos y manejo de errores).

Prioridad: MEDIA (Ayuda al usuario).

***

**[COMPLETADA] 28. Como usuario dependiente, quiero que mis alarmas repetitivas suenen solo en los días que he elegido, incluso si las empiezo en fin de semana o cambia la hora del reloj.**

Descripción: Garantiza que las alarmas recurrentes respeten el calendario del usuario.

Criterios de aceptación:
* Alarma de L-V iniciada en S-D suena primero el lunes.
* Cambios de horario verano/invierno no saltan días ni duplican avisos.

Tamaño: MEDIANO (Cálculo complejo de fechas).

Prioridad: ALTA (Afecta directamente al tratamiento).

***

**[COMPLETADA] 29. Como usuario dependiente, quiero ver al volver a abrir la aplicación las tomas de las últimas 6 horas que dejé sin confirmar, para poder tomar o confirmar una medicación que se me pasó.**

Descripción: Cubre el caso en que el paciente no estaba delante del móvil.

Criterios de aceptación:
* Mostrar tomas sin confirmar de las últimas 6 horas al abrir la app.
* Tomas más antiguas o ya confirmadas no aparecen.

Tamaño: PEQUEÑO (Consulta filtrada por tiempo).

Prioridad: ALTA (Permite recuperar medicación olvidada).

***

**[COMPLETADA] 30. Como usuario supervisor, quiero ver los recordatorios de medicación que mi familiar ha dejado sin confirmar en las últimas 24 horas, para poder llamarle si se le ha olvidado una toma.**

Descripción: Amplía el seguimiento del supervisor para detectar olvidos.

Criterios de aceptación:
* Panel muestra recordatorios sin confirmar de las últimas 24 horas de familiares vinculados.
* Tomas más antiguas o confirmadas no aparecen.

Tamaño: PEQUEÑO (Consulta sobre registros de toma).

Prioridad: ALTA (Permite reaccionar a una medicación olvidada).

***

**[COMPLETADA] 31. Como usuario dependiente, quiero consultar mis datos de salud (edad, peso, altura, IMC, grupo sanguíneo, alergias y medicación) en un solo apartado, para tenerlos siempre a mano.**

Descripción: Reúne en una sola pantalla la información de salud básica.

Criterios de aceptación:
* Mostrar datos o guion si están vacíos.
* IMC calculado correctamente.
* Solo visible para el propio paciente (supervisor accede a través de la historia 17).

Tamaño: PEQUEÑO (Lectura y cálculo de IMC).

Prioridad: MEDIA (Útil, no imprescindible).

***

**[COMPLETADA] 32. Como usuario dependiente, quiero consultar el registro de mis tomas de medicación de los últimos días, para saber qué he tomado y qué no.**

Descripción: Permite revisar el cumplimiento del tratamiento.

Criterios de aceptación:
* Registro por defecto de los últimos 30 días (fecha, hora, medicamento, confirmación).
* Manejo de periodos no válidos usando valor por defecto.

Tamaño: PEQUEÑO (Consulta filtrada por fechas).

Prioridad: MEDIA (Complementa gráfica de adherencia).

***

## Bloque F y G Unificados: Funciones Avanzadas, Integración Móvil y Servidor

*Nota: Se han unificado las historias de usuario redundantes o evolucionadas entre los sprints para mantener la coherencia del Backlog, renumerando los elementos del 33 al 47.*

***

**[PENDIENTE] 33. Como usuario dependiente, quiero poder cancelar un SOS que he pulsado sin querer durante los 3 segundos siguientes, para no alarmar a mi supervisor por error.**

Descripción: Sale de la historia 1. Es independiente, valiosa (evita falsas alarmas), pequeña, estimable y testable.

Criterios de aceptación:
* Al pulsar SOS aparece una cuenta atrás de 3 segundos con un botón grande «Cancelar».
* Si cancela, no se envía alerta.
* Si no cancela, la alerta se envía al terminar la cuenta atrás y aplican avisos de la historia 3.
* Cuenta atrás leída en voz alta (historia 23).

Tamaño: PEQUEÑO (Cuenta atrás y botón).

Prioridad: MEDIA (Evita falsas alarmas).

***

**[PENDIENTE] 34. Como usuario dependiente, quiero registrar cada día mis horas de sueño y mi estado de ánimo, y recibir un recordatorio diario, para conocer mi evolución.**

Descripción: Es valiosa, estimable y testable. Amplía la monitorización del paciente.

Criterios de aceptación:
* Registro de horas de sueño (0-24) y estado de ánimo (1-5), modificables el mismo día.
* Gráfica de últimos 14 días.
* Recordatorio diario a hora configurable.
* Supervisor solo consulta en modo lectura.

Tamaño: MEDIANO (Servicio, pantalla, gráficas y recordatorio).

Prioridad: MEDIA (Aporta valor, no imprescindible).

***

**[PENDIENTE] 35. Como usuario supervisor, quiero ver quién y cuándo ha atendido cada alerta SOS, para coordinarme con otros supervisores y tener un historial.**

Descripción: Valiosa para múltiples supervisores, pequeña y testable.

Criterios de aceptación:
* Guardar fecha, hora y supervisor que atendió al marcar alerta.
* Consulta de alertas atendidas en los últimos 30 días.
* Visibilidad limitada a pacientes vinculados.

Tamaño: PEQUEÑO (Guardar datos y mostrar lista).

Prioridad: MEDIA (Mejora coordinación).

***

**[COMPLETADA] 36. Como usuario/paciente, quiero que mis alarmas, alertas y datos estén guardados en una base de datos en un servidor en la nube siempre disponible, para no perderlos si cambio de dispositivo y asegurar que mis avisos lleguen siempre.**

Descripción: Esta historia unifica la necesidad de migrar el almacenamiento local a una base de datos universal en la nube (PostgreSQL) y desplegar el servidor para que esté accesible de forma ininterrumpida. Su objetivo es asegurar la persistencia y disponibilidad global de la información. Cumple INVEST: es valiosa para la fiabilidad, estimable y testeable verificando la sincronización de sesión.

Criterios de aceptación:
- Un usuario puede iniciar sesión con la misma cuenta desde distintos dispositivos y ver la misma información sincronizada en tiempo real.
- El servicio está accesible sin encendido manual, se recupera tras reinicio del servidor y la comunicación viaja cifrada (HTTPS).
- Al crear, editar o eliminar una alarma o dato, el cambio se procesa y persiste en el servidor central.

Tamaño: GRANDE (Requiere configurar base de datos, desplegar servidor, migraciones y asegurar acceso HTTPS).

Prioridad: MUY ALTA (Es la base estructural imprescindible para notificaciones móviles y fiabilidad).

***

**[COMPLETADA] 37. Como usuario/paciente, quiero instalar la aplicación en mi móvil y abrirla desde un icono a pantalla completa como una app más, para tenerla siempre a mano y usarla sin depender del navegador.**

Descripción: Esta historia dota a la aplicación web de capacidades instalables (creando app nativa con Capacitor/APK y PWA estándar). Mejora radicalmente la accesibilidad y UX. Es estimable y testable realizando la instalación en un dispositivo móvil. La vertiente PWA (tarea 2.6) ha sido implementada con un Service Worker seguro, manifiesto web estándar (`manifest.webmanifest`), soporte para iOS (`apple-mobile-web-app-capable`), pantalla accesible `/offline` y tests de backend en `test_pwa.py`.

Criterios de aceptación:
- La aplicación se puede instalar en móviles mediante APK o guardando la PWA instalable y se abre desde un icono propio.
- El icono abre la aplicación a pantalla completa en modo independiente (*standalone*), manteniendo sesión iniciada (cookies persistentes de 30 días).
- Se conservan funciones (SOS, alarmas, panel) y accesibilidad de historia 23, adaptado a interfaz móvil.
- Si falla la conexión a internet al navegar, el Service Worker sirve la pantalla de contingencia `/offline` con botón de reintento y acceso telefónico directo al 112.
- Las llamadas a `/api/*` (datos de salud, SOS) se excluyen de la caché para garantizar información médica en vivo.

Tamaño: GRANDE (Adaptar interfaz, compilar con Capacitor, implementar Service Worker, manifest y offline).

Prioridad: MUY ALTA (Experiencia de usuario móvil indispensable y base para notificaciones).

***

**[COMPLETADA] 38. Como paciente, quiero que mis alarmas de medicación suenen y vibren aunque tenga la pantalla bloqueada o la aplicación cerrada, para no olvidar nunca una toma.**

Descripción: Soluciona el riesgo crítico de depender de tener la web abierta, utilizando notificaciones locales del sistema operativo para disparar avisos en segundo plano. Es valiosa, estimable y depende de la app móvil.

Criterios de aceptación:
- Con alarma programada, al llegar la hora el aviso suena y vibra ininterrumpidamente (notificación local nativa) incluso con pantalla bloqueada o app cerrada.
- Al tocar la notificación se abre el aviso con opciones como «Ya lo hice» y «Posponer», registrando la toma.
- Reprogramación automática ante reinicios del móvil o cambios en la alarma.

Tamaño: GRANDE (Requiere desarrollo específico en Capacitor para permisos de batería y notificaciones nativas).

Prioridad: MUY ALTA (Supera el mayor riesgo de diseño: sin esto los avisos no son fiables).

***

**[COMPLETADA] 39. Como supervisor, quiero recibir una notificación Push inmediata en mi móvil cuando mi familiar pulse SOS, aunque yo tenga la app cerrada, para poder actuar de urgencia.**

Descripción: Implementa el sistema de notificaciones Push (Firebase/FCM) para alertas críticas. Garantiza que el aviso llegue en segundo plano y no dependa de estar mirando el panel activo. Valiosísima para la seguridad y testable.

Criterios de aceptación:
- Cuando el paciente pulsa SOS, el servidor reenvía la alerta vía Firebase y el móvil del supervisor recibe la notificación Push en menos de 10 segundos, con app cerrada o bloqueada.
- Notificación con sonido de prioridad alta que abre el panel al tocarla, mostrando solo el nombre (por privacidad en bloqueo).
- Solo recibe notificación el supervisor vinculado (y solo 1 vez por alerta, historia 24).

Tamaño: GRANDE (Involucra Firebase Cloud Messaging, tokens y backend).

Prioridad: MUY ALTA (Resuelve la mayor debilidad del sistema original para emergencias).

***

**[COMPLETADA] 40. Como usuario, quiero ver el nombre y el logo de la aplicación en sus pantallas y en su icono, para reconocerla fácilmente y confiar en ella.**

Descripción: Da identidad visual a la aplicación. Independiente, pequeña, estimable y testable.

Criterios de aceptación:
* Nombre y logo aparecen en inicio de sesión, pantalla de inicio e icono de app (historia 37).
* Respetan contrastes (historia 23).
* Incluye iconos adaptativos (*maskable*) y diversas resoluciones para PWA y app móvil.

Tamaño: PEQUEÑO (Elegir y colocar recursos visuales).

Prioridad: BAJA (Mejora imagen, no funcionalidad).

***

**[COMPLETADA] 41. Como usuario dependiente, quiero modificar mis datos de la ficha médica desde una pantalla específica, para que la pantalla principal solo muestre mis datos y no se edite nada por error.**

Descripción: Separa la consulta de la edición de datos. Aporta claridad y evita cambios accidentales.

Criterios de aceptación:
* Botón «Modificar datos» en pantalla principal abre pantalla específica (historia 31).
* Se pueden modificar altura, sangre, alergias y peso (ver historia 11).
* Al guardar, pantalla principal muestra datos actualizados.
* Supervisor no accede a esta pantalla.

Tamaño: PEQUEÑO (Mover formularios y conectar botón).

Prioridad: MEDIA (Mejora claridad).

***

**[COMPLETADA] 42. Como usuario dependiente, quiero poder desvincular a un supervisor, para decidir quién puede ver mis datos y recibir mis alertas.**

Descripción: Completa el control de la privacidad. Independiente, aporta control, estimable y testable.

Criterios de aceptación:
* Consulta de lista de supervisores vinculados y opción de desvincular tras confirmación.
* Supervisor desvinculado deja de ver datos (historias 15, 17 y 30), recibir alertas (historias 2 y 39) y pierde la pestaña en su panel (historia 18).
* Para volver a vincularse, necesita un código nuevo (historia 16).

Tamaño: PEQUEÑO (Eliminar relación y verificar permisos).

Prioridad: ALTA (Derecho básico de privacidad).

***

**[COMPLETADA] 43. Como supervisor, quiero vincularme con mi familiar desde mi propio móvil, para no depender de estar delante del mismo ordenador.**

Descripción: Facilita la conexión usando la cámara para escanear código QR, permitiendo vinculación remota.

Criterios de aceptación:
- Paciente muestra QR/credenciales.
- Escaneo con cámara o ingreso manual envía petición al sistema.
- Cuentas vinculadas permanentemente en servidor central.

Tamaño: MEDIANO (Integrar permisos de cámara y lógica backend).

Prioridad: ALTA (Flexibilidad para usuarios).

***

**[COMPLETADA] 44. Como supervisor, quiero que me avisen si una toma lleva 15 minutos sin confirmar, para poder llamar a mi familiar.**

Descripción: Monitorización pasiva evaluando el cumplimiento de tomas mediante un cronjob. Alerta ante posibles olvidos.

Criterios de aceptación:
- Paciente con alarma programada cuya hora ha pasado.
- Cronjob del servidor detecta más de 15 min sin confirmación.
- Envío automático de alerta Push al supervisor informando del olvido.

Tamaño: MEDIANO (Cronjob y conexión a Push).

Prioridad: MEDIA (Capa de seguridad pasiva útil).

***

**[COMPLETADA] 45. Como usuario, quiero elegir qué notificaciones recibo (menos las de SOS), para no sentirme saturado.**

Descripción: Panel de preferencias para gestionar avisos, blindando las alertas críticas.

Criterios de aceptación:
- Acceso a configuración en perfil para desactivar notificaciones opcionales (se guarda en servidor).
- Sistema deja de enviar desactivadas.
- Notificaciones SOS siempre activas sin poder apagarse.

Tamaño: PEQUEÑO (Controles frontend y filtro backend).

Prioridad: BAJA (Mejora UX sin afectar función base).

***

**[COMPLETADA] 46. Como paciente, quiero pulsar «Estoy bien» una vez al día, para que mi familiar sepa que todo va bien sin tener que llamarme.**

Descripción: Mecánica de "Check-in" diario preventivo. Aporta tranquilidad y registro de actividad.

Criterios de aceptación:
- Paciente accede al panel y pulsa botón «Estoy bien».
- Evento registrado en historial visual (14 días).
- Estado actualizado instantáneamente para supervisor sin recargar página.

Tamaño: MEDIANO (Interfaz paciente, modelo BBDD y visor supervisor).

Prioridad: ALTA (Funcionalidad proactiva que previene emergencias silenciosas).

***

**[COMPLETADA] 47. Como supervisor, quiero que me avisen si mi familiar no hace su check-in antes de su hora límite, para comprobar que está bien.**

Descripción: Monitorización pasiva del Check-in diario. Avisa si se supera horario sin noticias.

Criterios de aceptación:
- Paciente tiene hora límite diaria para Check-in.
- Cronjob detecta hora superada sin registro «Estoy bien».
- Envío automático de alerta Push al supervisor.

Tamaño: MEDIANO (Evaluación cronjob y disparo Push).

Prioridad: ALTA (Cierra ciclo del Check-in dando valor preventivo automático).