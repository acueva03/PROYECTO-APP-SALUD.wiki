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
*(En curso — pendiente de completar al cierre del Sprint 4)*

## 3. Retrospectiva
*(Pendiente de realizar al cierre del Sprint 4)*

## 4. Review
*(Pendiente de realizar al cierre del Sprint 4)*


