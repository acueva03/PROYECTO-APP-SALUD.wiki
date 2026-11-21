## 1. Sprint Planning

**Objetivos del sprint (Sprint Goal):**
Propósito principal: Convertir la aplicación en un producto utilizable por usuarios reales: que cualquier persona pueda crear su cuenta de forma segura, que el supervisor pueda vincularse con sus pacientes desde la propia aplicación y supervisar a varios a la vez, y que la pantalla del paciente sea accesible para personas mayores. Además, se busca cerrar los riesgos pendientes del Plan RSGR, ampliar las funcionalidades de salud y reforzar la calidad del código mediante pruebas aisladas de la base de datos real e infraestructura de calidad.

Las modificaciones se basan en los puntos a mejorar y en los objetivos para el siguiente sprint definidos en la Review del Sprint 2, y en el análisis del código realizado al inicio del Sprint 3.

**Roles Scrum:** los definidos en el README del repositorio.

**Entradas:** Product Backlog, Incremento del Sprint 2, puntos a mejorar y objetivos de su Review, acciones de su Retrospectiva y análisis del código hecho al inicio del sprint.

**¿Qué se puede hacer en este sprint?** El equipo seleccionó estas historias:

| ID | Historia | Tamaño | Prioridad |
|---|---|---|---|
| 11 | Vincular supervisor con familiar dependiente | Mediano | Alta |
| 20 | Código seguro o QR de un solo uso | Mediano | Muy alta |
| 42 | Desvincular a un supervisor | Pequeño | Alta |
| 22 | Supervisor con varios pacientes por pestañas | Grande | Media |
| 21 | Supervisor ve la salud en solo lectura | Mediano | Alta |
| 13 | Historial y gráfica de adherencia (14 días) | Grande | Alta |
| 23 | Accesibilidad: voz, alto contraste y tamaño de letra | Grande | Muy alta |
| 19 | Aviso de reloj desajustado | Pequeño | Alta |
| 28 | Días de repetición correctos de las alarmas | Mediano | Alta |
| 41 | Editar la ficha médica en una pantalla específica | Pequeño | Media |

Además: cierre de los riesgos del Plan RSGR (3.12 a 3.20) y aislamiento de las pruebas e infraestructura de calidad.

**Capacidad y reparto:** el trabajo se organizó en cinco bloques de carga similar, con tareas de un máximo de 2 días (riesgo 3.6).

| Bloque | Contenido | 
|---|---|
| 1 | Accesibilidad y riesgos de la pantalla del paciente (3.12, 3.14, 3.16, 3.18) |
| 2 | Cuentas seguras, código/QR de vinculación y riesgos 3.15 y 3.17 |
| 3 | Supervisor con varios pacientes (backend + interfaz) |
| 4 | Gráficos del supervisor, funcionalidades nuevas y riesgo 3.13 |
| 5 | Pruebas, infraestructura de calidad y revisión del documento de riesgos |

**¿Cómo se hará el trabajo?** Primero el aislamiento de las pruebas de la base de datos real y el helper de permisos. Después, los bloques 1, 2 y 3 en paralelo y el bloque 4 cuando exista el helper. Al final, integración de pruebas, sesión con usuarios mayores y actualización de riesgos. Hubo una reunión corta inicial para acordar el esquema nuevo de la base de datos, y cada integrante escribe al menos 3 pruebas por funcionalidad que programa.

**Mejoras de proceso incluidas (Retrospectiva del Sprint 2):** pruebas a la vez que cada funcionalidad, Wiki actualizada al cambiar el código y aviso en el Daily antes de tocar un archivo compartido.

**Definición de "Terminado":** versión 3 de la [Definición de Terminado](Definicion-de-Terminado).

## 2. Trabajo realizado y logros del Sprint

### A. Reorganización del código y aislamiento de las pruebas

* **Helper de permisos reutilizable.** Se ha creado `paciente_supervisado_o_403(paciente_id)`, que comprueba que el paciente pertenece al supervisor que lo pide. Todos los endpoints que acceden a datos de un paciente lo utilizan.
* **Pruebas aisladas de la base de datos real.** Se detectó que los tests podían ejecutarse sobre `app_salud.db` y borrar datos reales (`db.drop_all()` en `tearDown`). Ahora la configuración de la base de datos se decide al crear la aplicación (`create_app`/variable de entorno), de modo que los tests usan una base de datos en memoria.

