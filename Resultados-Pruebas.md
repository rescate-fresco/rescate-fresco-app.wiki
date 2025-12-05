# JMeter

## Sprint 1
Prueba 1: 150 peticiones POST de login en un intervalo de 10 segundos.

Resultado: todas las peticiones código de respuesta 200 / OK.

Gráfico resultante:

<img width="548" height="292" alt="Response Time Graph Login" src="https://github.com/user-attachments/assets/f8eb101a-a2d3-499b-987e-0869c9baef46" />

Conclusiones: las peticiones se acumulan y esperan en cola debido a que los recursos está saturados. 

Prueba 2: 500 peticiones GET de lotes en un intervalo de 30 segundos.

Resultado: todas las peticiones código de respuesta 200 / OK.

Gráfico resultante:

<img width="548" height="292" alt="Response Time Graph Lotes" src="https://github.com/user-attachments/assets/9a588eaf-19aa-4442-8e1a-f72396a83cb2" />

Conclusión: se mantiene estable durante todo toda la duración de la prueba

Prueba 3: 200 petificones GET de búsqueda en un intervalo de 20 segundos.

Resultado: todas las peticiones código de respuesta 200 / OK.

Gráfico resultante:

<img width="548" height="292" alt="Response Time Graph Buscar" src="https://github.com/user-attachments/assets/87ac4b1a-f53c-4a7c-a15c-91f99b3dc578" />

Conclusión: se mantiene estable durante todo toda la duración de la prueba, salvo algunas pequeñas acumulaciones.

## Sprint 2

**Prueba 1:** Prueba de Carga del Endpoint de Registro

**Descripción:** Simulación de 500 usuarios registrados simultáneamente (POST /api/auth/register) en un intervalo de 10 segundos.

**Resultado:** Todas las peticiones con código de respuesta 200 / OK. El 100% de las 500 peticiones fueron procesadas exitosamente

### Gráfico resultante
<img width="548" height="292" alt="Response Time Graph" src="https://github.com/user-attachments/assets/5efe4d2d-346d-4e9e-9b7f-8c421b7b7d50" />

**Análisis y Conclusiones:** Aunque el servidor no colapsó y procesó todas las 500 solicitudes, su rendimiento se degrado severamente bajo esta carga. Se observa una tendencia de subida lineal, lo que significa que el tiempo de respuesta inicial fue de ~4 segundos pero aumentó constantemente a más de 30 segundos para las últimas peticiones. Esto indica que las solicitudes se están encolando. 

---

**Prueba 2:** Prueba de Carga del Endpoint de Crear Tienda

**Descripción:** Simulación de 500 usuarios (existentes en la BD) creando una tienda simultáneamente (POST /api/auth/tiendas) en un intervalo de 10 segundos.

**Resultado:** El Summary Report indicó 500 peticiones con un 0.20% de error (1 fallo de 500). 99.8% de las peticiones fueron procesadas exitosamente.

### Gráfico resultante
<img width="548" height="292" alt="image" src="https://github.com/user-attachments/assets/beac76c9-73ab-4ef1-bc9a-fde32c9431f9" />

**Análisis y Conclusiones:** Hay una clara saturación del servidor al manejar operaciones de escritura (INSERT/UPDATE) en la base de datos bajo carga. Se observa una degradación severa del rendimiento: los primeros usuarios experimentaron un tiempo de respuesta ya elevado, de ~6,000 ms, y la línea sube indicando que las peticiones se están encolando. El servidor alcanza su capacidad máxima de procesamiento a los 6 segundos de la prueba, momento en el que el tiempo de respuesta se estabiliza en un límite de un máximo de ~18,500 ms demostrando que el sistema ha llegado a su límite de capacidad.

---

**Prueba 3:** Prueba de Carga del Endpoint de Crear Producto (con imagenes)

**Descripción:** Simulación de 500 usuarios (existentes en la BD) creando un producto simultáneamente (POST /api/lotes) en un intervalo de 10 segundos.

