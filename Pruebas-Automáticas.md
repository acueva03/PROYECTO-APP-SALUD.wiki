## 1. Introducción
Siguiendo los principios de las **Estrategias de pruebas orientadas a objetos**, el objetivo principal de nuestras pruebas es encontrar el mayor número posible de errores aplicando una cantidad razonable de esfuerzo. En nuestro entorno ágil, la construcción de software exige que verifiquemos continuamente la fiabilidad de nuestro código.

Para ello, hemos implementado **Pruebas de Unidad**, que representan la forma más básica de probar el software. Según la teoría aplicada en este proyecto, estas pruebas:
*   Se centran en las unidades más pequeñas (clases y sus métodos/operaciones).
*   Responden a la pregunta: *"¿El código hace siempre lo que quiero? ¿Puedo confiar en él?"*.
*   Cumplen con propiedades estrictas: son **automáticas, repetibles, independientes, completas y profesionales**.
*   Evalúan diferentes caminos independientes, el manejo de errores y, muy importante, las **condiciones límite**.

Para ejecutarlas, utilizamos el framework estándar `unittest` de Python, que nos permite instanciar un *Test Fixture* (una base de datos SQLite en memoria que se crea y destruye en cada prueba) para asegurar la total independencia de los casos de prueba (*Test Cases*).

Incluimos también alguna que otra **Prueba de Integración**, para probar ciertas "conexiones". Su objetivo es asegurar que la información fluye correctamente entre las distintas partes de la arquitectura.

Los tests nuevos comparten una clase base, `BaseTest` (`backend/base_tests.py`), que encapsula ese *Test Fixture*:
*   Fija `DATABASE_URL=sqlite:///:memory:` **antes** de importar la aplicación, de modo que los tests nunca tocan `app_salud.db` (Riesgo 3.27).
*   **Se niega a arrancar** si la base de datos no es la de memoria, como seguro contra tests que destruyan datos reales.
*   Crea en cada prueba dos usuarios (`maria`, dependiente, y `alberto`, supervisor con María vinculada) y ofrece un método `login()` para iniciar sesión rápidamente.

Además, todos los tests se ejecutan automáticamente en **GitHub Actions** en cada *push* (con una cobertura mínima del 60 %), de forma que ningún cambio se integra sin pasar la batería completa.

---

## 2. Casos de Prueba (Test Cases)

### 1. Archivo: `backend/tests/test_app.py`

Este archivo concentra las pruebas relativas al núcleo de la aplicación: seguridad de sesión, autorización por roles, validación de métricas y el ciclo de vida de las alarmas.

#### 1.1. `test_encriptacion_password` (Seguridad de Modelos)

- **Objetivo:** Verificar que las contraseñas de los usuarios se encriptan correctamente y que el sistema es capaz de validar coincidencias. Mitiga el Riesgo 3.5.
- **Justificación:** Es una prueba pura de caja blanca sobre la unidad más pequeña posible: los métodos `set_password` y `check_password` de la clase `User`. No requiere interacción con rutas de red.
- **Salida esperada (éxito):** La función `check_password` debe devolver `True` si se introduce la contraseña correcta, y el hash almacenado no debe coincidir jamás con la contraseña en texto plano.
- **Salida alternativa (fallo forzado):** Si se introduce una contraseña incorrecta (ej. `"clave_incorrecta"`), el método debe devolver `False`.

#### 1.2. `test_emision_sos_seguridad` (Control de Sesión)

- **Objetivo:** Garantizar que el botón de emergencias (SOS) está protegido y que registra correctamente la alerta en la base de datos si el usuario es legítimo.
- **Justificación:** Comprueba el camino de manejo de errores de la ruta `/api/sos` analizando la respuesta de la API dependiendo del estado de la sesión (Test Fixture).
- **Salida esperada (éxito):** Con una sesión iniciada de un usuario "dependiente", la API devuelve un código HTTP 201 Created, y la alerta se almacena en la tabla `AlertSOS` con estado `ACTIVA`.
- **Salida alternativa (fallo forzado):** Si se lanza una petición sin haber iniciado sesión, el sistema intercepta el intento y devuelve un código HTTP 401 Unauthorized.

#### 1.3. `test_crear_alarma_limites` (Análisis de Valores Límite)

- **Objetivo:** Validar que el servidor rechaza datos ilógicos al programar una alarma, protegiendo la integridad del sistema de recordatorios.
- **Justificación:** Aplica la técnica de pruebas de condiciones límite, verificando que el código que procesa las fechas y horas rechaza valores fuera de rango antes de tocar la base de datos.
- **Salida esperada (éxito):** Con formato de hora válido y una fecha en el futuro, se devuelve un 201 Created y la alarma se guarda.
- **Salida alternativa (fallo forzado):** Si la hora tiene un formato inválido (ej. `"25:99"`) o si la fecha pertenece al pasado, el servidor aborta la operación devolviendo un 400 Bad Request.

#### 1.4. `test_control_roles_autorizacion` (Autorización)

- **Objetivo:** Asegurar que los perfiles "supervisor" y "dependiente" están estrictamente aislados y no pueden ejecutar acciones del otro perfil.
- **Justificación:** Evalúa los caminos independientes lógicos (las bifurcaciones `if usuario.rol != 'X'`) dentro de los controladores de las rutas de Flask.
- **Salidas esperadas (fallo forzado bloqueado):**
  - Si un "dependiente" intenta acceder al panel web `/supervisor`, es expulsado y el sistema devuelve un HTTP 302 Found (redirección al login).
  - Si un "supervisor" intenta ejecutar un POST a `/api/sos`, la API le deniega la acción devolviendo un HTTP 400 Bad Request.

#### 1.5. `test_registro_peso_limites` (Validación de Métricas)

- **Objetivo:** Comprobar la robustez del registro de peso, asegurando que los datos médicos guardados sean realistas.
- **Justificación:** Aplica pruebas de validación de límites de caja blanca sobre la conversión de tipos (strings a floats) y rangos matemáticos (20 kg - 300 kg).
- **Salida esperada (éxito):** Registrar un peso normal (ej. 65 kg) en la fecha actual devuelve un 201 Created.
- **Salida alternativa (fallo forzado):** Introducir un peso irreal (ej. 10 kg) o asignar el registro a una fecha del futuro devuelve un 400 Bad Request.

#### 1.6. `test_flujo_alarma_sonada_confirmada` (Confirmación de recordatorio)

- **Objetivo:** Validar el ciclo de vida completo de la toma de una medicación: desde que la alarma se dispara en el frontend hasta que el paciente confirma que se la ha tomado.
- **Justificación:** Integra dos componentes del modelo (`Alarm` y `RegistroToma`). Verifica el cambio de estados en cascada y que las entidades se actualizan correctamente tras una secuencia de eventos.
- **Salida esperada (éxito):**
  - Simular que suena devuelve 200 OK y crea un `RegistroToma` en estado `PENDIENTE`.
  - Enviar la confirmación actualiza ese registro a `CONFIRMADA` devolviendo 200 OK.
- **Salida alternativa:** Si se intenta confirmar un ID de registro que no existe, el sistema debe devolver un 404 Not Found.

#### 1.7. `test_alarma_dias_y_eliminar` (Flujo de Alarmas Personalizadas)

- **Objetivo:** Verificar la lógica de salto de días (ej.: si hoy es sábado y creo una alarma para entre semana, la próxima fecha debe ser el lunes).
- **Justificación:** Prueba de integración del motor de tiempo. Combina cálculos de fechas futuras y persistencia de datos.
- **Salida esperada:** La alarma generada salta al día correspondiente. Posteriormente, la eliminación devuelve código 200, y una búsqueda posterior de esa misma alarma devuelve un código 404 (no encontrada).

---

### 2. Archivo: `backend/tests/test_registro.py`

Este archivo contiene las suites dedicadas exclusivamente a blindar la creación de nuevas cuentas, validando la seguridad de las contraseñas, los formatos de usuario y el aislamiento de las sesiones médicas.

#### 2.1: Validaciones de Seguridad (Caja Blanca)

Verifican funciones matemáticas y expresiones regulares sin tocar la base de datos. Se busca romper los algoritmos forzando condiciones límite.

- **`test_username_valido` y `test_username_invalido`:** Verifica que se admiten usuarios correctos (3 a 30 caracteres, minúsculas) y se rechazan formatos peligrosos (mayúsculas, tildes, símbolos, saltos de línea).
- **`test_password_valida` y `test_password_invalida`:** Asegura que ninguna contraseña débil se cuele en la base de datos (rechaza contraseñas sin letras, sin números o muy cortas).
- **`test_normalizar_y_username_desde_nombre`:** Prueba los algoritmos de migración y limpieza de texto, garantizando que transforma entradas como `"José Luis"` en `"joseluis"`.

#### 2.2: Rutas de Registro y Sesión (Caja Negra e Integración)

Utilizan una base de datos en memoria y simulan el uso de la aplicación a través de rutas web.

- **`test_registro_correcto`:** Simula el "camino feliz" de un usuario rellenando el formulario. Verifica la redirección 302 y la creación segura del usuario.
- **`test_dos_pedros_no_se_mezclan`:** Garantiza que si dos personas se llaman igual, el sistema usa sus usernames para separarlos. La sesión generada debe coincidir estrictamente con el usuario exacto.
- **`test_username_duplicado_incluso_con_mayusculas`:** Verifica que la base de datos impide colisiones (ej. registrar a `"PEDRO"` si ya existe `"pedro"`), devolviendo un HTTP 400.
- **`test_registro_rechazos`:** Batería de pruebas de error (claves que no coinciden, roles inventados) para asegurar que el servidor no guarda datos corruptos y devuelve sistemáticamente código 400.
- **`test_supervisor_nuevo_no_ve_ningun_dato`:** Cumple el principio de privacidad médica. Un supervisor recién registrado sin pacientes vinculados recibe un JSON vacío `[]` al consultar tomas y alertas.
- **`test_login_por_username` y `test_migracion_usernames_antiguos`:** Valida que el sistema repara cuentas viejas automáticamente y permite iniciar sesión con la nueva estructura de nombres de usuario.

---

### 3. Archivo: `backend/tests/test_vinculos.py`

