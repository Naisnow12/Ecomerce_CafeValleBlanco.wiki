# ⚡ CI/CD — Integración y Entrega Continua

## Visión General

El proyecto implementa pipelines de **CI/CD** con **GitHub Actions**, ubicados en `.github/workflows/`.

| Archivo | Propósito | Trigger |
|---------|-----------|---------|
| `ci.yml` | Integración Continua | Push/PR a `main`, `dev`, `new_dev` |
| `cd.yml` | Entrega Continua | Push a `main` o `new_dev` |

---

## CI — Integración Continua (`ci.yml`)

### ¿Qué hace?
Verifica que el código compila correctamente en cada push o Pull Request. Ejecuta **dos jobs en paralelo**:

```
Push / Pull Request
        │
        ├── Job: frontend-ci ──→ pnpm install → ng build
        │
        └── Job: backend-ci  ──→ mvn clean package -DskipTests
```

### Job 1: Frontend (Angular + Node 22 + pnpm 11)

```yaml
steps:
  - Checkout del código
  - Instalar pnpm 11
  - Configurar Node.js 22 (necesario: pnpm 11 requiere Node ≥ 22.13)
  - pnpm install --frozen-lockfile --dangerously-allow-all-builds
  - pnpm run build
```

### Job 2: Backend (Java 21 + Maven)

```yaml
steps:
  - Checkout del código
  - Configurar Java 21 (Eclipse Temurin)
  - chmod +x mvnw
  - ./mvnw clean package -DskipTests
```

### Triggers de CI

```yaml
on:
  push:
    branches: [ "main", "dev", "new_dev" ]
  pull_request:
    branches: [ "main", "dev", "new_dev" ]
```

---

## CD — Entrega Continua (`cd.yml`)

### ¿Qué hace?
Dispara el despliegue automático al hacer push a las ramas de producción o desarrollo.

```
Push a 'main'    → Job: deploy-production (Render prod + Vercel auto)
Push a 'new_dev' → Job: deploy-development (Render dev + Vercel preview)
```

### Job: deploy-production (rama `main`)

```yaml
steps:
  - Checkout del código
  - Trigger Render Deploy Hook (secreto: RENDER_DEPLOY_HOOK)
  - Log de URLs de producción
```

### Job: deploy-development (rama `new_dev`)

```yaml
steps:
  - Checkout del código
  - Trigger Render Deploy Hook Dev (secreto: RENDER_DEPLOY_HOOK_DEV)
  - Log de URLs de desarrollo
```

---

## Secretos de GitHub requeridos

Configurar en: **GitHub → Repo → Settings → Secrets and variables → Actions**

| Secreto | Requerido para | Cómo obtenerlo |
|---------|---------------|----------------|
| `RENDER_DEPLOY_HOOK` | CD Producción | Render → Servicio prod → Settings → Deploy Hook |
| `RENDER_DEPLOY_HOOK_DEV` | CD Desarrollo | Render → Servicio dev → Settings → Deploy Hook |

> Si los secretos no están configurados, el pipeline igual pasa — Render se sincroniza automáticamente por Git integration.

---

## Estado de los Pipelines

Puedes ver el estado en: **GitHub → Repositorio → Actions**

### Badges de estado

```markdown
![CI](https://github.com/Naisnow12/Ecomerce_CafeValleBlanco/actions/workflows/ci.yml/badge.svg)
![CD](https://github.com/Naisnow12/Ecomerce_CafeValleBlanco/actions/workflows/cd.yml/badge.svg)
```

---

## Errores Comunes en CI

### Error: `node:sqlite` / `ERR_UNKNOWN_BUILTIN_MODULE`

**Causa:** pnpm 11 requiere Node.js ≥ 22.13, pero el workflow usaba Node 20.

**Solución aplicada:**
```yaml
# ci.yml
- name: Configurar entorno Node.js 22
  uses: actions/setup-node@v4
  with:
    node-version: 22   # ← Cambio crítico (antes era 20)
```

### Error: `Permission denied` al ejecutar `mvnw`

**Causa:** El Maven Wrapper no tiene permisos de ejecución en Linux.

**Solución aplicada:**
```yaml
- name: Conceder permisos al Maven Wrapper
  run: chmod +x mvnw
```

### Error: `ERR_PNPM_IGNORED_BUILDS`

**Causa:** pnpm bloquea la ejecución de scripts de build nativos por seguridad.

**Solución aplicada:**
```yaml
- name: Instalar dependencias
  run: pnpm install --frozen-lockfile --dangerously-allow-all-builds
```

Y en `pnpm-workspace.yaml`:
```yaml
onlyBuiltDependencies:
  - "@parcel/watcher"
  - esbuild
  - lmdb
  - msgpackr-extract
dangerouslyAllowAllBuilds: true
```

---

## Diagrama Completo CI/CD

```
Developer
   │
   │  git push origin main
   ▼
GitHub
   │
   ├──→ CI Workflow (ci.yml)
   │        ├── frontend-ci: pnpm build Angular ✅/❌
   │        └── backend-ci:  mvn package    ✅/❌
   │
   └──→ CD Workflow (cd.yml)
            ├── deploy-production (si rama=main)
            │       ├── POST Render Deploy Hook → Render rebuilds Docker
            │       └── Vercel auto-detecta push → rebuild Angular
            │
            └── deploy-development (si rama=new_dev)
                    ├── POST Render Deploy Hook Dev → Render dev rebuilds
                    └── Vercel genera Preview URL para new_dev
```