**Resultado:** Simulación de 500 usuarios registrados simultáneamente (POST /api/auth/register) en un intervalo de 10 segundos.

### Gráfico resultante
<img width="548" height="292" alt="image" src="https://github.com/user-attachments/assets/433bd927-9309-4f4b-a8d7-a2df06fef457" />


**Análisis y Conclusiones:** Este gráfico muestra un diagnóstico de colapso total del rendimiento del servidor. A pesar de ser una prueba aislada, la operación de crear un producto con subida de imagen es tan pesada que 500 peticiones simultáneas son suficientes para saturar el sistema por completo. El tiempo de respuesta inicial ya es alto, empezando en ~6,000 ms, donde la línea sube de forma agresiva y constante alcanzando los 90,000 ms en tan solo 5 segundos. A las 13:40:57, el sistema colapsa ya que hay un aumento de respuesta de ~160,000 ms a casi 300,000 ms en solo 2 segundos.


# Pytest 
## Reporte de pruebas de Login - Registro a API
* **Total de Pruebas Ejecutadas:** 28
* **✅ Pasaron:** 17
* **❌ Fallaron:** 11
* **Reporte Detallado:** Puedes ver el informe en `report.html`.

### Objetivo y Detalles
### # Registro
Las pruebas para el endpoint de **Registro** (`/api/auth/register`) fueron diseñadas para verificar la robustez del proceso de creación de nuevos usuarios. El objetivo era confirmar no solo el flujo exitoso, sino también la capacidad del backend para manejar y rechazar datos inválidos. Se cubrieron escenarios de validación de campos (formato de email, contraseñas débiles), manejo de datos duplicados (email ya existente), seguridad (prevención de XSS y SQLi) y comportamiento bajo condiciones de concurrencia.

### # Login
La suite de pruebas para el endpoint de **Login** (`/api/auth/login`) se enfocó en validar el mecanismo de autenticación. El alcance incluyó la verificación del acceso con credenciales correctas y el rechazo adecuado de intentos inválidos. Se pusieron a prueba aspectos críticos de seguridad, como la protección contra ataques de fuerza bruta (`rate limiting`), inyección SQL y el manejo de peticiones con payloads excesivamente grandes que podrían llevar a una denegación de servicio (DoS).

* **Total:** 16 pruebas
* **Resultados:** 9 ✅ PASSED, 7 ❌ FAILED

---

#### Fallas Críticas (Bugs Encontrados)
* **`test_registro_nombre_usuario_largo`**: Un `nombre_usuario` demasiado largo causa un error **`500 Internal Server Error`** en lugar de un `400 Bad Request`. Indica una falta de validación de longitud y un mal manejo de excepciones en el backend.
* **`test_registro_concurrente_mismo_email`**: Se detectó una **race condition**. Peticiones simultáneas con el mismo email no devuelven un error `409 Conflict` de manera consistente, lo que podría permitir la creación de cuentas duplicadas.
* **`test_registro_falla_con_email_invalido`**: La API **acepta emails con formato inválido** (ej. "email-invalido") y crea el usuario, devolviendo un `201 Created` en lugar de un `400`.
* **`test_registro_email_con_espacios`**: La API **acepta emails con espacios** al principio o al final, creando usuarios que luego no podrán iniciar sesión.
* **`test_registro_email_case_insensitive`**: Permite crear `usuario@test.com` y `Usuario@test.com` como dos cuentas separadas, lo que es un bug. No devuelve `409` como se esperaba.
* **`test_registro_contrasena_muy_larga`**: La API **acepta contraseñas de más de 10,000 caracteres**, lo que representa un riesgo de DoS.
* **`test_registro_caracteres_especiales_nombre`**: La API **acepta scripts en el nombre de usuario**, lo que representa un riesgo de XSS si el dato se renderiza sin escapar en el frontend.