Este archivo contiene las suites dedicadas a blindar la generación de vínculos mediante códigos seguros y su posterior revocación, asegurando que el acceso a datos médicos solo existe mediante un vínculo autorizado por el paciente y que no puede ser vulnerado por fuerza bruta o suplantación.

#### 3.1: Generación y Validación de Códigos (Caja Blanca)

Verifican la lógica pura de la creación criptográfica de códigos, su alfabeto y su formato.

- **`test_codigo_longitud_y_alfabeto`:** Verifica que se generen siempre 8 caracteres dentro del alfabeto permitido.
- **`test_sin_caracteres_ambiguos`:** Garantiza que caracteres confusos visualmente (0, O, 1, I) no se utilicen jamás, mitigando errores humanos al teclear.
- **`test_codigos_distintos`:** Comprueba la alta aleatoriedad criptográfica, asegurando que 500 iteraciones no generan colisiones.
- **`test_normalizar_y_formato`:** Comprueba que el formato devuelto es válido y rechaza longitudes excesivas o caracteres inválidos.
- **`test_hash`:** Asegura que el código se cifra correctamente en SHA-256 (64 caracteres) y que la salida original nunca forma parte del hash almacenado.
- **`test_formatear`:** Verifica el formato visual de 4-4 caracteres (`"ABCD-EFGH"`).

#### 3.2: Flujos de la API de Vínculos: generar y canjear (Caja Negra e Integración)

Requieren base de datos en memoria para simular las peticiones HTTP entre el paciente, el supervisor y las rutas de validación.

- **`test_generar_codigo`:** El paciente solicita un código y la API devuelve un código válido (con QR opcional), una caducidad de 10 minutos y almacena correctamente los datos en la tabla.
- **`test_solo_se_guarda_el_hash`:** Comprueba directamente en la base de datos que el texto introducido jamás se guarda en plano. Solo persiste su representación cifrada (hash).
- **`test_permisos_generar`:** Verifica que ni usuarios anónimos ni supervisores puedan ejecutar la acción de generar el código del paciente.
- **`test_nuevo_codigo_invalida_el_anterior`:** Si un paciente genera un segundo código seguido, el primero queda obsoleto al instante impidiendo su uso.
- **`test_canjear_correcto`:** Simula un supervisor vinculando su cuenta exitosamente tras recibir el código del paciente.
- **`test_canjear_admite_minusculas_y_espacios`:** Asegura que la capa de normalización absorba errores tipográficos del supervisor (`" abcd - EFgh "`).
- **`test_supervisor_vinculado_ve_el_sos`:** Valida el caso de uso final: un supervisor que completa la vinculación pasa a tener acceso al endpoint SOS de ese paciente.
- **`test_un_solo_uso` y `test_codigo_caducado`:** Evita que un segundo supervisor utilice el código ya gastado, y rechaza los intentos si han pasado más de 10 minutos.
- **`test_mensaje_de_error_generico`:** Por seguridad, un código inexistente, ya usado o caducado debe devolver siempre el mismo mensaje genérico para no dar pistas en ataques.
- **`test_bloqueo_tras_5_fallos` y `test_fallos_antiguos_no_cuentan`:** (Defensa contra fuerza bruta). A partir de 5 intentos de canje erróneos, la API devuelve HTTP 429 bloqueando al usuario por IP/sesión en la ventana temporal, incluso si al sexto intento acertase.

#### 3.3: Desvinculación y Revocación de Vínculos (Caja Negra e Integración)

Comprueban que tanto el supervisor (`DELETE /api/vinculos/pacientes/<id>`) como el paciente (`DELETE /api/vinculos/supervisores/<id>`) pueden deshacer un vínculo, que cada parte solo toca su propio lado y que el acceso a los datos del paciente desaparece en el acto. Refuerzan el Riesgo 3.5 (fuga de datos médicos) y dejan trazabilidad de los cambios, al tratarse de datos de salud (RGPD).

**Desde el supervisor**

- **`test_listar_pacientes_vinculados`:** Un supervisor sin vínculos recibe una lista vacía `[]`; tras vincularse con María, `GET /api/vinculos/pacientes` devuelve únicamente a María.
- **`test_supervisor_se_desvincula`:** El supervisor se desvincula y recibe un 200 OK; su lista de dependientes queda vacía. Si después la paciente emite un SOS, el supervisor ya no lo ve en `/api/mis-alertas`.
- **`test_desvincular_no_afecta_a_otro_supervisor`:** Con dos supervisores vinculados a la misma paciente, cuando uno se desvincula el otro mantiene su vínculo intacto.
- **`test_desvincular_permisos_y_no_vinculado`:** Batería de errores: 404 si el supervisor no estaba vinculado a ese paciente, 401 sin sesión, 403 si quien lo intenta es un paciente y 404 si el identificador no existe.

**Desde el paciente**

- **`test_paciente_ve_sus_supervisores`:** El paciente consulta `GET /api/vinculos/supervisores`: lista vacía al principio y, tras vincular a Alberto y Lucía, ve a ambos. Garantiza que el paciente siempre sabe quién le supervisa.
- **`test_paciente_quita_a_un_supervisor`:** El paciente revoca a Alberto (200 OK). Lucía sigue vinculada y, ante un nuevo SOS, la alerta llega a Lucía y ya no a Alberto.
- **`test_paciente_quitar_permisos_y_no_vinculado`:** Batería de errores: 404 si ese supervisor no estaba vinculado, 401 sin sesión, 403 si quien lo intenta es un supervisor y 404 si el identificador no existe.

**Ciclo de vida, historial y mensajes**

- **`test_se_puede_volver_a_vincular_tras_desvincular`:** Tras quitar el vínculo, el paciente genera un código nuevo y el mismo supervisor puede volver a vincularse sin problemas.
- **`test_historial_de_vinculos`:** Comprueba en la tabla `VinculoLog` que cada vínculo y desvinculación queda registrado, con la acción y quién la inició (supervisor o paciente), en el orden correcto.
- **`test_mensajes_de_error_explican_el_motivo`:** Cuando un supervisor intenta generar un código o un paciente intenta canjearlo, la API devuelve 403 con un mensaje que explica la causa (por ejemplo, tener otra cuenta abierta en el mismo navegador) y no un simple `"Prohibido"`.

#### 3.4: Rutas Web de Vínculos (Caja Negra e Integración)

Pruebas para comprobar la protección y renderizado de las vistas HTML relacionadas.

- **`test_pagina_vincular_supervisor`:** El supervisor accede a la ruta web con un parámetro `?c=` en la URL (al leer un QR) y este se inyecta correctamente en el formulario.
- **`test_pagina_vincular_bloqueada`:** Asegura que los pacientes o usuarios no autenticados sean redirigidos si intentan acceder a la vista del lector de códigos del supervisor.
- **`test_codigo_en_la_url_no_inyecta_html`:** Prueba de ciberseguridad. Comprueba que parámetros maliciosos inyectados en el código de la URL (`<script>`) no se ejecutan (XSS).
- **`test_pantalla_paciente_tiene_el_boton`:** Verifica que el frontend se sirva correctamente al paciente con el botón para iniciar la vinculación y con la lista "Mis supervisores" disponibles en la interfaz.

---

### 4. Archivo: `backend/tests/test_p5.py`

Este archivo completa la cobertura de las rutas y funciones que no estaban probadas: permisos sobre recursos ajenos, la API de salud, las ventanas de tomas pendientes, el cálculo de fechas de las alarmas repetitivas y los casos límite del SOS y de las alarmas. Todas sus clases heredan de `BaseTest`, por lo que usan la base de datos en memoria y los usuarios `maria` (dependiente) y `alberto` (supervisor vinculado a ella).

#### 4.1: Permisos sobre recursos ajenos (Caja Negra e Integración)

Refuerzan los Riesgos 3.5 y 3.22 (acceso no autorizado a datos de otro paciente) y el 3.14.2 (un usuario no puede borrar la alarma de otro).

- **`test_atender_alerta_permisos`:**
  - **Objetivo:** Garantizar que solo el supervisor vinculado al paciente puede marcar como atendida una alerta SOS.
  - **Justificación:** Evalúa todas las ramas de autorización de `/api/alertas/<id>/atender`: sesión, rol, vínculo y existencia del recurso.
  - **Salida esperada (éxito):** El supervisor vinculado recibe 200 OK y la alerta pasa a estado `ATENDIDA`.
  - **Salidas alternativas (fallo forzado):** Sin sesión devuelve 401; un dependiente recibe 403; un supervisor no vinculado a ese paciente recibe 403 y la alerta sigue `ACTIVA`; un identificador inexistente devuelve 404.
- **`test_alarma_ajena_403`:**
  - **Objetivo:** Comprobar que un usuario no puede modificar ni hacer sonar la alarma de otro.
  - **Justificación:** Cada operación sobre una alarma (cambiar estado, eliminar, registrar que ha sonado) debe verificar que la alarma pertenece al usuario de la sesión.
  - **Salida esperada (fallo forzado bloqueado):** Sin sesión, eliminar devuelve 401. Con la sesión de María sobre una alarma de Alberto, cambiar el estado, eliminar y marcar como sonada devuelven 403, y la alarma sigue activa en la base de datos.

#### 4.2: API de salud del paciente (Caja Negra e Integración)

- **`test_mi_salud`:**
  - **Objetivo:** Validar `/api/mi-salud`, que alimenta la sección "Mis datos" del paciente.
  - **Justificación:** Combina control de acceso y un cálculo (el IMC) que debe ser correcto con las dos representaciones posibles de la altura (centímetros o metros).
  - **Salida esperada (éxito):** Con peso 60 kg y altura 160 cm, y también con 1,6 m, el IMC es 23,4. Sin ficha médica, el grupo sanguíneo es nulo.
  - **Salidas alternativas:** Sin sesión devuelve 401; un supervisor recibe 403.
- **`test_historial_tomas`:**
  - **Objetivo:** Verificar el filtrado por días de `/api/mi-historial-tomas`.
  - **Justificación:** Prueba de condiciones límite sobre el parámetro `dias`.
  - **Salida esperada:** Con `dias=30` solo aparece la toma de hoy y no la de hace 40 días; con `dias=365` aparecen las dos; con un valor negativo se aplica un mínimo de 1 día; con un valor no numérico (`abc`) la API no falla y usa el valor por defecto (200 OK).