### B. Cuentas seguras y vinculación supervisor-paciente

* **Registro de usuarios.** Ruta `/registro` con elección de rol (paciente o supervisor), nombre de usuario o email único, política mínima de contraseña y validación de los datos. El login busca ahora por ese campo único, de modo que dos usuarios con el mismo nombre ya no se mezclan.
* **Vinculación mediante código y QR.** Crear una cuenta de supervisor no da acceso a ningún dato: el acceso solo existe mediante un vínculo autorizado por el paciente.
  * El paciente genera un código de 8 caracteres sin caracteres ambiguos, de un solo uso y con caducidad de 10 minutos. En la base de datos solo se guarda su hash.
  * El código se muestra en letra grande y como QR que contiene la URL de vinculación.
  * El supervisor lo canjea escribiéndolo o escaneando el QR.
  * Los intentos fallidos están limitados.
* **Consentimiento y revocación.** El paciente puede ver qué supervisores tiene y quitarlos, y el supervisor puede desvincularse de un paciente. Se guarda un historial de vínculos con fecha y acción, al tratarse de datos de salud.
* **Seguridad de sesión.** La clave secreta (`SECRET_KEY`) se lee de una variable de entorno y `.env` se ha añadido al `.gitignore`. Las cookies usan `SameSite=Lax`, se bloquea el acceso tras varios intentos fallidos de login y la sesión dura 30 días. Cuando la sesión caduca se muestra el aviso "Tu sesión ha caducado" en lugar de "sin conexión".

### C. Supervisor con varios pacientes

* **Backend multipaciente.** Nuevo endpoint con la lista de pacientes del supervisor (id, nombre, estado, tomas pendientes y SOS activo) y endpoints por paciente. `/api/mis-alertas` y `/api/mis-tomas-supervisadas` devuelven ahora el identificador del paciente además de su nombre, y el panel ya no usa solo el primer dependiente.
* **Nueva interfaz del supervisor.** Pestaña de resumen con una tarjeta por paciente y vista individual con subpestañas (Alertas, Medicación, Salud y Ficha médica).
* **Alertas y sonido para todos los pacientes.** El banner y la alarma suenan si cualquier paciente tiene un SOS activo. Cada alerta muestra el nombre del paciente y un botón para ir a su pestaña, de forma que con varios SOS simultáneos no se pierde ningún aviso.

### D. Accesibilidad y pantalla del paciente

* **Panel "Ajustes de visualización".** El paciente puede cambiar el tamaño de letra (A− / A / A+), activar el modo de alto contraste y el modo oscuro, y reducir las animaciones mediante un interruptor propio. Los ajustes se guardan en el navegador y en el usuario, para que viajen entre dispositivos.
* **Voz y lectores de pantalla.** Las alarmas se leen en voz alta (por ejemplo, "Es hora de tomar Paracetamol 500 mg"). Se han añadido `aria-live`, gestión del foco al abrir el aviso, etiquetas en los campos y estados que no dependen solo del color (icono y texto).
* **Elementos táctiles y SOS accidental.** Los botones pequeños tienen un tamaño mínimo de 44×44 px y el SOS incorpora una cuenta atrás con opción de cancelar, sin retrasar el envío si nadie cancela.

### E. Gráficos y funcionalidades nuevas

* **Gráficas para el supervisor:** El código de las gráficas se ha movido a un archivo compartido (`graficos.js`) usado por las dos pantallas. El supervisor tiene una pestaña "Salud" por paciente con el peso y la adherencia a la medicación, en modo solo lectura (no puede modificar el peso).
* **Edición de ficha médica:** Se ha habilitado la posibilidad para el paciente de modificar sus datos médicos con un botón que lleva a una pantalla de edición que se encuentra debajo de los mismos.

### F. Gestión de riesgos

