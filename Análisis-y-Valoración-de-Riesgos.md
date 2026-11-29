## 1. Fuentes de Información y Metodología
Para realizar este análisis proactivo de riesgos, el equipo ha recopilado información de las siguientes fuentes:
1. **Análisis del código:** Revisión de nuestro código actual (Flask, SQLite, JavaScript, HTML/CSS).
2. **Herramientas relevantes:** Uso de la tabla de los *"Top 10 Software Risk Items"* de Barry Boehm y la taxonomía de la USAF/SEI exigida en la asignatura.
3. **Consulta a IA y Casos de Estudio e-Health:** Análisis de riesgos comunes en aplicaciones médicas móviles (latencia de red, falsos positivos, accesibilidad para la tercera edad).

En concreto, hemos clasificado cada riesgo con el uso de las herramientas comentadas (taxonomía USAF/SEI y la tabla de Boehm). En concreto, de este último, hemos cogido las siguientes ideas:
* R06 → Personnel shortfalls
* R14 → Unrealistic schedules and budgets
* R16 → Developing the wrong user interface
* R07 → Continuing stream of requirements changes
* R19 → Shortfalls in externally furnished components
* R10 y R21 → Real-time performance shortfalls

Además, la valoración de la probabilidad y severidad se estiman antes de aplicar medidas.
 
## 2. Identificación y Análisis de Riesgos (Matriz SQAS-SEI)
Se han identificado varios riesgos potenciales a lo largo de todo el ciclo de vida del proyecto. 
 
**Leyenda de Probabilidad (escala objetiva):**
* **(F) Frecuente:** > 50 % (ocurre de forma habitual en cada sprint o uso diario).
* **(P) Probable:** 25 % – 50 % (alta probabilidad de ocurrir durante el desarrollo o en producción).
* **(O) Ocasional:** 10 % – 25 % (puede ocurrir en escenarios concretos).
* **(R) Remoto:** 2 % – 10 % (poco probable, requiere condiciones específicas).
* **(I) Improbable:** < 2 % (excepcional).
 
**Leyenda de Severidad:** (Cat) Catastrófica, (Cri) Crítica, (Ser) Seria, (Men) Menor, (Ins) Insignificante.
 
**Niveles (matriz SQAS-SEI):** (IN) Intolerable, (H) Alto, (M) Medio, (L) Bajo, (T) Tolerable.
 