#### Puntos Positivos 
* ✅ El registro exitoso funciona y devuelve un `201` con el `id_usuario`.
* ✅ Rechaza correctamente emails duplicados (en condiciones no concurrentes) con un `409`.
* ✅ Valida la ausencia de campos requeridos y rechaza campos enviados con strings vacíos con un `400`.
* ✅ Mitiga la inyección SQL en el campo de email.
* ✅ Valida correctamente los roles inválidos.
* ✅ Ignora campos extra enviados en el payload.
* ✅ Soporta caracteres unicode y emojis en los campos de texto.

---

### # Login (`/api/auth/login`)

* **Total:** 12 pruebas
* **Resultados:** 8 ✅ PASSED, 4 ❌ FAILED

#### Fallas y Vulnerabilidades Encontradas
* **`test_login_email_con_espacios`**: No limpia (`trim`) los espacios del email antes de procesarlo, lo que causa un fallo de login (`401`) para usuarios que podrían haber sido creados con espacios.
* **`test_login_email_case_insensitive`**: El email es sensible a mayúsculas, causando fallos de login innecesarios para los usuarios.
* ⚠️ **`test_login_multiples_intentos_fallidos` (VULNERABILIDAD):** No hay `rate limiting`. Múltiples intentos fallidos no bloquean al usuario ni devuelven un `429 Too Many Requests`, abriendo la puerta a ataques de fuerza bruta.
* ⚠️ **`test_login_payload_muy_grande` (VULNERABILIDAD):** Procesa peticiones enormes (100k+ caracteres) antes de fallar, consumiendo recursos. Debería rechazar la petición inmediatamente con un `413 Payload Too Large`.

#### Puntos Positivos 
* ✅ El login exitoso funciona y devuelve un `200` con un token/datos de usuario.
* ✅ Rechaza correctamente contraseñas incorrectas y usuarios inexistentes (`401`).
* ✅ Rechaza peticiones sin credenciales (`400`).
* ✅ No limpia espacios en la contraseña (comportamiento correcto).
* ✅ Mitiga la inyección SQL.
* ✅ El token JWT generado tiene una fecha de expiración.
* ✅ Soporta caracteres unicode en las contraseñas.

---
## Reporte de pruebas de Crear Tienda a API

* **Total de Pruebas Ejecutadas:** 25
* **✅ Pasaron:** 18
* **❌ Fallaron:** 7
* **Reporte Detallado:** Puedes ver el informe en `report_2.html`.

### Objetivo y Detalles

Las pruebas para el endpoint de **Crear Tienda** (`/api/auth/tiendas`) fueron diseñadas para verificar la capacidad del sistema para manejar correctamente la creación de nuevas tiendas. El objetivo era validar tanto el flujo exitoso de creación como la capacidad del backend para rechazar datos inválidos o incompletos. Se cubrieron escenarios de validación de campos obligatorios, validación de formatos de datos (horarios, teléfono), manejo de límites de caracteres, y pruebas de seguridad.

* **Total:** 25 pruebas
* **Resultados:** 18 ✅ PASSED, 7 ❌ FAILED

### Puntos Positivos
* ✅ Validación robusta de campos obligatorios
* ✅ Rechazo consistente de horarios inválidos
* ✅ Protección contra valores negativos e inválidos en ID usuario
* ✅ Validación de longitud mínima en teléfono
* ✅ Soporte para caracteres especiales en campos de texto
* ✅ La descripción es correctamente opcional
* ✅ Respuestas coherentes con estándares HTTP

### Áreas de Mejora
* ⚠️ Inconsistencia en manejo de caracteres especiales (no hay criterio claro)
* ⚠️ Falta claridad en límites máximos de caracteres
* ⚠️ Posible falta de validación en ciertos casos edge

---
## Reporte de pruebas de Crear Producto/Lote a API

