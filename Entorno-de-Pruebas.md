## 🕵️‍♂️ Entorno de Pruebas – Sentry

El entorno de pruebas cuenta con la integración de Sentry, una plataforma de monitoreo y gestión de errores que permite detectar, registrar y analizar fallos tanto en el frontend (React) como en el backend (Express).

### Configuración del entorno

1. Se creó una cuenta en [Sentry.io](https://sentry.io/) y se configuró una organización para centralizar la gestión de proyectos y eventos.

2. Proyectos creados:
* Frontend: Proyecto configurado para una aplicación en React.
* Backend: Proyecto configurado para una aplicación en Express.

3. Integración:
* En el frontend, se agregó el SDK de Sentry en el punto de entrada de la aplicación (server.js), incluyendo el DSN proporcionado por el proyecto.
* En el backend, se integró el middleware de Sentry en el servidor Express para capturar errores y excepciones.

4. Propósito del entorno:
Este entorno permite registrar automáticamente los errores que se produzcan durante la ejecución del sistema, mostrando trazas detalladas, contexto del error y métricas de rendimiento en el panel de Sentry.

## ⚔️ Entorno de Pruebas – Cypress