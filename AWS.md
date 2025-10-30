# AWS Budgets
Se crea una alerta mensual de gasto máximo 50 USD, con el fin de tener monitoreado los gastos

# Bucket S3 (rescate-fresco-images)
Para almacenar imágenes

# Amazon RDS (rescate-fresco-db)
Para almacenar datos de PostgreSql 

# IAM (rescate-fresco-backend)
Crea un usuario con full access a S3 y RDS, para mayor seguridad y no coenctar con las credenciales de la cuenta de AWS.

# En pgAdmin
Crear un servidor con nombre bd-aws