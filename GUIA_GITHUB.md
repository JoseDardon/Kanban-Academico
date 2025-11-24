# 🚀 Guía para Subir el Proyecto a GitHub

## 📋 Pasos Previos

### 1. Configurar Git (si no lo has hecho antes)

Abre PowerShell o Git Bash y ejecuta estos comandos con **TUS DATOS**:

```bash
git config --global user.name "Tu Nombre Completo"
git config --global user.email "tu-email@ejemplo.com"
```

**Ejemplo:**
```bash
git config --global user.name "Juan Pérez"
git config --global user.email "juan.perez@universidad.edu"
```

---

## 🔧 Pasos para Subir a GitHub

### Paso 1: Crear el Repositorio en GitHub

1. Ve a [GitHub.com](https://github.com) e inicia sesión
2. Haz clic en el botón **"+"** (arriba a la derecha) → **"New repository"**
3. Completa el formulario:
   - **Repository name:** `kanban-academico` (o el nombre que prefieras)
   - **Description:** "Sistema de gestión de tareas tipo Trello para gestión académica"
   - **Visibility:** Elige **Public** o **Private**
   - ⚠️ **NO marques** "Initialize this repository with a README" (ya tenemos uno)
   - ⚠️ **NO agregues** .gitignore ni licencia (ya los tenemos)
4. Haz clic en **"Create repository"**

---

### Paso 2: Conectar el Repositorio Local con GitHub

Después de crear el repositorio en GitHub, verás una página con instrucciones. **NO las sigas todavía**.

En su lugar, ejecuta estos comandos en PowerShell (en la carpeta del proyecto):

```bash
# 1. Configurar tu identidad (si no lo hiciste antes)
git config user.name "Tu Nombre"
git config user.email "tu-email@ejemplo.com"

# 2. Crear el commit inicial
git commit -m "Initial commit: Kanban Académico - Sistema de gestión de tareas tipo Trello"

# 3. Renombrar la rama principal a 'main' (si es necesario)
git branch -M main

# 4. Agregar el repositorio remoto de GitHub
# ⚠️ REEMPLAZA 'TU-USUARIO' con tu nombre de usuario de GitHub
# ⚠️ REEMPLAZA 'kanban-academico' con el nombre que le diste al repositorio
git remote add origin https://github.com/TU-USUARIO/kanban-academico.git

# 5. Subir el código a GitHub
git push -u origin main
```

**Ejemplo completo:**
```bash
git config user.name "Juan Pérez"
git config user.email "juan.perez@universidad.edu"
git commit -m "Initial commit: Kanban Académico - Sistema de gestión de tareas tipo Trello"
git branch -M main
git remote add origin https://github.com/juanperez/kanban-academico.git
git push -u origin main
```

---

### Paso 3: Autenticación

Cuando ejecutes `git push`, GitHub te pedirá autenticarte:

**Opción A: Personal Access Token (Recomendado)**
1. Ve a GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Genera un nuevo token con permisos `repo`
3. Usa ese token como contraseña cuando Git te la pida

**Opción B: GitHub CLI**
```bash
# Instalar GitHub CLI (si no lo tienes)
winget install GitHub.cli

# Autenticarse
gh auth login
```

**Opción C: SSH (Avanzado)**
Si ya tienes SSH configurado, puedes usar:
```bash
git remote set-url origin git@github.com:TU-USUARIO/kanban-academico.git
```

---

## ✅ Verificación

Después de hacer push, ve a tu repositorio en GitHub y verifica que:
- ✅ Todos los archivos están subidos
- ✅ El README.md se muestra correctamente
- ✅ No hay archivos sensibles (como `.env` o `db.sqlite3`)

---

## 🔄 Comandos Útiles para el Futuro

### Subir cambios nuevos:
```bash
git add .
git commit -m "Descripción de los cambios"
git push
```

### Ver el estado del repositorio:
```bash
git status
```

### Ver el historial de commits:
```bash
git log --oneline
```

### Crear una nueva rama:
```bash
git checkout -b nombre-de-la-rama
```

### Volver a la rama principal:
```bash
git checkout main
```

---

## ⚠️ Problemas Comunes

### Error: "remote origin already exists"
```bash
git remote remove origin
git remote add origin https://github.com/TU-USUARIO/kanban-academico.git
```

### Error: "failed to push some refs"
```bash
git pull origin main --allow-unrelated-histories
git push -u origin main
```

### Error: "authentication failed"
- Verifica que tu token de acceso tenga permisos `repo`
- O usa GitHub CLI: `gh auth login`

---

## 📝 Notas Importantes

1. **Nunca subas archivos `.env`** - Ya están en `.gitignore`
2. **No subas `db.sqlite3`** - Ya está en `.gitignore`
3. **No subas `node_modules/`** - Ya está en `.gitignore`
4. **El archivo `env.example`** está bien subirlo (es un template)

---

## 🎉 ¡Listo!

Una vez completados estos pasos, tu proyecto estará en GitHub y podrás:
- Compartirlo con tu docente
- Colaborar con otros
- Hacer seguimiento de cambios
- Usar GitHub Actions para CI/CD

---

**¿Necesitas ayuda?** Revisa la documentación oficial de GitHub: [docs.github.com](https://docs.github.com)


