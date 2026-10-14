# Fase 1: Análisis y Valoración de Riesgos del Proyecto

## 1. Fuentes de Información y Metodología
Para realizar este análisis proactivo de riesgos, el equipo ha recopilado información de las siguientes fuentes:
1. **Análisis Arquitectónico:** Revisión de nuestro stack actual (Flask, SQLite, JavaScript, HTML/CSS).
2. **Literatura Clásica:** Uso de la tabla de los *"Top 10 Software Risk Items"* de Barry Boehm y la taxonomía de la USAF/SEI exigida en la asignatura.
3. **Consulta a IA y Casos de Estudio e-Health:** Análisis de riesgos comunes en aplicaciones médicas móviles (latencia de red, falsos positivos, accesibilidad para la tercera edad).

## 2. Identificación y Análisis de Riesgos (Matriz SQAS-SEI)
Se han identificado 25 riesgos potenciales a lo largo de todo el ciclo de vida del proyecto. 

**Leyenda de Probabilidad:** (F) Frecuente, (P) Probable, (O) Ocasional, (R) Remoto, (I) Improbable.

**Leyenda de Severidad:** (Cat) Catastrófica, (Cri) Crítica, (Ser) Seria, (Men) Menor, (Ins) Insignificante.

**Niveles:** (IN) Intolerable, (H) Alto, (M) Medio, (L) Bajo, (T) Tolerable.

| ID | Riesgo Identificado | Tipo | Origen de la idea | Prob. | Severidad | Nivel |
|---|---|---|---|---|---|---|
| **R01** | **Corte de red móvil al emitir SOS.** El `fetch` falla y el servidor no recibe la alerta. | Técnico | IA / e-Health | F | Cat | **IN** |
| **R02** | **Bloqueo de SQLite (Database is Locked).** Concurrencia entre el usuario y el hilo de alarmas[cite: 11]. | Técnico | Análisis `app.py` | P | Cri | **IN** |
| **R03** | **Caída del hilo de alarmas.** Un error detiene el `while True` y no suenan los avisos. | Técnico | Análisis `app.py` | O | Cat | **H** |
| **R04** | **Fuga de datos médicos.** No borrar los IDs temporales y que un paciente vea otra ficha. | Técnico | Previsión Sprint 2 | P | Cri | **IN** |
| **R05** | **Fallo de accesibilidad web.** El CSS del botón SOS se descoloca en móviles antiguos. | Técnico | Problemas UI/UX | O | Ser | **M** |
| **R06** | **Baja de un miembro clave.** Enfermedad o abandono de un desarrollador. | Proyecto | Boehm Top 10 | O | Ser | **M** |
| **R07** | **Cambio drástico de requisitos.** El profesor exige cambiar a PostgreSQL a mitad de curso. | Proyecto | Entorno académico | O | Ser | **M** |
| **R08** | **Conflictos al fusionar en GitHub.** Sobreescritura de archivos al unir ramas de trabajo. | Proyecto | Experiencia equipo | P | Men | **L** |
| **R09** | **Cierre accidental del panel del supervisor.** Se dejan de escuchar los avisos entrantes. | Técnico | IA / Usabilidad | O | Cri | **H** |
| **R10** | **Lentitud extrema (Cuello de botella).** El `setInterval` de 3s colapsa si hay muchos pacientes. | Técnico | Boehm Top 10 | R | Men | **T** |
| **R11** | **Incompatibilidad de navegador.** El código JS moderno no funciona en el Safari del paciente. | Técnico | Frontend testing | O | Ser | **M** |
| **R12** | **Pérdida de datos al reiniciar.** Borrado accidental de `app_salud.db` al hacer un deploy. | Técnico | Operaciones | R | Cat | **H** |
| **R13** | **Falsos positivos del SOS.** El paciente pulsa el botón rojo sin querer al guardar el móvil. | Negocio | e-Health UX | F | Men | **M** |
| **R14** | **Subestimación del tiempo de desarrollo.** El Sprint no se termina a tiempo para la entrega. | Proyecto | Boehm Top 10 | P | Ser | **H** |
| **R15** | **Errores de zona horaria.** Las alarmas de medicinas suenan a una hora incorrecta. | Técnico | IA / Python | P | Cri | **IN** |
| **R16** | **Falta de pruebas con usuarios reales.** Se diseña una interfaz que los ancianos no entienden. | Negocio | Boehm Top 10 | P | Ser | **H** |
| **R17** | **Ataque de inyección SQL / XSS.** Vulnerabilidad al meter campos de texto libres en las fichas. | Técnico | Ciberseguridad | O | Cri | **H** |
| **R18** | **El supervisor silencia el móvil.** Recibe la alerta visual pero no acústica y no se entera. | Negocio | e-Health UI | P | Cri | **IN** |
| **R19** | **Variables de entorno perdidas.** Subir contraseñas a GitHub por no usar el `.gitignore`. | Proyecto | Experiencia | O | Ser | **M** |
| **R20** | **Dependencias obsoletas.** Una actualización de Flask rompe la compatibilidad del código. | Técnico | Mantenimiento | R | Men | **T** |
| **R21** | **Mala calidad del código generado.** Funciones de IA que no se entienden y no se pueden depurar. | Proyecto | IA testing | O | Men | **L** |
| **R22** | **Falta de memoria RAM.** El servidor gratuito (futuro) se cuelga por las peticiones constantes. | Técnico | Boehm Top 10 | O | Ser | **M** |
| **R23** | **Diseño no adaptativo.** Tablas del panel del supervisor que se salen de la pantalla en vertical. | Técnico | UI/UX | P | Ins | **T** |
| **R24** | **Rechazo de la arquitectura por el profesor.** Suspenso por no seguir los patrones MVC de Flask. | Negocio | Académico | R | Cat | **H** |
| **R25** | **Fallo de persistencia de alarmas.** Se apaga el servidor y las alarmas programadas se borran. | Técnico | Análisis BD | O | Cri | **H** |

## 3. Priorización (Principio de Pareto)
Aplicando la regla 80-20, hemos filtrado esta lista para descartar los riesgos de nivel (M), (L) y (T). **Nuestro Plan RSGR documentará exclusivamente las acciones de contención para los riesgos de nivel IN y H** que suponen un peligro crítico para la salud del paciente o la viabilidad del proyecto.