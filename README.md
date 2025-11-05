# 🌦️ Weather Dashboard App

## 📋 Descripción del Proyecto
Esta aplicación web permite consultar el clima en tiempo real de cualquier ciudad del mundo.  
Fue desarrollada como proyecto de práctica para fortalecer mis habilidades en desarrollo **Full Stack**.

El usuario puede:
- Buscar una ciudad y ver su temperatura, humedad, viento y descripción del clima.
- Crear una cuenta e iniciar sesión.
- Guardar ciudades favoritas.
- Consultar sus ciudades guardadas en cualquier momento.

---

## 🧠 Objetivo
Desarrollar una aplicación funcional que integre una API pública, manejo de base de datos y autenticación de usuarios, demostrando competencias en backend y frontend.

---

## 🛠️ Tecnologías Utilizadas

**Frontend:**
- HTML5  
- CSS3  
- JavaScript (Fetch API)

**Backend:**
- Node.js  
- Express.js  
- MySQL  

**Integraciones:**
- OpenWeather API (para los datos meteorológicos)

---

## 🚀 Instalación

1️⃣ **Clona el repositorio:**
```bash

2️⃣ Entra al directorio del proyecto:

cd weather-dashboard-pro

3️⃣ Instala las dependencias:

npm install

4️⃣ Configura las variables de entorno (.env):
Crea un archivo .env en la raíz del proyecto con el siguiente contenido:

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=123456
DB_NAME=weather_app
OPENWEATHER_API_KEY=a14b42bc4f3c63048a7cbb673232a51c

5️⃣ Inicia el servidor:
El servidor se ejecutará en:
👉 http://localhost:3000

🗄️ Base de Datos (MySQL)

Ejecuta el siguiente script SQL en tu gestor (por ejemplo, phpMyAdmin o MySQL Workbench):

CREATE DATABASE IF NOT EXISTS weather_app;
USE weather_app;

CREATE TABLE IF NOT EXISTS users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(100) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS favorites (
  id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT NOT NULL,
  city VARCHAR(150) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);


👩‍💻 Autor

Autor: Jose Ricardo Casallas
📧 Correo: casallasjosericardo95@gmail.com

📱 Teléfono: 3124122863
💼 Perfil: Tecnólogo en Sistemas — Proyecto Full Stack con Node.js, Express y MySQL.


🚀 Próximas Mejoras

Añadir diseño responsive con TailwindCSS o Bootstrap.

Integrar mapas interactivos con Leaflet o Google Maps.

Implementar autenticación con tokens JWT.

Desplegar la app en Render o Railw



⭐ Si te gustó este proyecto, no olvides dejar una estrella en el repositorio.
