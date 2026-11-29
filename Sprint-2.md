## 1. Sprint Planning

**Objetivos del sprint (Sprint Goal):**
Propósito principal: Corregir los errores detectados en el Sprint 1 y añadir las funcionalidades que dan sentido a la aplicación: un sistema de inicio de sesión para que cada usuario acceda solo a su información y esta se guarde de forma persistente. Además, se busca terminar por completo la funcionalidad base de las alarmas, reforzar la fiabilidad del sistema mediante gestión de riesgos y pruebas, y mejorar la documentación de la Wiki, principalmente las historias de usuario que guían el desarrollo.

Las modificaciones se basan en los comentarios de mejora recibidos al exponer el Sprint 1 y en los puntos a mejorar de su Review.

**Roles Scrum:** los definidos en el README del repositorio.

**Entradas:** Product Backlog, Incremento del Sprint 1, comentarios del cliente al exponerlo, puntos a mejorar de su Review y acciones de su Retrospectiva.

**¿Qué se puede hacer en este sprint?** El equipo seleccionó estas historias:

| ID | Historia | Tamaño | Prioridad |
|---|---|---|---|
| 22 | Inicio de sesión seguro | Grande | Muy alta |
| 25 | Solo supervisores vinculados atienden alertas | Pequeño | Muy alta |
| 26 | Nadie más modifica mis alarmas | Pequeño | Alta |
| 21 | Crear alarma sencilla | Pequeño | Muy alta |
| 6 | Alarma a la hora programada | Grande | Muy alta |
| 7 | Activar y desactivar alarmas | Mediano | Media |
| 8 | Consultar alarmas programadas | Pequeño | Media |
| 12 | Alarmas repetitivas | Mediano | Alta |
| 27 | Validación de hora, fecha y descripción | Pequeño | Media |
| 14 | Confirmar la toma de medicación | Mediano | Muy alta |
| 29 | Ver tomas sin confirmar de las últimas 6 h | Pequeño | Alta |
| 30 | Supervisor: tomas sin confirmar de 24 h | Pequeño | Alta |
| 31 | Consultar mis datos de salud | Pequeño | Media |
| 32 | Registro de mis tomas | Pequeño | Media |
| 11 | Registrar peso con gráfica (parte del paciente) | Mediano | Media |
| 19 | Pantalla de inicio clara | Pequeño | Media |
| 9 | Copias de seguridad | Pequeño | Alta |

Además: gestión de riesgos (Plan RSGR), pruebas unitarias y mejora de la documentación de la Wiki (historias con INVEST, Reviews y Retrospectivas).

**¿Cómo se hará el trabajo?** Todos participan en todas las partes y el resto revisa los cambios. El trabajo de riesgos se reparte entre varios integrantes (identificación, análisis y plan de acción) y se conecta con el código.

**Mejoras de proceso incluidas (Retrospectiva del Sprint 1):** mantener el Daily Scrum para comentar avances y riesgos, y revisión cruzada de los cambios.

**Definición de "Terminado":** versión 2 de la [Definición de Terminado](Definición-de-Terminado).

## 2. Trabajo realizado y logros del Sprint

### A. Finalización del sistema de alarmas

Se ha completado el sistema de alarmas, tanto la parte visual como su funcionamiento:

* **Interfaz de alarmas del usuario.** El paciente puede crear y consultar sus alarmas desde su pantalla (`paciente.html`, `conexion.js`) con un formulario sencillo y campos grandes. Puede indicar título, dosis (opcional), fecha y hora.
* **Repetición flexible.** Una alarma puede sonar una sola vez, todos los días, de lunes a viernes, en fin de semana o en los días de la semana que el usuario elija.
* **Avisos sonoros y visuales.** A la hora programada se muestra un aviso destacado con sonido y vibración. El paciente puede pulsar "Ya lo hice" o "Posponer 10 minutos".
* **Gestión de alarmas.** Se pueden desactivar, reactivar y eliminar alarmas (con confirmación antes de eliminar), y se separan las activas de las que ya sonaron o están desactivadas.
* **Registro de tomas.** Cada vez que suena una alarma se crea un registro de toma que pasa de "pendiente" a "confirmada" cuando el paciente lo confirma. Si una alarma se pierde (por ejemplo, la página estaba cerrada), al volver a abrirla se avisa de que era una toma pendiente.
* **Recordatorios sin confirmar en el panel del supervisor.** El supervisor ve las tomas que el paciente no ha confirmado y se resaltan en rojo cuando llevan 15 minutos o más sin confirmarse.
* **Persistencia.** Las alarmas y sus registros se guardan en la base de datos, de modo que se conservan aunque se cierre la aplicación.