#### 4.3: Tomas pendientes (Caja Negra e Integración)

- **`test_ventanas_de_6_y_24_horas`:**
  - **Objetivo:** Comprobar que cada perfil ve las tomas sin confirmar dentro de su ventana de tiempo. Refuerza el Riesgo 3.7.3 (recuperar tomas perdidas) y el 3.17.3.
  - **Justificación:** Se crean tomas con 1, 7 y 25 horas de antigüedad más una ya confirmada, para probar los límites de ambas ventanas.
  - **Salida esperada:** La ventana de 6 horas (paciente, `/api/mis-tomas-pendientes`) devuelve solo la de 1 hora; la de 24 horas (supervisor, `/api/mis-tomas-supervisadas`) devuelve las de 1 y 7 horas. La toma de 25 horas y la confirmada no aparecen nunca.

#### 4.4: Fechas de alarmas repetitivas (Caja Blanca)

Funciones puras, sin base de datos ni rutas. Cubren el Riesgo 3.13.2. Los casos usan fechas concretas de 2026 (7 de noviembre = sábado; el cambio de hora de octubre es el día 25).

- **`test_primera_fecha_valida`:** Una alarma de lunes a viernes que empieza en sábado o domingo salta al lunes; si empieza en viernes se queda ese día; con una lista de días vacía se acepta cualquier día.
- **`test_siguiente_fecha`:** Si la alarma ya ha sonado hoy, la siguiente fecha pasa al día siguiente válido (viernes a lunes, domingo a lunes); si suena antes de su hora (reloj adelantado) se queda en el mismo día.
- **`test_cambio_de_hora_octubre`:** Del 24 al 25 y del 25 al 26 de octubre, el cálculo avanza exactamente un día, sin saltarse ni repetir ninguno. Se calcula con fechas y no con horas, por lo que el cambio de horario no le afecta.

#### 4.5: SOS y límites de las alarmas (Caja Negra e Integración)

- **`test_sos_duplicado_devuelve_200`:**
  - **Objetivo:** Evitar que pulsar SOS varias veces cree alertas duplicadas que saturen al supervisor.
  - **Salida esperada:** La primera pulsación devuelve 201 Created; la segunda, con la primera aún activa, devuelve 200 OK, y solo existe una alerta en la base de datos.
- **`test_hora_y_fecha_limite`:**
  - **Objetivo:** Análisis de valores límite sobre la creación de alarmas (`/api/alarmas`).
  - **Salida esperada (éxito):** Horas `00:00` y `23:59` devuelven 201; una fecha de ayer también es válida (margen de un día).
  - **Salidas alternativas (fallo forzado):** Hora `24:00` y formato sin ceros (`7:5`) devuelven 400; una fecha inexistente (`2030-02-30`) devuelve 400; un título formado solo por espacios devuelve 400; una fecha de anteayer devuelve 400.
- **`test_dos_alarmas_misma_hora`:**
  - **Objetivo:** Riesgo 3.16: dos medicamentos a la misma hora no deben confundirse ni confirmarse en bloque.
  - **Justificación:** Verifica que cada alarma genera su propio registro de toma y que reintentar el aviso de una alarma (el navegador reintenta si falla la red) no duplica registros.
  - **Salida esperada:** Dos alarmas a las 08:00 producen dos registros de toma con identificadores distintos. Reintentar la primera devuelve el mismo identificador y el total sigue siendo 2.

---

### 5. Archivo: `backend/tests/test_esquema.py`

Prueba la función `comprobar_esquema()` (`backend/esquema.py`), que se ejecuta al arrancar la aplicación y compara las tablas y columnas de `models.py` con las de la base de datos real (Riesgos 3.19 y 3.27).

- **`test_esquema_correcto`:**
  - **Objetivo:** Verificar que no hay falsos positivos.
  - **Salida esperada (éxito):** Con la base de datos creada a partir de los modelos, la función no lanza ninguna excepción.
- **`test_detecta_columna_que_falta`:**
  - **Objetivo:** Verificar que detecta un esquema desactualizado, que es el caso en que alguien añade una columna a `models.py` y olvida añadirla a `actualizar_columnas()`.
  - **Justificación:** Se crea a propósito una tabla `users` incompleta (solo con `id` y `nombre`).
  - **Salida alternativa (fallo forzado):** La función lanza un `RuntimeError` cuyo mensaje indica la columna que falta (por ejemplo, `users.username`), en lugar de dejar que la aplicación falle más tarde con un error 500.

---

### 6. Archivo: `backend/tests/test_sesion.py`

Este archivo contiene las suites dedicadas exclusivamente a blindar el sistema de autenticación contra ataques de fuerza bruta (Riesgo 3.15) y a garantizar la persistencia prolongada de las sesiones para mejorar la accesibilidad y evitar cortes abruptos (Riesgo 3.17). Se apoya en una base de datos en memoria para simular múltiples intentos de acceso consecutivos.

#### 6.1: Seguridad de Cookies y Claves (Riesgo 3.15 - Caja Blanca)
Pruebas enfocadas en verificar la configuración criptográfica del servidor y las cabeceras HTTP de las sesiones antes de procesar cualquier dato.

- **`test_secret_key_no_esta_en_el_codigo`:**
  - **Objetivo:** Verificar que la clave secreta que firma las sesiones se inyecta desde el entorno (`.env`) y no utiliza el valor vulnerable por defecto.
  - **Justificación:** Prueba de caja blanca sobre el diccionario de configuración de Flask para evitar firmas de sesión falsificables.
  - **Salida esperada (éxito):** La clave activa es distinta a la cadena de desarrollo original y tiene una longitud igual o superior a 32 caracteres.
- **`test_cookie_httponly_y_samesite`:**
  - **Objetivo:** Comprobar que la cookie de sesión está protegida contra robo por scripts (XSS) y falsificación de peticiones cruzadas (CSRF).
  - **Salida esperada (éxito):** Las cabeceras de respuesta (`Set-Cookie`) tras un login exitoso incluyen obligatoriamente los flags `HttpOnly` y `SameSite=Lax`.

#### 6.2: Bloqueo de Login por Fuerza Bruta (Riesgo 3.15 - Caja Negra e Integración)
Pruebas que simulan ataques reiterados contra el formulario de inicio de sesión para comprobar el aislamiento de la amenaza en la base de datos temporal `IntentoLogin`.

- **`test_bloqueo_tras_5_fallos_de_login`:**
  - **Objetivo:** Validar que el sistema bloquea los intentos de autenticación tras 5 fallos consecutivos en menos de 10 minutos.
  - **Salida esperada (fallo forzado bloqueado):** Al sexto intento, incluso introduciendo la contraseña correcta, el servidor deniega el acceso devolviendo HTTP 429 (Too Many Requests) y un mensaje de bloqueo. La sesión no se inicia.
- **`test_bloqueo_afecta_solo_al_usuario_que_falla`:**
  - **Objetivo:** Garantizar que el bloqueo aísla el ataque limitándolo al par usuario-IP, sin afectar a otros usuarios legítimos que compartan la misma red (ej. misma casa).
  - **Salida esperada (éxito):** Tras agotar los intentos y bloquear a "pedro", iniciar sesión con la cuenta de "ana" desde la misma IP devuelve un HTTP 302 Found y permite el acceso normal.
- **`test_usuario_inexistente_tambien_se_bloquea`:**
  - **Objetivo:** Evitar la vulnerabilidad de enumeración de usuarios (adivinar quién está registrado).
  - **Salida alternativa (fallo forzado):** Fallar 5 veces con un nombre de usuario que no existe ("nadie") devuelve igualmente HTTP 429, impidiendo que un atacante deduzca si la cuenta es real o no según la respuesta del servidor.
- **`test_fallos_antiguos_no_cuentan` y `test_login_correcto_pone_el_contador_a_cero`:**
  - **Objetivo:** Comprobar la lógica de limpieza de los contadores temporales de fallos.
  - **Salida esperada (éxito):** Los intentos fallidos con más de 10 minutos de antigüedad son descartados, permitiendo el login exitoso (HTTP 302). Asimismo, acertar la contraseña borra instantáneamente cualquier historial de fallos recientes de ese usuario, dejando el contador a cero.

#### 6.3: Persistencia de Sesiones (Riesgo 3.17 - Caja Blanca e Integración)
Pruebas que aseguran que la sesión del usuario no expirará al cerrar el navegador accidentalmente, facilitando la usabilidad para pacientes mayores.

- **`test_duracion_configurada_30_dias`:**
  - **Objetivo:** Verificar que la configuración global de Flask establece un tiempo de vida prolongado para las sesiones.
  - **Salida esperada (éxito):** La variable `PERMANENT_SESSION_LIFETIME` es exactamente igual a un `timedelta` de 30 días.
- **`test_login_crea_sesion_permanente` y `test_registro_tambien_crea_sesion_permanente`:**
  - **Objetivo:** Asegurar que los flujos de creación de sesión (tanto en registro como en inicio) emiten cookies persistentes y no de sesión temporal.
  - **Salida esperada (éxito):** Tras enviar el formulario de login o de registro (recibiendo un HTTP 302), la cookie de sesión generada incluye explícitamente el atributo de caducidad `Expires=`. Además, el objeto de sesión interno confirma que `session.permanent` es `True`.

---

### 7. Archivo: `backend/tests/test_paciente_riesgos.py`

Este archivo contiene la batería de pruebas (16 tests automatizados) desarrollada para verificar de forma rigurosa las medidas de reducción y supervisión de los riesgos críticos en la pantalla del paciente: el borrado accidental de alarmas (Riesgo 3.14), la confirmación en bloque de tomas (Riesgo 3.16) y la detección de alarmas no sonadas por inactividad de la pantalla (Riesgo 3.12.3). Se apoya en `BaseTest` con base de datos SQLite en memoria.

#### 7.1: Borrado Lógico y Papelera de Alarmas (Riesgo 3.14 - `TestBorradoLogico`)
Pruebas dirigidas a garantizar que ninguna alarma se destruye físicamente de la base de datos al ser eliminada y que puede ser recuperada por el paciente o su supervisor legítimo.

