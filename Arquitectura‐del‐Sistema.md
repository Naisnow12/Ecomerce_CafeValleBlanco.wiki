# 🏗️ Arquitectura del Sistema

## Visión General

El proyecto sigue una arquitectura **cliente-servidor** con separación clara entre frontend y backend, desplegados en servicios en la nube independientes.

```
┌─────────────────────────────────────────────────────────┐
│                    USUARIO (Browser)                     │
└───────────────────────────┬─────────────────────────────┘
                            │ HTTPS
                            ▼
┌─────────────────────────────────────────────────────────┐
│              VERCEL (CDN + Edge Network)                 │
│         Angular 22 SSR — ecomerce-cafe-valle-blanco      │
│              .vercel.app                                 │
└───────────────────────────┬─────────────────────────────┘
                            │ REST API (HTTPS + JWT)
                            ▼
┌─────────────────────────────────────────────────────────┐
│           RENDER (Docker Container — Free Instance)      │
│         Spring Boot 4.1.1 / Java 21                     │
│    ecomerce-cafevalleblanco.onrender.com                │
│                   Puerto 8081                            │
└───────────────────────────┬─────────────────────────────┘
                            │ JDBC + SSL
                            ▼
┌─────────────────────────────────────────────────────────┐
│          NEON (PostgreSQL 16 Serverless)                 │
│         Proyecto: valleblanco-db                        │
│         Base de datos: neondb                           │
│         Región: AWS us-east-1                           │
└─────────────────────────────────────────────────────────┘
```

---

## Capas del Backend (Arquitectura en Capas)

```
HTTP Request
     │
     ▼
┌──────────────────────────────────────────┐
│          SECURITY LAYER                  │
│   JwtAuthFilter → Spring Security        │
└──────────────────────┬───────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────┐
│          CONTROLLER LAYER                │
│  @RestController → maneja HTTP           │
│  AuthController, ProductController,      │
│  CarritoController, PedidoController,    │
│  AdminController, InventarioController   │
└──────────────────────┬───────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────┐
│          SERVICE LAYER                   │
│  Lógica de negocio pura                  │
│  AuthService, CarritoService,            │
│  PedidoService, AuditoriaService,        │
│  ReportePdfService, InventarioService    │
└──────────────────────┬───────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────┐
│          REPOSITORY LAYER                │
│  Spring Data JPA / Hibernate             │
│  ProductRepository, UsuarioRepository,  │
│  CarritoRepository, PedidoRepository,   │
│  MovimientoStockRepository              │
└──────────────────────┬───────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────┐
│          DATABASE LAYER                  │
│  PostgreSQL 16 (Neon Serverless)         │
│  Esquema gestionado por Flyway           │
└──────────────────────────────────────────┘
```

---

## Arquitectura del Frontend (Angular 22)

```
Angular App (SSR)
├── app.routes.ts               → Routing principal
├── core/
│   ├── guards/                 → Protección de rutas (AuthGuard, RoleGuard)
│   ├── interceptors/           → HTTP Interceptor (añade JWT Bearer token)
│   ├── services/               → AuthService, ProductService, CarritoService
│   ├── models/                 → Interfaces TypeScript
│   └── constants/
│       └── app-config.ts       → apiUrl (URL del backend)
└── modules/
    ├── auth/                   → Login, Register
    ├── client/                 → Home, Catálogo, Carrito, Checkout, Pedidos
    ├── admin/                  → Dashboard, Productos, Pedidos, Usuarios, Reportes
    └── stock/                  → Dashboard de inventario, Movimientos
```

---

## Flujo de Autenticación JWT

```
1. Usuario → POST /api/auth/login  {email, password}
2. Backend → valida credenciales → genera JWT (24h)
3. Backend → response {token, roles, ...}
4. Frontend → guarda token en localStorage
5. Frontend → cada request → Header: Authorization: Bearer <token>
6. Backend → JwtAuthFilter → valida token → Spring Security Context
7. Controllers → @PreAuthorize("hasRole('ROLE_ADMIN')") → autoriza/rechaza
```

---

## Despliegue: Entornos

| Entorno | Rama Git | Frontend | Backend |
|---------|----------|----------|---------|
| **Producción** | `main` | Vercel (auto-deploy) | Render prod |
| **Desarrollo** | `new_dev` | Vercel preview | Render dev |
