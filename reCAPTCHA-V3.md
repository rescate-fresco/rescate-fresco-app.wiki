### 🛡️ Configuración de Google reCAPTCHA v3

El proyecto utiliza Google reCAPTCHA v3 en el formulario de inicio de sesión para protegerlo contra bots. Para que funcione en un entorno de producción, necesitas obtener tus propias claves de API de Google.

**1. Obtener Claves de reCAPTCHA**

1.  Ve a la [consola de administración de reCAPTCHA](https://www.google.com/recaptcha/admin/create).
2.  Inicia sesión con tu cuenta de Google.
3.  Registra un nuevo sitio:
    *   **Etiqueta:** Elige un nombre descriptivo (ej. `Rescate Fresco App`).
    *   **Tipo de reCAPTCHA:** Selecciona **reCAPTCHA v3** (por puntuación) o **reCAPTCHA v2** (por desafío).
    *   **Dominios:** Agrega los dominios donde se ejecutará tu aplicación. Para desarrollo local, puedes agregar `localhost`.
4.  Acepta los términos del servicio y haz clic en "Enviar".
5.  En la siguiente página, se te proporcionarán la **Clave del sitio** y la **Clave secreta**.

**2. Configurar Variables de Entorno**

Ahora, debes agregar estas claves a los archivos `.env` correspondientes.

*   **Backend:** Agrega la **Clave secreta** al archivo `project/backend/.env`.
    ```bash
    RECAPTCHA_SECRET_KEY=TU_CLAVE_SECRETA_AQUI
    ```

*   **Frontend:** Agrega la **Clave del sitio** al archivo `project/frontend/.env`.
    ```bash
    VITE_RECAPTCHA_SITE_KEY=TU_CLAVE_DEL_SITIO_AQUI
    ```

> **Nota:** La validación de reCAPTCHA en el backend está configurada para ejecutarse únicamente en el entorno de producción (`NODE_ENV=production`). Esto facilita las pruebas durante el desarrollo sin necesidad de un token de CAPTCHA válido.