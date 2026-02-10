# Frontend Interview Questions for Freshers (Project-Based)

This document contains a curated list of frontend interview questions tailored for a fresher intern role, based on the technologies and patterns used in the **NewsFolio** project (Next.js, React, Tailwind CSS, etc.).

## 1. JavaScript & React Core Concepts

### Q1: Explain the `useEffect` hook. Why is the dependency array important?
**Answer:**
`useEffect` is a React Hook that lets you synchronize a component with an external system. It is commonly used for side effects like data fetching, subscriptions, or manually changing the DOM.
- **Dependency Array (`[]`):** It tells React when to re-run the effect.
  - If empty `[]`: The effect runs only once after the initial render (like `componentDidMount`).
  - If omitted: The effect runs after every render.
  - If it contains values `[prop, state]`: The effect runs only when any of those values change.
- **Example in Project:** In `app/page.js`, `useEffect` is used to fetch news articles when the `page` number changes.

### Q2: What is "Prop Drilling" and how can we avoid it?
**Answer:**
Prop Drilling is the process of passing data from a parent component down to a deeply nested child component through intermediate components that don't need the data themselves.
- **Solution:** We can use the **Context API** or state management libraries (like Redux, Zustand) to avoid prop drilling.
- **Example in Project:** `app/providers.js` uses `SessionProvider` (NextAuth), `SearchProvider`, and `ThemeProvider` to make authentication, search state, and theme data available globally without passing props manually through every component.

### Q3: What is the difference between `useState` and a normal variable?
**Answer:**
- **Normal Variable:** When a normal variable changes, it does not trigger a re-render of the component. The UI will not update to reflect the new value.
- **`useState`:** Updating a state variable triggers a re-render, ensuring the UI stays in sync with the data. It preserves the value between renders.

### Q4: How do you handle conditional rendering in React?
**Answer:**
Common ways include:
- **Ternary Operator:** `condition ? <ComponentA /> : <ComponentB />`
- **Logical AND (`&&`):** `condition && <ComponentA />` (renders ComponentA if condition is true, otherwise nothing).
- **If-Else Statements:** Used outside of JSX to return different components.
- **Example in Project:** In `app/page.js`, the loading spinner is conditionally rendered: `{loading ? <SkeletonCard /> : <NewsGrid />}`.

---

## 2. Next.js Specifics (App Router)

### Q5: What is the difference between Server Components and Client Components in Next.js?
**Answer:**
- **Server Components (Default in App Router):** Render on the server. They have direct access to backend resources (database, filesystem) and reduce the bundle size sent to the client. They cannot use hooks like `useState` or `useEffect`.
- **Client Components:** Render on the client (browser). They are interactive and can use hooks (`useState`, `useEffect`, event listeners). Marked with `"use client"` at the top of the file.
- **Example in Project:** `app/page.js` is a Client Component (`"use client"`) because it uses `useState` and `useEffect` for client-side data fetching and interactivity.

### Q6: How does Routing work in the Next.js App Router?
**Answer:**
Next.js uses a file-system based router.
- **Folders** define routes. A route is a single path of nested folders, following the file-system hierarchy from the root folder down to a final leaf folder that includes a `page.js` file.
- **`page.js`:** The UI for a route.
- **`layout.js`:** Shared UI for a segment and its children (e.g., navigation, footer).
- **Dynamic Routes:** Created by wrapping a folder name in square brackets, e.g., `[id]`.
- **Example in Project:** The `app/feed` folder corresponds to the `/feed` route.

### Q7: What is Middleware in Next.js?
**Answer:**
Middleware allows you to run code before a request is completed. You can modify the response by rewriting, redirecting, modifying the request or response headers, or responding directly.
- **Example in Project:** `middleware.js` (root) checks the `origin` and `referer` headers to protect API routes (`/api/*`) from unauthorized access (CORS protection). It also uses `matcher` to specify which paths the middleware applies to.

### Q8: How do you handle SEO (Search Engine Optimization) in Next.js?
**Answer:**
Next.js provides a Metadata API to define application metadata (e.g., `title`, `description`) in `layout.js` or `page.js`.
- **Static Metadata:** Export a `metadata` object.
- **Dynamic Metadata:** Export a `generateMetadata` function.
- **Example in Project:** `app/layout.js` exports a `metadata` object with `title: "NewsFolio"` and `description`.

---

## 3. Styling & CSS (Tailwind CSS)

### Q9: What are the benefits of using Tailwind CSS over traditional CSS or CSS Modules?
**Answer:**
- **Utility-First:** Write styles directly in your HTML (JSX) using predefined utility classes.
- **Speed:** Faster development as you don't need to switch between CSS and JS files or invent class names.
- **Consistency:** Uses a design system (config file) ensuring consistent spacing, colors, and typography.
- **Small Bundle Size:** Purges unused CSS in production.
- **Example in Project:** `className="text-3xl font-bold text-center p-4"` applies font size, weight, alignment, and padding without writing custom CSS.

