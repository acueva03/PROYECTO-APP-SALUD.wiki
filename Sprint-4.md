> **Estado del Sprint:** **En curso.** Todo el contenido recogido en esta página corresponde al **Sprint Planning (planificado / en curso)**. Ninguna historia ni funcionalidad se considera **entregada** hasta superar la Definición de Terminado y la Sprint Review al cierre del sprint.

## 1. Sprint Planning

**Objetivos del sprint (Sprint Goal):**
Propósito principal: Implementar una base de datos universal en la nube para que el sistema no dependa del ordenador de cada persona y esté disponible en internet. Además, se busca dotar a la aplicación de identidad visual (nombre y logo), crear la aplicación móvil instalable en Android con Capacitor (incluyendo una PWA como alternativa), incorporar notificaciones push y locales para avisos en segundo plano, e implementar una funcionalidad proactiva de "Check-in diario" para los pacientes. 

Las modificaciones se basan en los puntos a mejorar del Sprint 3 (dependencia del navegador abierto para alarmas y uso de la aplicación en red local) y en la necesidad de estructurar el desarrollo mediante historias de usuario bajo el criterio INVEST.

**Roles Scrum:** los definidos en el README del repositorio.

**Entradas:** Product Backlog, Incremento del Sprint 3, puntos a mejorar de su Review, acciones de su Retrospectiva y las nuevas prioridades de despliegue y notificaciones.

**¿Qué se puede hacer en este sprint?** El equipo seleccionó estas historias, reformuladas con el criterio INVEST:

| ID | Historia | Tamaño | Prioridad |
|---|---|---|---|
| 43 | Como supervisor, quiero vincularme con mi familiar desde mi propio móvil, para no depender de estar delante del mismo ordenador. | Mediano | Alta |
| 44 | Como supervisor, quiero que me avisen si una toma lleva 15 minutos sin confirmar, para poder llamar a mi familiar. | Mediano | Media |
| 45 | Como usuario, quiero elegir qué notificaciones recibo (menos las de SOS), para no sentirme saturado. | Pequeño | Baja |
| 46 | Como paciente, quiero pulsar «Estoy bien» una vez al día, para que mi familiar sepa que todo va bien sin tener que llamarme. | Mediano | Alta |
| 47 | Como supervisor, quiero que me avisen si mi familiar no hace su check-in antes de su hora límite, para comprobar que está bien. | Mediano | Alta |

**Aplazamiento justificado de historias del Sprint 3 (HU 33, 34 y 35):** Las historias 33 (*Cancelar un SOS accidental*), 34 (*Registro diario de sueño y ánimo*) y 35 (*Historial de quién atendió cada SOS*), que quedaron pendientes tras la Review del Sprint 3, se aplazan de forma deliberada fuera de este Sprint Backlog para priorizar la infraestructura en la nube, la identidad visual, las notificaciones push y locales, y el check-in diario (HU 43–47).

**¿Cómo se hará el trabajo? (Planificado / En curso):**
El desarrollo se apoyará en una base de datos PostgreSQL gestionada y un servidor Flask en la nube mediante HTTPS, dejando SQLite únicamente para tests y desarrollo local. En lugar de reescribir la app, se usará Capacitor para Android, embebiendo la web desplegada para mantener la sesión y el código unificado. El sistema de avisos operará en dos niveles: notificaciones nativas locales (para alarmas del paciente sin internet/pantalla bloqueada) y notificaciones push vía Firebase (para alertar al supervisor). 

**Mejoras de proceso incluidas (Retrospectiva del Sprint 3):** No crear ramas nuevas y trabajar directamente en la rama `main`, integrar los cambios con mayor frecuencia mediante pasos pequeños, ejecutar los tests y la integración continua antes de subir código, y mejorar la eficiencia para no bloquear dependencias técnicas entre miembros.