- **`test_eliminar_no_borra_la_fila`:**
  - **Objetivo:** Verificar que la petición `DELETE /api/alarmas/<id>` realiza un borrado lógico en lugar de un `DELETE` SQL.
  - **Salida esperada (éxito):** La alarma permanece en la base de datos con `eliminada = True` y su marca de tiempo `eliminada_en`. Un segundo intento de eliminación devuelve HTTP 404 Not Found.
- **`test_eliminada_no_se_lista_ni_suena`:**
  - **Objetivo:** Asegurar que una alarma eliminada queda excluida de las consultas habituales y no genera tomas ni puede activarse.
  - **Salida esperada (éxito):** `GET /api/mis-alarmas?todas=1` no incluye la alarma, invocar `/sonada` devuelve 404 sin crear registros en `RegistroToma`, e intentar activarla vía `PATCH` devuelve 404.
- **`test_papelera_y_recuperar`:**
  - **Objetivo:** Comprobar el flujo completo de la papelera de reciclaje (últimos 30 días) y la restauración de recordatorios.
  - **Salida esperada (éxito):** La alarma borrada figura en `GET /api/mis-alarmas-eliminadas`. Al llamar a `POST /api/alarmas/<id>/restaurar`, la alarma vuelve a las activas y desaparece de la papelera. Intentar restaurar una alarma ya activa devuelve HTTP 409 Conflict.
- **`test_recuperar_permisos`:**
  - **Objetivo:** Validar la matriz de autorización para restaurar alarmas eliminadas.
  - **Salida esperada (éxito y fallos controlados):** Sin sesión devuelve HTTP 401; otro paciente ajeno o un supervisor no vinculado reciben HTTP 403; y el supervisor vinculado al paciente sí puede restaurarla satisfactoriamente (HTTP 200).
- **`test_recuperar_alarma_pasada_la_reprograma`:**
  - **Objetivo:** Evitar que una alarma cuya hora ya pasó se dispare inmediatamente como «perdida» al ser recuperada.
  - **Salida esperada (éxito):** La fecha y hora de la alarma restaurada se mueven automáticamente al futuro.
- **`test_supervisor_ve_eliminadas_aparte`:**
  - **Objetivo:** Comprobar que el supervisor puede auditar las alarmas eliminadas por su familiar desde el endpoint de medicación.
  - **Salida esperada (éxito):** La alarma no aparece en `alarmas`, pero sí en la lista `eliminadas` del JSON recibido por el supervisor.
- **`test_papelera_solo_para_pacientes`:**
  - **Objetivo:** Restringir el acceso a la papelera únicamente al rol dependiente.
  - **Salida esperada (fallo controlado):** Un supervisor o usuario anónimo reciben 403 o 401 respectivamente.

#### 7.2: Confirmación Individualizada y Reversión de Tomas (Riesgo 3.16 - `TestConfirmacionIndividual`)
Pruebas que evalúan el desacoplamiento de medicamentos concurrentes y la capacidad de deshacer una toma confirmada por error.

- **`test_confirmar_una_no_confirma_la_otra`:**
  - **Objetivo:** Verificar que ante dos alarmas a la misma hora, confirmar una no altera el estado de la otra.
  - **Salida esperada (éxito):** Tras confirmar la toma 1, esta pasa a `CONFIRMADA` mientras que la toma 2 permanece en `PENDIENTE` tanto en la base de datos como en `GET /api/mis-tomas-supervisadas`.
- **`test_pendientes_traen_la_dosis`:**
  - **Objetivo:** Comprobar que los avisos de tomas pendientes incluyen la dosis asociada para su renderizado independiente.
  - **Salida esperada (éxito):** El objeto devuelto por `/api/mis-tomas-pendientes` contiene el campo `dosis` con su valor correspondiente.
- **`test_deshacer_devuelve_a_pendiente`:**
  - **Objetivo:** Permitir la reversión de una confirmación accidental dentro del margen de 1 minuto.
  - **Salida esperada (éxito):** `POST /api/tomas/<id>/deshacer` devuelve HTTP 200, restablece el estado a `PENDIENTE` y limpia `confirmada_en`. Un segundo intento devuelve HTTP 409.
- **`test_deshacer_caduca`:**
  - **Objetivo:** Validar que la ventana de reversión expira transcurrido el tiempo límite.
  - **Salida esperada (fallo forzado):** Si la toma se confirmó hace más de 90 segundos, el endpoint rechaza la petición con HTTP 409 y mantiene la toma como `CONFIRMADA`.
- **`test_deshacer_permisos`:**
  - **Objetivo:** Proteger el endpoint de reversión frente a accesos no autorizados.
  - **Salida esperada (fallos controlados):** Peticiones sin sesión devuelven 401 y usuarios ajenos reciben 403.

#### 7.3: Detección de Alarmas No Sonadas en el Móvil (Riesgo 3.12.3 - `TestAlarmasSinSonar`)
Pruebas del mecanismo de vigilancia proactiva para alertar al supervisor ante alarmas que no se activaron en el cliente.

- **`test_alarma_pasada_sin_sonar_avisa_al_supervisor`:**
  - **Objetivo:** Verificar que una alarma activa programada cuya hora pasó hace más de 15 minutos sin evento sonado es notificada al supervisor.
  - **Salida esperada (éxito):** El endpoint `/api/mis-tomas-supervisadas` incluye el elemento con `sin_sonar: true`, la dosis y el tiempo transcurrido (`creado`).
- **`test_margen_de_15_minutos`:**
  - **Objetivo:** Comprobar que no se generan falsos positivos con alarmas que aún están en margen de sonada (ej. hace 5 minutos) o futuras.
  - **Salida esperada (éxito):** La lista de alarmas `sin_sonar` devuelta está vacía.
- **`test_no_avisa_si_sono_esta_eliminada_o_desactivada`:**
  - **Objetivo:** Confirmar que no se avisa si la alarma llegó a sonar (creó `RegistroToma`), si está inactiva (`activa = False`) o si fue borrada (`eliminada = True`).
  - **Salida esperada (éxito):** Ninguna alarma descartada genera alertas espurias en el supervisor.
- **`test_solo_la_ve_su_supervisor`:**
  - **Objetivo:** Garantizar la privacidad y aislamiento de las advertencias entre familias.
  - **Salida esperada (éxito):** Un supervisor vinculado ve el aviso y otro supervisor no vinculado recibe una lista vacía.

---

### 8. Archivo: `backend/tests/test_reloj.py`

Este archivo contiene la suite `TestRelojRiesgo313`, dedicada al Riesgo 3.13: el servidor debe mandar con la hora de Madrid y no fiarse del reloj del móvil, que puede estar adelantado, atrasado o en otra zona horaria. Usa su propio *Test Fixture* (base de datos en memoria y la paciente `maria`, con sesión iniciada) y, en algunas pruebas, sustituye la función `hoy_madrid` mediante `unittest.mock.patch` para fijar «el día de hoy» y poder probar límites de fecha de forma determinista.

#### 8.1: Hora de referencia del servidor (Caja Blanca y Caja Negra)

- **`test_hoy_madrid_usa_la_zona_de_madrid`:**
  - **Objetivo:** Verificar que `hoy_madrid()` devuelve el día según la zona `Europe/Madrid` y no según la zona del sistema donde corra el servidor.
  - **Justificación:** Prueba de caja blanca sobre la unidad más pequeña que sostiene todas las validaciones de fecha de la aplicación.
  - **Salida esperada (éxito):** El valor devuelto coincide con `datetime.now(ZoneInfo('Europe/Madrid')).date()`.
- **`test_api_hora`:**
  - **Objetivo:** Comprobar que `GET /api/hora` ofrece al cliente la hora oficial del servidor para poder contrastarla con la del móvil.
  - **Justificación:** El frontend necesita una referencia fiable; la ruta es pública (no exige sesión) porque la hora no es un dato sensible.
  - **Salida esperada (éxito):** Devuelve 200 OK con un JSON que contiene: `ahora_utc` (con zona horaria, no «ingenua», y con una desviación máxima de 5 segundos respecto al reloj real), `zona` igual a `Europe/Madrid`, `fecha` igual a `hoy_madrid()` y `hora` con formato `HH:MM`.

#### 8.2: Defensa frente a relojes erróneos del cliente (Caja Negra e Integración)

- **`test_sonada_rechaza_fecha_local_con_mas_de_un_dia_de_diferencia`:**
  - **Objetivo:** Evitar que un móvil con la fecha muy desajustada registre tomas en días absurdos al avisar de que una alarma ha sonado.
  - **Justificación:** Análisis de valores límite sobre el campo `fecha_local` de `/api/alarmas/<id>/sonada`, comparándolo con el día de Madrid del servidor.
  - **Salida esperada (éxito):** Con una diferencia de 0, −1 o +1 días respecto a Madrid (cambio de día entre móvil y servidor) la petición se tolera y devuelve 200 OK.
  - **Salida alternativa (fallo forzado):** Con +5, −2 o +400 días de diferencia el servidor devuelve 400 Bad Request.
- **`test_peso_no_admite_fecha_futura_segun_madrid`:**
  - **Objetivo:** Comprobar que la validación de «fecha futura» del registro de peso usa el día de Madrid y no el del sistema.
  - **Justificación:** Se fija `hoy_madrid` a `2026-10-25` (día del cambio de hora de otoño, una fecha especialmente delicada).
  - **Salida esperada (éxito):** Registrar 65 kg con fecha `2026-10-25` devuelve 201 Created.
  - **Salida alternativa (fallo forzado):** Registrarlo con fecha `2026-10-26` devuelve 400 Bad Request.
- **`test_alarma_en_el_pasado_segun_madrid`:**
  - **Objetivo:** Comprobar que la validación de «alarma en el pasado» también se hace con el día de Madrid.
  - **Justificación:** Con `hoy_madrid` fijado a `2026-10-25`, se comprueba el margen de un día que admite la aplicación al crear alarmas.
  - **Salida esperada (éxito):** Una alarma con fecha `2026-10-24` (ayer) devuelve 201 Created.
  - **Salida alternativa (fallo forzado):** Una alarma con fecha `2026-10-22` devuelve 400 Bad Request.

---

### 9. Archivo: `backend/tests/test_ficha.py`

