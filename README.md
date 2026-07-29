# Global Mart

**Marketplace global multi-divisa** con custodia Escrow, autenticación 2FA y sistema completo de compradores y vendedores.

Proyecto serio de e-commerce orientado a compras y ventas internacionales seguras.

---

## 🎨 Diseño UI (Figma)

**Todas las pantallas (49+):**  
👉 [https://www.figma.com/design/VppiFRqTC6TpEvD4XtqWEO](https://www.figma.com/design/VppiFRqTC6TpEvD4XtqWEO)

### Pantallas incluidas
- Onboarding & Splash
- Login / Registro / Recuperar contraseña
- Home (Feed de productos verificados)
- Product Detail
- Carrito + Checkout + Éxito de pago
- Wishlist
- Mis Pedidos + Seguimiento + Cancelación + Reembolso
- Chat en tiempo real
- Seller Hub + Analíticas + Verificación de vendedor
- Perfil de Usuario + Perfil de Vendedor
- Filtros y Búsqueda
- Notificaciones
- Seguridad (2FA, Escrow, dispositivos)
- Settings, Idioma/Moneda, Métodos de pago, Direcciones
- Empty states, Error screens, Loading, 404, Mantenimiento
- Centro de Ayuda, Términos, Eliminar cuenta, Invitar amigos, etc.

---

## 🚀 Características principales

| Área | Funcionalidad |
|------|---------------|
| **Compras** | Catálogo, filtros, carrito, checkout multi-método |
| **Seguridad** | Escrow, 2FA, verificación de vendedores |
| **Vendedores** | Seller Hub, pedidos, inventario, analíticas |
| **Comunicación** | Chat en tiempo real |
| **Multi-divisa** | EUR, USD, GBP, BRL (extensible) |
| **Internacional** | Envíos globales con custodia |

---

## 🛠️ Stack recomendado (MVP)

- **Mobile**: Flutter (o React Native)
- **Backend**: Supabase o Firebase
- **Pagos**: Stripe + Mercado Pago
- **Auth**: Firebase Auth / Supabase Auth + 2FA
- **Base de datos local**: Room / Hive (offline-first)
- **Web Admin**: Next.js (Vercel)

---

## 📌 Estado actual

- [x] Diseño UI completo en Figma (49+ pantallas)
- [ ] Estructura de código base
- [ ] Backend y autenticación
- [ ] Integración de pagos y Escrow
- [ ] MVP funcional

---

**Global Mart** — Compra y vende en todo el mundo con seguridad.
## 🎯 MVP – Primera versión (lo que se construye primero)

El objetivo del MVP es lanzar una versión **usable y con valor real** lo más rápido posible.

### Flujo principal

**Comprador:**
Splash → Onboarding → Login → Home → Detalle de Producto → Carrito → Checkout → Éxito de Pago → Mis Pedidos

**Vendedor:**
Login → Publicar Producto → Mis Productos → Pedidos recibidos → Chat

---

### Pantallas del MVP (16)

| # | Pantalla | Usuario |
|---|----------|---------|
| 1 | Splash | Todos |
| 2 | Onboarding | Nuevos |
| 3 | Login / Registro | Todos |
| 4 | Home (lista de productos) | Comprador |
| 5 | Detalle de Producto | Comprador |
| 6 | Carrito | Comprador |
| 7 | Checkout / Pago | Comprador |
| 8 | Éxito de Pago | Comprador |
| 9 | Mis Pedidos | Comprador |
| 10 | Seguimiento de Pedido | Comprador |
| 11 | Publicar Producto | Vendedor |
| 12 | Mis Productos | Vendedor |
| 13 | Pedidos del Vendedor | Vendedor |
| 14 | Chat básico | Ambos |
| 15 | Perfil de Usuario | Todos |
| 16 | Empty States | Todos |

---

### Lo que NO entra en el MVP (se deja para después)

- Wishlist
- Filtros avanzados
- Notificaciones push
- Seller Hub completo + Analíticas
- Verificación avanzada de vendedores
- 2FA
- Multi-divisa avanzada
- Invitar amigos
- Centro de ayuda completo

---

### Stack del MVP

- **Mobile:** Flutter
- **Backend:** Supabase
- **Pagos:** Stripe / Mercado Pago
- **Auth:** Supabase Auth
- **Chat:** Supabase Realtime

---

### Estado actual

- [x] Diseño UI completo (Figma)
- [x] MVP definido
- [x] Estructura de base de datos
- [ ] Código base
- [ ] Auth funcional
- [ ] Publicar y comprar productos
- [ ] Pagos + Escrow básico