### B. Sistema de inicio de sesión

* **Login de usuarios.** Los usuarios acceden mediante nombre y contraseña (`login.html`, ruta `/login`). Tras iniciar sesión, cada rol (paciente o supervisor) es redirigido a su pantalla, y existe la opción de cerrar sesión.
* **Contraseñas cifradas.** Las contraseñas no se guardan en texto plano.
* **Eliminación de los usuarios fijos.** Se han eliminado `USER_ID` y `SUPERVISOR_ID` del código. Ahora el usuario se obtiene de la sesión del servidor, no del navegador.
* **Control de acceso por rol y propietario.** Cada ruta de la API comprueba que hay sesión (401) y que el recurso pertenece al usuario que lo pide (403). Un paciente no puede acceder a las alarmas de otro y un supervisor solo atiende alertas de sus dependientes.
* **Panel del supervisor con datos reales.** El panel muestra el nombre y la edad del paciente vinculado desde la base de datos y consulta las alertas y las tomas pendientes de sus dependientes.

### C. Apartado "Mi salud"

* **Datos del paciente.** El paciente consulta su edad, peso, altura, IMC y su ficha médica.
* **Evolución del peso.** Puede registrar su peso (validado entre 20 y 300 kg y sin fechas futuras) y verlo en una gráfica.
* **Seguimiento de la medicación.** Se muestra una gráfica con el porcentaje de tomas confirmadas en los últimos 14 días y un historial de tomas.

### D. Gestión de riesgos y pruebas

* **Gestión de riesgos.** Se ha seguido con la gestión de riesgos iniciada en el sprint 1. En la Wiki se ha documentado el análisis de nuevos riegos que han surgido con las nuevas funcionalidades, además de tratar aquellos Intolerables y Altos.
* **Riesgos ya resueltos en el código.** Entre otros: tiempo máximo y aviso "LLAME AL 112" si falla el envío del SOS, sonido de alerta en el panel del supervisor, aviso al cerrar el panel por error, control de acceso por usuario y copias de seguridad de la base de datos (`backup_bd.py`).
* **Pruebas unitarias.** Se ha creado `test_app.py` con 6 pruebas diseñadas para intentar que el código falle: cifrado de contraseñas, seguridad del SOS, validación de alarmas (hora y fecha inválidas), control de roles, validación del peso y ciclo completo de una alarma (sonada y confirmada).
* **Detección y corrección de errores.** A partir de las pruebas se han identificado y corregido errores, mejorando la estabilidad y fiabilidad de la aplicación.

### E. Documentación del proyecto

* **Actualización de las historias de usuario.** Se ha modificado la Wiki para completar las historias de usuario según los comentarios recibidos tras el Sprint 1. Se han revisado con el criterio INVEST y se han justificado su tamaño y su prioridad.
* **Mejora de las Reviews.** Se han reescrito las Reviews de los Sprints anteriores para que se centren en la reflexión sobre los avances del producto.
* **Mejora de las Retrospectivas.** Se han revisado las Retrospectivas anteriores para analizar mejor la organización del equipo, los problemas encontrados y las acciones de mejora.

### F. Incremento del sprint

El incremento añade a la aplicación del Sprint 1: usuarios reales con inicio de sesión y permisos por rol, sistema de alarmas completo con registro de tomas, panel del supervisor con datos reales, apartado "Mi salud" y un primer conjunto de pruebas automáticas. Es utilizable y se puede demostrar al cliente.

## 3. Retrospectiva

**Cómo hemos trabajado.** En el Sprint 1 corregimos la organización dividiendo el trabajo de forma más centralizada. En este Sprint hemos mantenido ese modelo, en el que cada integrante avanza en todos los aspectos del proyecto y el resto revisa sus cambios. Los comentarios recibidos al exponer el Sprint 1 nos sirvieron como guía para priorizar: dedicamos una parte importante del tiempo a corregir y documentar mejor, además de desarrollar funcionalidades nuevas.

**Qué ha funcionado bien.**

* **Daily Scrum.** Seguimos usándolo para comentar los avances y los errores o riesgos nuevos. Ha sido útil para saber en qué punto está cada parte del proyecto antes de que otra persona la revise.
* **Gestión de riesgos como actividad propia.** Repartimos el trabajo de riesgos entre varios integrantes (identificación, análisis y plan de acción) y lo conectamos con el código. Varias de las medidas del Plan RSGR se implementaron durante el propio Sprint.
* **Pruebas.** Empezamos a pensar las pruebas para que el código falle y no solo para comprobar que funciona, lo que nos hizo detectar errores.

