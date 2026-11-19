# ⚙️ Instalación y Configuración Local

## Requisitos Previos

| Herramienta | Versión mínima | Verificar |
|-------------|---------------|-----------|
| **Node.js** | 22.13+ | `node --version` |
| **pnpm** | 11.x | `pnpm --version` |
| **Java JDK** | 21 (LTS) | `java --version` |
| **Maven** | 3.9+ | `mvn --version` |
| **PostgreSQL** | 15+ | `psql --version` |
| **Git** | 2.40+ | `git --version` |

> **Nota:** pnpm 11 requiere Node.js ≥ 22.13. Node 20 NO es compatible.

---

## 1. Clonar el Repositorio

```bash
git clone https://github.com/Naisnow12/Ecomerce_CafeValleBlanco.git
cd Ecomerce_CafeValleBlanco
```

---

## 2. Configurar la Base de Datos Local

### Opción A — PostgreSQL local

1. Abrir pgAdmin o psql
2. Crear la base de datos:
```sql
CREATE DATABASE "ValleBlanco";
```
3. Las tablas se crean automáticamente con **Flyway** al iniciar el backend.

### Opción B — Neon (nube, gratuito)

Usar la cadena de conexión del proyecto `valleblanco-db` en Neon. Ver sección [Despliegue](Despliegue).

---

## 3. Configurar el Backend

### Variables de entorno (desarrollo local)

Crea el archivo `Backend/src/main/resources/application-local.properties`:

```properties
# Base de datos local
spring.datasource.url=jdbc:postgresql://localhost:5432/ValleBlanco
spring.datasource.username=postgres
spring.datasource.password=tu_password_local

# Deshabilitar validación estricta en local (opcional)
spring.jpa.hibernate.ddl-auto=update
```

### Iniciar el backend

```bash
cd Backend

# Con Maven Wrapper (recomendado)
./mvnw spring-boot:run

# O compilar primero
./mvnw clean package -DskipTests
java -jar target/backend-*.jar
```

El backend estará disponible en: **http://localhost:8081**

### Variables de entorno disponibles

| Variable | Descripción | Valor por defecto |
|----------|-------------|-------------------|
| `PORT` | Puerto del servidor | `8081` |
| `DB_URL` | URL JDBC de PostgreSQL | `jdbc:postgresql://localhost:5432/ValleBlanco` |
| `DB_USERNAME` | Usuario de BD | `postgres` |
| `DB_PASSWORD` | Contraseña de BD | *(configurar localmente)* |
| `JWT_SECRET` | Clave secreta JWT | *(valor de desarrollo incluido)* |
| `SPRING_PROFILES_ACTIVE` | Perfil activo | `local` |

---

## 4. Configurar el Frontend

### Instalar dependencias

```bash
cd Frontend
pnpm install
```

### Configurar URL del backend

Editar `Frontend/src/app/core/constants/app-config.ts`:

```typescript
export const APP_CONFIG = {
  whatsappNumber: '51999999999',
  apiUrl: 'http://localhost:8081/api'  // ← Backend local
};
```

### Iniciar el frontend

```bash
cd Frontend
pnpm start
# O: pnpm run ng serve
```

El frontend estará disponible en: **http://localhost:4200**

---

## 5. Usuarios de Prueba

Una vez iniciado el backend, el `DataInitializer` crea automáticamente estos usuarios:

| Rol | Email | Contraseña | Acceso |
|-----|-------|-----------|--------|
| **Administrador** | `admin@valleblanco.pe` | `admin123` | Panel completo |
| **Encargado de Stock** | `stock@valleblanco.pe` | `stock123` | Dashboard inventario |
| **Cliente** | `cliente@valleblanco.pe` | `cliente123` | Tienda y pedidos |

---

## 6. Verificar que todo funciona

1. ✅ Backend responde: `GET http://localhost:8081/api/products`
2. ✅ Frontend carga: http://localhost:4200
3. ✅ Login funciona con `admin@valleblanco.pe` / `admin123`
4. ✅ Se ven productos en el catálogo

---

## Comandos Útiles

```bash
# Frontend — Build de producción
cd Frontend && pnpm run build

# Frontend — Ejecutar SSR
node dist/Frontend/server/server.mjs

# Backend — Solo compilar (sin tests)
cd Backend && ./mvnw clean package -DskipTests

# Backend — Ejecutar tests
cd Backend && ./mvnw test

# Git — Ver ramas disponibles
git branch -a
```
