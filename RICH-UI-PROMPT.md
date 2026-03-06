# Rich UI Generation Prompt for ShopHub

Use the prompt below with an AI (Cursor, ChatGPT, Claude, etc.) or a designer to upgrade the ShopHub frontend to a **rich, polished UI** while keeping all existing functionality intact.

---

## Copy-paste prompt

```
I have an Angular 19 e-commerce app called **ShopHub**. All functionality works (auth, products, cart, checkout, orders, seller dashboard, admin). I need a **rich, modern UI** upgrade without changing behavior or breaking existing logic.

## Tech stack
- **Framework:** Angular 19 (standalone components)
- **UI library:** PrimeNG 19 + PrimeIcons (already in package.json)
- **Styles:** SCSS per component + global `src/styles.css` (CSS variables)
- **Routing:** Angular Router; no state management library

## Design system (current – you may refine)
- **CSS variables** in `:root`: --primary-color (#2563eb), --primary-dark, --primary-light, --secondary-color (#10b981), --text-primary, --text-secondary, --text-light, --bg-primary, --bg-secondary, --border-color, --error
- **Brand:** ShopHub (e-commerce); currently blue/green gradient accents, white/light gray backgrounds
- Prefer **refining** this system (e.g. spacing scale, typography scale, shadows, radii) rather than replacing it, so the app stays consistent

## Pages & components to upgrade (HTML + SCSS only; keep TS logic as-is)

1. **Shell**
   - **app.component:** Navbar (logo, nav links by role: Shop, My Orders, My Products, Admin, Dashboard), cart icon with badge, user menu (avatar, email, role badges, logout), Login/Sign Up when guest. Footer with sections (ShopHub, Quick Links, Support). Make it feel premium: clear hierarchy, subtle shadows, smooth hover states, optional glass/blur on scroll.

2. **Auth**
   - **login:** Centered card with email/password, validation errors, “Logging in...” state, OR divider, “Continue with Google” button, links to Register and Forgot Password. Rich form UI: floating labels or clear focus states, nice buttons, optional subtle background pattern or gradient.
   - **register:** Same level of polish; form fields, role selector if any, terms checkbox, link to Login.
   - **forgot-password / reset-password:** Clean, minimal forms with clear CTAs and success/error states.
   - **google-callback:** Simple loading/success state.

3. **Products**
   - **product-list:** Header with title and search (input + button). Grid of **product cards**: image (with placeholder fallback), name, short description, category, status badge, price, stock indicator, “Add to Cart” with loading/added states. Add hover effects, consistent card shadows, better typography, optional skeleton loaders.
   - **product-detail:** Hero with image(s), name, description, category, price, stock, quantity selector, Add to Cart. Use clear sections, good spacing, and a polished CTA.

4. **Cart**
   - **cart-page:** Header (“My Cart”, item count, “Continue Shopping”). Empty state: illustration/message + “Start Shopping”. When filled: table/cards of items (image, name, category, stock, price, quantity stepper, subtotal, remove). Order summary sidebar: line items, total, “Free shipping”, “Proceed to Checkout”, “Continue Shopping”. Loading skeleton. Make the summary sticky on scroll if applicable; polish steppers and buttons.

5. **Checkout**
   - **checkout-page:** Back link, title, step indicator (Cart → Review → Confirm). Order review (list of items with image, name, qty, price, subtotal). Delivery info card. Sidebar: price breakdown, total, “Place Order” (with loading spinner), secure badge. **Success state:** full-screen or card with checkmark animation, order ID, item count, total, “View My Orders” and “Continue Shopping”. Keep all existing bindings and logic.

6. **Orders**
   - **order-list:** List/cards of orders with key info (ID, date, status, total). Clear status pills, hover states, link to detail.
   - **order-detail:** Order info, status, line items (image, name, qty, price), totals. Clean, readable layout.

7. **Dashboard**
   - **dashboard.component:** Sidebar (collapsible) with role-based menu (Admin: Categories, Product Approval; Seller: My Products, Add Product; Customer: Products; General: Dashboard, Browse). Main: welcome card, user info (email, roles, ID). Make sidebar and card feel modern (icons, spacing, active state).

8. **Seller**
   - **seller-products:** Page title, “Add Product” button, list/table of products (image, name, category, status, price, stock, actions: Edit/Delete). Rich table or card layout, status badges, primary action prominent.
   - **product-form:** Form for create/edit: name, description, price, stock, category, images, etc. Sectioned layout, clear labels, validation styling, Save/Cancel.

9. **Admin**
   - **admin:** Landing with links to Categories and Product Approval (or tabs).
   - **categories:** List/add/edit categories; clean list and form UI.
   - **product-approval:** List of products pending approval with Approve/Reject (or similar). Table or cards with clear actions and status.

## Requirements
- **Do not change:** Component class names, Angular bindings (ngModel, formControlName, *ngIf, *ngFor, routerLink, click handlers), route paths, or service calls. Only improve HTML structure (e.g. wrappers for styling) and SCSS.
- **Use PrimeNG where it fits:** Buttons, InputText, Card, Table, Dialog, Toast, Skeleton, Tag, etc. Replace plain HTML elements with PrimeNG components only when it improves the UI and keeps behavior the same (e.g. same events and form controls).
- **Responsive:** Mobile-first or at least mobile-friendly (navbar collapse, grid stacking, touch-friendly buttons).
- **Accessibility:** Keep or add focus states, semantic HTML, ARIA where needed.
- **Rich touches:** Consistent spacing (e.g. 4/8/16/24px scale), typography hierarchy, subtle shadows and borders, hover/focus transitions, loading and empty states that look intentional. Optional: very subtle motion (e.g. fade-in, button feedback) with Angular animations or CSS.
- **Assets:** Images use product.images[0] or placeholder `/assets/placeholder.png`; keep that. No new asset URLs unless you add a single logo SVG or similar.

Apply the design system consistently across all listed components. Output the updated HTML and SCSS (and any global CSS variable changes in styles.css) so I can drop them into the project. Keep the same file names and component selectors.
```