* **Riesgos del Plan RSGR cerrados en el código:**
  * 3.12: bloqueo de pantalla (Wake Lock) y aviso para mantenerla abierta con el volumen subido.
  * 3.13: hora del servidor fijada en `Europe/Madrid`, rechazo de fechas con más de un día de diferencia y aviso si el reloj del móvil difiere más de 5 minutos.
  * 3.14: diálogo propio con botones grandes, nombre y dosis en lugar de `confirm()`, y borrado lógico de alarmas.
  * 3.15: clave secreta en variable de entorno, cookies más seguras y límite de intentos de login.
  * 3.16: un aviso por cada toma, con "Ya lo hice", "Posponer" y "Deshacer" durante 1 minuto.
  * 3.17: sesión permanente y aviso de sesión caducada.
  * 3.18: SOS extraído a `sos.js`, captura global de errores con aviso visible y eliminación de los `catch {}` vacíos.
* **Control de la base de datos y del repositorio.** Comprobación del esquema al arrancar (3.19) y `.gitignore` con `*.db`, `backups/` y `.env` (3.20).
* **Revisión del documento de riesgos.** Se ha actualizado el estado de cada riesgo y se ha corregido el riesgo 3.5.3 (purgar la base de datos contradecía la protección de datos de los pacientes; ahora se aísla el sistema, se restaura la copia y se notifica). Se han añadido riesgos nuevos: fuerza bruta del código de vinculación, supervisor no autorizado, uso de cámara/QR, RGPD, accesibilidad, pérdida de datos al migrar y tests que destruyen la base de datos.

### G. Pruebas e infraestructura de calidad

* **Pruebas a la vez que cada funcionalidad.** Cada integrante ha escrito, como mínimo, 3 pruebas por cada funcionalidad que ha programado (acción de mejora del Sprint 2).
* **Nuevas pruebas.** Permisos al atender alertas, acceso a alarmas ajenas (403), `/api/mi-salud`, historial de tomas, tomas pendientes, cálculo de fechas de repetición (fin de semana, domingo a lunes y cambio de hora de octubre), SOS duplicado, validación de hora y fecha límite, dos alarmas a la misma hora y vinculación con códigos (caducidad, un solo uso, intentos).
* **Integración continua.** Flujo de GitHub Actions que ejecuta las pruebas con cobertura, y ESLint con la regla `no-undef` para detectar variables no definidas en JavaScript.
* **Guía de pruebas manuales.** Checklist de aceptación para ejecutar antes de cada entrega.

### H. Documentación del proyecto

* **Wiki actualizada.** Se ha actualizado el análisis de riesgos y el Plan RSGR con el nuevo estado de cada riesgo.
* **Historias de usuario.** Se han añadido las historias de los nuevos objetivos del sprint con tareas de un tamaño máximo de 2 días, tal como establece el riesgo 3.6.

### I. Incremento del sprint

El incremento añade al producto del Sprint 2: registro de usuarios y vinculación supervisor-paciente por código/QR desde la aplicación, panel del supervisor con varios pacientes y gráficas de salud, pantalla del paciente accesible, edición de la ficha médica, cierre de los riesgos principales del Plan RSGR y una base de calidad con pruebas aisladas, integración continua y guía de pruebas manuales. Es utilizable y se puede demostrar al cliente.

## 3. Retrospectiva

**Cómo hemos trabajado.** En este Sprint dividimos el trabajo en cinco bloques con responsables claros (accesibilidad, cuentas y vinculación, supervisor con varios pacientes, gráficos y funcionalidades nuevas, y pruebas y calidad). Cada persona escribió los tests de lo que programaba y el resto revisó los cambios. Al inicio acordamos el esquema nuevo de la base de datos en una reunión corta y se hizo primero la reorganización del código y el aislamiento de las pruebas, para que los demás pudieran trabajar en paralelo.

**Qué ha funcionado bien.**

* **Reparto equilibrado del trabajo.** Dividir el sprint en cinco bloques de carga similar evitó que alguien se quedara sin tareas o sobrecargado.
* **Tests junto a cada funcionalidad.** Cumplimos la acción de mejora del Sprint 2: las pruebas se escribieron a la vez que el código, y esto permitió detectar fallos antes de integrar.
* **Revisión del código existente.** Analizar el código al inicio del sprint permitió detectar problemas importantes (como que los tests podían borrar la base de datos real) antes de que causaran daños.
* **Riesgos conectados con el código.** Casi todas las medidas del Plan RSGR pendientes se implementaron durante el sprint.
* **Daily Scrum.** Seguimos usándolo para coordinar los avances y avisar de los archivos compartidos.

