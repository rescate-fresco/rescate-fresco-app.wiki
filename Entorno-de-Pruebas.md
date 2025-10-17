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

## ⚔️ Entorno de Pruebas – JMeter
El entorno de pruebas utiliza Apache JMeter, una aplicación de código abierto escrita en Java, diseñada para cargar, medir y analizar el rendimiento funcional de diferentes tipos de servicios y protocolos, siendo ideal para pruebas de carga y rendimiento de la arquitectura Sentry.

### Configuración del entorno

1. Requisitos de Software y Plataforma:
* JMeter requiere tener Java instalado para poder ejecutarse.
* Es necesaria la instalación de una versión estable de [Apache JMeter](https://jmeter.apache.org/download_jmeter.cgi).

2. Plan de Pruebas:
* Se ha definido y creado un Plan de Pruebas (Test Plan).
* Este plan se encuentra guardado con el nombre plan_de_carga.jmx.
* El archivo de plan de pruebas está ubicado en la carpeta tests/jmeter/.

3. Protocolo de Ejecución de Pruebas:
* Apertura del Plan: En la aplicación Apache JMeter, se debe abrir el archivo plan_de_carga.jmx.
* Ejecución: A partir de este archivo, se puede ejecutar el escenario de carga completo.
* Resultados: Una vez finalizada la prueba, los resultados de carga se guardarán en la carpeta tests/jmeter/reports/.