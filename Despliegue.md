# 🚀 Despliegue

## Visión General

| Componente | Plataforma | Plan | URL |
|------------|-----------|------|-----|
| **Frontend** | Vercel | Hobby (gratuito) | https://ecomerce-cafe-valle-blanco.vercel.app |
| **Backend Prod** | Render | Free Instance (Docker) | https://ecomerce-cafevalleblanco.onrender.com |
| **Backend Dev** | Render | Free Instance (Docker) | https://ecomerce-cafevalleblanco-dev.onrender.com |
| **Base de datos** | Neon | Free Tier (PostgreSQL) | AWS us-east-1 |

---

## Frontend — Vercel

### Configuración del proyecto en Vercel

| Setting | Valor |
|---------|-------|
| Framework Preset | Angular |
| Root Directory | `Frontend` |
| Build Command | `pnpm run build` |
| Output Directory | `dist/Frontend/browser` |
| Install Command | `pnpm install --frozen-lockfile --dangerously-allow-all-builds` |
| Node.js Version | 22.x |
| Include files outside root | ✅ Habilitado |

### vercel.json
```json
{
  "outputDirectory": "dist/Frontend/browser",
  "rewrites": [
    { "source": "/(.*)", "destination": "/index.html" }
  ]
}
```

### Deploy automático
Vercel detecta push a `main` y hace deploy automáticamente. Las ramas `new_dev` generan Vercel Preview URLs en `*.vercel.app`.

---

## Backend — Render (Docker)

### Configuración del servicio (Producción)

| Setting | Valor |
|---------|-------|
| Language | Docker |
| Branch | `main` |
| Root Directory | `Backend` |
| Region | Virginia (US East) |
| Instance Type | Free |

### Dockerfile (`Backend/Dockerfile`)

```dockerfile
# Stage 1: Build con Maven
FROM eclipse-temurin:21-jdk-alpine AS builder
WORKDIR /app
COPY pom.xml .
COPY .mvn .mvn
COPY mvnw .
RUN chmod +x mvnw
RUN ./mvnw dependency:go-offline -B
COPY src ./src
RUN ./mvnw clean package -DskipTests

# Stage 2: Runtime con JRE
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=builder /app/target/*.jar app.jar
ENV PORT=8081
EXPOSE 8081
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Variables de entorno en Render

Configurar en: **Render Dashboard → Service → Environment**

| Variable | Descripción |
|----------|-------------|
| `DB_URL` | `jdbc:postgresql://[neon-host]/neondb?sslmode=require` |
| `DB_USERNAME` | `neondb_owner` |
| `DB_PASSWORD` | Contraseña de Neon |
| `JWT_SECRET` | Clave secreta larga y aleatoria |
| `PORT` | `8081` (Render la inyecta automáticamente) |

> ⚠️ **Free Instance:** Render pone el servicio a dormir tras 15 min de inactividad. El primer request puede tardar ~50 segundos.

---

## Base de Datos — Neon

### Configuración en Neon

1. Crear proyecto en https://neon.tech
2. Nombre del proyecto: `valleblanco-db`
3. Base de datos: `neondb`
4. Región: AWS us-east-1

### Obtener cadena de conexión para Java

1. En el Dashboard de Neon → **Connect**
2. Seleccionar lenguaje: **Java**
3. Copiar la URL y agregar el prefijo `jdbc:` al inicio

```
jdbc:postgresql://ep-divine-dust-bcb87292-pooler.c-16.us-east-1.aws.neon.tech/neondb?sslmode=require
```

---

## Pipeline de Despliegue

```
Push a 'main'
      │
      ├── GitHub Actions CI ──→ Build Frontend (pnpm + Angular)
      │                    └──→ Build Backend (Maven)
      │
      └── GitHub Actions CD ──→ Trigger Render Deploy Hook (Backend)
                           └──→ Vercel auto-deploy detecta push (Frontend)
```

---

## Troubleshooting de Despliegue

| Problema | Causa | Solución |
|----------|-------|----------|
| Backend lento al responder | Render Free tier spin-down | Esperar ~50s el primer request |
| `ERR_PNPM_IGNORED_BUILDS` | pnpm bloquea builds nativos | Verificar `pnpm-workspace.yaml` con `allowBuilds` |
| `node:sqlite` error en CI | Node < 22.13 con pnpm 11 | Usar `node-version: 22` en workflow |
| CORS error desde frontend | Origen no permitido | Agregar origen en `SecurityConfig.java` |
| Flyway migration error | Esquema de BD no coincide | Revisar migraciones en `db/migration/` |
| `invalid_grant` en Neon | Credenciales incorrectas | Verificar variables de entorno en Render |

---

## Configurar Deploy Hook de Render (CD Automatizado)

Para activar el despliegue automático desde GitHub Actions:

1. Render Dashboard → Servicio → **Settings** → **Deploy Hook**
2. Copiar la URL del webhook
3. GitHub → Repo → **Settings** → **Secrets and variables** → **Actions**
4. Crear secreto:
   - Producción: `RENDER_DEPLOY_HOOK`
   - Desarrollo: `RENDER_DEPLOY_HOOK_DEV`