| ID | Riesgo Identificado | Tipo | Origen de la idea | Prob. | Severidad | Nivel |
|---|---|---|---|---|---|---|
| **R01** | **Corte de red móvil al emitir SOS.** El `fetch` falla y el servidor no recibe la alerta. | Técnico | IA / e-Health | F | Cat | **IN** |
| **R02** | **Bloqueo de SQLite.** Peticiones concurrentes compiten por escribir en la misma base de datos. | Técnico | Análisis `app.py` | P | Cri | **IN** |
| **R03** | **Fallo del comprobador de alarmas en el navegador (pestaña cerrada o suspendida)**. La alarma no suena a su hora *(agrupado con R24/R47)*. | Técnico | Análisis `app.py` | O | Cat | **IN** |
| **R04** | **Fuga de datos médicos.** No borrar los IDs temporales y que un paciente vea otra ficha *(agrupado con R37)*. | Técnico | IA / Código | P | Cri | **IN** |
| **R05** | **Fallo de compatibilidad web.** El CSS del botón SOS se descoloca en móviles antiguos. | Técnico | Problemas UI/UX | O | Ser | **M** |
| **R06** | **Baja de un miembro clave.** Enfermedad o abandono de un desarrollador. | Proyecto | Boehm Top 10 | O | Ser | **M** |
| **R07** | **Cambio drástico de requisitos.** El profesor exige cambios de requisitos a mitad del proyecto. | Proyecto | Entorno académico | O | Ser | **M** |
| **R08** | **Conflictos al fusionar en GitHub.** Sobreescritura de archivos al unir archivos de trabajo. | Proyecto | Experiencia equipo | P | Men | **M** |
| **R09** | **Cierre accidental del panel del supervisor.** Se dejan de escuchar los avisos entrantes. | Técnico | IA / Usabilidad | O | Cri | **H** |
| **R10** | **Lentitud extrema.** El `setInterval` de 3s colapsa si hay muchos pacientes. | Técnico | Boehm Top 10 | O | Ser | **M** |
| **R11** | **Incompatibilidad de navegador.** El código JS moderno no funciona en el Safari del paciente. | Técnico | Frontend testing | O | Ser | **M** |
| **R12** | **Pérdida de datos al reiniciar.** Borrado accidental de `app_salud.db` al hacer un deploy *(agrupado con R23)*. | Técnico | Operaciones | R | Cat | **H** |
| **R13** | **Falsos positivos del SOS.** El paciente pulsa el botón rojo sin querer al guardar el móvil. | Negocio | e-Health UX | F | Men | **M** |
| **R14** | **Subestimación del tiempo de desarrollo.** El Sprint no se termina a tiempo para la entrega. | Proyecto | Boehm Top 10 | P | Ser | **H** |
| **R15** | **Errores de zona horaria.** Las alarmas de medicinas suenan a una hora incorrecta *(agrupado con R28)*. | Técnico | IA / Python | P | Cri | **IN** |
| **R16** | **Falta de pruebas con usuarios reales.** Se diseña una interfaz que los ancianos no entienden. | Negocio | Boehm Top 10 | P | Ser | **H** |
| **R17** | **El supervisor silencia el móvil.** Recibe la alerta visual pero no acústica y no se entera. | Negocio | e-Health UI | P | Cri | **IN** |
| **R18** | **Variables de entorno perdidas.** Subir contraseñas a GitHub por no usar el `.gitignore` *(agrupado con R31)*. | Proyecto | Experiencia | O | Ser | **M** |
| **R19** | **Dependencias obsoletas.** Una actualización de Flask rompe la compatibilidad del código. | Técnico | Mantenimiento | R | Men | **T** |
| **R20** | **Mala calidad del código generado.** Funciones de IA que no se entienden y no se pueden depurar. | Proyecto | IA testing | O | Men | **L** |
| **R21** | **Falta de memoria RAM.** El servidor gratuito (futuro) se cuelga por las peticiones constantes. | Técnico | Boehm Top 10 | O | Ser | **M** |
| **R22** | **Diseño no adaptativo.** Tablas del panel del supervisor que se salen de la pantalla en vertical. | Técnico | UI/UX | P | Ins | **L** |
| **R23** | **Fallo de persistencia de alarmas.** Se apaga el servidor y las alarmas programadas se borran *(agrupado con R12)*. | Técnico | Análisis BD | O | Cri | **H** |
| **R24** | **Alarmas que solo suenan con la pestaña abierta.** `comprobarAlarmas()` es un `setInterval` del navegador: si el móvil bloquea la pantalla, minimiza el navegador o se cierra la pestaña, no suena nada y el servidor no se entera *(agrupado con R03/R47)*. | Técnico | Análisis `conexion.js` | P | Cri | **IN** |
| **R25** | **Sesión caducada tratada como «sin conexión».** Si la cookie caduca, el servidor responde 401, el JS lo interpreta como fallo de red y las alarmas dejan de cargarse sin llevar al paciente al login. | Técnico | Análisis `app.py` / `conexion.js` | O | Cri | **H** |
| **R26** | **Errores de JavaScript ocultos por `catch` genéricos.** Una variable sin declarar (`inputTitulo`) se mostró como «Error de conexión» sin llegar a enviarse la petición. | Técnico | Incidente en pruebas | P | Ser | **H** |
| **R27** | **Desajuste entre modelo y base de datos.** Las columnas nuevas se añaden a mano en `models.py` y en `actualizar_columnas()`; si divergen (faltaba `dias_semana` en `Alarm`), el servidor devuelve error 500. | Técnico | Incidente en pruebas | P | Ser | **H** |
| **R28** | **Reloj del dispositivo y fechas de alarmas repetitivas.** `siguiente_fecha()` usa la `fecha_local` y `hora_local` que manda el navegador, y el servidor valida con su propio `date.today()`. Un móvil con hora o zona mal puesta salta o adelanta días *(agrupado con R15)*. | Técnico | Análisis `app.py` / IA | P | Cri | **IN** |
| **R29** | **Borrado accidental de una alarma de medicación.** Eliminar solo pide un `confirm()` y nadie más se entera; sin alarma no hay aviso ni toma pendiente que ver. | Negocio | UX / e-Health | P | Cri | **IN** |
| **R30** | **Secretos y credenciales débiles en el código.** `SECRET_KEY` fija en `app.py`, contraseña `1234` en `seed.py`, sin límite de intentos de login ni protección CSRF explícita. | Técnico | Análisis `app.py`, `seed.py` | P | Cri | **IN** |
| **R31** | **Datos médicos en GitHub.** `app_salud.db` y la carpeta `backups/` contienen datos de salud y hashes de contraseñas; si no están en `.gitignore` se suben al repositorio *(agrupado con R18)*. | Proyecto | Experiencia / `backup_bd.py` | O | Cri | **H** |
| **R32** | **Confirmación en bloque de tomas.** El botón «Ya lo hice» confirma todos los avisos en pantalla a la vez, incluso medicamentos que el paciente aún no ha tomado; el supervisor ve como hecha una toma que no lo está. | Negocio | Análisis `conexion.js` | P | Cri | **IN** |
| **R33** | **Duplicados de registros de toma.** Los reintentos de `registrarSonada` (hasta 10) y tener dos pestañas abiertas pueden crear `RegistroToma` repetidos, porque no hay restricción única en la BD. | Técnico | Análisis `app.py` | O | Ser | **M** |
| **R34** | **Recursos estáticos que faltan.** Sin `alarma.mp3` la alarma no suena; sin `chart.umd.min.js` fallan las gráficas de «Mi salud». | Técnico | Análisis `paciente.html` | O | Ser | **M** |
| **R35** | **Datos de salud mal introducidos o interpretados.** El peso admite de 20 a 300 kg y el IMC usa una heurística para decidir si la altura está en cm o en m. | Negocio | Análisis `app.py` | P | Men | **M** |
| **R36** | **Fuerza bruta del código de vinculación.** Un atacante prueba códigos hasta vincularse a un paciente que no es suyo. | Técnico | Análisis de la vinculación | P | Cri | **IN** |
| **R37** | **Supervisor no autorizado accede a datos de un paciente.** Falta comprobar el vínculo en algún endpoint y un supervisor ve datos de un paciente ajeno *(agrupado con R04)*. | Técnico | Análisis `app.py` | P | Cri | **IN** |
| **R38** | **Fallo de la cámara o del escáner QR.** Sin HTTPS o con el permiso de cámara denegado no se puede escanear el código. Existe la alternativa de escribirlo a mano. | Técnico | Pruebas en móvil | O | Men | **L**|
| **R39** | **Incumplimiento del RGPD.** Los datos de salud son categoría especial (art. 9.2 RGPD) y requieren base jurídica explícita (art. 6 y 9.2), plazos de retención, ejercicio de derechos y protocolo diferenciado de notificación de brechas (AEPD 72 h vs. afectados). | Negocio | Normativa | P | Cri | **IN** |
| **R40** | **Accesibilidad insuficiente para personas mayores.** Tamaño de letra, contraste o botones que los mayores no pueden usar bien. | Negocio | e-Health UX | P | Ser | **H** |
| **R41** | **Pérdida de datos al migrar el esquema.** Un cambio en las tablas de la base de datos borra o daña datos existentes. | Técnico | Análisis BD | O | Cri | **H** |
| **R42** | **Tests que destruyen la base de datos real.** Al ejecutar los tests se borra o modifica `app_salud.db`. | Técnico | Incidente en pruebas | P | Cri | **IN** |
| **R43** | **Fallo al migrar de SQLite a PostgreSQL.** Hay SQL que solo funciona en SQLite (`DEFAULT 0`, `activa = 1`, `check_same_thread`) y las secuencias de `id` pueden quedar desajustadas: el servidor devuelve error 500 o se pierden filas al copiar los datos. | Técnico | Análisis `app.py` / BD | P | Cri | **IN** |
| **R44** | **El servidor gratuito se «duerme».** Tras un rato sin tráfico, la primera petición tarda de 30 a 60 segundos, más que los 5 segundos tras los que el SOS muestra error, y el supervisor no recibe la alerta a tiempo. | Técnico | Operaciones / IA | P | Cri | **IN** |
| **R45** | **Dependencia de servicios de terceros.** Una caída o un cambio de condiciones del hosting, de la base de datos gestionada, de Firebase o del cron externo deja la aplicación sin servidor o sin avisos push. | Proyecto | Boehm Top 10 | O | Cri | **H** |
| **R46** | **Notificaciones push que no llegan o llegan tarde.** Con el permiso de notificaciones denegado (Android 13+), el ahorro de batería del fabricante o un token no registrado, el supervisor no se entera del SOS con la aplicación cerrada. | Técnico | IA / e-Health | P | Cat | **IN** |
| **R47** | **Alarmas nativas que no suenan o se retrasan.** Sin el permiso de alarmas exactas, con el canal de notificaciones silenciado o con el ahorro de batería activo, la notificación local llega con minutos de retraso o no llega *(agrupado con R03/R24)*. | Técnico | Análisis `conexion.js` / IA | P | Cri | **IN** |
| **R48** | **Alarmas nativas mal programadas.** Python numera los días desde el lunes = 0 y Capacitor desde el domingo = 1, el sonido web y la notificación local pueden duplicarse, y hay que reprogramar las alarmas al crear, pausar, eliminar o reiniciar el móvil. | Técnico | Análisis `app.py` / `conexion.js` | P | Cri | **IN** |
| **R49** | **Datos médicos visibles en la pantalla de bloqueo.** Un aviso con detalles (por ejemplo, el medicamento olvidado) lo puede leer cualquiera que tenga el móvil a la vista. | Negocio | Normativa / e-Health UX | O | Cri | **H** |
| **R50** | **Avisos o datos para quien ya no debería recibirlos.** El token de notificaciones no se borra al cerrar sesión (móviles compartidos) o un supervisor desvinculado sigue recibiendo alertas o viendo datos. | Técnico | IA / Código | O | Cri | **H** |
| **R51** | **Avisos duplicados o repetidos.** La tarea periódica que se ejecuta cada minuto, sin control de los avisos ya enviados o con varios procesos, repite el mismo aviso y el supervisor deja de hacer caso a las notificaciones. | Técnico | Análisis `app.py` / IA | P | Ser | **H** |
| **R52** | **La tarea periódica del servidor no se ejecuta.** Si falla el cron externo o el servidor está dormido, no hay avisos de tomas sin confirmar ni de check-in no realizado y nadie se entera. | Técnico | Operaciones | O | Cri | **H** |
| **R53** | **Endpoint de la tarea periódica expuesto.** Si se filtra el `CRON_TOKEN` o no se comprueba, cualquiera puede lanzar la tarea y generar avisos falsos. | Técnico | IA / Código | O | Ser | **M** |
| **R54** | **Falsos avisos de check-in.** El paciente está de viaje, se acuesta tarde o falla la hora del servidor, y el supervisor recibe un aviso sin motivo. | Negocio | e-Health UX | P | Men | **M** |
| **R55** | **Falsa sensación de seguridad con el check-in.** El paciente pulsa «Estoy bien» por costumbre sin estarlo, o el supervisor confía en el check-in y deja de revisar las tomas y las alertas. | Negocio | e-Health UX | P | Ser | **H** |
| **R56** | **La cuenta atrás del SOS retrasa una emergencia real.** Los 3 segundos de cancelación se suman al envío, y una persona que se asusta o no puede pulsar «Cancelar» pierde tiempo. | Negocio | e-Health UX | O | Cri | **H** |
| **R57** | **Bloqueos entre paquetes de trabajo del sprint.** Si se retrasan la URL del servidor o el proyecto móvil, no se pueden probar las notificaciones ni las alarmas nativas, y varios miembros modifican `app.py`, `conexion.js` y `AndroidManifest.xml`. | Proyecto | Experiencia equipo | P | Ser | **H** |
| **R58** | **Curva de aprendizaje de tecnologías nuevas.** PostgreSQL, Alembic, Capacitor, Firebase y los service workers son nuevos para el equipo, y las tareas tardan más de lo estimado. | Proyecto | Boehm Top 10 | P | Ser | **H** |
| **R59** | **Aplicación móvil en blanco o con el SOS inutilizable.** La aplicación carga la web desplegada: si cae el servidor, falla el `WebView` o no se concede el permiso de cámara, el paciente se queda sin pantalla ni plan B. | Técnico | IA / e-Health | O | Cri | **H** |
| **R60** | **Usuarios de iPhone sin cobertura completa.** La aplicación nativa es solo para Android y la PWA no recibe las notificaciones push del plan, así que un supervisor con iPhone solo se entera de las alertas con la aplicación abierta. | Negocio | Frontend testing | P | Ser | **H** |
| **R61** | **Datos de salud alojados fuera de la UE o sin garantías.** Elegir una región o un proveedor que no cumple el RGPD (ubicación en la UE, contrato de encargado del tratamiento, bases art. 6/9.2, retención y copias) para el servidor y la base de datos en la nube. | Negocio | Normativa | O | Cri | **H** |
| **R62** | **Copias de seguridad que dejan de funcionar con PostgreSQL.** `backup_bd.py` copia el archivo SQLite: tras migrar, las copias se hacen de una base vacía o no se hacen, sin que nadie lo note. | Técnico | Operaciones / `backup_bd.py` | O | Cri | **H** |
| **R63** | **Caché de la PWA con datos antiguos.** El service worker sirve pantallas o datos de alertas y salud obsoletos y el supervisor decide con información que ya no es real. | Técnico | IA / Frontend testing | O | Cri | **H** |
| **R64** | **Lectura en voz alta no disponible en la aplicación móvil.** La síntesis de voz puede no funcionar igual en el `WebView` de todos los Android, y el paciente con problemas de visión pierde esa ayuda. | Técnico | Frontend testing / e-Health UX | O | Ser | **M** |
| **R65** | **Documentación desactualizada.** La wiki, las historias de usuario y este documento dejan de reflejar el código (por ejemplo, la numeración de los riesgos o el estado de las historias) y se pierde la trazabilidad. | Proyecto | Experiencia equipo | P | Men | **M** |
 
