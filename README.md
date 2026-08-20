# BienesRaices

BienesRaices es una plataforma MVC en Node.js para publicar y gestionar anuncios inmobiliarios. Permite a usuarios autenticados crear propiedades con imágenes, administrar su visibilidad y recibir mensajes de interesados. Incluye panel de administración, subida de imágenes, paginación y APIs públicas para consumo de datos.

## Características
- Registro, inicio de sesión y control de permisos para propietarios.
- Crear, editar, publicar y eliminar propiedades con:
  - título, descripción, habitaciones, baños, parqueadero
  - ubicación (lat/lng), precio y categoría
  - subida y gestión de imágenes por propiedad (almacenamiento local)
- Paginación en listados de propiedades.
- Mensajería entre interesados y propietarios; listado de mensajes por propiedad.
- Endpoints públicos bajo `/api`.
- Protección CSRF y validación de entradas en formularios.
- Scripts para poblar o limpiar la base de datos con datos de prueba.

## Tecnologías utilizadas
- Lenguajes: JavaScript (Node.js), Pug (vistas), CSS (Tailwind)
- Framework / runtime: Express.js (Node) — patrón MVC
- Base de datos: MySQL con Sequelize (ORM)
- Principales librerías:
  - sequelize (ORM), mysql2 (driver)
  - pug (templating)
  - multer / dropzone (subida de archivos)
  - bcrypt (hash de contraseñas)
  - jsonwebtoken (tokens)
  - csurf (protección CSRF)
  - express-validator (validaciones)
  - nodemailer (envío de correos)
- Herramientas de desarrollo/build:
  - Webpack (bundling), PostCSS + Tailwind (CSS), nodemon, concurrently

## Requisitos
- Node.js (v16+ recomendado)
- MySQL
- Copiar y configurar archivo de entorno: `.env` (usar `.env.template` como base)

## Instalación rápida (desde una terminal)
1. Clonar el repositorio:
   ```bash
   git clone https://github.com/IvanAponza/BienesRaices.git
   cd BienesRaices
   ```
2. Instalar dependencias:
   ```bash
   npm install
   ```
3. Copiar plantilla de variables de entorno y configurarlas:
   ```bash
   cp .env.template .env
   # Edita .env con tus credenciales de MySQL y otros valores
   ```

## Modo desarrollo
- Levantar servidor con reinicio automático:
  ```bash
  npm run server
  ```
- Compilar assets en desarrollo (CSS y JS watchers):
  ```bash
  npm run dev
  ```
  Esto ejecuta en paralelo:
  - `npm run css` (PostCSS/Tailwind watch)
  - `npm run js` (webpack --watch)

- Comandos útiles:
  - Iniciar en producción: `npm start`
  - Poblar la base de datos con datos de prueba: `npm run db:importar`
  - Eliminar datos de prueba: `npm run db:eliminar`

## Estructura relevante (resumen)
- index.js — punto de entrada (configura Express, CSRF, vistas Pug, routing)
- routes/ — definiciones de rutas (appRoutes, usuarioRoutes, propiedadesRoutes, apiRoutes)
- controllers/ — lógica de controladores (propiedades, usuarios, API, vistas)
- models/ — modelos Sequelize y asociaciones (Propiedad, Usuario, Precio, Categoria, Mensaje)
- views/ — plantillas Pug
- public/ — assets públicos (CSS, JS, imágenes)
- seed/ — scripts para poblar/limpiar la base de datos
- config/ — configuración de base de datos (db.js)

## Seguridad y buenas prácticas
- CSRF habilitado con `csurf`
- Validación de formularios con `express-validator`
- Hash de contraseñas con `bcrypt`
- Control de acceso en controladores (verificación de propietario)

## Contribuir / Próximos pasos
- Revisar y completar variables en `.env`
- Añadir tests automatizados
- Considerar almacenamiento de imágenes en un servicio (S3) para producción
- Mejorar manejo de errores y logging

## Licencia
- ISC
