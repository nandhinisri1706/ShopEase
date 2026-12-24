# ShopEase: Development Plan

Planning only, no application code. Based on the six wireframes and README, 24 December 2026.

## Overview

ShopEase is a responsive React store with mock data, simulated sign-in and simulated payment. The wireframes show layout but no text, so **labels and field names are proposed**. Confirm these:

- Header links are Home, Shop and Bag.
- Header icons open Sign in and the bag (with a count).
- Guests can check out without signing in. Prices are in ₹.
- Order confirmation and 404 pages are added, though not wireframed.

## Pages and features

| Page | Route | Purpose | Main features |
|---|---|---|---|
| Storefront | / | Introduce the store | Hero with Shop button, 4 category tiles, 4 featured products, footer |
| Shop | /shop | Browse the catalogue | Title band, 5 category checkboxes, result count, sort, product grid |
| Product detail | /product/:id | Decide and add to bag | Breadcrumb, image with 3 thumbnails, price, description, options, quantity, Add to bag, accordion, 3 related |
| Shopping bag | /bag | Review the order | Item rows, quantity, remove (add this), summary, Checkout, Continue shopping, empty state |
| Checkout | /checkout | Collect details | Contact, shipping and payment sections, Place order, summary |
| Sign in | /signin | Identify the user | Email, password, Sign in, Google, help and privacy icons |
| Confirmation | /order-confirmed | Confirm the order | Order number, summary, Continue shopping |

## Reusable components

| Group | Components |
|---|---|
| Layout | Header, Footer, MainLayout, AuthLayout, PageBanner, Container |
| UI basics | Button, Input, Checkbox, Select, QuantityStepper, Accordion, Breadcrumb |
| Product | ProductCard, ProductGrid, CategoryTile, FilterSidebar, ImageGallery, OptionPicker |
| Order | BagItem, OrderSummary |
| Feedback | FieldError, EmptyState, Loader, Toast |

## Navigation and user flow

**Storefront → Shop → Product detail → Bag → Checkout → Confirmation**

- Category tiles open Shop with that filter; product cards open their detail page.
- Add to bag stays on the page, updates the count and shows a toast.
- Checkout with an empty bag redirects to the bag.
- Sign in returns the user to the previous page.
- Unknown routes or product IDs show the 404 page.

## Functional requirements

- Multiple category filters; sort by price (both directions) and newest; choices kept in the URL.
- Different options of a product are separate bag lines. Quantity is 1 to stock, maximum 10.
- Bag persists in localStorage and clears after a successful order.
- One shared function calculates subtotal, shipping, tax and total.
- Works on mobile, tablet and desktop; filters become a drawer on mobile.

## Form validations

Validate on blur and submit, show the message under the field, and focus the first invalid field.

| Field | Rule |
|---|---|
| Email (sign in, checkout) | Required, valid format; prefilled at checkout if signed in |
| Password | Required, at least 8 characters |
| Product option | Selected before Add to bag |
| First and last name | Required after trimming |
| Address | Required, at least 10 characters |
| City, State | Required; State as a dropdown |
| PIN code | 6 digits, not starting with 0 |
| Phone | 10-digit Indian mobile starting 6 to 9 |
| Card number | 16 digits, Luhn check |
| Expiry | MM/YY, not in the past |
| CVV | 3 digits |

Payment is a labelled demo: test numbers only, never store or send card data. A real store would use a provider such as Razorpay or Stripe. Add Sign up and Forgot password only if real accounts are in scope.

## Folder structure

```
ShopEase/
  wireframes/
  public/images/
  src/
    assets/
    components/   layout/ ui/ product/ order/
    pages/        one file per route
    context/      CartContext, AuthContext
    hooks/
    services/     product, auth, order (mock)
    data/         products.json, categories.json
    utils/        validators, price calculations
    styles/
    routes/
    App.jsx
    main.jsx
  tests/
  package.json
  README.md
```

## Technologies

| Need | Choice |
|---|---|
| Framework, build | React with Vite, JavaScript |
| Routing, state | React Router; Context with useReducer |
| Styling, icons | CSS Modules and variables; Lucide React |
| Forms | React Hook Form |
| Data | Local JSON behind a service layer; no backend |
| Sign-in | Mock first; Firebase Authentication later |
| Testing | Vitest, React Testing Library |
| Tooling, hosting | Node.js LTS, npm, ESLint, Prettier, Git; Vercel or Netlify |

## Development and testing order

| Step | Build | Done when |
|---|---|---|
| 1 | Setup, folders, linting, style variables | App runs with npm run dev |
| 2 | Mock data and services | Products have images, price, category, options, stock |
| 3 | Layouts, header, footer, routes, 404 | All routes reachable |
| 4 | UI basics and ProductCard | Work by keyboard and on mobile |
| 5 | Storefront | Tiles and cards link correctly |
| 6 | Shop, filters, sorting | Tests pass; URL restores the view |
| 7 | Product detail | Gallery, options, quantity work |
| 8 | Cart context and bag | Add, update, remove, persistence tested |
| 9 | Checkout and confirmation | Every validation rule tested |
| 10 | Sign in | Mock login and redirect work |
| 11 | Responsive and accessibility pass | Checked at 360, 768, 1280 px |
| 12 | End-to-end check and deploy | Buying path works on the live link |

**Final checklist**

- Buy one and several items with different options.
- Refresh on every page.
- Submit forms empty and with wrong values.
- Open checkout with an empty bag and visit a bad product ID.
- Complete the whole path with keyboard only.