Este archivo contiene las pruebas de la ficha médica del paciente (alergias, enfermedades crónicas, medicación, grupo sanguíneo, contacto de emergencia, etc.), tanto de la función de validación como de la API y de las pantallas que la utilizan. Los datos de ficha son datos de salud, por lo que se comprueba especialmente que nunca se guarden valores corruptos y que ningún otro perfil pueda modificarlos.

#### 9.1: Validación de la ficha (`TestValidarFicha` - Caja Blanca)

Verifican la función pura `validar_ficha()` (`backend/ficha.py`), sin base de datos ni rutas. Devuelve la pareja *(datos limpios, error)*.

- **`test_normaliza`:**
  - **Objetivo:** Comprobar que los datos válidos se limpian y normalizan antes de guardarse.
  - **Salida esperada (éxito):** Una edad vacía se interpreta como «sin rellenar» (`None`); la altura admite coma decimal (`"170,5"` → `170.5`); el grupo sanguíneo se pasa a mayúsculas (`"o-"` → `"O-"`); se eliminan los espacios sobrantes de los textos; y los campos que no llegan quedan a `None`.
- **`test_rechaza_valores_malos`:**
  - **Objetivo:** Forzar el fallo de la validación con una batería de valores límite y tipos inesperados.
  - **Justificación:** Aplica la técnica de condiciones límite sobre cada campo de la ficha.
  - **Salida alternativa (fallo forzado):** Se rechazan, devolviendo error y sin datos limpios: edad fuera de rango (`121`, `-1`), no numérica (`"abc"`), booleana (`True`), decimal (`12.5`) o una lista; altura fuera de rango (`49`, `251`) o valores especiales (`"nan"`, `"inf"`); grupo sanguíneo inexistente (`"Z+"`) o no textual; teléfonos con letras, de más de 20 caracteres o demasiado cortos (`"12"`); y textos demasiado largos (alergias de más de 500 caracteres, nombre del contacto de más de 120) o de tipo erróneo.
- **`test_no_es_un_diccionario`:**
  - **Objetivo:** Verificar que la función no se rompe si el cuerpo recibido no es un objeto.
  - **Salida alternativa (fallo forzado):** Con `None`, una lista, un texto o un número, devuelve siempre un error.
- **`test_limites_exactos_validos`:**
  - **Objetivo:** Comprobar que los valores justo en el límite se aceptan (evitar errores de «uno de más o de menos»).
  - **Salida esperada (éxito):** Se aceptan edad `0` y `120`, altura `50` y `250`, y un texto de alergias de exactamente 500 caracteres.

#### 9.2: API y pantallas de la ficha médica (`TestFichaApi` - Caja Negra e Integración)

Requieren base de datos en memoria y heredan de `BaseTest`; todas las pruebas parten con la sesión de María (paciente) iniciada.

- **`test_guardar_y_leer`:**
  - **Objetivo:** Validar el ciclo completo de guardado y lectura de la ficha mediante `PUT` y `GET /api/mi-ficha`.
  - **Salida esperada (éxito):** `PUT` devuelve 200 OK; al leerla, la edad y la altura se conservan, el grupo sanguíneo aparece en mayúsculas (`A+`) y las alergias sin espacios sobrantes. Los datos aparecen también en `/api/mi-salud` (sección «Mis datos», incluido el contacto de emergencia como `Alberto (+34 600 000 001)`) y el teléfono queda guardado en el usuario.
- **`test_actualizar_no_duplica_la_ficha`:**
  - **Objetivo:** Garantizar que guardar la ficha varias veces actualiza la existente en lugar de crear otra.
  - **Salida esperada (éxito):** Tras dos guardados, solo existe un registro `MedicalProfile` de María y contiene el valor más reciente.
- **`test_vaciar_un_campo_lo_borra`:**
  - **Objetivo:** Comprobar que el paciente puede borrar un dato (por ejemplo, una alergia que ya no tiene).
  - **Salida esperada (éxito):** Al enviar un campo vacío, al leer la ficha ese campo es `None`.
- **`test_datos_malos_dan_400_y_no_cambian_nada`:**
  - **Objetivo:** Asegurar que un guardado inválido es atómico: o se guarda todo o no se guarda nada.
  - **Salida alternativa (fallo forzado):** Edad `200`, grupo sanguíneo `Z+`, teléfono `abc` o alergias de más de 500 caracteres devuelven 400 Bad Request y la ficha conserva lo guardado antes. Un cuerpo que no es un objeto JSON (una lista, o texto plano) también devuelve 400 y no borra la ficha.
- **`test_permisos`:**
  - **Objetivo:** Verificar que solo el propio paciente accede y modifica su ficha.
  - **Salida alternativa (fallo forzado):** Sin sesión, `GET` y `PUT` devuelven 401; con la sesión de un supervisor devuelven 403 y la ficha de María no se modifica.
- **`test_pantalla_del_paciente_enlaza_a_la_ficha`:**
  - **Objetivo:** Comprobar que la pantalla principal del paciente solo enlaza a la ficha médica, sin incluir sus formularios.
  - **Salida esperada (éxito):** `GET /` devuelve 200 OK, contiene el enlace `/ficha-medica` y no contiene el formulario `form-ficha`.
- **`test_pantalla_ficha_medica_tiene_los_formularios`:**
  - **Objetivo:** Verificar que la pantalla dedicada a la ficha incluye lo necesario para editarla.
  - **Salida esperada (éxito):** `GET /ficha-medica` devuelve 200 OK y contiene los formularios `form-ficha` y `form-peso`.
- **`test_pantalla_ficha_medica_exige_ser_paciente`:**
  - **Objetivo:** Proteger la vista de la ficha frente a usuarios no autorizados.
  - **Salida alternativa (fallo forzado):** Un usuario anónimo y un supervisor son redirigidos (HTTP 302).

---

### 10. Archivo: `backend/tests/test_supervisor_multi.py`

Este archivo verifica el soporte de **varios pacientes por supervisor**: la lista de pacientes, el aislamiento entre ellos y el correcto funcionamiento de las alertas y tomas cuando un supervisor atiende a más de una persona. Se apoya en una clase `BaseMulti`, que hereda de `BaseTest` (María, paciente de Alberto) y añade a **Pedro** (segundo paciente de Alberto), **Rosa** (paciente sin supervisor) y **Lucía** (supervisora sin pacientes). Incluye métodos auxiliares para crear usuarios, abrir una sesión independiente por usuario (`cli()`) y crear alertas SOS.

#### 10.1: Lista de pacientes del supervisor (`TestListaPacientes` - Caja Negra e Integración)

- **`test_lista_varios_pacientes`:**
  - **Objetivo:** Comprobar que `GET /api/supervisor/pacientes` devuelve a todos los pacientes vinculados.
  - **Salida esperada (éxito):** Alberto recibe a María y a Pedro; ambos con estado `OK`, sin SOS activo, sin tomas pendientes y sin última toma.
- **`test_paciente_con_sos_sale_primero`:**
  - **Objetivo:** Garantizar que la emergencia es lo primero que ve el supervisor.
  - **Salida esperada (éxito):** Si Pedro emite un SOS, aparece el primero de la lista con `sos_activo = true` y estado `SOS`, y el otro paciente mantiene su estado normal.
- **`test_tomas_pendientes_y_ultima_toma_por_paciente`:**
  - **Objetivo:** Verificar que los contadores se calculan por paciente y no se mezclan.
  - **Justificación:** Se crean para María dos tomas pendientes y una confirmada.
  - **Salida esperada (éxito):** María figura con 2 tomas pendientes y con fecha de última toma; Pedro sigue con 0 pendientes.

#### 10.2: Permisos entre pacientes y supervisores (`TestPermisos` - Caja Negra e Integración)

Refuerzan la privacidad de los datos médicos: un supervisor solo accede a los datos de sus pacientes.

- **`test_no_ve_pacientes_ajenos`:**
  - **Objetivo:** Asegurar que no se filtran pacientes entre supervisores.
  - **Salida esperada (éxito):** Lucía (sin pacientes) recibe una lista vacía `[]`, y la lista de Alberto no incluye a Rosa.
- **`test_listado_exige_sesion_de_supervisor`:**
  - **Objetivo:** Proteger el listado según sesión y rol.
  - **Salida alternativa (fallo forzado):** Sin sesión devuelve 401; con la sesión de un paciente devuelve 403.
- **`test_endpoints_por_paciente`:**
  - **Objetivo:** Validar la matriz de autorización de las rutas `/api/supervisor/pacientes/<id>/alertas` y `/api/supervisor/pacientes/<id>/medicacion`.
  - **Salida esperada (éxito):** Alberto obtiene 200 OK con sus dos pacientes (María y Pedro).
  - **Salidas alternativas (fallo forzado):** 403 para un paciente que no supervisa (Rosa), para otro supervisor no vinculado (Lucía sobre María) y para un identificador inexistente (no se revela si el paciente existe); 401 sin sesión; 403 si quien consulta es un paciente.
- **`test_no_atiende_alertas_ajenas`:**
  - **Objetivo:** Evitar que un supervisor no vinculado marque como atendida una alerta de otro paciente.
  - **Salida alternativa (fallo forzado):** Lucía recibe 403 al intentar atender el SOS de María y la alerta sigue `ACTIVA`.
  - **Salida esperada (éxito):** Alberto, supervisor vinculado, recibe 200 OK.

#### 10.3: Alertas y tomas con varios pacientes (`TestAlertasVariosPacientes` - Caja Negra e Integración)

- **`test_mis_alertas_trae_los_dos_sos_con_dependiente_id`:**
  - **Objetivo:** Comprobar que el supervisor recibe los SOS de todos sus pacientes y puede saber de quién es cada uno.
  - **Salida esperada (éxito):** `/api/mis-alertas` devuelve las dos alertas, cada una con su `dependiente_id`.
- **`test_atender_uno_no_apaga_el_otro`:**
  - **Objetivo:** Garantizar que atender la emergencia de un paciente no oculta la de otro.
  - **Salida esperada (éxito):** Tras atender el SOS de María (200 OK), `/api/mis-alertas` solo devuelve el de Pedro.
- **`test_tomas_supervisadas_trae_dependiente_id`:**
  - **Objetivo:** Verificar que las tomas pendientes indican a qué paciente pertenecen.
  - **Salida esperada (éxito):** Una toma pendiente de Pedro aparece en `/api/mis-tomas-supervisadas` con el `dependiente_id` de Pedro.