**Definición de "Terminado":** 
Versión 4 de la [Definición de Terminado](Definición-de-Terminado) (planificada para este sprint: comprobación en móviles reales —notificaciones Push al cerrar app, alarmas locales bloqueadas, check-in diario alertando al supervisor— y validación INVEST).

## 2. Trabajo realizado y logros del Sprint

### A. Base de datos universal y despliegue
- *Migración a la nube.* Se ha desplegado el servidor Flask en internet mediante HTTPS conectado a una base de datos PostgreSQL. Se crearon las migraciones correspondientes con Alembic para que cualquier cambio en las tablas sea replicable.
- *Seguridad en producción.* Se ha configurado el servidor con Gunicorn, restringido el modo debug y resguardado los secretos (credenciales y SECRET_KEY) en variables de entorno. 

### B. Identidad visual y PWA
- *Marca y accesibilidad.* Se ha definido un nombre definitivo y un logo en formato SVG, integrándolo en toda la aplicación respetando los niveles de alto contraste (WCAG AA). 
- *Aplicación web instalable (PWA).* Se implementó un manifest y un Service Worker para cachear elementos estáticos. Ahora la web puede instalarse directamente desde el navegador, sirviendo como plan B para dispositivos donde no funcione el APK nativo.

### C. Aplicación móvil Android con Capacitor
- *Integración con WebView.* Se generó el proyecto móvil con Capacitor, el cual carga directamente la URL HTTPS de producción. Esto mantiene la sesión por cookies (30 días de persistencia) y centraliza el código en un único repositorio web.
- *Funciones nativas.* Se integraron permisos de cámara para escanear el código QR de vinculación, gestión del botón "atrás" de Android, mantenimiento de pantalla encendida y un APK firmado listo para distribución.

### D. Notificaciones Push (Supervisor)
- *Firebase Cloud Messaging (FCM).* Se configuró el backend para enviar notificaciones Push a los dispositivos de los supervisores.
- *Avisos críticos en segundo plano.* El supervisor ahora recibe un aviso inmediato (menos de 10 segundos) cuando su paciente pulsa el botón SOS, incluso si la app está cerrada.
- *Cronjob de alertas.* Se configuró un endpoint /interno/tick llamado cada minuto para evaluar y notificar sobre tomas sin confirmar (más de 15 min) y check-ins perdidos.

### E. Alarmas nativas y Check-in diario (Paciente)
- *Alarmas con pantalla bloqueada.* Usando notificaciones locales del sistema operativo, las alarmas de medicación suenan y vibran aunque la app esté cerrada o el dispositivo bloqueado, superando el mayor riesgo de diseño previo (riesgo 3.12).
- *Funcionalidad "Estoy bien".* Una función preventiva que complementa al botón SOS al detectar situaciones en las que el paciente no puede pedir ayuda. Se añadió una tarjeta en el panel del paciente para realizar un check-in diario antes de una hora límite configurable, pulsando un botón grande en su pantalla principal. El supervisor ve en su panel el estado de hoy y el historial de los últimos 14 días de cada paciente, y recibe una notificación push si el check-in no se realiza a tiempo.

### F. Historias de usuario y Documentación
- *Criterio INVEST.* Se revisó todo el Product Backlog. Las nuevas funcionalidades se redactaron asegurando que sean Independientes, Negociables, Valiosas, Estimables, Pequeñas y Testables, incorporando criterios de aceptación medibles en formato Dado/Cuando/Entonces.

### G. Incremento del sprint
El incremento añade al producto: un sistema desplegado en internet accesible globalmente, empaquetado como aplicación nativa Android y PWA, identidad visual completa, notificaciones push (para emergencias SOS y check-ins fallidos) y alarmas locales que solucionan la dependencia de tener la pantalla abierta. La app es completamente usable y lista para ser probada por usuarios reales en sus propios dispositivos móviles.

## 3. Retrospectiva
*(Pendiente de realizar al cierre del Sprint 4)*

## 4. Review
*(Pendiente de realizar al cierre del Sprint 4)*