**Qué problemas hemos tenido.**

* **Trabajo sin ramas.** Al trabajar todos sobre el mismo código sin ramas, hay riesgo de pisar los cambios de otro compañero (riesgo R08 del análisis). Para evitarlo, hemos tenido que coordinarnos en el Daily Scrum.
* **Pruebas tardías.** Las pruebas unitarias se han empezado a hacer en un momento del proyecto en el que muchas funciones ya estaban terminadas.

**Acciones de mejora para el Sprint 3.**

1. Escribir las pruebas a la vez que cada funcionalidad.
2. Actualizar la Wiki en cuanto se cambie el código relacionado.
3. Acordar una norma simple para evitar pisarnos al subir cambios (avisar en el Daily antes de tocar un archivo compartido).

## 4. Review

**Asistentes:** Equipo Scrum y cliente.

**Demostración:** inicio de sesión por rol, ciclo completo de una alarma (crear, sonar, confirmar o posponer), tomas sin confirmar en el panel del supervisor y gráficas de "Mi salud".

**Historias terminadas:** 5, 6, 7, 8, 9, 11, 12, 14, 19, 21, 22, 25, 26, 27, 29, 30, 31 y 32.

**No terminadas, vuelven al Product Backlog:** registro y vinculación desde la app (13), registro diario de sueño y ánimo (34) y notificaciones con la pantalla bloqueada (38). También quedan avisos en tiempo real, actividad reciente real y seguridad de despliegue.

**Product Backlog revisado:** el Product Owner las prioriza para el Sprint Planning del Sprint 3.

**Qué ha ido bien**

* **Ya hay un producto con usuarios reales.** Cada persona inicia sesión con sus credenciales y solo ve y modifica su propia información. Se ha resuelto el principal punto a mejorar del Sprint 1: los usuarios fijados en el código.
* **El sistema de alarmas está completo.** El paciente crea alarmas con dosis y repetición, le suenan, las confirma o pospone, y el supervisor puede ver las que no ha confirmado. Es la funcionalidad más útil para el cliente.
* **El panel del supervisor ya usa datos de la base de datos.** El nombre y la edad del paciente, las alertas SOS y los recordatorios pendientes provienen del servidor, no de texto fijo.
* **Aplicación más fiable y segura.** Si el aviso SOS no llega, el paciente ve un mensaje que le indica que llame al 112. Los errores de base de datos no la dejan bloqueada, las contraseñas están cifradas y se pueden restaurar copias de seguridad.
* **El producto es más completo.** Con "Mi salud", el paciente puede seguir su peso y su adherencia a la medicación.
* **Hay pruebas automáticas** que comprueban los casos más críticos de seguridad y validación.

**Qué hay que mejorar**

* **El panel sigue consultando al servidor cada 3 segundos** en lugar de recibir los avisos en tiempo real.
* **Las alarmas solo suenan con la página del paciente abierta.** Se comprueban desde el navegador. Si la pestaña está cerrada, el aviso aparece al volver a abrirla como "pendiente". Habría que estudiar notificaciones del móvil o del sistema.
* **El sonido necesita un clic previo.** Los navegadores bloquean el audio hasta que el usuario interactúa con la página, por lo que se ha añadido un botón para activarlo, pero un usuario podría olvidarlo.
* **La sección "Actividad reciente" del supervisor sigue siendo texto estático.**
* **No hay registro diario de sueño y estado de ánimo**, un objetivo que no se ha abordado aun. El modelo de datos existe, pero falta la interfaz.
* **No hay registro de usuarios ni vinculación desde la aplicación.** Los usuarios y la relación supervisor-paciente se crean con datos de prueba (`seed.py`).
* **Seguridad pendiente.** La clave secreta de sesión está escrita en el código y debería leerse de una variable de entorno antes de un despliegue real.

**Objetivos para el siguiente sprint**

* Implementar avisos en tiempo real.
* Alimentar la "Actividad reciente" con datos reales (SOS, tomas confirmadas, alarmas).
* Registro diario de métricas de salud (sueño y estado de ánimo).
* Registro de usuarios y vinculación supervisor-paciente desde la aplicación.
* Mover la clave secreta a una variable de entorno y aislar las pruebas de la base de datos real.