**Qué problemas hemos tenido.**

* **Ramas nuevas en lugar de trabajar en `main`.** En este Sprint algunos integrantes crearon ramas nuevas en vez de trabajar directamente sobre `main`, que es como habíamos acordado trabajar. Esto provocó que hubiera versiones distintas del código, conflictos al unir los cambios y algún fallo de integración que hubo que corregir a última hora.
* **Dependencias entre bloques.** Algunas partes (como la vista del supervisor por paciente) no podían avanzar del todo hasta que estuviera terminado el helper de permisos, lo que obligó a hacer primero el frontend y conectar el backend después.
* **Cambios de esquema de la base de datos.** Al añadir columnas y modelos nuevos (usuario único, códigos de vinculación, borrado lógico, ajustes de accesibilidad) hubo que coordinar bien las migraciones para no perder datos.

**Acciones de mejora para el Sprint 4.**

1. No crear ramas nuevas: todos trabajamos directamente en `main`.
2. Integrar los cambios en `main` con frecuencia, en pasos pequeños, para evitar versiones distintas del código durante días.
3. Ejecutar los tests y la integración continua antes de subir cualquier cambio.
4. Trabajar de manera eficiente (tema a tratar en la planificación del siguiente sprint), para que nadie se quede bloqueado esperando a otra persona.

## 4. Review

**Asistentes:** Equipo Scrum y cliente.

**Demostración:** registro y vinculación por código/QR, supervisión de varios pacientes con alertas simultáneas, ajustes de accesibilidad y gráficas de salud en el panel del supervisor.

**Historias terminadas:** 11, 13, 19, 20, 21, 22, 23, 28, 41 y 42.

**Product Backlog revisado, pendientes para el Sprint Planning del Sprint 4:** 34, 36, 38, 39, 33, 35, 37, 40

**Qué ha ido bien**

* **Los usuarios se registran y se vinculan desde la aplicación.** Ya no hacen falta datos de prueba (`seed.py`): cada persona crea su cuenta y el paciente decide quién puede supervisarlo mediante un código o un QR de un solo uso. Además, aunque se cierre la aplicación los datos quedan registrados.
* **El supervisor puede atender a varios pacientes.** El panel muestra un resumen por paciente y una vista detallada con alertas, medicación, salud y ficha médica, y ninguna alerta se pierde aunque haya varios SOS a la vez.
* **La aplicación es más accesible y mejor organizada.** Letra ajustable, alto contraste, modo oscuro, lectura en voz alta de las alarmas, botones táctiles más grandes y protección frente a SOS accidentales. Además, se ha modificado la vista previa de la aplicación para que esté mejor organizada.
* **Aplicación más segura y fiable.** Clave secreta fuera del código, límite de intentos, sesiones de 30 días con aviso al caducar, borrado lógico de alarmas y pruebas que ya no ponen en riesgo la base de datos real.
* **El supervisor puede consultar la evolución de salud de sus pacientes** (peso y adherencia a la medicación) en modo solo lectura.
* **Mayor control de calidad.** Hay integración continua con pruebas y ESLint, una guía de pruebas manuales y un documento de riesgos actualizado y revisado.

**Qué hay que mejorar**

* **Las alarmas siguen sonando solo con la página del paciente abierta.** Tenemos que implementar notificaciones push.
* **El panel sigue consultando al servidor cada 3 segundos** en lugar de recibir los avisos en tiempo real.
* **Algunas funcionalidades pendientes de la lista acordada** se han dejado para el próximo sprint.
* **La cámara para escanear el QR exige HTTPS o `localhost`,** por lo que habrá que tenerlo en cuenta en un despliegue real.

**Objetivos para el siguiente sprint**

* Implementar avisos en tiempo real y notificaciones.
* Añadir el aviso al supervisor si el SOS no se atiende.
* Completar las funcionalidades de salud pendientes.
* Preparar el despliegue (HTTPS, variables de entorno y migraciones de la base de datos).