---

### 11. Archivo: `backend/tests/test_supervisor_salud.py`

Este archivo comprueba que el supervisor puede **consultar** (nunca modificar) los datos de salud de sus pacientes (peso, tomas de medicación y ficha) y que las pantallas del paciente y del supervisor muestran lo que corresponde a cada perfil tras la refactorización de la interfaz. Se apoya en una clase `BaseSalud`, que hereda de `BaseTest` y añade a **Pedro** (paciente sin supervisor) y **Lucía** (supervisora sin pacientes), además de datos de salud: María con 78 años, 160 cm, dos registros de peso (64 kg y 62 kg), la alergia «Penicilina» y dos tomas de «Pastilla» (una `CONFIRMADA` y otra `PENDIENTE`), y un registro de peso para Pedro.

#### 11.1: Endpoints de salud para el supervisor (`TestEndpointsSupervisor` - Caja Negra e Integración)

- **`test_supervisor_vinculado_ve_los_datos_de_su_paciente`:**
  - **Objetivo:** Verificar que Alberto accede a los datos de salud de María.
  - **Salida esperada (éxito):** `/peso` devuelve solo los pesos de María (64,0 y 62,0, en orden); `/tomas?dias=30` devuelve sus dos tomas (`CONFIRMADA` y `PENDIENTE`); `/salud` devuelve su edad (78) y su alergia (`Penicilina`).
- **`test_no_ve_pacientes_ajenos`:**
  - **Objetivo:** Asegurar el aislamiento de los datos médicos en las tres rutas (`peso`, `tomas`, `salud`).
  - **Salida alternativa (fallo forzado):** 403 si Alberto consulta a Pedro (no es su paciente), si Lucía consulta a María (no está vinculada) y si el identificador no existe (mismo código, para no revelar qué pacientes existen).
- **`test_sin_sesion_y_rol_incorrecto`:**
  - **Objetivo:** Proteger las rutas según sesión y rol.
  - **Salida alternativa (fallo forzado):** Sin sesión devuelve 401; un paciente (aunque consulte sus propios datos por esta ruta) recibe 403, ya que no es supervisor.
- **`test_el_supervisor_no_puede_modificar`:**
  - **Objetivo:** Garantizar que la vista del supervisor es de solo lectura.
  - **Justificación:** Se prueban todos los métodos de escritura (`POST`, `PUT`, `PATCH` y `DELETE`) sobre las tres rutas.
  - **Salida alternativa (fallo forzado):** Todos devuelven 405 Method Not Allowed y los registros de peso de María siguen siendo 2.
- **`test_dias_raros_no_rompen`:**
  - **Objetivo:** Análisis de valores límite sobre el parámetro `dias` de `/tomas`.
  - **Salida esperada (éxito):** Con `abc`, `0`, `-5` y `99999` la API no falla y devuelve 200 OK.

#### 11.2: Pantallas del paciente y del supervisor (`TestPantallas` - Caja Negra e Integración)

- **`test_pagina_de_salud_del_supervisor`:**
  - **Objetivo:** Comprobar que el supervisor dispone de una pantalla de salud por paciente (`/supervisor/salud/<id>`).
  - **Salida esperada (éxito):** Alberto recibe 200 OK; la página contiene la sección `seccion-salud-supervisor` y el atributo `data-paciente-id` con el identificador de María.
- **`test_pagina_bloqueada_para_otros`:**
  - **Objetivo:** Proteger la pantalla frente a accesos no autorizados.
  - **Salida alternativa (fallo forzado):** Se redirige (HTTP 302) a un usuario anónimo, a un paciente, a una supervisora no vinculada (Lucía) y también cuando el identificador no existe.
- **`test_pantalla_del_paciente_ya_no_tiene_graficos`:**
  - **Objetivo:** Verificar la separación de responsabilidades de la interfaz: los gráficos pasan a ser del supervisor.
  - **Salida esperada (éxito):** La pantalla principal del paciente no contiene `grafico-peso`, `grafico-tomas` ni `lista-historial`, ni el formulario `form-peso`; sí conserva los datos de arriba (`data-campo="peso"`) y el enlace a `/ficha-medica`, desde donde ahora se registra el peso.
- **`test_panel_del_supervisor_tiene_el_enlace`:**
  - **Objetivo:** Comprobar que el panel del supervisor permite llegar a la salud de cada paciente.
  - **Salida esperada (éxito):** `/supervisor` contiene el enlace `/supervisor/salud/<id de María>`.
- **`test_mi_salud_sigue_igual_tras_refactorizar`:**
  - **Objetivo:** Prueba de regresión: la refactorización de la lógica de salud no debe cambiar lo que ve el paciente en «Mis datos».
  - **Salida esperada (éxito):** `/api/mi-salud` sigue devolviendo la edad (78) y la alergia (`Penicilina`) de María.

---

### 12. Archivo: `backend/tests/test_pwa.py`

Este archivo contiene la suite `TestPWA`, dedicada a validar la infraestructura de la Progressive Web App (PWA) instalable (tarea 2.6): la validez del manifiesto web estándar, el ciclo de vida y cabeceras de red del Service Worker, la pantalla de contingencia sin conexión (*offline*) y la integración de los metadatos en las vistas HTML compartidas. Se apoya en `BaseTest` con la base de datos SQLite en memoria.

#### 12.1: Manifiesto Web e Instalabilidad (Caja Negra e Integración)

- **`test_manifest_accesible_y_campos_obligatorios`:**
  - **Objetivo:** Verificar que el archivo `manifest.webmanifest` se sirve correctamente, es un JSON sintácticamente válido y contiene todas las claves requeridas para que los navegadores lo consideren una aplicación instalable.
  - **Justificación:** Los navegadores (Chrome, Safari, Edge) exigen un conjunto estricto de campos para habilitar «Añadir a pantalla de inicio» e iniciar en modo independiente (*standalone*).
  - **Salida esperada (éxito):** `GET /static/manifest.webmanifest` devuelve 200 OK y un JSON que contiene: `name` (`"SaludOS"`), `short_name` (`"SOS"`), `start_url` (`"/"`), `display` (`"standalone"`), `theme_color` (`"#0F2C59"`), `background_color` (`"#F4F6F9"`) y una colección de iconos que incluye las resoluciones obligatorias `192x192` y `512x512`, así como una variante con propósito `maskable` (icono adaptativo para Android).

#### 12.2: Servicio y Seguridad del Service Worker (Caja Negra e Integración)

- **`test_service_worker_servido_desde_raiz_con_cabeceras`:**
  - **Objetivo:** Comprobar que el *Service Worker* se expone directamente desde la raíz (`/sw.js`) con las cabeceras HTTP de ámbito y control de caché obligatorias, y que respeta las reglas de seguridad médica.
  - **Justificación:** Por especificación W3C, un Service Worker solo puede controlar URLs de su mismo nivel jerárquico o inferiores; además, la respuesta no debe cachearse en el navegador para que las actualizaciones de la aplicación se apliquen de inmediato. Crucialmente, los datos de salud y las alertas SOS **nunca deben servirse desde la caché**.
  - **Salida esperada (éxito):** `GET /sw.js` devuelve 200 OK con tipo MIME `application/javascript`, la cabecera `Service-Worker-Allowed: /` y la directiva `Cache-Control` con `no-cache`. El contenido del script incluye la declaración del versionado de caché (`CACHE_VERSION`), la exclusión expresa de rutas `/api/` y el enlace a `/offline`.

#### 12.3: Respaldo y Modo Sin Conexión (Caja Negra)

- **`test_pagina_offline_disponible`:**
  - **Objetivo:** Verificar que la ruta de contingencia `GET /offline` está implementada, devuelve un estado HTTP 200 y ofrece una interfaz accesible con opciones de recuperación y emergencia.
  - **Justificación:** Es la pantalla que el Service Worker precachea y sirve al usuario cuando falla una navegación por pérdida de cobertura o corte de red. En una aplicación de salud es crítico no dejar al usuario desamparado.
  - **Salida esperada (éxito):** Devuelve 200 OK, el cuerpo HTML incluye el mensaje explicativo `"Sin conexión a internet"`, el control para `"Reintentar conexión"` y el enlace telefónico directo para emergencias médicas `tel:112`.

#### 12.4: Integración en la Plantilla Base (Caja Negra e Integración)

- **`test_base_html_incluye_metadatos_pwa_y_script`:**
  - **Objetivo:** Garantizar que todas las pantallas que heredan de `base.html` (comprobado sobre `/login`) inyectan en su `<head>` y `<body>` los elementos necesarios para activar la PWA.
  - **Justificación:** Asegura que tanto usuarios autenticados como no autenticados reciben la configuración para poder instalar la app desde el primer momento.
  - **Salida esperada (éxito):** El documento HTML resultante contiene el enlace al manifiesto (`<link rel="manifest">`), la etiqueta de color de tema (`<meta name="theme-color">`), el icono táctil de Apple (`<link rel="apple-touch-icon">`) y la carga del script cliente de registro `pwa.js`.


***

### 13. Archivo: `backend/tests/test_checkin.py`

Este archivo contiene las pruebas del check-in diario «Estoy bien». Comprueba la creación y validación del check-in, su configuración por parte del paciente, la información que recibe el supervisor, el sistema de avisos cuando el check-in no se realiza y los casos límite relacionados con fechas, horas y aislamiento entre pacientes. Todas las pruebas utilizan una base de datos SQLite en memoria mediante BaseTest.


#### 13.1: Realización del Check-in (Caja Negra e Integración)

- **`test_hacer_checkin`:**
  - **Objetivo:** Comprobar que un paciente puede realizar correctamente el *check-in* diario indicando su estado de ánimo.
  - **Justificación:** El registro diario del estado de ánimo constituye la funcionalidad central del seguimiento preventivo y debe quedar vinculado de forma inequívoca a la fecha local del paciente.
  - **Salida esperada (éxito):** Devuelve `201 Created` y almacena el registro de *check-in* asociado al paciente autenticado y a la fecha actual en zona horaria de Madrid.