## 3. Priorización, consolidación y Top 10 de exposición

### 3.1 Criterio de corte (criterio sanitario, no Pareto literal)
Al tratarse de una aplicación de salud, el equipo ha decidido **no aplicar de forma literal la regla 80-20 de Pareto** (que obligaría a dejar sin plan de contingencia riesgos críticos) y fijar la línea de corte en el nivel **Alto (H)**: **nuestro Plan RSGR documenta el 100 % de los riesgos de nivel Intolerable (IN) y Alto (H)** (45 riesgos sobre 65, incluyendo los duplicados históricos para mantener trazabilidad). Los riesgos de nivel (M), (L) y (T) no se documentan en el plan; se revisan en cada Sprint Retrospective por si cambia su probabilidad o severidad.

### 3.2 Consolidación de riesgos duplicados
Para evitar dispersión manteniendo la trazabilidad de IDs, se consolidan los siguientes grupos equivalentes:
* **Ejecución de alarmas en segundo plano / móvil:** `R03` + `R24` + `R47`
* **Persistencia y pérdida de datos en BD:** `R12` + `R23`
* **Zona horaria y reloj del dispositivo:** `R15` + `R28`
* **Control de acceso y fuga de datos médicos:** `R04` + `R37`
* **Exposición de secretos/datos en GitHub:** `R18` + `R31`

### 3.3 Top 10 de mayor exposición
Dentro de los riesgos `IN` tratados, los 10 de mayor exposición por impacto clínico o legal inmediato son:
1. **R01** (Corte de red al emitir SOS — F / Cat / IN)
2. **R46** (Push de SOS que no llega o llega tarde — P / Cat / IN)
3. **R24 / R03 / R47** (Alarmas que no suenan en segundo plano o pantalla bloqueada — P / Cri / IN)
4. **R04 / R37** (Fuga o acceso no autorizado a datos médicos — P / Cri / IN)
5. **R39** (Incumplimiento del RGPD en datos de salud — P / Cri / IN)
6. **R32** (Confirmación en bloque de tomas no realizadas — P / Cri / IN)
7. **R29** (Borrado accidental de alarma de medicación — P / Cri / IN)
8. **R15 / R28** (Errores de zona horaria / reloj en alarmas — P / Cri / IN)
9. **R44** (Servidor gratuito dormido ante un SOS — P / Cri / IN)
10. **R02** (Bloqueo de SQLite en concurrencia — P / Cri / IN)