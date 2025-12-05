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

## 4. Ejecución del Análisis ⚡

Una vez configurado el archivo `sonar-project.properties`, ejecutar el siguiente comando en la terminal (ubicada en la raíz del proyecto):

```bash
sonar-scanner
```

**Lo que sucederá:**
1.  El scanner detectará los lenguajes del proyecto (JS, TS, CSS, HTML).
2.  Ignorará las carpetas excluidas en la configuración (como `node_modules` o `build`).
3.  Procesará el código y enviará el reporte al servidor local.

Si la ejecución es correcta, la terminal mostrará al final:
> `INFO: EXECUTION SUCCESS`

## 5. Resultados de la Ejecución 📊

Para visualizar e interpretar el análisis:

1.  **Acceder al Dashboard:**
    * Abrir navegador en: [http://localhost:9000](http://localhost:9000)
    * Entrar al proyecto **Rescate Fresco App**.

2.  **Métricas a revisar:**
    * 🐞 **Bugs:** Errores de lógica que pueden causar fallos en producción. *(Prioridad Alta)*
    * 🔓 **Vulnerabilities:** Brechas de seguridad o riesgos potenciales.
    * 💩 **Code Smells:** Código confuso, complejo o difícil de mantener.
    * 📉 **Duplications:** Bloques de código repetidos que deberían refactorizarse.


# Resultados

<img width="500" height="89" alt="image" src="https://github.com/user-attachments/assets/8567179a-b79f-432a-8f8e-71868a292eb4" />

¡Excelente! Tener este dashboard en verde (o casi verde) es una satisfacción enorme. Aquí tienes el diagnóstico de tu paciente "Rescate Fresco":

🩺 Diagnóstico General: Estable, pero con riesgo de fallos
Tienes muy buenas noticias en seguridad y limpieza, pero hay un foco rojo importante en la estabilidad (Reliability).

### Lo bueno🏆

Seguridad (A - 0 Vulnerabilidades): Sonar no encontró brechas obvias por donde te puedan hackear fácilmente. El código es seguro a nivel estructural.

Duplicación (0.0%): Tener 0% de código duplicado es muy difícil de lograr. Habla muy bien de la modularización.

Mantenibilidad (A): Se tiene 82 "Code Smells" (olores de código), pero el rating sigue siendo A. Significa que son cosas menores (variables mal nombradas, indentación, funciones un poco largas) que no molestan mucho para seguir trabajando.

### Lo malo 🚨

Reliability (Fiabilidad): Calificación C (68 bugs) Este es el problema principal. Tener una C aquí significa que hay al menos un "Major Bug" (Bug Mayor). Son 68 puntos donde la aplicación podría crashear, comportarse de forma inesperada o lanzar errores al usuario final.

Ejemplos típicos: Variables que pueden ser null y no lo verificas, bucles infinitos potenciales, promesas que no tienen catch, etc.

Hotspots Reviewed (E - 0.0%) No son vulnerabilidades confirmadas, son "sospechas". Como no se ha revisado ninguno (0.0%), sonar pone la peor nota. Solo se debe entrar, leerlos y marcar "Safe" (Seguro) o arreglarlos.

### Tu Plan de Acción 🛠️

Atacar los problemas en este orden:

Prioridad 1: Corregit 68 (Reliability): Filtra por Severity: Major o Critical. Esos son los que rompen la app.

Prioridad 2: Entra a Security Hotspots (E). Seguramente son cosas de configuración.

Prioridad 3: Los 82 Code Smells. Arreglarlos poco a poco, no son urgentes.