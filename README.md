# Ridgewell Hardscaping 🧱

> A premium, modern, and highly interactive Next.js static showcase page for **Ridgewell Hardscaping**, fully prepared for Cloudflare Pages with static HTML export configurations.

---

## 🔗 Live Links & Repository

*   **Live Deployment URL:** [https://ridgewell.pages.dev](https://ridgewell.pages.dev)
*   **GitHub Repository:** [https://github.com/V1b3Harshal/ridgewell-hardscaping-landing-page](https://github.com/V1b3Harshal/ridgewell-hardscaping-landing-page)

---

## 🎯 Project Overview & Creative Focus

This landing page showcases premium stonework and masonry. Built with a high-end editorial grid and smooth animations, it converts visitors into clients with interactive project showcases and booking triggers.

### Key Visual & UX Design Decisions:
*   **Next-Gen Masonry Gallery:** Dynamic layout structures presenting high-definition project highlights cleanly across all screen sizes.
*   **Buttery Smooth Animation Entries:** Utilizing modern React animation engines to reveal sections gracefully on scroll.
*   **Modern Interactive Booking Flow:** A highly polished consultation request block with responsive forms and custom glows.
*   **Full Search Engine Optimization (SEO):** Native Next.js metadata rules, descriptive alt text elements, and canonical references.

---

## 🛠️ Technology Stack & Optimization

*   **Core Framework:** [Next.js 16 (App Router)](https://nextjs.org)
*   **Language:** [TypeScript 5](https://www.typescriptlang.org)
*   **Styling:** [Tailwind CSS v4](https://tailwindcss.com) (Utility-first styling with theme variables)
*   **Animation:** [Motion (formerly Framer Motion) v12](https://motion.dev) (Fluid gestures and entrance reveals)
*   **Icons:** [Lucide React](https://lucide.dev)
*   **Deployment Setup:** Fully ready for Cloudflare Pages with static export:
    *   `next.config.ts`: Configured with `output: "export"` and `images: { unoptimized: true }` to compile all routes into static HTML assets.
    *   `wrangler.toml`: Pointed to serve from the Next.js build output directory `./out`.

---

## ⚙️ How to Run & Build

### Local Development
1. Install dependencies:
   ```bash
   bun install # or npm install
   ```
2. Run development server:
   ```bash
   bun dev # or npm run dev
   ```

### Compile for Production
Generates optimized static HTML/CSS/JS in the `/out` directory:
```bash
bun run build # or npm run build
```

---

## ☁️ Cloudflare Pages Deploy Configuration

*   **Framework preset:** `Next.js (Static HTML Export)`
*   **Build command:** `bun run build` *(or `npm run build`)*
*   **Build output directory:** `out`
