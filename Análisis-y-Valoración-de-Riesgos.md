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

**Leyenda de Probabilidad:** (F) Frecuente, (P) Probable, (O) Ocasional, (R) Remoto, (I) Improbable.

**Leyenda de Severidad:** (Cat) Catastrófica, (Cri) Crítica, (Ser) Seria, (Men) Menor, (Ins) Insignificante.

**Niveles:** (IN) Intolerable, (H) Alto, (M) Medio, (L) Bajo, (T) Tolerable.

| ID | Riesgo Identificado | Tipo | Origen de la idea | Prob. | Severidad | Nivel |
|---|---|---|---|---|---|---|
| **R01** | **Corte de red móvil al emitir SOS.** El `fetch` falla y el servidor no recibe la alerta. | Técnico | IA / e-Health | F | Cat | **IN** |
| **R02** | **Bloqueo de SQLite.** Peticiones concurrentes compiten por escribir en la misma base de datos. | Técnico | Análisis `app.py` | P | Cri | **IN** |
| **R03** | **Fallo del comprobador de alarmas en el navegador (pestaña cerrada o suspendida)**. La alarma no suena a su hora. | Técnico | Análisis `app.py` | O | Cat | **H** |
| **R04** | **Fuga de datos médicos.** No borrar los IDs temporales y que un paciente vea otra ficha. | Técnico | IA / Código | P | Cri | **IN** |
| **R05** | **Fallo de compatibilidad web.** El CSS del botón SOS se descoloca en móviles antiguos. | Técnico | Problemas UI/UX | O | Ser | **M** |
| **R06** | **Baja de un miembro clave.** Enfermedad o abandono de un desarrollador. | Proyecto | Boehm Top 10 | O | Ser | **M** |
| **R07** | **Cambio drástico de requisitos.** El profesor exige cambios de requisitos a mitad del proyecto. | Proyecto | Entorno académico | O | Ser | **M** |
| **R08** | **Conflictos al fusionar en GitHub.** Sobreescritura de archivos al unir archivos de trabajo. | Proyecto | Experiencia equipo | P | Men | **L** |
| **R09** | **Cierre accidental del panel del supervisor.** Se dejan de escuchar los avisos entrantes. | Técnico | IA / Usabilidad | O | Cri | **H** |
| **R10** | **Lentitud extrema.** El `setInterval` de 3s colapsa si hay muchos pacientes. | Técnico | Boehm Top 10 | R | Men | **T** |
| **R11** | **Incompatibilidad de navegador.** El código JS moderno no funciona en el Safari del paciente. | Técnico | Frontend testing | O | Ser | **M** |
| **R12** | **Pérdida de datos al reiniciar.** Borrado accidental de `app_salud.db` al hacer un deploy. | Técnico | Operaciones | R | Cat | **H** |
| **R13** | **Falsos positivos del SOS.** El paciente pulsa el botón rojo sin querer al guardar el móvil. | Negocio | e-Health UX | F | Men | **M** |
| **R14** | **Subestimación del tiempo de desarrollo.** El Sprint no se termina a tiempo para la entrega. | Proyecto | Boehm Top 10 | P | Ser | **H** |
| **R15** | **Errores de zona horaria.** Las alarmas de medicinas suenan a una hora incorrecta. | Técnico | IA / Python | P | Cri | **IN** |
| **R16** | **Falta de pruebas con usuarios reales.** Se diseña una interfaz que los ancianos no entienden. | Negocio | Boehm Top 10 | P | Ser | **H** |
| **R17** | **El supervisor silencia el móvil.** Recibe la alerta visual pero no acústica y no se entera. | Negocio | e-Health UI | P | Cri | **IN** |
| **R18** | **Variables de entorno perdidas.** Subir contraseñas a GitHub por no usar el `.gitignore`. | Proyecto | Experiencia | O | Ser | **M** |
| **R19** | **Dependencias obsoletas.** Una actualización de Flask rompe la compatibilidad del código. | Técnico | Mantenimiento | R | Men | **T** |
| **R20** | **Mala calidad del código generado.** Funciones de IA que no se entienden y no se pueden depurar. | Proyecto | IA testing | O | Men | **L** |
| **R21** | **Falta de memoria RAM.** El servidor gratuito (futuro) se cuelga por las peticiones constantes. | Técnico | Boehm Top 10 | O | Ser | **M** |
| **R22** | **Diseño no adaptativo.** Tablas del panel del supervisor que se salen de la pantalla en vertical. | Técnico | UI/UX | P | Ins | **T** |
| **R23** | **Fallo de persistencia de alarmas.** Se apaga el servidor y las alarmas programadas se borran. | Técnico | Análisis BD | O | Cri | **H** |
| **R24** | **Alarmas que solo suenan con la pestaña abierta.** `comprobarAlarmas()` es un `setInterval` del navegador: si el móvil bloquea la pantalla, minimiza el navegador o se cierra la pestaña, no suena nada y el servidor no se entera (incluye R03). | Técnico | Análisis `conexion.js` | P | Cri | **IN** |
| **R25** | **Sesión caducada tratada como «sin conexión».** Si la cookie caduca, el servidor responde 401, el JS lo interpreta como fallo de red y las alarmas dejan de cargarse sin llevar al paciente al login. | Técnico | Análisis `app.py` / `conexion.js` | O | Cri | **H** |
| **R26** | **Errores de JavaScript ocultos por `catch` genéricos.** Una variable sin declarar (`inputTitulo`) se mostró como «Error de conexión» sin llegar a enviarse la petición. | Técnico | Incidente en pruebas | P | Ser | **H** |
| **R27** | **Desajuste entre modelo y base de datos.** Las columnas nuevas se añaden a mano en `models.py` y en `actualizar_columnas()`; si divergen (faltaba `dias_semana` en `Alarm`), el servidor devuelve error 500. | Técnico | Incidente en pruebas | P | Ser | **H** |
| **R28** | **Reloj del dispositivo y fechas de alarmas repetitivas.** `siguiente_fecha()` usa la `fecha_local` y `hora_local` que manda el navegador, y el servidor valida con su propio `date.today()`. Un móvil con hora o zona mal puesta salta o adelanta días. | Técnico | Análisis `app.py` / IA | P | Cri | **IN** |
| **R29** | **Borrado accidental de una alarma de medicación.** Eliminar solo pide un `confirm()` y nadie más se entera; sin alarma no hay aviso ni toma pendiente que ver. | Negocio | UX / e-Health | P | Cri | **IN** |
| **R30** | **Secretos y credenciales débiles en el código.** `SECRET_KEY` fija en `app.py`, contraseña `1234` en `seed.py`, sin límite de intentos de login ni protección CSRF explícita. | Técnico | Análisis `app.py`, `seed.py` | P | Cri | **IN** |
| **R31** | **Datos médicos en GitHub.** `app_salud.db` y la carpeta `backups/` contienen datos de salud y hashes de contraseñas; si no están en `.gitignore` se suben al repositorio. | Proyecto | Experiencia / `backup_bd.py` | O | Cri | **H** |
| **R32** | **Confirmación en bloque de tomas.** El botón «Ya lo hice» confirma todos los avisos en pantalla a la vez, incluso medicamentos que el paciente aún no ha tomado; el supervisor ve como hecha una toma que no lo está. | Negocio | Análisis `conexion.js` | P | Cri | **IN** |
| **R33** | **Duplicados de registros de toma.** Los reintentos de `registrarSonada` (hasta 10) y tener dos pestañas abiertas pueden crear `RegistroToma` repetidos, porque no hay restricción única en la BD. | Técnico | Análisis `app.py` | O | Ser | **M** |
| **R34** | **Recursos estáticos que faltan.** Sin `alarma.mp3` la alarma no suena; sin `chart.umd.min.js` fallan las gráficas de «Mi salud». | Técnico | Análisis `paciente.html` | O | Ser | **M** |
| **R35** | **Datos de salud mal introducidos o interpretados.** El peso admite de 20 a 300 kg y el IMC usa una heurística para decidir si la altura está en cm o en m. | Negocio | Análisis `app.py` | P | Men | **L** |
| **R36** | **Fuerza bruta del código de vinculación.** Un atacante prueba códigos hasta vincularse a un paciente que no es suyo. | Técnico | Análisis de la vinculación | P | Cri | **IN** |
| **R37** | **Supervisor no autorizado accede a datos de un paciente.** Falta comprobar el vínculo en algún endpoint y un supervisor ve datos de un paciente ajeno. | Técnico | Análisis `app.py` | P | Cri | **IN** |
| **R38** | **Fallo de la cámara o del escáner QR.** Sin HTTPS o con el permiso de cámara denegado no se puede escanear el código. Existe la alternativa de escribirlo a mano. | Técnico | Pruebas en móvil | O | Men | **L**|
| **R39** | **Incumplimiento del RGPD.** Los datos de salud son una categoría especial y no se tratan con las garantías necesarias. | Negocio | Normativa | P | Cri | **IN** |
| **R40** | **Accesibilidad insuficiente para personas mayores.** Tamaño de letra, contraste o botones que los mayores no pueden usar bien. | Negocio | e-Health UX | P | Ser | **H** |
| **R41** | **Pérdida de datos al migrar el esquema.** Un cambio en las tablas de la base de datos borra o daña datos existentes. | Técnico | Análisis BD | O | Cri | **H** |
| **R42** | **Tests que destruyen la base de datos real.** Al ejecutar los tests se borra o modifica `app_salud.db`. | Técnico | Incidente en pruebas | P | Cri | **IN** |

## 3. Priorización (Principio de Pareto)
Al ordenar los riesgos por nivel, aplicando la regla 80-20, hemos fijado la línea de corte en el nivel Alto. Por lo tanto, hemos filtrado esta lista para descartar los riesgos de nivel (M), (L) y (T). Es por esto que, estos últimos no se documentan en el plan; simplemente, se revisan en cada Sprint Retrospective y se documentan en caso de que cambie su probabilidad o severidad.

**Nuestro Plan RSGR documentará exclusivamente las acciones de contención para los riesgos de nivel IN y H** que suponen un peligro crítico para la salud del paciente o la viabilidad del proyecto.