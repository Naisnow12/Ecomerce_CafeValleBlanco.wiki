# 🔌 API REST

**Base URL Producción:** `https://ecomerce-cafevalleblanco.onrender.com`  
**Base URL Desarrollo:** `https://ecomerce-cafevalleblanco-dev.onrender.com`  
**Base URL Local:** `http://localhost:8081`

Todos los endpoints privados requieren el header:
```
Authorization: Bearer <JWT_TOKEN>
```

---

## 🔓 Autenticación — `/api/auth`

| Método | Endpoint | Acceso | Descripción |
|--------|----------|--------|-------------|
| `POST` | `/api/auth/register` | Público | Registrar nuevo usuario |
| `POST` | `/api/auth/login` | Público | Iniciar sesión, obtiene JWT |

### POST `/api/auth/register`
```json
// Request body
{
  "nombres": "Juan",
  "apellidos": "García",
  "email": "juan@email.com",
  "password": "miPassword123",
  "telefono": "51987654321"
}

// Response 200
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "email": "juan@email.com",
  "roles": ["ROLE_CLIENTE"]
}
```

### POST `/api/auth/login`
```json
// Request body
{
  "email": "admin@valleblanco.pe",
  "password": "admin123"
}

// Response 200
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "email": "admin@valleblanco.pe",
  "roles": ["ROLE_ADMIN"]
}
```

---

## 📦 Productos — `/api/products`

| Método | Endpoint | Acceso | Descripción |
|--------|----------|--------|-------------|
| `GET` | `/api/products` | Público | Listar todos los productos |
| `GET` | `/api/products/{id}` | Público | Obtener producto por ID |
| `POST` | `/api/products` | ADMIN | Crear nuevo producto |
| `PUT` | `/api/products/{id}` | ADMIN | Actualizar producto |
| `DELETE` | `/api/products/{id}` | ADMIN | Eliminar producto |

### GET `/api/products` — Respuesta
```json
[
  {
    "id": 1,
    "slug": "cafe-altura-cajamarca",
    "nombre": "Altura Cajamarca",
    "tipoCafe": "Filtrado",
    "molienda": "Molido Medio",
    "tueste": "Claro",
    "variedad": "Typica",
    "altitud": "1800-2200 msnm",
    "stock": 50,
    "esDestacado": true,
    "precios": [
      {"id": 1, "peso": 250, "precio": 25.00},
      {"id": 2, "peso": 500, "precio": 45.00}
    ],
    "notasCata": ["Floral", "Durazno", "Panela"]
  }
]
```

---

## 🛒 Carrito — `/api/carrito`

| Método | Endpoint | Acceso | Descripción |
|--------|----------|--------|-------------|
| `GET` | `/api/carrito` | CLIENTE | Ver carrito del usuario |
| `POST` | `/api/carrito/items` | CLIENTE | Agregar item al carrito |
| `PUT` | `/api/carrito/items/{itemId}` | CLIENTE | Actualizar cantidad |
| `DELETE` | `/api/carrito/items/{itemId}` | CLIENTE | Eliminar item |
| `DELETE` | `/api/carrito` | CLIENTE | Vaciar carrito completo |

### POST `/api/carrito/items`
```json
// Request
{
  "productoId": 1,
  "precioId": 2,
  "cantidad": 2
}
```

---

## 📋 Pedidos — `/api/pedidos`

| Método | Endpoint | Acceso | Descripción |
|--------|----------|--------|-------------|
| `POST` | `/api/pedidos` | CLIENTE | Crear pedido desde carrito |
| `GET` | `/api/pedidos` | CLIENTE | Listar mis pedidos |
| `GET` | `/api/pedidos/{id}` | CLIENTE | Ver detalle de pedido |

### POST `/api/pedidos`
```json
// Request
{
  "direccionId": 1,
  "metodoPago": "MERCADO_PAGO"
}
```

---

## 👑 Admin — `/api/admin`

> Requiere rol `ROLE_ADMIN`

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `GET` | `/api/admin/dashboard` | Métricas del negocio |
| `GET` | `/api/admin/usuarios` | Listar todos los usuarios |
| `PUT` | `/api/admin/usuarios/{id}/estado` | Activar/desactivar usuario |
| `PUT` | `/api/admin/usuarios/{id}/roles` | Cambiar roles de usuario |
| `GET` | `/api/admin/pedidos` | Ver todos los pedidos |
| `PATCH` | `/api/admin/pedidos/{id}/estado` | Cambiar estado de pedido |
| `GET` | `/api/admin/reportes` | Métricas (JSON) |
| `GET` | `/api/admin/reportes/pdf` | Descargar reporte en PDF |

---

## 📊 Inventario — `/api/inventario`

> Requiere rol `ROLE_ADMIN` o `ROLE_ENCARGADO_STOCK`

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `GET` | `/api/inventario/dashboard` | Resumen de stock |
| `GET` | `/api/inventario/movimientos` | Historial de movimientos |
| `POST` | `/api/inventario/movimientos` | Registrar movimiento |
| `GET` | `/api/inventario/alertas` | Productos con stock bajo |
| `PUT` | `/api/inventario/productos/{id}/nivel-minimo` | Configurar stock mínimo |

### POST `/api/inventario/movimientos`
```json
// Request
{
  "productoId": 1,
  "tipo": "ENTRADA",
  "cantidad": 100,
  "motivo": "Reposición mensual - Proveedor Cajamarca"
}
// tipo: ENTRADA | SALIDA | AJUSTE
```

---

## 💳 Pagos — `/api/pagos`

| Método | Endpoint | Acceso | Descripción |
|--------|----------|--------|-------------|
| `POST` | `/api/pagos/mercadopago` | CLIENTE | Iniciar pago Mercado Pago |

> **Nota:** El módulo de pagos está en modo **sandbox** (testing). Las transacciones no son reales.

---

## 👤 Usuario — `/api/usuarios`

| Método | Endpoint | Acceso | Descripción |
|--------|----------|--------|-------------|
| `GET` | `/api/usuarios/perfil` | Autenticado | Ver perfil propio |
| `PUT` | `/api/usuarios/perfil` | Autenticado | Actualizar perfil |
| `PUT` | `/api/usuarios/cambiar-password` | Autenticado | Cambiar contraseña |

---

## Códigos de Respuesta

| Código | Significado |
|--------|-------------|
| `200 OK` | Éxito |
| `201 Created` | Recurso creado |
| `400 Bad Request` | Error de validación |
| `401 Unauthorized` | Token ausente o inválido |
| `403 Forbidden` | Sin permisos para el recurso |
| `404 Not Found` | Recurso no encontrado |
| `500 Internal Server Error` | Error del servidor |