### Q10: How do you merge Tailwind classes conditionally or dynamically?
**Answer:**
Libraries like `clsx` and `tailwind-merge` (often combined into a `cn` utility in shadcn/ui projects) are used.
- `clsx`: Constructs `className` strings conditionally.
- `tailwind-merge`: intelligently merges conflicting Tailwind classes (e.g., `p-4` and `p-6`).
- **Example in Project:** Used in `lib/utils.js` (common pattern in shadcn/ui) to allow components to accept `className` props that override default styles.

---

## 4. General Web & Performance

### Q11: What is the difference between `localStorage`, `sessionStorage`, and `cookies`?
**Answer:**
- **`localStorage`:** Stores data with no expiration date. Data persists even after the browser is closed and reopened. (Capacity: ~5-10MB).
- **`sessionStorage`:** Stores data for one session. Data is lost when the browser tab is closed. (Capacity: ~5MB).
- **Cookies:** Primarily for server-side reading (sent with every HTTP request). Can have expiration dates. Used for authentication tokens. (Capacity: ~4KB).

### Q12: How do you optimize images in a Next.js application?
**Answer:**
Use the `next/image` component (`<Image />`).
- **Automatic Optimization:** Resizes, optimizes, and serves images in modern formats (like WebP) based on the device.
- **Lazy Loading:** Images are loaded only when they enter the viewport.
- **Blur Placeholders:** Can show a blur placeholder while the image loads.
- **Layout Stability:** Prevents Cumulative Layout Shift (CLS) by requiring width/height or `fill` prop.

### Q13: What is "Debouncing" and when would you use it?
**Answer:**
Debouncing is a programming practice used to ensure that time-consuming tasks do not fire so often. It limits the rate at which a function can fire.
- **Use Case:** A search bar input. Instead of firing an API request on every keystroke, wait until the user has stopped typing for a certain delay (e.g., 300ms) before making the request.
- **Relevance:** The project has a search feature (`SearchProvider`). Implementing debounce on the search input would improve performance.

---

## 5. Advanced Next.js & Project Patterns

### Q14: How do API Routes work in the App Router (Route Handlers)?
**Answer:**
In the App Router, API endpoints are defined in `route.js` files inside the `app` directory.
- **Methods:** You export async functions named after HTTP verbs: `GET`, `POST`, `PUT`, `DELETE`, etc.
- **Response:** You return a `NextResponse` object (standard Web Response API).
- **Accessing Data:**
    - `req.json()`: To read the JSON body (for POST/PUT).
    - `req.nextUrl.searchParams` or `new URL(req.url).searchParams`: To read query parameters.
- **Example in Project:** `app/api/news/route.js` exports a `GET` function that reads `search`, `page`, and `limit` from query parameters, connects to the database, and returns a JSON response.

### Q15: What is the difference between fetching data in `useEffect` (Client) vs Server Components?
**Answer:**
- **Client-Side Fetching (`useEffect`):** The page loads first (showing a loading state), then the browser fetches data from an API. Good for SEO-unimportant, highly interactive, or user-specific data behind a login.
    - *Pros:* Immediate initial paint, user-specific caching.
    - *Cons:* "Layout shift" or loading spinners, slower Time to Interactive, requires an API route.
    - *Project Usage:* `app/feed/page.js` uses this pattern (`useEffect` -> `fetch('/api/feed')`) because the feed is personalized to the logged-in user.
- **Server-Side Fetching (RSC):** The server fetches data *before* sending HTML to the browser.
    - *Pros:* Better SEO, faster First Contentful Paint (FCP), no client-side waterfalls, direct DB access (no API route needed).
    - *Cons:* Page transition might feel slower if data is slow (unless streaming is used).

### Q16: What are Dynamic Routes and "Catch-all" Segments?
**Answer:**
- **Dynamic Routes (`[slug]`):** Match a specific segment. E.g., `app/blog/[slug]/page.js` matches `/blog/hello-world`.
- **Catch-all Segments (`[...slug]`):** Match one or more segments. E.g., `app/shop/[...slug]/page.js` matches `/shop/clothes`, `/shop/clothes/tops`, etc.
- **Optional Catch-all (`[[...slug]]`):** Also matches the base route (without the parameter).
- **Example in Project:** `app/api/auth/[...nextauth]/route.js` uses a catch-all route to handle all NextAuth.js authentication endpoints (signin, signout, callback, etc.) under `/api/auth/`.

### Q17: How is Authentication state managed in the client?
**Answer:**
The project uses `NextAuth.js`.
- **`SessionProvider`:** Wraps the app in `app/providers.js` to provide session context.
- **`useSession` Hook:** Used in client components to access the logged-in user's data (`data.user`) and authentication status (`status`: "loading", "authenticated", "unauthenticated").
- **Example in Project:** In `app/subscribe/page.js`, the component checks `status === "authenticated"` before fetching user-specific subscriptions.

### Q18: How are Custom Fonts optimized in Next.js?
**Answer:**
Next.js uses `next/font` to automatically optimize fonts (including custom fonts and Google Fonts) and remove external network requests for improved privacy and performance.
- **Self-hosted Fonts:** `localFont` is used to load font files stored locally.
- **Variable Fonts:** Allow using a single file for multiple weights/styles.
- **Example in Project:** `app/layout.js` uses `localFont` to load `GeistVF.woff` and `GeistMonoVF.woff`, injecting them as CSS variables (`--font-geist-sans`) into the `<body>`.
