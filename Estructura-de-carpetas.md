miranda-gourmet-food/
<br/>├─ api/                          # Serverless (Stripe) — fuera de src para deploy fácil
<br/>│  └─ checkout/
<br/>│     └─ create-session.ts
<br/>│
<br/>├─ public/
<br/>│  ├─ favicon.ico
<br/>│  └─ assets/                    # imágenes estáticas públicas (si aplica)
<br/>│
<br/>├─ src/
<br/>│  ├─ app/                       # Composición de la app
<br/>│  │  ├─ providers/
<br/>│  │  │  └─ CartProvider.tsx
<br/>│  │  ├─ router/
<br/>│  │  │  ├─ AppRouter.tsx
<br/>│  │  │  └─ routes.ts
<br/>│  │  ├─ layout/
<br/>│  │  │  ├─ AppLayout.tsx
<br/>│  │  │  ├─ Navbar.tsx
<br/>│  │  │  └─ Footer.tsx
<br/>│  │  ├─ config/
<br/>│  │  │  └─ env.ts              # lectura/validación de env vars públicas
<br/>│  │  └─ main.tsx               # entrypoint
<br/>│  │
<br/>│  ├─ features/                  # Dominios
<br/>│  │  ├─ products/
<br/>│  │  │  ├─ pages/
<br/>│  │  │  │  ├─ CatalogPage.tsx
<br/>│  │  │  │  └─ ProductDetailPage.tsx
<br/>│  │  │  ├─ components/
<br/>│  │  │  │  ├─ ProductCard.tsx
<br/>│  │  │  │  └─ ProductGrid.tsx
<br/>│  │  │  ├─ data/
<br/>│  │  │  │  └─ products.mock.ts  # catálogo inicial (luego se reemplaza por API/CMS)
<br/>│  │  │  ├─ services/
<br/>│  │  │  │  └─ products.service.ts
<br/>│  │  │  ├─ types/
<br/>│  │  │  │  └─ product.types.ts
<br/>│  │  │  └─ index.ts
<br/>│  │  │
<br/>│  │  ├─ cart/
<br/>│  │  │  ├─ pages/
<br/>│  │  │  │  └─ CartPage.tsx
<br/>│  │  │  ├─ components/
<br/>│  │  │  │  ├─ CartItemRow.tsx
<br/>│  │  │  │  └─ CartSummary.tsx
<br/>│  │  │  ├─ state/
<br/>│  │  │  │  ├─ cart.reducer.ts
<br/>│  │  │  │  ├─ cart.actions.ts
<br/>│  │  │  │  ├─ cart.selectors.ts
<br/>│  │  │  │  └─ cart.storage.ts    # localStorage (hydrate/persist)
<br/>│  │  │  ├─ hooks/
<br/>│  │  │  │  └─ useCart.ts
<br/>│  │  │  ├─ types/
<br/>│  │  │  │  └─ cart.types.ts
<br/>│  │  │  └─ index.ts
<br/>│  │  │
<br/>│  │  ├─ checkout/
<br/>│  │  │  ├─ pages/
<br/>│  │  │  │  ├─ CheckoutSuccessPage.tsx
<br/>│  │  │  │  └─ CheckoutCancelPage.tsx
<br/>│  │  │  ├─ services/
<br/>│  │  │  │  ├─ checkout.api.ts     # llama a /api/checkout/create-session
<br/>│  │  │  │  └─ checkout.mapper.ts  # cart -> payload serverless
<br/>│  │  │  ├─ types/
<br/>│  │  │  │  └─ checkout.types.ts
<br/>│  │  │  └─ index.ts
<br/>│  │  │
<br/>│  │  └─ orders/                 # (fase posterior) historial/estado
<br/>│  │     ├─ types/
<br/>│  │     └─ index.ts
<br/>│  │
<br/>│  ├─ shared/                    # Reutilizables cross-feature (sin lógica de negocio)
<br/>│  │  ├─ components/
<br/>│  │  │  ├─ LoadingState.tsx
<br/>│  │  │  ├─ EmptyState.tsx
<br/>│  │  │  └─ ErrorState.tsx
<br/>│  │  ├─ utils/
<br/>│  │  │  ├─ money.ts             # formatCurrency, cents helpers
<br/>│  │  │  └─ assert.ts            # invariant helpers
<br/>│  │  ├─ types/
<br/>│  │  │  └─ common.types.ts
<br/>│  │  └─ constants/
<br/>│  │     └─ paths.ts             # rutas "fuertes" (evita strings sueltos)
<br/>│  │
<br/>│  ├─ styles/
<br/>│  │  ├─ bootstrap-overrides.scss
<br/>│  │  └─ global.scss
<br/>│  │
<br/>│  └─ vite-env.d.ts
<br/>│
<br/>├─ .env.example
<br/>├─ package.json
<br/>├─ tsconfig.json
<br/>├─ vite.config.ts
<br/>└─ README.md