En este apartado de la Wiki, se recogen las historias de usuario de nuestro proyecto. Cada historia de usuario cuenta con una descripción que justifica que sigue el criterio INVEST, los criterios de aceptación, el tamaño y la prioridad.

##  Bloque A: Sistema de Alertas y Conexión en Tiempo Real (Enfoque Sprint 1)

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

## Bloque C: Métricas de Salud y Enlaces Familiares

**[COMPLETADA] 9. Como usuario, quiero registrar métricas diarias (como mi peso, horas de sueño y estado de ánimo) para generar estadísticas básicas sobre mi evolución.**

Criterios de aceptación:
* Hay un apartado de registros de métricas diarias al que el usuario puede acceder con facilidad, pudiendo modificarlo a lo largo del día.
* Las estadísticas generadas deben ser visuales.
* Debe saltar una notificación para que el usuario recuerde registrar dichas métricas.

Tamaño: MEDIO

Prioridad: MEDIA

**[COMPLETADA] 10. Como usuario, quiero configurar alertas que se repitan solas (como recordar beber agua cada 2 horas) para recibir avisos periódicos.**

Descripción: Esta historia de usuario tiene como objetivo facilitar que el usuario mantenga sus rutinas sin tener que crear constantemente nuevos recordatorios. Se trata de una funcionalidad independiente que aporta un valor claro y cuyo funcionamiento puede delimitarse mediante la configuración de un intervalo de repetición. Además, permite cierta flexibilidad, ya que el usuario puede elegir la frecuencia de los avisos, y su correcto funcionamiento puede comprobarse fácilmente verificando que las notificaciones se generan en los momentos establecidos.

Criterios de aceptación:

* El usuario debe poder crear una alerta indicando su descripción y el intervalo de tiempo con el que desea que se repita.

* La aplicación debe generar automáticamente un aviso cada vez que se cumpla el intervalo configurado.

* El usuario debe poder consultar las alertas periódicas que ha creado.

* El usuario debe poder activar y desactivar estas alertas para controlar cuándo desea recibir los avisos.

Tamaño: MEDIANO (Aunque crear una alerta es relativamente sencillo, su repetición automática requiere gestionar intervalos de tiempo y controlar que los avisos se generen correctamente mientras la alerta esté activa).

Prioridad: ALTA (Esta funcionalidad permite establecer rutinas y mantener hábitos saludables de forma constante, evitando que el usuario tenga que recordar manualmente cuándo debe realizar cada actividad).

**[COMPLETADA] 11. Como usuario supervisor, quiero vincular mi cuenta a la de un familiar dependiente para establecer un seguimiento constante de sus rutinas.**

Criterios de aceptación:
* El usuario supervisor puede enviar una solicitud de vinculación (con un código único, vía email, etc).
* El familiar dependiente debe poder aceptar/rechazar la solicitud.

Tamaño: MEDIO

Prioridad: ALTA

**[COMPLETADA] 12. Como usuario dependiente, quiero poder confirmar la toma de mi medicación tras una alarma para que quede registrada.**

**13. Como usuario supervisor, quiero visualizar un historial y una gráfica de adherencia de los últimos 14 días para comprobar si se está cumpliendo correctamente con la medicación.**

***

## Bloque D: Interfaz Visual Básica, Perfiles y Alertas

**[COMPLETADA] 14. Como usuario, quiero visualizar una pantalla de inicio clara y estática para entender rápidamente el diseño general y cómo usar la aplicación.**

Criterios de aceptación:
* El panel de inicio debe ser visual y desde él, el usuario puede acceder a todas las partes de la aplicación mediante botones directos.
* La pantalla de inicio debe ser fija. 

Tamaño: PEQUEÑO

Prioridad: MEDIA

**[COMPLETADA] 15. Como usuario, quiero registrar mi perfil con datos básicos (nombre, edad, peso y tipo de cuenta) para disponer de un registro propio en el sistema.**

Criterios de aceptación:
* Al abrir la aplicación por primera vez, el usuario debe poder ingresar sus datos básicos en un formulario.
* La información no se debe reiniciar si se cierra la aplicación.
* El usuario puede consultar y actualizar dichos datos.

Tamaño: PEQUEÑO

Prioridad: MUY ALTA

**[COMPLETADA] 16. Como usuario, quiero crear una alarma sencilla especificando la hora y una descripción para definir mis primeros recordatorios diarios.**

**[COMPLETADA] 17. Como usuario, quiero iniciar sesión de forma segura utilizando una contraseña para asegurar que mi perfil y mis datos médicos son privados y no se cruzan con los de otros pacientes.**

## Bloque E: Futuras Propuestas

**18. Como usuario, quiero poder exportar mis resúmenes de salud en un documento para presentarlos físicamente en mis consultas médicas.**

**19. Como usuario, quiero recibir logros visuales por cumplir mis hábitos durante varios días seguidos para mantenerme motivado.**

**20. Como usuario, quiero recibir correos electrónicos automáticos de aviso cuando se active una alerta de SOS en la cuenta de mi familiar.**

**21. Como usuario supervisor, quiero recibir una advertencia de seguridad si mi familiar dependiente pasa mucho tiempo sin interactuar con el sistema.**