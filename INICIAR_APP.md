# 🚀 Cómo Iniciar la Aplicación Manualmente

## Opción 1: Iniciar Backend y Frontend en Terminales Separadas

### Paso 1: Iniciar el Backend (Terminal 1)

```powershell
# Navegar al directorio del backend
cd backend

# Activar el entorno virtual
.\.venv\Scripts\activate

# Iniciar el servidor Django
python manage.py runserver
```

El backend estará disponible en: `http://localhost:8000`

### Paso 2: Iniciar el Frontend (Terminal 2 - Nueva Terminal)

```powershell
# Navegar al directorio del frontend
cd frontend

# Iniciar el servidor de desarrollo
npm run dev
```

El frontend estará disponible en: `http://localhost:5173`

---

## Opción 2: Iniciar Ambos con un Solo Script (PowerShell)

Crea un archivo `start.ps1` en la raíz del proyecto con este contenido:

```powershell
# Iniciar Backend en una nueva ventana
Start-Process powershell -ArgumentList "-NoExit", "-Command", "cd '$PSScriptRoot\backend'; .\.venv\Scripts\activate; python manage.py runserver"

# Esperar un momento
Start-Sleep -Seconds 2

# Iniciar Frontend en otra nueva ventana
Start-Process powershell -ArgumentList "-NoExit", "-Command", "cd '$PSScriptRoot\frontend'; npm run dev"

Write-Host "✅ Backend y Frontend iniciados en ventanas separadas"
Write-Host "📍 Backend: http://localhost:8000"
Write-Host "📍 Frontend: http://localhost:5173"
```

Luego ejecuta:
```powershell
.\start.ps1
```

---

## ⚠️ Notas Importantes

1. **El backend debe iniciarse primero** antes que el frontend
2. **Mantén ambas terminales abiertas** mientras uses la aplicación
3. **Para detener los servidores**, presiona `Ctrl + C` en cada terminal

---

## 🔍 Verificar que Todo Esté Funcionando

### Backend:
- Abre en tu navegador: `http://localhost:8000/api/docs/` (Swagger UI)
- Deberías ver la documentación de la API

### Frontend:
- Abre en tu navegador: `http://localhost:5173`
- Deberías ver la página de Login

---

## 🐛 Si Tienes Problemas

### Error: "No module named 'django'"
```powershell
cd backend
.\.venv\Scripts\activate
pip install -r requirements.txt
```

### Error: "npm run dev" no funciona
```powershell
cd frontend
npm install
npm run dev
```

### Error: Puerto 8000 o 5173 ya está en uso
- Cierra otros procesos que usen esos puertos
- O cambia el puerto en los comandos:
  - Backend: `python manage.py runserver 8001`
  - Frontend: `npm run dev -- --port 5174`