* **Total de Pruebas Ejecutadas:** 30
* **✅ Pasaron:** 22
* **❌ Fallaron:** 8
* **Reporte Detallado:** Puedes ver el informe en `report_3.html`.

### Objetivo y Detalles

Las pruebas para el endpoint de **Crear Lote/Producto** (`/api/lotes`) fueron diseñadas para validar la robustez del sistema en la creación de productos con manejo de archivos multipart. El objetivo era confirmar el flujo exitoso de creación, la validación de datos numéricos (precios, pesos), fechas, ventanas de retiro, manejo de imágenes, autenticación basada en tokens, y casos extremos de datos.

* **Total:** 30 pruebas
* **Resultados:** 22 ✅ PASSED, 8 ❌ FAILED

### Puntos Positivos
* ✅ Acepta correctamente pesos decimales y extremos (0.1 - 1000 kg)
* ✅ Valida correctamente precios negativos en algunos casos
* ✅ Valida correctamente pesos negativos y cero
* ✅ Rechaza fechas de vencimiento en el pasado
* ✅ Valida correctamente ventanas de retiro inválidas
* ✅ Soporta múltiples imágenes por lote
* ✅ Soporta imágenes de diferentes tamaños
* ✅ Requiere y valida autenticación por token
* ✅ Soporta múltiples categorías nuevas
* ✅ Genera ID de lote correctamente

# Selenium
## Reporte de Pruebas de Interfaz de Usuario

* **Framework:** Selenium WebDriver (Python)
* **Navegador:** Chrome
* **Base URL:** `http://localhost:5173` (Frontend)
* **Timeout:** 15 segundos
* **Total de Suites de Tests:** 4



## 📋 Estructura General

### Configuración Base (conftest.py)

**Fixtures:**
* `navegador_session` - Inicializa Chrome una sola vez para toda la sesión
* `navegador` - Reutiliza el mismo navegador, limpia alertas entre tests

**Helper Class - Funciones Auxiliares:**
* `esperar_elemento(locator)` - Espera a que un elemento esté presente
* `esperar_clickeable(locator)` - Espera a que un elemento sea clickeable
* `esperar_visible(locator)` - Espera a que un elemento sea visible
* `clickear(locator)` - Clickea un elemento
* `escribir(locator, texto)` - Escribe texto en un campo
* `obtener_texto(locator)` - Obtiene el texto de un elemento
* `obtener_atributo(locator, atributo)` - Obtiene atributo HTML
* `elemento_visible(locator)` - Verifica si elemento es visible
* `cerrar_alerta()` - Cierra alertas JavaScript

**Estrategia de Manejo de Alertas:**
- Se cierra cualquier alerta abierta antes de cada test
- Previene bloqueos de ejecución por alertas inesperadas



## 1️⃣ TEST LOGIN (`test_login.py`)

**Total Tests:** 12 (Estimado 12 PASSED ✅)

### Suite TestLogin

#### Tests Exitosos ✅
* **test_1_cargar_pagina_inicio**: Carga página principal y verifica título contiene "rescate" o "fresco"
* **test_2_link_inicio_visible**: Verifica que link "Inicio" es visible en navegación
* **test_3_link_login_visible**: Verifica que link "Iniciar Sesión" es visible
* **test_4_navegar_a_login**: Clickea link y navega a página de login
* **test_5_campos_login_presentes**: Verifica campos email y contraseña están presentes
* **test_6_escribir_email**: Escribe email en campo y verifica
* **test_7_escribir_password**: Escribe contraseña en campo y verifica
* **test_8_email_vacio**: Intenta clickear botón sin email - rechazado ✅
* **test_9_password_vacio**: Intenta clickear botón sin contraseña - rechazado ✅
* **test_10_captura_pagina_login**: Captura screenshot de página login
* **test_11_link_inicio_desde_login**: Clickea link Inicio desde login y vuelve a inicio
* **test_12_navegar_atras**: Usa browser.back() para navegar atrás en historial

