# EcoRed Circular — Oracle

Aplicación educativa HTML/CSS/JS y Flask con Oracle Autonomous Database. Adaptación de https://github.com/adanbeltran/ecored-estatica.

Crear el esquema ECORED y las tablas EMPRESAS y MATERIALES siguiendo el taller. Copiar `.env.example` a `.env` y configurar DB_USER, DB_PASSWORD y DB_DSN (descriptor TLS sin wallet). Instalar dependencias con `python -m pip install -r requirements.txt` y ejecutar `python app.py`. Abrir http://localhost:5000.

El acceso es simulado, no es autenticación real. Usar datos ficticios y no publicar la aplicación ni el archivo .env. El Dockerfile se crea durante el taller.
