# 🛒 High-Level Design – Angular E-commerce Frontend

This High-Level Design (HLD) outlines the frontend architecture for a scalable Angular-based e-commerce application. The focus is on structuring the application to support modularity, performance, and ease of maintenance.

---

## 🧱 HLD Overview

### 🔧 Tech Stack

- **Framework**: Angular 17+
- **Routing**: Angular Router
- **State Management**: NgRx (or Angular Signals)
- **UI Library**: Angular Material or TailwindCSS
- **HTTP Layer**: Angular HttpClient (for RESTful APIs)

---

## 🗂️ Folder Structure

Organized using **feature-based modules** for clarity and scalability.

```plaintext
src/
├── app/
│   ├── core/             # Singleton services, guards, interceptors
│   ├── shared/           # Reusable UI components (buttons, loaders)
│   ├── features/
│   │   ├── auth/         # Login, Register pages
│   │   ├── user/         # User dashboard, profile, order history
│   │   ├── admin/        # Admin dashboard, product/order management
│   │   ├── products/     # Product list, details, filters
│   │   ├── cart/         # Cart logic and view
│   │   ├── wishlist/     # Wishlist logic and view
│   │   ├── orders/       # Shared order logic (service, models)
│   │   ├── checkout/     # Address selection, payment, confirmation
│   └── app.component.ts  # Root layout shell
├── assets/               # Static files (images, icons, logos)
└── environments/         # Environment-based config
```

---

## 🌲 Component Tree

The component hierarchy reflects the typical user flow in an e-commerce application.

```plaintext
AppComponent
├── HeaderComponent
│   ├── LogoComponent
│   ├── NavigationLinksComponent
│   ├── CartIconComponent         # Shows cart badge count
│   └── UserMenuComponent         # Profile, Orders, Logout dropdown
├── RouterOutlet
│   ├── HomeComponent
│   ├── ProductListComponent
│   │   └── ProductCardComponent
│   ├── ProductDetailComponent
│   ├── CartComponent
│   │   └── CartItemComponent
│   ├── WishlistComponent
│   ├── CheckoutComponent
│   │   ├── AddressSelectionComponent
│   │   ├── PaymentMethodComponent
│   │   └── OrderSummaryComponent
│   ├── OrderHistoryComponent         # User view
│   ├── AdminProductListComponent     # Admin view (uses same ProductCard)
│   ├── AdminOrderListComponent       # Admin order view
│   ├── LoginComponent
│   └── RegisterComponent
└── FooterComponent
```

---

## 🧩 Feature Modules

Each module encapsulates specific business logic and UI.

| Module       | Description                                                    |
|--------------|----------------------------------------------------------------|
| `auth/`      | User login, register, JWT session management                   |
| `user/`      | User dashboard, profile, address book, order history           |
| `admin/`     | Admin dashboard, product CRUD, order management                |
| `products/`  | Product listing, search, filters, detail pages                 |
| `cart/`      | Add/remove items, cart summary, quantity controls              |
| `wishlist/`  | Save products for later                                        |
| `orders/`    | Shared order logic (models, services, status handling)         |
| `checkout/`  | Checkout flow with address selection, payment, confirmation    |
| `shared/`    | Common UI components, directives, pipes                        |
| `core/`      | App-wide services, route guards, interceptors                  |

---

## 🔄 State Management

Use NgRx for structured, scalable logic, or Angular Signals for lightweight state.

| Slice        | Description                              |
|--------------|------------------------------------------|
| `auth`       | Stores user session, token, roles        |
| `products`   | Products, filters, search metadata       |
| `cart`       | Cart items, totals, item count           |
| `wishlist`   | Wishlist product IDs                     |
| `orders`     | User orders (history), admin orders      |
| `user`       | Profile data, addresses                  |

### With NgRx:
- **Actions**: `AddToCart`, `LoadProducts`, `PlaceOrder`
- **Reducers**: Handle immutable state updates
- **Effects**: API calls (load, create, delete)
- **Selectors**: For cart total, user data, admin views

### With Signals:
- Directly use Angular’s reactive primitives for small or local slices.

---

## 🌐 Routing Structure

```plaintext
/
├── /products
│   └── /:id                   # Product detail
├── /cart
├── /wishlist
├── /checkout
│   ├── /address
│   ├── /payment
│   └── /summary
├── /orders
│   └── /history               # User-specific orders
├── /user
│   ├── /profile
│   ├── /addresses
│   └── /settings
├── /admin
│   ├── /dashboard
│   ├── /products
│   │   ├── /                  # Admin product list
│   │   ├── /new               # Add product
│   │   └── /:id/edit          # Edit product
│   └── /orders
│       ├── /                  # All orders (admin view)
│       └── /:id               # View/edit order
├── /login
├── /register
```

---

## 🔒 Route Guards

- **AuthGuard**: Required for `/checkout`, `/wishlist`, `/user`, `/orders/history`
- **RoleGuard**: Protect `/admin` routes for admin users only

---

## 🎨 UI/UX Guidelines

- Responsive design (CSS Grid/Flex)
- Cart icon badge in header
- User dropdown with "Profile", "Orders", "Logout"
- Checkout as multi-step wizard
- Use toasts/snackbars for feedback
- Skeleton loaders while fetching
- Accessible HTML (ARIA, tab indexes, keyboard nav)

---

## 🛡️ Best Practices

| Area              | Practice                                                                 |
|-------------------|--------------------------------------------------------------------------|
| **Performance**   | Lazy load routes, `OnPush` strategy for components                        |
| **Change Detection** | Prefer `OnPush` for performance gains                                  |
| **Security**      | Avoid unsafe HTML, sanitize user input, use guards                       |
| **Testing**       | Unit (Jasmine), E2E (Cypress), test guards/routes/services/components     |
| **Scalability**   | Feature-based folders, isolated modules, NgRx facades                    |
| **Maintainability**| SRP, DRY, Angular style guide, clean module boundaries                   |
| **Reliability**   | Retry failed calls, show fallback UIs, add error boundaries/logging      |

---

## 🔁 Component Reuse Tips

- **ProductCardComponent**: Used in both user and admin views with an `@Input() mode: 'user' | 'admin'`
- **OrderListComponent**: Used for both user history and admin list, filtered by role
- **ProductFormComponent**: Shared for both add/edit with mode flags
---