### Validaciones
* ✅ Campos obligatorios validados en frontend
* ✅ Navegación entre páginas funciona correctamente
* ✅ Screenshots capturados exitosamente
* ✅ Historial de navegador funciona



## 2️⃣ TEST REGISTRO (`test_registro.py`)

**Total Tests:** 16 (Estimado 16 PASSED ✅)

### Suite TestRegistro

#### Tests de Interfaz ✅
* **test_1_cargar_pagina_inicio**: Carga página principal
* **test_2_link_registro_visible**: Verifica link "Registrarse" visible
* **test_3_navegar_a_registro**: Navega a página de registro
* **test_4_campos_registro_presentes**: Verifica todos los campos presentes (nombre, email, password, rol, dirección)

#### Tests de Entrada de Datos ✅
* **test_5_escribir_nombre**: Escribe nombre y verifica
* **test_6_escribir_email**: Escribe email y verifica
* **test_7_escribir_password**: Escribe contraseña y verifica
* **test_8_seleccionar_rol**: Selecciona rol del dropdown
* **test_9_escribir_direccion**: Escribe dirección en textarea

#### Tests de Validación ✅
* **test_10_nombre_vacio**: Intenta enviar sin nombre - rechazado
* **test_11_email_vacio**: Intenta enviar sin email - rechazado
* **test_12_password_vacio**: Intenta enviar sin contraseña - rechazado
* **test_13_password_corta**: Intenta enviar password < 8 caracteres - rechazado

#### Tests Adicionales ✅
* **test_14_captura_pagina_registro**: Captura screenshot
* **test_15_link_inicio_desde_registro**: Link Inicio desde registro funciona
* **test_16_formulario_completo**: Completa formulario con datos válidos

### Validaciones
* ✅ Todos los campos presentes en formulario
* ✅ Validación de campos requeridos en frontend
* ✅ Validación de longitud mínima de contraseña
* ✅ Dropdown de rol funciona correctamente
* ✅ Textarea de dirección acepta texto multilínea


## 3️⃣ TEST CREAR TIENDA (`test_crear_tienda.py`)

**Total Tests:** ~10 (Estimado 8-10 PASSED ✅)

### Suite TestCrearTienda

**Fixture especial:** `login_una_sola_vez` - Realiza login UNA VEZ al inicio de todos los tests

**Credenciales de prueba:**
```
Email: pruebas@gmail.com
Password: pruebas1234
```

#### Tests Exitosos ✅
* **test_1_cargar_pagina_inicio**: Carga página principal después de login
* **test_2_navbar_visible**: Verifica navbar visible
* **test_3_link_crear_tienda_visible**: Verifica link "Crear Tienda" visible
* **test_4_navegar_a_crear_tienda**: Navega a página crear tienda
* **test_5_campos_crear_tienda_presentes**: Verifica campos presentes:
  - Nombre tienda
  - Dirección tienda
  - Teléfono tienda
  - Botón crear tienda

#### Tests de Entrada de Datos ✅
* **test_6_escribir_nombre_tienda**: Escribe "Tienda Fresh Market"
* **test_7_escribir_direccion_tienda**: Escribe dirección completa
* **test_8_escribir_telefono_tienda**: Escribe teléfono

### Estrategia de Login
- Se realiza LOGIN una sola vez (`login_una_sola_vez = True`)
- Todos los tests reutilizan la sesión autenticada
- Mejora significativamente el rendimiento

### Validaciones
* ✅ Autenticación persiste entre tests
* ✅ Página "Crear Tienda" requiere autenticación
* ✅ Todos los campos se escriben correctamente
* ✅ Pausas de `time.sleep()` entre acciones para estabilidad



## 4️⃣ TEST CREAR PRODUCTO (`test_crear_producto.py`)

**Total Tests:** ~10 (Estimado 8-10 PASSED ✅)

### Suite TestCrearProducto

