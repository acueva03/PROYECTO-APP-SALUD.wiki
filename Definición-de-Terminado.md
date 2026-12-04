Todo el equipo comparte esta definición. Un elemento del Product Backlog solo se considera terminado si la cumple. Se amplía en cada sprint a medida que el proyecto se va desarrollando.

## Versión 1 (Sprints 0 y 1)
- Cumple todos sus criterios de aceptación.
- Funciona de extremo a extremo y sus datos se guardan en la base de datos.
- El código está en el repositorio y lo ha revisado otro integrante.
- Está reflejado en la columna Done de GitHub Projects.

## Versión 2 (Sprint 2), añade
- Comprueba sesión (401) y propietario o rol (403).
- Sus casos críticos tienen pruebas unitarias.
- La Wiki está actualizada con los cambios.

## Versión 3 (Sprint 3), añade
- Incluye al menos 3 pruebas automáticas por funcionalidad.
- Las pruebas y ESLint pasan en la integración continua, sin tocar la base de datos real.
- Respeta la accesibilidad (historia 23).
- El documento de riesgos refleja su estado.

## Versión 4 (Sprint 4), añade
- Comprobado en móviles reales (notificaciones push con la app cerrada, alarmas locales con pantalla bloqueada cuando aplique, y check-in diario alertando al supervisor).
- Todas las historias del sprint cumplen y están documentadas bajo el criterio INVEST.
- Las pruebas automáticas y la integración continua pasan sin errores tras los cambios.

Versión 4 (Sprint 4), añade

* La historia está bien redactada (criterios INVEST) y tiene al menos 2 criterios de aceptación.
* Lo que depende del móvil (avisos con la app cerrada, alarmas con la pantalla bloqueada, cámara/QR y check-in) se ha probado en móviles Android reales, no solo en emulador.
* Funciona con el servidor en la nube y las pruebas pasan en la integración continua, tanto con SQLite como con PostgreSQL.
* Si cambia la base de datos, el cambio se hace con una migración.
* Las contraseñas y claves (SECRET_KEY, Firebase, base de datos) nunca se suben al repositorio.
* Las notificaciones no muestran datos médicos detallados, porque se ven con el móvil bloqueado.
* Si el usuario no da un permiso (notificaciones, alarmas, cámara), la app se lo explica y le ofrece otra opción.
* Si algo falla, el usuario ve un mensaje claro.