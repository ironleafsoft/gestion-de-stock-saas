# Gestión de stock: plataforma SaaS para comercios

Sistema web de ventas, stock y facturación electrónica para comercios argentinos. Una sola instalación atiende a muchos negocios; cada uno ve únicamente sus datos y tiene su propia marca, su vocabulario y sus módulos.

Nació como proyecto de tesis para una tienda de indumentaria: migré a TypeScript un sistema hecho originalmente en GeneXus. Después lo convertí en una plataforma multi-tienda pensada para venderse por suscripción.

> **El código fuente es privado.** Este repositorio muestra el proyecto. Si estás evaluando mi trabajo, puedo mostrarte el código y recorrerlo en una entrevista.

![Landing](capturas/landing.png)

| Login | Modo oscuro |
|---|---|
| ![Login](capturas/login.png) | ![Login en modo oscuro](capturas/login-oscuro.png) |

| Landing en modo oscuro | En el celular |
|---|---|
| ![Landing en modo oscuro](capturas/landing-oscuro.png) | ![Celular](capturas/celular.png) |

[Ver la landing completa](capturas/landing-completa.png)

### Por dentro

| Inicio | Punto de venta |
|---|---|
| ![Inicio con lo vendido hoy y lo que hay que reponer](capturas/inicio.png) | ![Punto de venta con el carrito](capturas/ventas.png) |

| Caja | Compras |
|---|---|
| ![Caja abierta con el cierre](capturas/caja.png) | ![Carga de una compra al proveedor](capturas/compras.png) |

| Productos con sus variantes | Modo oscuro |
|---|---|
| ![Producto desplegado con talles y colores](capturas/productos.png) | ![Inicio en modo oscuro](capturas/inicio-oscuro.png) |

<p align="center">
  <img src="capturas/celular-ventas.png" alt="Punto de venta en el celular" width="260" />
  <img src="capturas/celular-variantes.png" alt="Elección de talle y color en el celular" width="260" />
</p>

Los datos de las capturas son de un negocio de ejemplo.

## Qué hace

**Para cada negocio**
- **Punto de venta:** el stock se descuenta en una transacción, así dos cajas no pueden vender la última unidad a la vez. Imprime tickets de 80 mm o PDF.
- **Código de barras y pago combinado:** el lector suma el producto a la venta, y se puede cobrar una parte en efectivo y otra con tarjeta o transferencia.
- **Control de caja:** apertura con el efectivo inicial, retiros e ingresos, y cierre que muestra si sobra o falta plata.
- **Compras y ganancia:** lo que llega del proveedor suma stock y actualiza el costo. La ganancia la ve solo el dueño.
- **Variantes:** talles y colores agrupados en un solo producto, y aumentos de precio por porcentaje.
- **Stock por sucursal,** con alertas de stock mínimo.
- **Cambios y devoluciones** por número de ticket, con plazo configurable y cálculo de diferencias. En un cambio no se puede "regalar" una promo.
- **Promociones** por fechas: porcentaje, 2x1, 3x2 y segunda unidad, aplicadas automáticamente en caja.
- **Facturación electrónica con ARCA:** facturas A, B y C y notas de crédito con CAE y el QR obligatorio. No duplica comprobantes aunque se corte la conexión con ARCA.
- **Reportes:** ventas por día, semana y mes, stock y exportación a Excel y PDF.
- **Usuarios con roles** (dueño y empleado), auditoría de cada acción sensible y modo claro y oscuro.
- **Aplicación instalable (PWA)** en computadoras, tablets y celulares.

**Adaptado a cada rubro**

Al dar de alta un negocio se elige su rubro, y el sistema se adapta. Una tienda de ropa habla de *prendas*, con talle y color. Una librería habla de *artículos*, con autor y editorial. Electrónica usa marca y modelo. Cambian los textos, los campos de los productos, las categorías iniciales y los íconos.

