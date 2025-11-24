# Kanban Académico - Proyecto Final

Sistema de gestión de tareas tipo Trello para gestión académica con tableros de cursos, listas de fases, tarjetas con tareas, comentarios, etiquetas y fechas límite.

## 📋 Índice

- [Descripción](#descripción)
- [Stack Tecnológico](#stack-tecnológico)
- [Arquitectura](#arquitectura)
- [Instalación](#instalación)
- [Configuración](#configuración)
- [Uso](#uso)
- [API Endpoints](#api-endpoints)
- [Pruebas](#pruebas)
- [Despliegue](#despliegue)
- [Capturas](#capturas)
- [Autores](#autores)

## 🎯 Descripción

Aplicación web full-stack para gestión académica que permite:
- **Autenticación**: Registro y login con JWT
- **Roles**: Estudiante y Docente
- **Tableros**: Crear y gestionar tableros por curso
- **Listas**: Organizar tareas en columnas (Por hacer/En curso/Hecho)
- **Tarjetas**: Gestionar tareas con descripción, responsables, etiquetas, fechas límite
- **Comentarios**: Conversaciones en cada tarjeta
- **Checklists**: Listas de verificación
- **Búsqueda y Filtros**: Por etiqueta, responsable, vencimiento
- **Drag & Drop**: Mover tarjetas entre listas
- **Actividad**: Historial de cambios

## 🔧 Stack Tecnológico

### Backend
- Django 5
- Django REST Framework (DRF)
- JWT Authentication (simplejwt)
- PostgreSQL
- drf-spectacular (OpenAPI docs)
- Django CORS Headers
- Pytest (testing)

### Frontend
- React 18
- TypeScript
- Vite
- React Router
- Zustand (state management)
- Axios
- Tailwind CSS
- @dnd-kit (drag & drop)

### DevOps
- GitHub Actions (CI)
- Railway/Render (deployment)

## 🏗 Arquitectura

```
kanban-academico/
├── backend/              # Django backend
│   ├── app/             # Main Django app
│   ├── core/            # Settings and config
│   ├── manage.py
│   └── requirements.txt
├── frontend/            # React frontend
│   ├── src/
│   ├── package.json
│   └── vite.config.ts
├── docs/               # Documentation
├── .github/workflows/  # CI/CD
└── README.md
```

## 🚀 Instalación

Para instrucciones detalladas, consulta [docs/SETUP.md](./docs/SETUP.md)

### Guía Rápida

1. **Clonar repositorio**
   ```bash
   git clone <repository-url>
   cd ProyectoFinal
   ```

2. **Backend**
   ```bash
   cd backend
   python -m venv .venv
   # Windows: .venv\Scripts\activate
   # Linux/Mac: source .venv/bin/activate
   pip install -r requirements.txt
   python manage.py migrate
   python manage.py seed_data  # Datos de prueba
   python manage.py runserver
   ```

3. **Frontend**
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

El backend estará en `http://localhost:8000` y el frontend en `http://localhost:5173`

## ⚙️ Configuración

### Variables de Entorno Backend (.env)

```env
SECRET_KEY=your-secret-key-here
DEBUG=True
DATABASE_URL=postgresql://user:password@localhost:5432/kanban_db
CORS_ALLOWED_ORIGINS=http://localhost:5173
```

### Variables de Entorno Frontend (.env)

```env
VITE_API_URL=http://localhost:8000/api
```

## 🎮 Uso

### Credenciales de Prueba

```
Docente:
- Email: teacher@example.com
- Password: teacher123

Estudiante:
- Email: student@example.com
- Password: student123
```

### Flujo de Usuario

1. **Registro**: Crear cuenta como estudiante o docente
2. **Login**: Iniciar sesión con tus credenciales
3. **Crear Tablero**: Los docentes pueden crear tableros para sus cursos
4. **Invitar Miembros**: Docentes pueden invitar estudiantes a sus tableros
5. **Crear Listas**: Organizar tareas en columnas (Por hacer, En curso, Hecho)
6. **Crear Tarjetas**: Agregar tareas con detalles, responsables y fechas
7. **Drag & Drop**: Mover tarjetas entre listas
8. **Comentar**: Agregar comentarios y seguimiento
9. **Filtrar**: Buscar por etiqueta, responsable o fecha

## 📡 API Endpoints

### Autenticación
- `POST /api/auth/register/` - Registrar usuario
- `POST /api/auth/login/` - Iniciar sesión
- `POST /api/auth/refresh/` - Refrescar token

### Usuarios
- `GET /api/me/` - Perfil del usuario
- `PATCH /api/me/` - Actualizar perfil

### Tableros
- `GET /api/boards/` - Listar tableros
- `POST /api/boards/` - Crear tablero
- `GET /api/boards/{id}/` - Detalle del tablero
- `PATCH /api/boards/{id}/` - Actualizar tablero
- `DELETE /api/boards/{id}/` - Eliminar tablero
- `POST /api/boards/{id}/members/` - Invitar miembro
- `GET /api/boards/{id}/activity/` - Actividad del tablero

### Listas
- `POST /api/boards/{id}/lists/` - Crear lista
- `PATCH /api/lists/{id}/` - Actualizar lista
- `DELETE /api/lists/{id}/` - Eliminar lista

### Tarjetas
- `POST /api/lists/{id}/cards/` - Crear tarjeta
- `GET /api/cards/{id}/` - Detalle de tarjeta
- `PATCH /api/cards/{id}/` - Actualizar tarjeta
- `DELETE /api/cards/{id}/` - Eliminar tarjeta
- `POST /api/cards/{id}/assignees/` - Asignar responsables
- `POST /api/cards/{id}/labels/` - Agregar etiqueta
- `GET /api/cards/search/` - Buscar tarjetas

### Comentarios y Checklists
- `POST /api/cards/{id}/comments/` - Crear comentario
- `GET /api/cards/{id}/comments/` - Listar comentarios
- `POST /api/cards/{id}/checklist/` - Crear item de checklist
- `PATCH /api/checklist/{id}/` - Actualizar item

### Documentación
- `GET /api/schema/` - Esquema OpenAPI
- `GET /api/docs/` - Swagger UI
- `GET /api/redoc/` - ReDoc

## 🧪 Pruebas

### Backend

```bash
cd backend

# Ejecutar todas las pruebas
pytest

# Con cobertura
pytest --cov=app --cov-report=html

# Cobertura objetivo: ≥70%
```

### Frontend

```bash
cd frontend

# Ejecutar pruebas
npm test

# Con cobertura
npm test -- --coverage

# Cobertura objetivo: ≥50%
```

## 🚢 Despliegue

### Backend (Railway/Render)

1. Conectar repositorio en Railway/Render
2. Configurar variables de entorno
3. Seleccionar build command: `pip install -r requirements.txt`
4. Seleccionar start command: `python manage.py migrate && python manage.py collectstatic && gunicorn core.wsgi:application`
5. Desplegar

### Frontend (Vercel/Netlify)

1. Conectar repositorio en Vercel/Netlify
2. Configurar build command: `npm run build`
3. Configurar output directory: `dist`
4. Configurar variables de entorno
5. Desplegar

## 📸 Capturas

_Agregar capturas de pantalla del proyecto_

## 👥 Autores

- Tu Nombre - [@tu-usuario](https://github.com/tu-usuario)

## 📄 Licencia

Este proyecto está bajo la Licencia MIT.

## 🔗 Enlaces

- [Backend API](https://tu-backend.railway.app/api/docs/)
- [Frontend](https://tu-frontend.vercel.app)
- [Documentación Completa](./docs/)
- [Video Demo](#)