- **`test_idempotente_no_duplica`:**
  - **Objetivo:** Comprobar que un paciente no puede generar varios registros de *check-in* para el mismo día.
  - **Justificación:** Evita la duplicidad de entradas en el historial clínico y garantiza que múltiples envíos accidentales desde el cliente no alteren ni sobreescriban la valoración diaria inicial.
  - **Salida esperada (éxito):** El primer *check-in* se crea correctamente y los intentos posteriores en la misma fecha no generan nuevos registros ni modifican el existente.

- **`test_datos_malos_dan_400`:**
  - **Objetivo:** Comprobar que el sistema rechaza datos de *check-in* no válidos.
  - **Justificación:** La validación estricta en el servidor impide almacenar estados de ánimo fuera del catálogo permitido o tipos de datos corruptos que comprometan la integridad de la base de datos.
  - **Salida esperada (fallo forzado):** Las peticiones con estados de ánimo inexistentes o con tipos de datos incorrectos devuelven `400 Bad Request`.

#### 13.2: Configuración Personal (Caja Negra y Seguridad)

- **`test_guardar_config`:**
  - **Objetivo:** Comprobar que el paciente puede configurar su hora límite para realizar el *check-in* y activar o desactivar los avisos.
  - **Justificación:** Permite adaptar el seguimiento diario a las rutinas individuales de cada paciente y respetar su preferencia sobre la recepción de alertas.
  - **Salida esperada (éxito):** La configuración se guarda correctamente y la respuesta devuelve los valores establecidos.

- **`test_config_permisos`:**
  - **Objetivo:** Comprobar que únicamente el paciente puede modificar su propia configuración del *check-in*.
  - **Justificación:** Protege la privacidad y autonomía del paciente frente a accesos anónimos o modificaciones no autorizadas por parte de otros roles del sistema.
  - **Salida esperada (fallo forzado):** Un usuario sin sesión recibe `401 Unauthorized` y un usuario con un rol que no corresponde al de paciente recibe `403 Forbidden`.

#### 13.3: Información para el Supervisor (Caja Negra e Integración)

- **`test_supervisor_ve_los_ultimos_14_dias`:**
  - **Objetivo:** Comprobar que el supervisor puede consultar el historial de *check-ins* de sus pacientes durante los últimos 14 días.
  - **Justificación:** Proporciona al supervisor una ventana temporal de dos semanas para detectar tendencias en el estado de ánimo o faltas de adherencia sin ambigüedad en los días sin registro.
  - **Salida esperada (éxito):** Se devuelven exactamente 14 días, indicando correctamente si el paciente realizó el *check-in* y su estado de ánimo.

- **`test_estado_hoy_pendiente_y_no_realizado`:**
  - **Objetivo:** Comprobar que el sistema distingue correctamente entre un *check-in* pendiente, uno no realizado y uno desactivado según la hora actual y la configuración del paciente.
  - **Justificación:** Evita falsas alarmas antes de que venza el plazo diario configurado por el paciente y refleja con precisión cuándo el seguimiento se encuentra deshabilitado.
  - **Salida esperada (éxito):** Antes de la hora límite aparece como `PENDIENTE`, después como `NO_REALIZADO` y, si está desactivado, como `DESACTIVADO`.

- **`test_no_ve_pacientes_ajenos`:**
  - **Objetivo:** Comprobar que un supervisor no puede consultar la información de pacientes que no están bajo su supervisión.
  - **Justificación:** Garantiza el aislamiento de datos médicos sensibles entre distintos supervisores cumpliendo el principio de mínimo privilegio.
  - **Salida esperada (fallo forzado):** La petición devuelve `403 Forbidden`.

#### 13.4: Avisos por Check-in No Realizado (Integración y Lógica de Negocio)

- **`test_avisa_a_la_hora_limite_y_solo_una_vez`:**
  - **Objetivo:** Comprobar que el sistema genera un aviso cuando un paciente no ha realizado el *check-in* a la hora límite y que no lo repite innecesariamente.
  - **Justificación:** Asegura la detección oportuna de posibles incidencias o falta de actividad sin saturar al paciente ni al supervisor con notificaciones duplicadas.
  - **Salida esperada (éxito):** Se genera un único aviso para el paciente que no ha realizado el *check-in*.

- **`test_sin_aviso_si_ya_hizo_el_checkin`:**
  - **Objetivo:** Comprobar que un paciente que ya ha realizado el *check-in* no genera ningún aviso de incumplimiento.
  - **Justificación:** Evita notificaciones erróneas o molestas a usuarios que ya han cumplido con su seguimiento dentro del plazo establecido.
  - **Salida esperada (éxito):** No se genera ningún aviso.

#### 13.5: Integración del Sistema de Avisos (Integración)

- **`test_el_tick_de_p4_incluye_los_avisos_de_checkin`:**
  - **Objetivo:** Comprobar que el proceso periódico del sistema (`tick`) ejecuta correctamente el mecanismo de avisos del *check-in*.
  - **Justificación:** Garantiza que la evaluación de vencimientos horarios funciona de manera autónoma dentro del planificador global de tareas en segundo plano sin requerir intervención manual.
  - **Salida esperada (éxito):** La ejecución del `tick` finaliza correctamente y contabiliza los avisos de *check-in* generados.


***

### 14. Archivo: `backend/tests/test_alarmas_nativas.py`
Pruebas unitarias y de integración para `frontend/static/alarmas_nativas.js` ejecutadas en un entorno aislado con Node.js que simula `LocalNotifications` (Capacitor), la red (`fetch`), el DOM y `conexion.js` (se omiten si Node.js no está instalado).

#### 14.1: Funciones Puras (Caja Blanca)

- **`test_dia_de_la_semana_de_python_a_capacitor` y `test_el_id_de_la_notificacion_guarda_alarma_y_slot`:**
  - **Objetivo:** Comprobar la conversión de días de Python (`0`–`6`) a Capacitor (`1`–`7`) y la codificación reversible de `alarmaId` y *slot* en el ID de notificación.
  - **Justificación:** Evita desfases de calendario entre backend y Android y permite identificar cada ocurrencia al cancelarla o posponerla.
  - **Salida esperada (éxito):** Devuelve `[2, 3, 4, 5, 6, 7, 1]` para los días y `{'id': 1237, 'alarma': 123, 'slot': 7}` para `(123, 7)`.

- **`test_alarma_de_una_vez_futura` y `test_sin_dosis_el_cuerpo_es_generico`:**
  - **Objetivo:** Verificar la construcción de notificaciones puntuales futuras con dosis o con mensaje genérico si la dosis está vacía.
  - **Justificación:** Asegura que las notificaciones incluyen canal, hora local exacta, `allowWhileIdle` y un texto legible aunque falte la dosis.
  - **Salida esperada (éxito):** Genera `id=30`, `channelId='alarmas'`, `schedule.at='2026-11-27T10:30'` y `body` igual a `'Dosis: 500 mg'` o `'Es la hora de tu recordatorio'`.

- **`test_no_se_programa_si_esta_pasada_desactivada_eliminada_o_rara`:**
  - **Objetivo:** Comprobar que se descartan alarmas pasadas, desactivadas, eliminadas, sin fecha o con hora mal formada (`'9:5'`).
  - **Justificación:** Impide programar avisos obsoletos, borrados o con datos corruptos en el planificador del dispositivo.
  - **Salida esperada (fallo forzado):** Devuelve una lista vacía `[]` en todos los casos.

- **`test_diaria_ya_empezada_se_repite_cada_dia`, `test_lunes_a_viernes_una_por_dia`, `test_sabado_y_domingo_el_domingo_es_el_dia_1`, `test_siete_dias_equivale_a_diaria_y_los_repetidos_no_duplican`, `test_repetitiva_que_aun_no_ha_empezado_solo_programa_la_primera` y `test_la_huella_cambia_si_cambia_algo_y_no_si_no`:**
  - **Objetivo:** Validar la programación repetitiva (diaria, lunes a viernes, fin de semana, deduplicación e inicio futuro) y el cálculo de la huella (`firma`).
  - **Justificación:** Garantiza repeticiones exactas por *slot* sin avisos prematuros ni duplicados, y permite detectar cambios reales al sincronizar.
  - **Salida esperada (éxito):** Usa `schedule.on` según los días (domingo=`1`), `schedule.at` si aún no ha empezado, simplifica 7 días a 1 diaria y cambia la huella solo si varía hora o dosis.

#### 14.2: Arranque, Permisos y Sincronización (Caja Negra e Integración)

- **`test_al_arrancar_prepara_el_canal_y_los_botones`:**
  - **Objetivo:** Comprobar la inicialización del módulo (`iniciar()`) con su canal, botones de acción y *listeners*.
  - **Justificación:** Prepara sonido, vibración y acciones interactivas en Android antes de recibir notificaciones.
  - **Salida esperada (éxito):** Crea el canal `'alarmas'`, registra `['ya-lo-hice', 'posponer']`, suscribe ambos *listeners* y deja `activo=True`.

- **`test_programa_las_alarmas_nuevas`, `test_sincronizar_dos_veces_lo_mismo_no_toca_nada`, `test_al_cambiar_la_hora_solo_se_reprograma_esa_alarma`, `test_al_desactivar_una_alarma_se_cancela_su_notificacion` y `test_el_recordatorio_pospuesto_se_respeta_mientras_la_alarma_sigue_activa`:**
  - **Objetivo:** Verificar la sincronización diferencial e idempotente (altas, cambios de hora, desactivación y respeto de notificaciones pospuestas).
  - **Justificación:** Evita reprogramar alarmas sin cambios, actualiza solo la modificada y protege aplazamientos en curso mientras la alarma siga activa.
  - **Salida esperada (éxito):** Programa nuevas (`[30]`), omite llamadas sin cambios, reprograma solo `[20]` al editarla, cancela al desactivar y mantiene `id=39` hasta eliminar la alarma.

- **`test_sin_permiso_no_programa_nada_y_enseña_el_aviso_con_su_boton` y `test_con_permiso_pero_sin_alarmas_exactas_lleva_a_los_ajustes`:**
  - **Objetivo:** Comprobar el bloqueo de programación y los avisos en pantalla cuando faltan permisos de notificaciones o de alarmas exactas.
  - **Justificación:** Evita fallos silenciosos y guía al usuario directamente a los ajustes del sistema mediante el botón del banner.
  - **Salida esperada (fallo forzado):** `pendientes=[]`, banner visible con texto de `'notificaciones'` o `'Alarmas y recordatorios'` y llamada a `changeExactNotificationSetting` al pulsar.

