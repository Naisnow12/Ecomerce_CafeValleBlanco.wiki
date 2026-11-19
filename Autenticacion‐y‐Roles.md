# 🔐 Autenticación y Roles

## Sistema de Autenticación

El sistema utiliza **JSON Web Tokens (JWT)** para autenticación stateless, implementado con **Spring Security 6** y **jjwt**.

### Flujo completo

```
1. POST /api/auth/login  →  {email, password}
2. AuthService valida credenciales con BCrypt
3. JwtService genera token firmado (HS256, 24h)
4. Response: {token, email, roles}
5. Frontend guarda token en localStorage
6. Cada request → Header: Authorization: Bearer <token>
7. JwtAuthFilter intercepta → valida firma → extrae usuario
8. Spring Security carga roles → autoriza endpoints
```

---

## Configuración JWT

| Parámetro | Valor |
|-----------|-------|
| **Algoritmo** | HMAC-SHA256 (HS256) |
| **Duración** | 24 horas (86,400,000 ms) |
| **Variable de entorno** | `JWT_SECRET` |
| **Claim principal** | `sub` = email del usuario |

---

## Roles del Sistema

| Rol | Nombre interno | Descripción |
|-----|---------------|-------------|
| **Administrador** | `ROLE_ADMIN` | Acceso total: productos, usuarios, pedidos, reportes |
| **Encargado de Stock** | `ROLE_ENCARGADO_STOCK` | Gestión de inventario y movimientos de stock |
| **Cliente** | `ROLE_CLIENTE` | Compras: catálogo, carrito, pedidos, perfil |

---

## Matriz de Permisos por Endpoint

| Endpoint | ADMIN | STOCK | CLIENTE | Público |
|----------|:-----:|:-----:|:-------:|:-------:|
| `GET /api/products` | ✅ | ✅ | ✅ | ✅ |
| `POST /api/products` | ✅ | ❌ | ❌ | ❌ |
| `PUT/DELETE /api/products/{id}` | ✅ | ❌ | ❌ | ❌ |
| `POST /api/auth/login` | ✅ | ✅ | ✅ | ✅ |
| `POST /api/auth/register` | ✅ | ✅ | ✅ | ✅ |
| `/api/carrito/**` | ✅ | ❌ | ✅ | ❌ |
| `/api/pedidos/**` | ✅ | ❌ | ✅ | ❌ |
| `/api/admin/**` | ✅ | ❌ | ❌ | ❌ |
| `/api/inventario/**` | ✅ | ✅ | ❌ | ❌ |
| `/api/usuarios/perfil` | ✅ | ✅ | ✅ | ❌ |

---

## Rutas Protegidas en Frontend

Los guards de Angular protegen las rutas del frontend:

| Ruta | Guard | Rol requerido |
|------|-------|---------------|
| `/admin/**` | `AuthGuard` + `RoleGuard` | `ROLE_ADMIN` |
| `/stock/**` | `AuthGuard` + `RoleGuard` | `ROLE_ENCARGADO_STOCK` |
| `/carrito` | `AuthGuard` | Autenticado |
| `/checkout` | `AuthGuard` | Autenticado |
| `/mis-pedidos` | `AuthGuard` | Autenticado |
| `/perfil` | `AuthGuard` | Autenticado |

---

## Configuración CORS

El backend permite requests desde:

```java
// SecurityConfig.java
configuration.setAllowedOriginPatterns(Arrays.asList(
    "http://localhost:4200",
    "http://localhost:3000",
    "https://*.vercel.app",
    "https://ecomerce-cafe-valle-blanco.vercel.app"
));
configuration.setAllowedMethods(Arrays.asList("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"));
configuration.setAllowedHeaders(List.of("*"));
configuration.setAllowCredentials(true);
```

---

## Interceptor HTTP (Frontend)

El interceptor automáticamente añade el JWT a todos los requests hacia el backend:

```typescript
// auth.interceptor.ts
export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const token = localStorage.getItem('token');
  if (token) {
    const authReq = req.clone({
      headers: req.headers.set('Authorization', `Bearer ${token}`)
    });
    return next(authReq);
  }
  return next(req);
};
```

---

## Usuarios Iniciales (DataInitializer)

Al arrancar el backend por primera vez, se crean automáticamente:

| Email | Contraseña | Rol |
|-------|-----------|-----|
| `admin@valleblanco.pe` | `******` | `ROLE_ADMIN` |
| `stock@valleblanco.pe` | `******` | `ROLE_ENCARGADO_STOCK` |
| `cliente@valleblanco.pe` | `******` | `ROLE_CLIENTE` |

>  **Importante:** Cambiar estas contraseñas antes de pasar a producción real.
