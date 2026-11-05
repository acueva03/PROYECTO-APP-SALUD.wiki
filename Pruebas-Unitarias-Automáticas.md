## 1. Introducción
Siguiendo los principios de las **Estrategias de pruebas orientadas a objetos**, el objetivo principal de nuestras pruebas es encontrar el mayor número posible de errores aplicando una cantidad razonable de esfuerzo. En nuestro entorno ágil, la construcción de software exige que verifiquemos continuamente la fiabilidad de nuestro código.

Para ello, hemos implementado **Pruebas de Unidad**, que representan la forma más básica de probar el software. Según la teoría aplicada en este proyecto, estas pruebas:
*   Se centran en las unidades más pequeñas (clases y sus métodos/operaciones).
*   Responden a la pregunta: *"¿El código hace siempre lo que quiero? ¿Puedo confiar en él?"*.
*   Cumplen con propiedades estrictas: son **automáticas, repetibles, independientes, completas y profesionales**.
*   Evalúan diferentes caminos independientes, el manejo de errores y, muy importante, las **condiciones límite**.

Para ejecutarlas, utilizamos el framework estándar `unittest` de Python, que nos permite instanciar un *Test Fixture* (una base de datos SQLite en memoria que se crea y destruye en cada prueba) para asegurar la total independencia de los casos de prueba (*Test Cases*).

---

## 2. Casos de Prueba (Test Cases)

A continuación se documentan las pruebas divididas por bloques y archivos en los que están ubicadas. Todas buscan forzar fallos, evaluar condiciones límite y asegurar la integridad de la base de datos y la gestión de usuarios.

### Bloque 1: Lógica de la Base de Datos, Control de Rutas y Roles (Caja Blanca e Integración)
**Ubicación:** `TestAppSalud` en `test_app.py`

#### 2.1. `test_encriptacion_password` (Seguridad de Modelos)
*   **Objetivo:** Probar la lógica interna de los modelos (Caja Blanca). Verifica que los métodos `set_password` y `check_password` en la clase `User` encripten correctamente las contraseñas y validen coincidencias, mitigando el Riesgo 3.5.
*   **Justificación como prueba unitaria:** Es una prueba pura de caja blanca sobre la unidad más pequeña posible: los métodos de clase, sin requerir interacción con rutas de red.
*   **Salida Esperada (Éxito):** La función `check_password` debe devolver `True` si se introduce la contraseña correcta. El hash almacenado no debe coincidir jamás con la contraseña en texto plano.
*   **Salida Alternativa (Fallo forzado):** Si se introduce una contraseña incorrecta (ej. "clave_incorrecta"), el método debe devolver `False`.

#### 2.2. `test_emision_sos_seguridad` (Control de Sesión)
*   **Objetivo:** Probar la seguridad de la ruta `/api/sos` (Caja Negra y límites). Garantiza que el botón de emergencias está protegido y registra la alerta si el usuario es legítimo.
*   **Justificación como prueba unitaria:** Comprueba el camino de manejo de errores de la ruta dependiendo del estado de la sesión, integrando el controlador de la ruta y la persistencia en base de datos.
*   **Salida Esperada (Éxito):** Con una sesión iniciada de un usuario "dependiente", la API devuelve HTTP 201 Created y la alerta se almacena como `ACTIVA` en `AlertSOS`.
*   **Salida Alternativa (Fallo forzado):** Si se lanza la petición sin sesión iniciada, el sistema devuelve un HTTP 401 Unauthorized.

#### 2.3. `test_crear_alarma_limites` (Análisis de Valores Límite)
*   **Objetivo:** Probar el control de errores de la ruta `/api/alarmas`. Valida que el servidor rechace datos ilógicos al programar una alarma, protegiendo la integridad del sistema.
*   **Justificación como prueba unitaria:** Aplica pruebas de condiciones límite verificando que el código que procesa fechas y horas rechaza valores fuera de rango antes de guardarlos.
*   **Salida Esperada (Éxito):** Con un formato de hora válido y una fecha en el futuro, devuelve HTTP 201 Created y guarda la alarma.
*   **Salida Alternativa (Fallo forzado):** Si la hora es inválida (ej. "25:99") o la fecha es del pasado, el servidor aborta y devuelve HTTP 400 Bad Request.