- **`test_con_todo_concedido_no_molesta_con_ningun_aviso`, `test_sin_alarmas_tampoco_molesta_aunque_falte_el_permiso`, `test_al_crear_una_alarma_pide_el_permiso_y_si_se_concede_programa` y `test_si_el_paciente_rechaza_el_permiso_se_le_indica_como_activarlo`:**
  - **Objetivo:** Validar cuándo ocultar el banner y el flujo de solicitud de permisos al crear una alarma (`alCrearAlarma`).
  - **Justificación:** No interrumpe si todo está correcto o no hay alarmas, y pide el permiso en contexto o indica ir a `'Ajustes del móvil'` si se rechaza.
  - **Salida esperada (éxito / fallo forzado):** Banner oculto sin alarmas o con permisos; tras `requestPermissions`, pasa a `1` pendiente si se concede o muestra instrucciones si se deniega.

- **`test_en_un_navegador_normal_todo_es_inofensivo`:**
  - **Objetivo:** Comprobar que las funciones públicas no realizan operaciones fuera del entorno nativo de Capacitor.
  - **Justificación:** Permite reutilizar el mismo código frontend en navegadores convencionales sin errores.
  - **Salida esperada (éxito):** `activo=False` y `llamadas=[]`.

#### 14.3: Interacción y Botones de la Notificación (Caja Negra e Integración)

- **`test_ya_lo_hice_con_la_alarma_vencida_registra_y_confirma`, `test_ya_lo_hice_si_la_app_ya_registro_la_toma_confirma_las_pendientes` y `test_ya_lo_hice_limpia_la_bandeja_y_cancela_la_pospuesta`:**
  - **Objetivo:** Comprobar el flujo completo del botón `'ya-lo-hice'` (registrar/confirmar toma, limpiar la bandeja y cancelar pospuestas).
  - **Justificación:** Permite confirmar tomas desde la notificación sin duplicar registros y elimina avisos ya resueltos sin tocar otras alarmas.
  - **Salida esperada (éxito):** Llama a `/api/alarmas/3/sonada` y `/api/tomas/77/confirmar` (o `/api/mis-tomas-pendientes` y `/api/tomas/5/confirmar`), retira `30`, cancela `39` y ejecuta `cerrarAviso` y `recargar`.

- **`test_si_la_red_falla_no_se_rompe_nada_ni_se_avisa_de_algo_que_no_ocurrio`:**
  - **Objetivo:** Verificar la tolerancia a fallos cuando las rutas de la API devuelven errores `404`.
  - **Justificación:** Impide cerrar el aviso o simular una confirmación exitosa si falló la comunicación con el servidor.
  - **Salida esperada (fallo forzado):** No lanza excepciones y `registro` queda vacío (`[]`).

- **`test_posponer_programa_una_notificacion_nueva_dentro_de_10_minutos`, `test_tocar_la_notificacion_sin_boton_no_hace_nada_aqui` y `test_las_notificaciones_que_no_son_nuestras_se_ignoran`:**
  - **Objetivo:** Comprobar el aplazamiento de 10 minutos (`'posponer'`) y que toques simples (`'tap'`) o notificaciones ajenas se ignoran.
  - **Justificación:** Ofrece un aplazamiento rápido respetando las responsabilidades de `conexion.js` y evitando procesar avisos externos.
  - **Salida esperada (éxito / fallo forzado):** `'posponer'` programa `id=39` a ~10 min (`pospuesta=True`) y actualiza `conexion.js`; `'tap'` y notificaciones sin `extra` no realizan llamadas.

- **`test_con_la_app_abierta_la_notificacion_recibida_se_quita_de_la_bandeja`, `test_una_pospuesta_con_la_app_abierta_reabre_el_aviso_y_no_se_quita_de_la_bandeja` y `test_al_confirmar_un_aviso_en_pantalla_se_limpia_la_notificacion_de_esa_alarma`:**
  - **Objetivo:** Validar la recepción en primer plano (`_alRecibir`) y la limpieza de notificaciones al confirmar desde la web (`alConfirmar`).
  - **Justificación:** Mantiene sincronizada la bandeja del móvil con la pantalla de la app, evitando duplicados pero conservando respaldo en pospuestas.
  - **Salida esperada (éxito):** Las normales en primer plano y las confirmadas en web retiran `30` (y cancelan `39` al confirmar); las pospuestas llaman a `reabrir(3)` sin retirarse.

---

### 15. Archivo: `backend/tests/test_notificaciones.py` (30 tests)
Cubre el ciclo completo de notificaciones push (FCM), preferencias por usuario y el endpoint periódico `/interno/tick` (riesgos 3.30 y 3.33).
* **Registro y limpieza de dispositivos:** `test_registro_dispositivo_sin_sesion_da_401`, `test_registro_dispositivo_token_invalido_da_400`, `test_registro_dispositivo_exitoso`, `test_registro_dispositivo_reasigna_token_existente`, `test_desregistro_dispositivo_por_token`, `test_desregistro_todos_dispositivos_usuario`, `test_limpieza_token_invalido_fcm`.
* **Envío SOS y alertas:** `test_enviar_a_usuario_sin_dispositivos_devuelve_cero`, `test_enviar_a_usuario_con_dispositivo_registrado`, `test_enviar_a_supervisores_de_paciente_vinculado`, `test_enviar_a_supervisores_paciente_sin_supervisores`, `test_sos_dispara_push_a_supervisores`, `test_sos_repetido_no_duplica_push`, `test_sos_devuelve_dispositivos_notificados_cero`, `test_atender_alerta_envia_push_al_paciente`.
* **Tick periódico, idempotencia y privacidad:** `test_tick_sin_token_da_403`, `test_tick_token_incorrecto_da_403`, `test_tick_token_correcto_devuelve_200`, `test_idempotencia_helpers_ya_avisado`, `test_toma_sin_confirmar_15_minutos_aviso_unico`, `test_toma_sin_confirmar_con_cero_dispositivos_no_marca_avisado`, `test_toma_sin_confirmar_cuerpo_generico_sin_datos_medicos`.
* **Preferencias de notificación (HU 45):** `test_obtener_preferencias_sin_sesion_da_401`, `test_obtener_preferencias_por_defecto_todo_true`, `test_actualizar_preferencias_sin_sesion_da_401`, `test_actualizar_preferencias_cuerpo_invalido_da_400`, `test_actualizar_preferencias_exitoso`, `test_actualizar_preferencias_sos_no_se_desactiva_nunca`, `test_envio_respeta_preferencias_desactivadas`, `test_envio_con_dos_supervisores_respeta_preferencias_individuales`.

### 16. Archivo: `backend/tests/test_backup_pg.py` (22 tests)
Valida el script `backend/backup_pg.py` de copias de seguridad y restauración para PostgreSQL (HU 9 y riesgo 3.44): formato de nombre con fecha, ejecución de `pg_dump --format=custom`, generación y comprobación de recuentos `.recuentos.json`, verificación con `pg_restore --list`, rotación con `--conservar`, rechazo de restauración sobre producción sin `--forzar`, y prueba de ida y vuelta contra PostgreSQL real cuando `TEST_DATABASE_URL` y `PG_BIN` están disponibles.

### 17. Archivo: `backend/tests/test_config_bd.py` (21 tests)
Comprueba `backend/config_bd.py`: normalización de URLs de PostgreSQL (`postgres://` → `postgresql://`), selección de opciones de pool del motor, enmascaramiento de contraseñas en logs (`describir_url`) y detección de bases en memoria (`es_memoria`).

### 18. Archivo: `backend/tests/test_entorno_tests.py` (8 tests)
Valida `backend/tests/entorno_tests.py`: uso por defecto de SQLite en memoria, aceptación de PostgreSQL local de pruebas, rechazo de bases remotas o de producción sin exponer contraseñas, y configuración de zona UTC en PostgreSQL (riesgo 3.27).

### 19. Archivo: `backend/tests/test_migraciones.py` (7 tests)
Comprueba `backend/migraciones.py` y las migraciones Alembic: creación de esquema desde cero, coherencia con `models.py`, idempotencia al aplicar dos veces, marcado de base existente sin perder datos y relleno de `username` para registros previos.

### 20. Archivo: `backend/tests/test_migrar_sqlite_a_postgres.py` (17 tests)
Valida `backend/migrar_sqlite_a_postgres.py`: copia íntegra de tablas conservando booleanos y fechas, apertura del origen en solo lectura, rechazo de destinos no vacíos, reversión transaccional si fallan recuentos o hay errores, modo simulacro, seguridad ante credenciales y ajuste de secuencias en PostgreSQL.

---

## 3. Ejecución y comprobación automática

*   **Batería completa (321 pruebas automáticas en `backend/tests/`):** desde la carpeta `backend`, con `python -m unittest discover -v`. Antes conviene hacer una copia con `python backup_bd.py`. En Windows hace falta tener instalado el paquete `tzdata` (`pip install -r backend/requirements.txt`).
*   **En GitHub Actions (CI):** el flujo `.github/workflows/ci.yml` ejecuta toda la batería en dos trabajos:
    1. `tests-python`: SQLite en memoria con cobertura mínima del 60 %.
    2. `tests-postgres`: servicio PostgreSQL 16 real, comprobando `flask --app app db upgrade`, `flask --app app db check` y la batería completa de tests (incluida la concurrencia básica sobre PostgreSQL).
*   **Latencia, concurrencia y JavaScript:**
    - *JavaScript:* la lógica del navegador se valida estáticamente en CI con ESLint (`no-undef` como error) y la lógica de `alarmas_nativas.js` cuenta además con 34 pruebas unitarias automatizadas en `test_alarmas_nativas.py`.
    - *Concurrencia y latencia:* la concurrencia de escritura en base de datos se valida en `tests-postgres` sobre PostgreSQL 16 (y en `test_p5.py` para SQLite), mientras que la latencia en dispositivo real, red móvil y UI se verifica mediante la lista de comprobaciones de [doc/PRUEBAS_MANUALES.md](https://github.com/acueva03/PROYECTO-APP-SALUD/blob/main/doc/PRUEBAS_MANUALES.md) antes de cada entrega.