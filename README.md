# ProReserve - Sistema de Reservas

Sistema de gestión de reservas desarrollado con Laravel y Vue.js.

## 🚀 Estructura del Proyecto

```
ProReserve/
├── backend/          # Aplicación Laravel (API REST)
└── frontend/         # Aplicación Vue.js + Tailwind CSS
```

## 📋 Requisitos Previos

- PHP 8.4 o superior
- Composer 2.9 o superior
- Node.js 18+ y npm
- SQLite (o MySQL/PostgreSQL si prefieres)

## ⚙️ Configuración del Entorno

### Backend (Laravel)

1. Navega al directorio del backend:

```bash
cd /var/www/html/ProReserve/backend
```

2. Copia el archivo de entorno (ya está configurado):

```bash
cp .env.example .env
```

3. Genera la clave de la aplicación (ya generada):

```bash
php artisan key:generate
```

4. Ejecuta las migraciones (ya ejecutadas):

```bash
php artisan migrate
```

5. Inicia el servidor de desarrollo:

```bash
php artisan serve --host=127.0.0.1 --port=8000
```

El backend estará disponible en: `http://127.0.0.1:8000`

### Frontend (Vue.js + Tailwind CSS)

1. Navega al directorio del frontend:

```bash
cd /var/www/html/ProReserve/frontend
```

2. Instala las dependencias (ya instaladas):

```bash
npm install
```

3. Inicia el servidor de desarrollo:

```bash
npm run dev
```

El frontend estará disponible en: `http://localhost:3000`

## 🛠️ Tecnologías Utilizadas

### Backend

- **Laravel 12** - Framework PHP
- **SQLite** - Base de datos (configurable a MySQL/PostgreSQL)
- **Laravel Sanctum** - Autenticación API
- **Laravel Pint** - Code styling

### Frontend

- **Vue.js 3** - Framework JavaScript progresivo
- **TypeScript** - Superset tipado de JavaScript
- **Vue Router** - Enrutamiento
- **Pinia** - Estado global
- **Tailwind CSS** - Framework de utilidades CSS
- **Vite** - Build tool y dev server

## 📁 Estructura de Directorios

### Backend (Laravel)

```
backend/
├── app/
│   ├── Http/Controllers/    # Controladores API
│   ├── Models/              # Modelos Eloquent
│   └── ...
├── database/
│   ├── migrations/          # Migraciones de BD
│   └── seeders/            # Datos de prueba
├── routes/
│   ├── api.php             # Rutas API
│   └── web.php
└── .env                     # Configuración del entorno
```

### Frontend (Vue.js)

```
frontend/
├── src/
│   ├── assets/             # Archivos estáticos
│   ├── components/         # Componentes Vue
│   ├── views/              # Vistas/Páginas
│   ├── router/             # Configuración de rutas
│   ├── stores/             # Stores de Pinia
│   └── main.ts             # Punto de entrada
├── tailwind.config.js      # Configuración Tailwind
└── vite.config.ts          # Configuración Vite
```

## 🔌 API y Proxy

El frontend está configurado para hacer proxy de las peticiones `/api` al backend de Laravel:

- Frontend: `http://localhost:3000`
- Backend API: `http://127.0.0.1:8000`
- Proxy: Las peticiones a `/api/*` se redirigen automáticamente al backend

Ejemplo de uso en el frontend:

```javascript
// Esto hará una petición a http://127.0.0.1:8000/endpoint
fetch("/api/endpoint");
```

## 🎨 Tailwind CSS

Tailwind CSS está configurado y listo para usar. Los estilos están disponibles en:

- `frontend/src/assets/main.css` - Incluye las directivas de Tailwind
- `frontend/tailwind.config.js` - Configuración de Tailwind

Ejemplo de uso:

```vue
<template>
    <div class="bg-blue-500 text-white p-4 rounded-lg">Hola Tailwind!</div>
</template>
```

## 🚦 Comandos Útiles

### Backend

```bash
# Ejecutar tests
php artisan test

# Limpiar caché
php artisan cache:clear
php artisan config:clear

# Crear controlador
php artisan make:controller NombreController

# Crear modelo y migración
php artisan make:model NombreModelo -m

# Ejecutar migraciones
php artisan migrate

# Rollback migraciones
php artisan migrate:rollback
```

### Frontend

```bash
# Ejecutar en modo desarrollo
npm run dev

# Compilar para producción
npm run build

# Preview de producción
npm run preview

# Lint del código
npm run lint

# Type-check
npm run type-check
```

## 🔒 Configuración de CORS

Laravel ya incluye configuración CORS. Para ajustarla, edita:

```
backend/config/cors.php
```

## 📝 Notas Importantes

1. **Base de Datos**: El proyecto usa SQLite por defecto. La base de datos está en `backend/database/database.sqlite`

2. **Variables de Entorno**:
    - Backend: `backend/.env`
    - Frontend: Las variables deben tener prefijo `VITE_`

3. **Desarrollo**: Ambos servidores (backend y frontend) deben estar corriendo simultáneamente

4. **Producción**:
    - Compila el frontend con `npm run build`
    - Configura el servidor web (Apache/Nginx) para servir la aplicación

## 🤝 Contribuir

1. Crea una rama para tu característica: `git checkout -b feature/nueva-caracteristica`
2. Haz commit de tus cambios: `git commit -m 'Añade nueva característica'`
3. Push a la rama: `git push origin feature/nueva-caracteristica`
4. Abre un Pull Request

## 📄 Licencia

Este proyecto es privado y confidencial.

## 👥 Equipo

ProReserve Development Team

---

**¡Feliz desarrollo! 🎉**
