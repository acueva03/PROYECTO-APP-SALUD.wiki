# Pruebas Unitarias Automáticas

## 1. Introducción
Siguiendo los principios de las **Estrategias de pruebas orientadas a objetos**, el objetivo principal de nuestras pruebas es encontrar el mayor número posible de errores aplicando una cantidad razonable de esfuerzo. En nuestro entorno ágil, la construcción de software exige que verifiquemos continuamente la fiabilidad de nuestro código.

Para ello, hemos implementado **Pruebas de Unidad**, que representan la forma más básica de probar el software. Según la teoría aplicada en este proyecto, estas pruebas:
*   Se centran en las unidades más pequeñas (clases y sus métodos/operaciones).
*   Responden a la pregunta: *"¿El código hace siempre lo que quiero? ¿Puedo confiar en él?"*.
*   Cumplen con propiedades estrictas: son **automáticas, repetibles, independientes, completas y profesionales**.
*   Evalúan diferentes caminos independientes, el manejo de errores y, muy importante, las **condiciones límite**.

Para ejecutar esta suite, utilizamos el framework estándar `unittest` de Python, que nos permite instanciar un *Test Fixture* (una base de datos SQLite en memoria que se crea y destruye en cada prueba) para asegurar la total independencia de los casos de prueba (*Test Cases*).

---

## 2. Casos de Prueba (Test Cases)

A continuación, se documentan las 6 pruebas unitarias implementadas en `backend/test_app.py`, diseñadas para forzar fallos, evaluar condiciones límite y garantizar la seguridad del sistema.

### 2.1. `test_encriptacion_password` (Seguridad de Modelos)
*   **Objetivo:** Verificar que las contraseñas de los usuarios se encriptan correctamente y que el sistema es capaz de validar coincidencias. Mitiga el **Riesgo 3.5**.
*   **Justificación como prueba unitaria:** Es una prueba pura de caja blanca sobre la unidad más pequeña posible: los métodos `set_password` y `check_password` de la clase `User`. No requiere interacción con rutas de red.
*   **Salida Esperada (Éxito):** La función `check_password` debe devolver `True` si se introduce la contraseña correcta, y el hash almacenado no debe coincidir jamás con la contraseña en texto plano.
*   **Salida Alternativa (Fallo forzado):** Si se introduce una contraseña incorrecta (ej. "clave_incorrecta"), el método debe devolver `False`.

### 2.2. `test_emision_sos_seguridad` (Control de Sesión)
*   **Objetivo:** Garantizar que el botón de emergencias (SOS) está protegido y que registra correctamente la alerta en la base de datos si el usuario es legítimo.
*   **Justificación como prueba unitaria:** Comprueba el camino de manejo de errores de la ruta `/api/sos` analizando la respuesta de la API dependiendo del estado de la sesión (Test Fixture).
*   **Salida Esperada (Éxito):** Con una sesión iniciada de un usuario "dependiente", la API devuelve un código HTTP `201 Created`, y la alerta se almacena en la tabla `AlertSOS` con estado `ACTIVA`.
*   **Salida Alternativa (Fallo forzado):** Si se lanza una petición sin haber iniciado sesión, el sistema intercepta el intento y devuelve un código HTTP `401 Unauthorized`.

### 2.3. `test_crear_alarma_limites` (Análisis de Valores Límite)
*   **Objetivo:** Validar que el servidor rechaza datos ilógicos al programar una alarma, protegiendo la integridad del sistema de recordatorios.
*   **Justificación como prueba unitaria:** Aplica la técnica de pruebas de **condiciones límite**, verificando que el código que procesa las fechas y horas rechaza valores fuera de rango antes de tocar la base de datos.
*   **Salida Esperada (Éxito):** Con formato de hora válido y una fecha en el futuro, se devuelve un `201 Created` y la alarma se guarda.
*   **Salida Alternativa (Fallo forzado):** Si la hora tiene un formato inválido (ej. "25:99") o si la fecha pertenece al pasado, el servidor aborta la operación devolviendo un `400 Bad Request`.

### 2.4. `test_control_roles_autorizacion` (Autorización)
*   **Objetivo:** Asegurar que los perfiles "supervisor" y "dependiente" están estrictamente aislados y no pueden ejecutar acciones del otro perfil.
*   **Justificación como prueba unitaria:** Evalúa los caminos independientes lógicos (las bifurcaciones `if usuario.rol != 'X'`) dentro de los controladores de las rutas de Flask.
*   **Salida Esperada (Éxito/Fallo forzado):** 
    *   Si un "dependiente" intenta acceder al panel web `/supervisor`, es expulsado y el sistema devuelve un HTTP `302 Found` (Redirección al login).
    *   Si un "supervisor" intenta ejecutar un POST a `/api/sos`, la API le deniega la acción devolviendo un HTTP `400 Bad Request`.

### 2.5. `test_registro_peso_limites` (Validación de Métricas)
*   **Objetivo:** Comprobar la robustez del endpoint de registro de peso, asegurando que los datos médicos guardados sean realistas.
*   **Justificación como prueba unitaria:** Aplica pruebas de validación de límites de caja blanca sobre la conversión de tipos (strings a floats) y rangos matemáticos (20 kg - 300 kg).
*   **Salida Esperada (Éxito):** Registrar un peso normal (ej. 65 kg) en la fecha actual devuelve un `201 Created`.
*   **Salida Alternativa (Fallo forzado):** Introducir un peso irreal (ej. 10 kg) o asignar el registro a una fecha del futuro devuelve un `400 Bad Request`.

### 2.6. `test_flujo_alarma_sonada_confirmada` (Confirmación de recordatorio)
*   **Objetivo:** Validar el ciclo de vida completo de la toma de una medicación: desde que la alarma se dispara en el frontend hasta que el paciente confirma que se la ha tomado.
*   **Justificación como prueba unitaria/integración:** Integra dos componentes del modelo (`Alarm` y `RegistroToma`). Verifica el cambio de estados en cascada y que las entidades se actualizan correctamente tras una secuencia de eventos.
*   **Salida Esperada (Éxito):** 
    1. Simular que suena devuelve `200 OK` y crea un `RegistroToma` en estado `PENDIENTE`.
    2. Enviar la confirmación actualiza ese registro a `CONFIRMADA` devolviendo `200 OK`.
*   **Salida Alternativa:** Si se intenta confirmar un ID de registro que no existe, el sistema debe devolver un `404 Not Found`.