# 📄 Arquitectura de Cloud y Justificación de Decisiones

## AWS Budgets: Alerta de Costos (50 USD)

* Componente: AWS Budgets.
* Configuración: Alerta mensual al alcanzar los 50 USD.
* Propósito: Control financiero y monitoreo proactivo del gasto.

El objetivo principal es prevenir gastos inesperados ("bill shock"), lo cual es crucial durante las fases de desarrollo, pruebas o en las primeras etapas de producción. Permite al equipo reaccionar a tiempo si un servicio está consumiendo más recursos de lo previsto, asegurando que el proyecto se mantenga dentro del presupuesto asignado.

## Amazon S3 (rescate-fresco-images)

* Componente: Amazon Simple Storage Service (S3).
* Configuración: Un bucket llamado rescate-fresco-images.
* Propósito: Almacenamiento centralizado y escalable para las imágenes de la aplicación.

Justificación:
* Alta Durabilidad y Disponibilidad: S3 está diseñado para una durabilidad del 99.999999999%.
* Escalabilidad: El almacenamiento es virtualmente ilimitado.
* Rendimiento Optimizado: S3 está diseñado para servir contenido web de forma rápida y eficiente a nivel global.
* Desacoplamiento: Almacenar imágenes en S3 libera al servidor de la aplicación (backend) y a la base de datos de la carga de almacenar y servir archivos pesados.

## Amazon RDS (Instancia: rescate-fresco-db)

* Componente: Amazon Relational Database Service (RDS).
* Configuración: Una instancia de base de datos con el motor PostgreSQL.
* Propósito: Proveer una base de datos relacional gestionada para los datos de la aplicación.

Esta decisión permite al equipo de desarrollo centrarse en diseñar el esquema y optimizar las consultas de la aplicación, en lugar de actuar como administradores de bases de datos (DBA).

## IAM (rescate-fresco-backend)

* Componente: AWS Identity and Access Management (IAM).
* Configuración: Un usuario de IAM con políticas de acceso para S3 y RDS.
* Propósito: Proporcionar credenciales de acceso seguras y aisladas para que el backend interactúe con los servicios de AWS.

Esta es una práctica de seguridad fundamental en AWS. Nunca se deben utilizar las credenciales de la cuenta raíz (root) de AWS para una aplicación.

## Configuración Local (pgAdmin: Servidor bd-aws)

* Componente: pgAdmin (Software local).
* Configuración: Definición de un nuevo servidor llamado bd-aws.
* Propósito: Facilitar la conexión y administración de la base de datos RDS desde el entorno de desarrollo local.

Este no es un recurso de AWS, sino un paso en el flujo de trabajo de desarrollo. La creación de una entrada "bd-aws" en pgAdmin simplemente almacena de forma lógica los detalles de conexión (el endpoint de la instancia RDS, el puerto 5432, el usuario y la contraseña) para que los desarrolladores puedan conectarse, inspeccionar tablas, ejecutar consultas y administrar la base de datos en la nube directamente desde su máquina local.