#### 2.4. `test_control_roles_autorizacion` (Autorización)
*   **Objetivo:** Asegurar que los roles "supervisor" y "dependiente" están aislados y no pueden acceder o realizar acciones del otro perfil.
*   **Justificación como prueba unitaria:** Evalúa los caminos independientes lógicos (las bifurcaciones if rol != 'X') dentro de los controladores de las rutas Flask.
*   **Salida Esperada (Éxito/Fallo forzado):**
    *   Si un "dependiente" intenta acceder a `/supervisor`, es expulsado devolviendo HTTP 302 Found (redirección al login).
    *   Si un "supervisor" intenta ejecutar un POST a `/api/sos`, devuelve HTTP 400 Bad Request.

#### 2.5. `test_registro_peso_limites` (Validación de Métricas)
*   **Objetivo:** Comprobar la robustez del registro de peso en la API de salud (Bloque C), asegurando que los datos guarden valores realistas y fechas correctas.
*   **Justificación como prueba unitaria:** Aplica pruebas de validación de límites (Caja Blanca) sobre conversiones de tipos y rangos numéricos.
*   **Salida Esperada (Éxito):** Registrar un peso normal (ej. 65 kg) en la fecha actual devuelve HTTP 201 Created.
*   **Salida Alternativa (Fallo forzado):** Un peso irreal (ej. 10 kg) o una fecha futura devuelve HTTP 400 Bad Request.

#### 2.6. `test_flujo_alarma_sonada_confirmada` (Confirmación de recordatorio)
*   **Objetivo:** Simular el ciclo de vida real de un medicamento (Bloque B). Validar la integración entre la alarma que suena y la posterior confirmación del paciente.
*   **Justificación como prueba de integración:** Evalúa la interacción y el cambio de estados en cascada entre los modelos `Alarm` y `RegistroToma` tras una secuencia de eventos.
*   **Salida Esperada (Éxito):**
    1.  Simular el evento sonada devuelve 200 OK y crea un `RegistroToma` en estado `PENDIENTE`.
    2.  Enviar la confirmación actualiza el registro a `CONFIRMADA`, devolviendo 200 OK.
*   **Salida Alternativa:** Confirmar un ID de registro inexistente devuelve 404 Not Found.

#### 2.7. `test_alarma_dias_y_eliminar` (Motor de Tiempo)
*   **Objetivo:** Verificar la lógica de persistencia y cálculo del motor de tiempo al crear una alarma específica por días (ej: "Lunes a viernes") y su eliminación.
*   **Justificación como prueba de integración:** Combina el cálculo de fechas futuras con la persistencia, verificando el comportamiento en saltos de días.
*   **Salida Esperada (Éxito):**
    1. Si hoy es sábado y se pide entre semana, la alarma se guarda para el día 0 (Lunes).
    2. Al eliminarla, devuelve código 200.
    3. Una consulta posterior a esa misma alarma devuelve un 404 (No encontrada).

---

### Bloque 2: Validaciones de Seguridad y Formato (Caja Blanca)
**Ubicación:** `TestValidaciones` en `test_registro.py`

Estas pruebas verifican funciones matemáticas y expresiones regulares aislando la lógica sin tocar la base de datos. Se busca romper los algoritmos forzando condiciones límite en los inputs.

#### 2.8. `test_username_valido` y `test_username_invalido`
*   **Objetivo:** Verificar el control del *regex* que dicta si un nombre de usuario tiene un formato aceptable.
*   **Justificación como prueba unitaria:** Evaluación de límites de caja blanca sobre expresiones regulares de validación pura.
*   **Salida Esperada (Éxito):** Ante formatos correctos (3 a 30 caracteres, minúsculas, números), devuelve `None`.
*   **Salida Alternativa (Fallo forzado):** Si un usuario intenta usar "Ana perez", tildes, o un salto de línea, devuelve un mensaje de error específico.

#### 2.9. `test_password_valida` y `test_password_invalida`
*   **Objetivo:** Comprobar que la contraseña cumple con la longitud y composición mínima.
*   **Justificación como prueba unitaria:** Estructural, recorriendo todos los caminos del algoritmo (validación de longitud, letras, números).
*   **Salida Esperada (Éxito):** `None` si la clave es robusta.
*   **Salida Alternativa (Fallo forzado):** Mensajes estrictos si la contraseña es corta o carece de números ("La contraseña debe tener al menos 8 caracteres").