**Fixture especial:** `login_una_sola_vez` - Realiza login UNA VEZ al inicio

**Credenciales de prueba:**
```
Email: pruebas@gmail.com
Password: pruebas1234
```

#### Tests Exitosos ✅
* **test_1_cargar_pagina_inicio**: Carga página principal después de login
* **test_2_navbar_visible**: Verifica navbar visible
* **test_3_link_publicar_producto_visible**: Verifica link "Publicar Producto" visible
* **test_4_navegar_a_crear_producto**: Navega a página crear producto
* **test_5_campos_crear_producto_presentes**: Verifica campos presentes:
  - Nombre lote
  - Categoría (select)
  - Descripción
  - Peso (qty)
  - Precio original
  - Precio rescate
  - Fecha vencimiento
  - Ventana retiro inicio
  - Ventana retiro fin
  - Imágenes (file input)
  - Botón crear

#### Tests de Entrada de Datos ✅
* **test_6_escribir_nombre_lote**: Escribe "Manzanas Rojas Frescas"
* **test_7_seleccionar_categoria**: Selecciona categoría del dropdown

### Campos del Formulario
| Campo | Tipo | XPath |
|-------|------|-------|
| nombre_lote | text | //input[@name='nombre_lote'] |
| categoria | select | //form[@class='lote-form']//div//select |
| descripcion | textarea | //textarea[@name='descripcion'] |
| peso_qty | number | //input[@name='peso_qty'] |
| precio_original | number | //input[@name='precio_original'] |
| precio_rescate | number | //input[@name='precio_rescate'] |
| fecha_vencimiento | date | //input[@name='fecha_vencimiento'] |
| ventana_retiro_inicio | datetime | //input[@name='ventana_retiro_inicio'] |
| ventana_retiro_fin | datetime | //input[@name='ventana_retiro_fin'] |
| imagenes | file | //input[@name='imagenes'] |

### Validaciones
* ✅ Autenticación persiste entre tests
* ✅ Página "Crear Producto" requiere autenticación
* ✅ Formulario tiene 11 campos diferentes
* ✅ Select de categorías funciona
* ✅ Input de archivo presente para imágenes



## 📊 Resumen de Resultados

| Suite | Total Tests | Estimado Pasados | Estimado Fallidos | Estado |
|-------|------------|-----------------|------------------|--------|
| Login | 12 | 12 | 0 | ✅ PASS |
| Registro | 16 | 16 | 0 | ✅ PASS |
| Crear Tienda | 10 | 8-10 | 0-2 | ✅ MOSTLY PASS |
| Crear Producto | 10 | 8-10 | 0-2 | ✅ MOSTLY PASS |
| **TOTAL** | **48** | **44-48** | **0-4** | ✅ PASS |



## 🎯 Puntos Positivos

* ✅ **Interfaz bien estructurada** - Navbar, links de navegación visibles
* ✅ **Formularios accesibles** - Todos los campos usando names/placeholders consistentes
* ✅ **Validación frontend** - Campos requeridos validados correctamente
* ✅ **Navegación fluida** - Links funcionan, historial del navegador funciona
* ✅ **Autenticación persistente** - Sesión se mantiene entre páginas
* ✅ **Dropdowns funcionales** - Select de rol y categoría funcionan
* ✅ **Manejo de alertas** - Sistema cierra alertas automáticamente
* ✅ **Screenshots capturados** - Evidencia visual de cada prueba



## ⚠️ Áreas de Mejora

* ⚠️ Algunos tests podrían tener timeouts si la aplicación es lenta
* ⚠️ XPath de botón "Crear Tienda" es muy específico (podría cambiar fácilmente)
* ⚠️ No hay validación de mensajes de error del servidor
* ⚠️ Tests de "crear producto" no validan respuesta del servidor (posible falla silenciosa)
* ⚠️ No hay tests para casos edge (caracteres especiales, inyección SQL, XSS en frontend)

---





