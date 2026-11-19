# 📋 Descripción del Proyecto

## ¿Qué es Cafetería Valle Blanco?

**Cafetería Valle Blanco** es una plataforma de comercio electrónico especializada en la venta de cafés especiales de origen peruano. El sistema permite a los clientes explorar el catálogo, realizar pedidos y gestionar sus compras; mientras que los administradores controlan el inventario, los usuarios y los reportes de negocio.

---

## 🎯 Objetivos

- Ofrecer una experiencia de compra moderna y fluida para cafés de especialidad
- Implementar un sistema de gestión de inventario en tiempo real
- Proporcionar reportes y métricas de negocio a administradores
- Demostrar buenas prácticas de desarrollo: CI/CD, arquitectura en capas, seguridad JWT

---

## 🧩 Módulos del Sistema

### Frontend (Angular 22)

| Módulo | Ruta | Descripción |
|--------|------|-------------|
| **Auth** | `/login`, `/register` | Autenticación de usuarios |
| **Client** | `/`, `/catalogo`, `/producto/:id`, `/carrito`, `/checkout`, `/mis-pedidos`, `/perfil` | Experiencia de compra del cliente |
| **Admin** | `/admin/dashboard`, `/admin/productos`, `/admin/pedidos`, `/admin/usuarios`, `/admin/reportes` | Panel de administración |
| **Stock** | `/stock/dashboard`, `/stock/movimientos` | Gestión de inventario |

### Backend (Spring Boot)

| Paquete | Responsabilidad |
|---------|-----------------|
| `controller` | Endpoints REST de la API |
| `service` | Lógica de negocio |
| `repository` | Acceso a datos (Spring Data JPA) |
| `model` | Entidades JPA (tablas de base de datos) |
| `dto` | Objetos de transferencia de datos (request/response) |
| `security` | Configuración JWT y Spring Security |
| `config` | Configuración de CORS, Flyway, DataInitializer |

---

## 💻 Tecnologías Utilizadas

### Frontend
| Tecnología | Versión | Uso |
|------------|---------|-----|
| Angular | 22.1 | Framework SPA + SSR |
| TypeScript | 6.x | Lenguaje principal |
| Angular SSR | 22.1 | Server-Side Rendering |
| pnpm | 11.x | Gestor de paquetes |
| RxJS | 7.8 | Programación reactiva |

### Backend
| Tecnología | Versión | Uso |
|------------|---------|-----|
| Java | 21 (LTS) | Lenguaje principal |
| Spring Boot | 4.1.1 | Framework backend |
| Spring Security | 6.x | Autenticación y autorización |
| Hibernate / JPA | 6.x | ORM |
| Flyway | 10.x | Migraciones de base de datos |
| Maven | 3.9+ | Build tool |
| Lombok | 1.18+ | Reducción de boilerplate |

### Infraestructura
| Servicio | Plan | Uso |
|----------|------|-----|
| Vercel | Hobby (gratuito) | Hosting frontend |
| Render | Free Instance | Hosting backend (Docker) |
| Neon | Free Tier | PostgreSQL serverless |
| GitHub Actions | Free | CI/CD |

---

## 📁 Estructura del Repositorio

```
Ecomerce_CafeValleBlanco/
├── .github/
│   └── workflows/
│       ├── ci.yml          # Integración Continua
│       └── cd.yml          # Entrega Continua
├── Frontend/
│   ├── src/
│   │   └── app/
│   │       ├── core/       # Guards, Interceptors, Services, Models
│   │       └── modules/    # admin, auth, client, stock
│   ├── public/             # favicon.svg, favicon.ico
│   ├── vercel.json         # Configuración Vercel
│   └── package.json
├── Backend/
│   ├── src/main/
│   │   ├── java/com/valleblanco/backend/
│   │   │   ├── config/     # Security, CORS, DataInitializer
│   │   │   ├── controller/ # REST Controllers
│   │   │   ├── dto/        # Request/Response DTOs
│   │   │   ├── model/      # JPA Entities
│   │   │   ├── repository/ # Spring Data Repositories
│   │   │   ├── security/   # JWT Filter, JWT Service
│   │   │   └── service/    # Business Logic
│   │   └── resources/
│   │       ├── db/migration/   # Flyway SQL migrations
│   │       └── application.properties
│   └── Dockerfile
├── pnpm-workspace.yaml     # Config pnpm monorepo
└── README.md
```