#### 2.10. `test_normalizar_y_username_desde_nombre`
*   **Objetivo:** Comprobar la lógica de limpieza y migración de texto de usuarios antiguos sin romper el sistema.
*   **Justificación como prueba unitaria:** Validación directa de funciones auxiliares matemáticas/string.
*   **Salida Esperada (Éxito):** El texto " PeDrO " se limpia y almacena como "pedro", y un nombre antiguo como "José Luis" se migra correctamente a "joseluis".

---

### Bloque 3: Rutas de Registro, Aislamiento y Migración (Caja Negra e Integración)
**Ubicación:** `TestRegistro` en `test_registro.py`

Estas pruebas simulan el uso de la aplicación interactuando con la red a través de rutas web (vistas), comprobando la integridad en las sesiones y base de datos de los flujos de creación de cuentas.

#### 2.11. `test_registro_correcto`
*   **Objetivo:** Validar el "camino feliz" donde un usuario rellena el formulario de registro correctamente.
*   **Justificación como prueba de integración:** Integra la ruta POST web, la invocación de utilidades de cifrado y el modelo de BD.
*   **Salida Esperada (Éxito):** Devuelve HTTP 302 (redirección). Se comprueba que en la BD se guarda la id y rol indicados y la contraseña en formato hash.

#### 2.12. `test_dos_pedros_no_se_mezclan`
*   **Objetivo:** Garantizar la integridad de los datos, demostrando que dos personas con igual nombre real pueden tener cuentas distintas basadas en `usernames`.
*   **Justificación como prueba de integración:** Aislamiento de sesiones e identidades de BD.
*   **Salida Esperada (Éxito):** Si `pedro` y `pedro2` existen, el inicio de sesión genera un `s['user_id']` que se corresponde estrictamente a la identidad que hace el login, sin colisiones.

#### 2.13. `test_username_duplicado_incluso_con_mayusculas`
*   **Objetivo:** Asegurar que el backend impide el registro de usuarios que colisionan a pesar de estar escritos diferente ("PEDRO" frente a "pedro").
*   **Justificación como prueba de integración:** Validación límite de base de datos para prevenir registros duplicados.
*   **Salida Esperada (Éxito/Fallo forzado):** El servidor rechaza la creación de "PEDRO", devolviendo un HTTP 400 Bad Request, y el tamaño total de usuarios en BD no se incrementa.

#### 2.14. `test_registro_rechazos`
*   **Objetivo:** Batería de intentos fallidos en formulario: contraseñas que no coinciden, contraseñas débiles, roles inventados, nombre vacío, etc.
*   **Justificación como prueba de integración:** Analiza el blindaje y validación de entrada por API.
*   **Salida Esperada (Fallo forzado):** El sistema responde repetidamente con un HTTP 400 para prevenir guardar inconsistencias o basura en la BD.

#### 2.15. `test_supervisor_nuevo_no_ve_ningun_dato`
*   **Objetivo:** Cumplir la restricción de privacidad donde el registro como supervisor no te otorga derechos automáticos a datos ajenos hasta tener vinculación.
*   **Justificación como prueba de integración:** Controla que los permisos iniciales sean restrictivos y estancos (por defecto denegado).
*   **Salida Esperada (Éxito):** El backend devuelve datos vacíos (`[]`) al intentar leer alertas o tomas.

#### 2.16. `test_login_por_username` y `test_migracion_usernames_antiguos`
*   **Objetivo:** Comprobar que el endpoint de autenticación valida ahora unívocamente por `username`, y que la rutina de auto-reparación rellena todos los datos faltantes en cuentas pre-existentes heredadas.
*   **Justificación como prueba de integración:** Validación de migración sobre bases de datos no parcheadas, así como acceso web por nuevo método.
*   **Salida Esperada (Éxito):** La función de migración genera nombres limpios para las cuentas sin nombre y el endpoint valida logins cruzados entre mayúsculas y minúsculas re-dirigiendo satisfactoriamente.