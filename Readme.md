# Guía Práctica - API de Productos y Categorías

Esta es una guía práctica de una API sencilla desarrollada con Node.js, Express y Sequelize.  
Permite realizar operaciones básicas (crear, listar, actualizar y eliminar) tanto de productos como de categorías.

## Endpoints disponibles

### Productos

- **POST** /api/productos/crear 
  Crea un nuevo producto.  

- **GET** /api/productos/listar
Muestra todos los productos registrados.

- **PUT** /api/productos/actualizar/:id
Actualiza la información de un producto existente según su ID.

- **DELETE** /api/productos/eliminar/:id
Elimina un producto de la base de datos según su ID.

 ### Categorías

- **POST** /api/categorias/crear
Crea una nueva categoría.

- **GET** /api/categorias/listar
Muestra todas las categorías registradas.

- **PUT** /api/categorias/actualizar/:id
Actualiza la información de una categoría existente según su ID.

- **DELETE** /api/categorias/eliminar/:id
Elimina una categoría de la base de datos según su ID.

Para ejecutar el proyecto, abre la terminal en la carpeta del proyecto y escribe:

`npm run dev`

Por defecto, el servidor se ejecutará en:
http://localhost:3000