---

## Optional: one-screen-at-a-time prompt

If you prefer to upgrade **one page at a time**, use this shorter prompt and replace `[PAGE_NAME]` and `[BRIEF_DESCRIPTION]`:

```
Upgrade only the [PAGE_NAME] screen of my Angular 19 ShopHub app to a rich UI. Do not change any TypeScript or behavior—only the template (HTML) and styles (SCSS). [BRIEF_DESCRIPTION]. Use PrimeNG 19 where it fits. Keep existing CSS variables (--primary-color, --secondary-color, etc.) and improve spacing, typography, shadows, and hover/focus states. Keep all bindings (ngModel, formControlName, *ngIf, *ngFor, routerLink, (click)) unchanged.
```

**Examples:**
- `[PAGE_NAME]` = "product list" | `[BRIEF_DESCRIPTION]` = "Grid of product cards with search header; each card has image, name, description, category, price, stock, Add to Cart with loading/added state."
- `[PAGE_NAME]` = "checkout" | `[BRIEF_DESCRIPTION]` = "Order review list, price breakdown sidebar, Place Order button; success state with order ID and two CTAs."
- `[PAGE_NAME]` = "login" | `[BRIEF_DESCRIPTION]` = "Centered card with email/password form, validation errors, Google button, links to register and forgot password."

---

## File reference (for the AI or you)

| Area        | Component path (template + styles) |
|------------|------------------------------------|
| Shell      | `app.component.html` / `app.component.scss` |
| Auth       | `auth/login`, `auth/register`, `auth/forgot-password`, `auth/reset-password`, `auth/google-callback` |
| Products   | `products/product-list`, `products/product-detail` |
| Cart       | `cart/cart-page` |
| Checkout   | `checkout/checkout-page` |
| Orders     | `orders/order-list`, `orders/order-detail` |
| Dashboard  | `dashboard/dashboard` |
| Seller     | `seller/seller-products`, `seller/product-form` |
| Admin      | `admin/admin`, `admin/categories`, `admin/product-approval` |
| Global     | `src/styles.css` (CSS variables and base styles) |

Use this prompt (and optional one-screen prompt) in Cursor or any AI to get concrete HTML/SCSS changes that keep your functionality and give you a rich UI.
