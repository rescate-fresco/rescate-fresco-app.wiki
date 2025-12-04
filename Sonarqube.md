# 🕵️‍♂️ Guía de Integración SonarQube - Proyecto Rescate Fresco

Este documento detalla el proceso para ejecutar el análisis de calidad de código estático en entorno local (Windows).

## 1. Dependencias y Prerrequisitos 📦

Para que el entorno funcione correctamente, se requieren las siguientes herramientas instaladas:

* **Java JDK 17+**: Requisito obligatorio para correr el servidor.
* **SonarQube Community Edition**: El servidor que procesa los reportes.
* **SonarScanner CLI**: La herramienta que escanea el código fuente.

## 2. Iniciar el Servidor Local 🚀

1.  Navegar a la carpeta de instalación del servidor.
2.  Ejecutar el script de inicio:
    `path/to/sonarqube/bin/windows-x86-64/StartSonar.bat`
3.  Esperar a que la consola indique "SonarQube is operational".
4.  Acceder al dashboard en el navegador:
    * **URL:** `http://localhost:9000`
    * **Credenciales por defecto:** `admin` / `admin` (pedirá cambio en el primer inicio).

## 3. Configuración del Proyecto ⚙️

En la raíz del proyecto (`rescate-fresco-app/project`), se debe crear el archivo `sonar-project.properties` con la siguiente configuración depurada:

```properties
sonar.projectKey=rescate-fresco-local
sonar.projectName=Rescate Fresco App
sonar.host.url=http://localhost:9000

# 🔐 Token de Seguridad (Generado en: User > My Account > Security)
sonar.token=tu_token_generado_aqui

# 📂 Rutas de código fuente (Front y Back)
sonar.sources=front end/src, back end/src

# 🚫 Exclusiones (Archivos que no se analizan)
sonar.exclusions=**/node_modules/**, **/*.test.js, **/build/**, **/dist/**, **/*.spec.js

# Nota: Se eliminaron referencias a reportes de test (Cypress/Jest) para evitar errores de ruta en Windows.
```

# Resultados

<img width="500" height="475" alt="image" src="https://github.com/user-attachments/assets/9dd25417-f02c-4912-bf55-f254f1119298" />
