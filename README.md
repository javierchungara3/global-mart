# Global Mart

**Marketplace global multi-divisa** con custodia Escrow, autenticación 2FA y sistema completo de compradores y vendedores.

Proyecto serio de e-commerce orientado a compras y ventas internacionales seguras.

---

## 🎨 Diseño UI (Figma)

**Todas las pantallas (49+):**  
👉 [https://www.figma.com/design/VppiFRqTC6TpEvD4XtqWEO](https://www.figma.com/design/VppiFRqTC6TpEvD4XtqWEO)

---

## 🎯 MVP – Primera versión

### Flujo principal
- **Comprador:** Splash → Onboarding → Login → Home → Detalle → Carrito → Checkout → Éxito → Mis Pedidos
- **Vendedor:** Login → Publicar Producto → Mis Productos → Pedidos → Chat

### Pantallas del MVP (16)
1. Splash  
2. Onboarding  
3. Login / Registro  
4. Home  
5. Detalle de Producto  
6. Carrito  
7. Checkout / Pago  
8. Éxito de Pago  
9. Mis Pedidos  
10. Seguimiento de Pedido  
11. Publicar Producto  
12. Mis Productos  
13. Pedidos del Vendedor  
14. Chat básico  
15. Perfil de Usuario  
16. Empty States  

---

## 🛠️ Stack del MVP

| Capa | Tecnología |
|------|------------|
| App móvil | Flutter |
| Backend | Supabase |
| Auth | Supabase Auth (Email + Google) |
| Base de datos | PostgreSQL (Supabase) |
| Storage | Supabase Storage (`product-images`) |
| Pagos | Stripe / Mercado Pago (próximamente) |

---

## ✅ Estado actual

- [x] Diseño UI completo (Figma)
- [x] Repositorio GitHub
- [x] MVP definido
- [x] Base de datos (tablas + índices + triggers)
- [x] Políticas de seguridad (RLS)
- [x] Auth Email + Google
- [x] Storage de imágenes + políticas
- [x] Usuario de prueba
- [ ] Código Flutter
- [ ] Pantallas de Auth conectadas
- [ ] Flujo de compra completo
- [ ] Escrow básico
- [ ] MVP funcional

---

## 📁 Estructura Flutter (preparada)

VITE_SUPABASE_URL=https://vxkzcewdbsmbwoxbandv.supabase.co
VITE_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6InZ4a3pjZXdkYnNtYndveGJhbmR2Iiwicm9sZSI6ImFub24iLCJpYXQiOjE3ODUzNjE4ODksImV4cCI6MjEwMDkzNzg4OX0.7NkW6BLVg9xcDZK2YxywFV9R1h-88i-6hvCoGCD-oGw
