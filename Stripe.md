### 💳 Configuración de Stripe

El proyecto utiliza Stripe para procesar los pagos de las reservas de productos. Para habilitar esta funcionalidad, necesitas obtener tus propias claves de API desde el dashboard de Stripe.

**1. Obtener Claves de API de Stripe**

1.  Crea una cuenta o inicia sesión en el Dashboard de Stripe.
2.  Asegúrate de que estás en **modo de prueba** (el interruptor suele estar en la parte superior izquierda).
3.  Ve a la sección de **Desarrolladores > Claves de API**.
4.  Allí encontrarás dos claves que necesitas:
    *   **Clave publicable (Publishable key):** Empieza con `pk_test_...`. Se usa en el frontend.
    *   **Clave secreta (Secret key):** Empieza con `sk_test_...`. Se usa en el backend. Haz clic en "Revelar clave de prueba" para verla.

**2. Configurar Variables de Entorno**

Agrega estas claves a tus archivos `.env` para que la aplicación pueda usarlas.

*   **Backend:** Agrega la **Clave secreta** al archivo `project/backend/.env`.
    ```bash
    STRIPE_SECRET_KEY=TU_CLAVE_SECRETA_AQUI
    ```

*   **Frontend:** Agrega la **Clave publicable** al archivo `project/frontend/.env`.
    ```bash
    VITE_STRIPE_PUBLIC_KEY=TU_CLAVE_PUBLICABLE_AQUI
    ```

> **Nota:** Los comandos `npm install` que ejecutaste anteriormente en las carpetas `frontend` y `backend` ya se encargaron de instalar los paquetes necesarios de Stripe (`@stripe/react-stripe-js`, `@stripe/stripe-js` y `stripe`).

**3. Configurar Webhooks para Desarrollo Local (con Stripe CLI)**

Para probar el flujo de pago completo localmente, necesitas que Stripe pueda notificar a tu backend cuando un pago es exitoso. Para ello, se utiliza la CLI de Stripe.

1.  **Descarga la CLI de Stripe:** Ve a la página de lanzamientos de la [CLI en GitHub](https://github.com/stripe/stripe-cli/releases/tag/v1.32.0) y descarga el archivo para tu sistema operativo (ej. `stripe_1.32.0_windows_i386.zip`).

2.  **Inicia sesión (solo una vez):** Descomprime el archivo y abre una terminal en la carpeta donde está el ejecutable `stripe.exe`. Ejecuta el siguiente comando para vincular la CLI con tu cuenta de Stripe. **Este paso solo se hace una vez.**
    ```bash
    ./stripe login
    ```
    Esto abrirá tu navegador para que confirmes el acceso.

    > **Importante:** Si recibes un error de "comando no encontrado", asegúrate de que la terminal esté abierta **dentro de la carpeta** donde se encuentra `stripe.exe`. El comando `./` le indica a la terminal que ejecute el programa desde el directorio actual.

3.  **Escucha y reenvía eventos (para cada sesión de desarrollo):** Con tu servidor backend corriendo, ejecuta el siguiente comando en la terminal de la CLI de Stripe. **Debes hacer esto cada vez que inicies una sesión de desarrollo para probar los pagos.**
    ```bash
    .\stripe.exe listen --forward-to http://localhost:5000/api/payments/stripe-webhook
    ```

4.  **Configura el Webhook Secret:** Al ejecutar el comando `listen`, la terminal te mostrará un **secreto de firma de webhook** (empieza con `whsec_...`).

    Copia este valor y agrégalo a tu archivo `project/backend/.env`:
    ```bash
    STRIPE_WEBHOOK_SECRET=whsec_...
    ```

### Configuración para correo electronico
1. Ir a [resent.com](https://resend.com) y crear una cuenta
2. Obtener las API Keys y crear una nueva clave
3. Instalar con npm install en el backend las dependencias de resend
4. En el .env, colocar RESEND_API_KEY = 'clave'