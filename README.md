# Distribuidora de Agua Potable ? Cliente

Tienda Laravel independiente que consume la API. Incluye cat?logo, carrito, cuenta y pedidos.

## Instalaci?n

1. Copia .env.example a .env.
2. Ejecuta composer install y php artisan key:generate.
3. Configura API_BASE_URL=http://127.0.0.1:8000/api.
4. Ejecuta npm install y npm run build para generar los recursos visuales.
5. Inicia php artisan serve --port=8001.

La API debe estar encendida. La base de datos y las credenciales de PayPal y Cloudinary pertenecen a la API.

## Repositorios del sistema

- [Administrador](https://github.com/Delicsyd/Distribuidora_de_Agua_Potable)
- [API](https://github.com/Delicsyd/Distribuidora_de_Agua_Potable_API)
- [Cliente](https://github.com/Delicsyd/Distribuidora_de_Agua_Potable_Cliente)
