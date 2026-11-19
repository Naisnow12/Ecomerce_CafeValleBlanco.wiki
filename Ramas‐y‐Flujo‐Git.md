# 🌿 Ramas y Flujo Git

## Estrategia de Ramas

```
main ──────────────────────────────────→  PRODUCCIÓN
  │
  └── new_dev ───────────────────────→  DESARROLLO / TESTING
        │
        └── feature/xxx ───────────→  Nuevas funcionalidades
```

| Rama | Propósito | Despliegue |
|------|-----------|-----------|
| `main` | Código estable de producción | Render prod + Vercel prod |
| `new_dev` | Integración de features en desarrollo | Render dev + Vercel preview |
| `feature/*` | Nuevas funcionalidades (crear desde `new_dev`) | Solo local |

---

## Flujo de Trabajo

### 1. Crear una nueva feature

```bash
# Asegurarse de estar en new_dev actualizado
git checkout new_dev
git pull origin new_dev

# Crear rama de feature
git checkout -b feature/nombre-de-la-funcionalidad
```

### 2. Desarrollar y hacer commits

```bash
# Ver cambios
git status
git diff

# Añadir cambios
git add .

# Commit con mensaje descriptivo
git commit -m "feat: descripción corta de la funcionalidad"
```

### 3. Subir cambios y crear Pull Request

```bash
# Subir rama
git push origin feature/nombre-de-la-funcionalidad

# Luego en GitHub: Pull Request → feature/* → new_dev
```

### 4. Merge a new_dev (después de revisión)

```bash
git checkout new_dev
git merge feature/nombre-de-la-funcionalidad
git push origin new_dev
# → CI/CD se activa automáticamente
```

### 5. Merge a main (para producción)

```bash
git checkout main
git pull origin main
git merge new_dev
git push origin main
# → Deploy automático a producción
```

---

## Convención de Commits

Seguimos **Conventional Commits**:

```
<tipo>(<alcance>): <descripción corta>
```

### Tipos de commit

| Tipo | Descripción | Ejemplo |
|------|-------------|---------|
| `feat` | Nueva funcionalidad | `feat: agregar filtro por tipo de café` |
| `fix` | Corrección de bug | `fix: corregir cálculo del total en carrito` |
| `docs` | Documentación | `docs: actualizar README con instrucciones` |
| `style` | Formato, sin cambio lógico | `style: aplicar formato a ProductController` |
| `refactor` | Refactorización | `refactor: extraer lógica de JWT a servicio` |
| `test` | Añadir/corregir tests | `test: agregar tests para AuthService` |
| `ci` | Cambios en CI/CD | `ci: actualizar Node.js 20 → 22` |
| `build` | Sistema de build | `build: actualizar Dockerfile a JRE 21` |
| `chore` | Tareas de mantenimiento | `chore: actualizar dependencias pnpm` |

---

## Historial de Commits Recientes

```
1b99d5c feat(dev): conectar new_dev con backend dev + mejorar pipeline CD
51e1c97 feat: implement admin dashboard, user management, and PDF reporting
6d88693 fix(ci): actualizar a Node.js 22 compatible con pnpm 11
d4d1218 ci/cd: correcciones de configuración pipelines de integración y entrega
cf90478 feat: integración backend con vercel
9f0dc88 build: Dockerfile para despliegue en Render
a312a4e fix: corrección del favicon
2ab8b86 feat: add security configuration, application properties, and frontend assets
e5987bc fix: configurar outputDirectory y rutas en vercel.json
0210f1c fix: configurar pnpm-workspace y allowBuilds en la raiz para vercel
```

---

## Reglas del Repositorio

- ❌ **No hacer push directo a `main`** — usar PR desde `new_dev`
- ✅ **Siempre correr CI** antes de merge a main
- ✅ **Nunca hardcodear credenciales** — usar variables de entorno
- ✅ **El directorio `Backend/target/`** está en `.gitignore`
- ✅ **Los archivos `application-local.properties`** están en `.gitignore`

---

## Comandos Git Útiles

```bash
# Ver todas las ramas (locales y remotas)
git branch -a

# Sincronizar con remoto
git fetch origin
git pull origin new_dev

# Ver log bonito
git log --oneline --graph --all

# Deshacer último commit (manteniendo cambios)
git reset --soft HEAD~1

# Ver diferencias entre ramas
git diff main..new_dev

# Crear tag de versión
git tag -a v1.1.0 -m "Release v1.1.0"
git push origin --tags
```
