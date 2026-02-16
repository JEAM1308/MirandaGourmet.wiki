# Principios
### 1) App modular por dominio (feature-first) 
Decisión: organizar por dominios de negocio (products, cart, checkout, orders) en vez de por tipo (components/pages).
Porque:
- Escala mejor cuando crece el proyecto.
- Reduce spaghetti imports.
Regla: cada dominio tiene sus routes/pages, components, hooks, types, services, state.

### 2) Capas claras (UI → Domain → Infrastructure)

Decisión: separar responsabilidades para que no tengas lógica de negocio en componentes.
- UI (presentation): componentes + páginas (React).
- Domain (business rules): tipos, lógica de precios, validaciones, mapeos.
- Infrastructure: APIs externas (Stripe), storage (localStorage), serverless endpoints.
Esto permite:
- cambiar Stripe por otro proveedor sin reescribir media app.
- testear lógica sin renderizar React.

### 3) Estado: Context + Reducer para Carrito (y solo para carrito)
Decisión: Context + Reducer + persistencia en localStorage solo para el carrito.
- Es un estado global real (se necesita en Navbar, Product page, Cart page, Checkout).
- Reducer da trazabilidad (acciones claras).
- localStorage da persistencia entre sesiones sin backend.
Regla: nada de "meter todo a context". 
Productos se cargan por queries/servicios (fetch), no por estado global.

### 4) Datos: catálogo desacoplado del backend
Decisión: para la primera versión, el catálogo puede venir de:

- src/features/products/data/*.ts (mock sólido), o
- un JSON/endpoint simple (luego migrar a CMS o DB).

Mientras tanto, Stripe se integra vía:
- Price IDs guardados en Product.
- checkout session desde serverless.
Esto hace al proyecto "production-shaped" sin necesitar un backend completo desde el principio.

### 5) Stripe: Checkout + serverless
Decisión: el frontend nunca habla directo con Stripe secret key.
Solo crea una sesión vía /api/checkout/create-session.

Flujo:
1. Frontend manda cartItems (ids + qty).
2. Serverless valida y traduce a line_items con priceId.
3. Stripe devuelve session.url.
4. Frontend redirige.

***

## Arquitectura base (diagrama mental)

App monta:
> - Router
> - Layout
> - CartProvider

Routes por dominio:
> - /home + catálogo
> - /product/:slug
> - /cart
> - /checkout/success
> - /checkout/cancel

Serverless:
> - POST /api/checkout/create-session
> - (opcional fase 2) POST /api/webhooks/stripe

***
## Convenciones

### Rutas y UI
- React Router con un archivo central de rutas y “pages” por feature.
- Layout con Navbar + Footer + Container.

### Tipado
- type/interface bien definidos (Product, CartItem, OrderDraft).
- price en COP (number) si lo manejas localmente; pero idealmente Stripe manda precios.

### Errores y loading
- componentes ErrorState, EmptyState, LoadingSpinner
- No se dejan pantallas en blanco ni console.log

### Config
- .env solo para public keys (ej: Stripe publishable key).
- Secret keys solo en serverless.