**Panel del administrador de la plataforma**
- Alta de negocios con su logo, su color y sus módulos contratados.
- **Módulos a medida:** funciones desarrolladas para un cliente puntual que se activan solo en su negocio.
- Cobro del abono mensual: registro de pagos, aviso de vencimiento, días de gracia y modo de solo lectura si no paga.
- Estadísticas del negocio: cobrado por mes, ventas de todas las tiendas, módulos más contratados y clientes que dejaron de usar el sistema.

## Arquitectura

```mermaid
flowchart LR
  subgraph Navegador
    W[React 19 + Vite<br/>PWA]
  end
  subgraph Servidor
    A[API Fastify<br/>TypeScript]
    S[(PostgreSQL 17<br/>Row Level Security)]
  end
  ARCA[ARCA<br/>WSAA + WSFEv1]
  W -- HTTPS · cookie de sesión --> A
  A -- rol sin privilegios<br/>+ tienda del pedido --> S
  A -- certificado X.509<br/>firma CMS --> ARCA
```

## Decisiones técnicas que destaco

- **Aislamiento entre negocios en la base de datos, no solo en el código.**
  - Todas las tablas llevan `tienda_id` y una política de *Row Level Security*.
  - La API se conecta con un rol sin privilegios y, en cada pedido, fija la tienda del usuario (con `AsyncLocalStorage`).
  - Aunque una consulta olvide el filtro, Postgres no devuelve datos de otro negocio.
  - Las claves foráneas incluyen la tienda, así una venta no puede apuntar al producto de otro negocio aunque se fuerce el id.
  - Un test intenta leer y modificar datos ajenos y verifica que falle. Comprobé que ese test falla si se desactiva la protección.
- **Seguridad:**
  - sesiones del lado del servidor (en la base solo se guarda el hash del token), revocables al instante;
  - bloqueo por intentos fallidos por IP y por email;
  - protección CSRF, política de seguridad de contenido (CSP) y contraseñas con bcrypt;
  - doble factor (TOTP, RFC 6238) para el administrador, implementado sin librerías externas.
- **Facturación sin duplicados:** antes de pedir el CAE se guarda el comprobante como "pendiente". Si ARCA autoriza pero la respuesta no llega, el reintento consulta ese número en lugar de emitir otra factura.
- **Una sola definición por entidad:** cada entidad (campos, validación con zod y permisos) se declara una vez y la usan la API y la interfaz. Agregar un ABM es agregar un objeto.
- **Dinero en centavos enteros** y numeración de tickets correlativa por negocio, sin huecos aunque dos cajas vendan a la vez.

## Calidad

- **64 tests automáticos de la API** (`node:test`):
  - funcionamiento: ventas, cambios, promociones y facturación con un ARCA simulado;
  - ataques: inyección SQL, CSRF, robo de sesión, escalada de permisos y contaminación de prototipos;
  - aislamiento entre negocios, cobros y panel del administrador.
- **Prueba de una venta completa en el navegador:** abre la caja, escanea, cobra con dos medios de pago y cierra.
- **GitHub Actions** corre todas las pruebas en cada cambio.
- **19 migraciones SQL versionadas.**

## Tecnologías

| Capa | Tecnologías |
|---|---|
| Interfaz | React 19, TypeScript, Vite, Tailwind CSS v4, TanStack Query, React Router, PWA |
| API | Node.js, Fastify, TypeScript, zod, bcrypt |
| Base de datos | PostgreSQL 17 con Row Level Security, SQL directo con `pg` |
| Integraciones | ARCA (WSAA + WSFEv1) con node-forge, códigos QR, PDF (jsPDF) y Excel |
| Calidad | node:test, GitHub Actions |
| Infraestructura | Docker, Portainer, Caddy (HTTPS) |

## Autor

**Fabricio Comparetto** · [github.com/FabricioComparetto](https://github.com/FabricioComparetto)

Desarrollador full-stack (TypeScript, React, Node.js, PostgreSQL).
