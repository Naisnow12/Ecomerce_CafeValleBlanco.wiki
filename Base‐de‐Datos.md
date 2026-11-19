# 🗄️ Base de Datos

## Motor y Hosting

| Parámetro | Valor |
|-----------|-------|
| **Motor** | PostgreSQL 16 |
| **Hosting** | Neon (Serverless, AWS us-east-1) |
| **Proyecto** | `valleblanco-db` |
| **Base de datos** | `neondb` |
| **Gestión de esquema** | Flyway (migraciones versionadas) |

---

## Migraciones Flyway

Las migraciones se encuentran en `Backend/src/main/resources/db/migration/` y se ejecutan automáticamente al iniciar el backend.

| Archivo | Contenido |
|---------|-----------|
| `V1__crear_esquema_inicial.sql` | Tablas `productos`, `precios`, `notas_cata`, `producto_notas_cata` |
| `V2__usuarios_carrito_pedidos.sql` | Tablas `roles`, `usuarios`, `usuario_roles`, `direcciones`, `carrito`, `carrito_items`, `pedidos`, `pedido_items` |
| `V3__rbac_auditoria_inventario.sql` | Tablas `auditoria`, `movimientos_stock` y rol `ROLE_ENCARGADO_STOCK` |

---

## Modelo Entidad-Relación

### Productos y Catálogo

```
productos (id, slug, nombre, nombre_secundario, tipo_cafe, molienda, tueste,
           variedad, altitud, descripcion, stock, es_destacado, es_oscuro,
           badge_text, imagen_url)
     │
     ├──< precios (id, product_id, peso[g], precio)
     │
     └──< producto_notas_cata (producto_id, nota_cata_id)
                │
                └──> notas_cata (id, nombre)
```

### Usuarios y Roles

```
usuarios (id, nombres, apellidos, email, telefono, password_hash,
          activo, creado_en, actualizado_en)
     │
     └──< usuario_roles (usuario_id, rol_id)
                │
                └──> roles (id, nombre)
                     Valores: ROLE_CLIENTE | ROLE_ADMIN | ROLE_ENCARGADO_STOCK
```

### Carrito y Pedidos

```
usuarios
   │
   ├──< carrito (id, usuario_id)
   │        │
   │        └──< carrito_items (id, carrito_id, producto_id, precio_id, cantidad)
   │
   ├──< pedidos (id, usuario_id, estado, total, creado_en, direccion_*)
   │        │
   │        └──< pedido_items (id, pedido_id, producto_id, cantidad, precio_unitario)
   │
   └──< direcciones (id, usuario_id, alias, destinatario, linea1, linea2,
                     distrito, provincia, departamento)
```

### Auditoría e Inventario

```
auditoria (id, usuario_email, accion, entidad, entidad_id, detalle, creado_en)

movimientos_stock (id, producto_id, tipo[ENTRADA|SALIDA|AJUSTE],
                   cantidad, motivo, usuario_email, creado_en)
      │
      └──> productos (id, nombre, stock)
```

---

## Tablas del Sistema

### `productos`
| Columna | Tipo | Descripción |
|---------|------|-------------|
| `id` | BIGINT PK | Identificador |
| `slug` | VARCHAR(255) | URL amigable |
| `nombre` | VARCHAR(255) | Nombre del café |
| `tipo_cafe` | VARCHAR | Espresso, Filtrado, etc. |
| `molienda` | VARCHAR | Grano entero, Molido fino, etc. |
| `tueste` | VARCHAR | Claro, Medio, Oscuro |
| `variedad` | VARCHAR | Typica, Caturra, Geisha, etc. |
| `altitud` | VARCHAR | Altura de cultivo (msnm) |
| `stock` | INTEGER | Unidades disponibles |
| `es_destacado` | BOOLEAN | Aparece en sección destacados |

### `usuarios`
| Columna | Tipo | Descripción |
|---------|------|-------------|
| `id` | BIGINT PK | Identificador |
| `email` | VARCHAR(150) UNIQUE | Correo (login) |
| `password_hash` | VARCHAR(255) | BCrypt hash |
| `activo` | BOOLEAN | Cuenta habilitada |

### `pedidos` — Estados posibles
| Estado | Significado |
|--------|-------------|
| `PENDIENTE` | Recién creado |
| `CONFIRMADO` | Pago verificado |
| `EN_PREPARACION` | En cocina/almacén |
| `ENVIADO` | En camino |
| `ENTREGADO` | Completado |
| `CANCELADO` | Cancelado |

---

## Configuración de Conexión

### application.properties (producción en Render)
```properties
spring.datasource.url=${DB_URL}
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
spring.datasource.driver-class-name=org.postgresql.Driver
spring.jpa.hibernate.ddl-auto=validate
spring.flyway.enabled=true
spring.flyway.locations=classpath:db/migration
```

### Formato de URL JDBC (Neon)
```
jdbc:postgresql://ep-divine-dust-bcb87292-pooler.c-16.us-east-1.aws.neon.tech/neondb?sslmode=require
```
