##  Bloque A: Sistema de Alertas y Conexión en Tiempo Real (Enfoque Sprint 1)

**1. Como usuario, en una situación de emergencia quiero pulsar un botón SOS en la página web para enviar una señal de auxilio inmediata al sistema.**

Criterios de aceptación:
* El botón SOS debe ser visible, de un color llamativo y accesible siempre. 
* Debe funcionar en todo momento.
* Debe enviar la geolocalización del usuario con un API.
* Hay una opción de cancelación de la alerta de SOS durante 3 segundos.

Tamaño: MEDIANO

Prioridad: MUY ALTA

**2. Como usuario supervisor, quiero ver un panel interactivo que se actualice en tiempo real para conocer el estado de las alertas de mi familiar al instante.**

Criterios de aceptación:
* El usuario supervisor debe recibir una notificación si algún familiar manda alguna alerta. 
* El usuario supervisor debe poder ver la ubicación del familiar.

Tamaño: MEDIANO

Prioridad: MUY ALTA

**3. Como usuario, quiero recibir una confirmación cuando mi señal SOS haya sido enviada correctamente para saber que mi petición de ayuda ha sido recibida.**

Criterios de aceptación:
* La aplicación debe mandar una notificación si la alerta ha sido enviada correctamente. 
* La aplicación debe mandar una notificación si la alerta ha sido recibida correctamente.

Tamaño: PEQUEÑO

Prioridad: ALTA

**4. Como usuario supervisor, quiero poder marcar una alerta como atendida para indicar que ya he gestionado la situación.**

Criterios de aceptación:
* El supervisor debe ver una opción de "Marcar como atendida" y que el estado de la alerta pase inmediatamente a ser "Atendida". 
* Se debe registrar la fecha y hora de la alerta.

Tamaño: PEQUEÑO

Prioridad: ALTA


***

## Bloque B: Motor de Tiempo y Persistencia de Datos

**5. Como usuario, quiero que la aplicación guarde toda mi información y configuración para no perder mis datos si el programa se reinicia.**

Criterios de aceptación:
* Si se cierra la aplicación, no se deben perder los datos.
* Se debe poder modificar la información personal por si hubiera algún cambio.

Tamaño: MEDIANO

Prioridad: MUY ALTA

**6. Como usuario, quiero que el sistema mande una alerta a la hora programada de la alarma para que me avise en el momento exacto.**

Criterios de aceptación:
* La alarma debería debería sonar aunque la aplicación estuviera cerrada, deberá solicitar permisos al dispositivo .
* Debe ser una alarma vistosa y sonora.

Tamaño: GRANDE

Prioridad: MEDIA

**7. Como usuario, quiero poder activar y desactivar mis alarmas para decidir cuándo quiero recibir sus avisos.**

Criterios de aceptación:
* Cada alarma tiene un interruptor que indica si está activa o inactiva.
* El estado de la alarma se mantiene aunque se cierre la aplicación.

Tamaño: MEDIO

Prioridad: MEDIA

**8. Como usuario, quiero poder consultar mis alarmas programadas para saber qué avisos tengo pendientes y a qué hora se producirán.**

Criterios de aceptación:
* La aplicación tiene un apartado de alarmas en la que aparece un listado de las alarmas del usuario.
* En ese apartado, también se debe poder activar/desactivar las alarmas como se indica en la historia de usuario anterior.

Tamaño: MEDIO

Prioridad: MEDIA


***

## Bloque C: Métricas de Salud y Enlaces Familiares

**9. Como usuario, quiero registrar métricas diarias (como mi peso, horas de sueño y estado de ánimo) para generar estadísticas básicas sobre mi evolución.**

Criterios de aceptación:
* Hay un apartado de registros de métricas diarias al que el usuario puede acceder con facilidad, pudiendo modificarlo a lo largo del día.
* Las estadísticas generadas deben ser visuales.
* Debe saltar una notificación para que el usuario recuerde registrar dichas métricas.

Tamaño: MEDIO

Prioridad: MEDIA

10. Como usuario que teletrabaja, quiero configurar alertas que se repitan solas (como recordar beber agua cada 2 horas) para recibir avisos periódicos.
                       (ES UNA HISTORIA DE USUARIO PARECIDA A LA DE LAS ALARMAS)


**11. Como usuario supervisor, quiero vincular mi cuenta a la de un familiar dependiente para establecer un seguimiento constante de sus rutinas.**

Criterios de aceptación:
* El usuario supervisor puede enviar una solicitud de vinculación (con un código único, vía email, etc).
* El familiar dependiente debe poder aceptar/rechazar la solicitud.

Tamaño: MEDIO

Prioridad: ALTA


***

## Bloque D: Interfaz Visual Básica, Perfiles y Alertas

**12. Como usuario, quiero visualizar una pantalla de inicio clara y estática para entender rápidamente el diseño general y cómo usar la aplicación.**

Criterios de aceptación:
* El panel de inicio debe ser visual y desde él, el usuario puede acceder a todas las partes de la aplicación mediante botones directos.
* La pantalla de inicio debe ser fija. 

Tamaño: PEQUEÑO

Prioridad: MEDIA

**13. Como usuario, quiero registrar mi perfil con datos básicos (nombre, edad, peso y tipo de cuenta) para disponer de un registro propio en el sistema.**

Criterios de aceptación:
* Al abrir la aplicación por primera vez, el usuario debe poder ingresar sus datos básicos en un formulario.
* La información no se debe reiniciar si se cierra la aplicación.
* El usuario puede consultar y actualizar dichos datos.

Tamaño: PEQUEÑO

Prioridad: MUY ALTA

12. Como usuario, quiero visualizar una pantalla de inicio clara y estática para entender rápidamente el diseño general y cómo usar la aplicación.

14. Como usuario, quiero crear una alarma sencilla especificando la hora y una descripción para definir mis primeros recordatorios diarios.

15. Como usuario, quiero poder añadir varias de estas alertas a mi perfil para poder organizar toda mi rutina.


## Bloque E: Futuras Propuestas

16. Como usuario, quiero poder exportar mis resúmenes de salud en un documento para presentarlos físicamente en mis consultas médicas.

17. Como usuario, quiero recibir logros visuales por cumplir mis hábitos durante varios días seguidos para mantenerme motivado.

18. Como usuario, quiero recibir correos electrónicos automáticos de aviso cuando se active una alerta de SOS en la cuenta de mi familiar.

19. Como usuario supervisor, quiero recibir una advertencia de seguridad si mi familiar dependiente pasa mucho tiempo sin interactuar con el sistema.