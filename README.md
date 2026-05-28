# Car_Booking
# 🚗 Velora Drive — Luxury Car Rental & Booking
> *A curated collection of the world's most refined automobiles, reserved on demand and delivered to your door.*
A modern, full-stack luxury car rental web application built with **React 19**, **TanStack Start**, and **Tailwind CSS v4**. Features a cinematic dark-mode UI, real-time filtering, animated interactions, and a complete booking flow.
---
## ✨ Features
- **Cinematic Landing Page** — Hero section with a full-bleed supercar image, animated statistics (120+ vehicles, 40 cities, 4.9★ rating), featured vehicle grid, and a testimonial section.
- **Fleet Browser** — Browse the entire collection with live search and a multi-filter sidebar (category, brand, fuel type, transmission, seats, max price per day).
- **Vehicle Detail Pages** — Full spec sheet (fuel, transmission, seats, top speed, horsepower, rating), signature features checklist, gallery thumbnails, real-time availability badge, and a sticky booking card.
- **Related Vehicles** — Contextual recommendations based on the same vehicle category.
- **About & Contact Pages** — Brand story and a concierge contact form.
- **Skeleton Loading States** — Graceful loading skeletons while the fleet initialises.
- **Framer Motion Animations** — Scroll-triggered fade-ins, staggered card entrances, and a bouncing scroll cue.
- **SEO Ready** — Per-route `<title>`, `<meta description>`, and Open Graph tags (including `og:image` on detail pages).
- **Responsive Design** — Mobile-first layout with a collapsible filter panel on small screens.
---
## 🛠️ Tech Stack
|
 Layer 
|
 Technology 
|
|
---
|
---
|
|
 Framework 
|
[
TanStack Start
](
https://tanstack.com/start
)
 (React 19) 
|
|
 Routing 
|
[
TanStack Router
](
https://tanstack.com/router
)
 (file-based) 
|
|
 Styling 
|
[
Tailwind CSS v4
](
https://tailwindcss.com/
)
 + custom design tokens 
|
|
 Animations 
|
[
Framer Motion
](
https://www.framer.com/motion/
)
|
|
 Icons 
|
[
Lucide React
](
https://lucide.dev/
)
|
|
 Forms 
|
[
React Hook Form
](
https://react-hook-form.com/
)
 + 
[
Zod
](
https://zod.dev/
)
|
|
 Build Tool 
|
[
Vite 7
](
https://vitejs.dev/
)
|
|
 Deployment 
|
[
Cloudflare Workers
](
https://workers.cloudflare.com/
)
 (via 
`@cloudflare/vite-plugin`
) 
|
|
 Package Manager 
|
[
Bun
](
https://bun.sh/
)
|
|
 Language 
|
 TypeScript 5 
|
---
## 📁 Project Structure
```
src/
├── assets/          # Static assets (hero image, etc.)
├── components/
│   ├── site/        # Domain components (Navbar, Footer, CarCard, CarCardSkeleton)
│   └── ui/          # Reusable shadcn/ui primitives
├── data/
│   └── cars.ts      # Fleet data — car objects, brands, categories, filters
├── hooks/           # Custom React hooks
├── lib/             # Utility helpers (cn, etc.)
├── routes/
│   ├── __root.tsx   # Root layout (Navbar + Footer)
│   ├── index.tsx    # Landing page  /
│   ├── cars.tsx     # Fleet browser  /cars
│   ├── cars.$id.tsx # Vehicle detail  /cars/:id
│   ├── about.tsx    # About page  /about
│   └── contact.tsx  # Contact page  /contact
├── styles.css       # Global CSS + design tokens
├── router.tsx       # Router configuration
└── server.ts        # Cloudflare Workers entry point
```
---
## 🚀 Getting Started
### Prerequisites
- [Bun](https://bun.sh/) ≥ 1.0 (or Node.js ≥ 20 with npm)
- Git
### Installation
```bash
# Clone the repository
git clone https://github.com/your-username/velora-drive.git
cd velora-drive
# Install dependencies
bun install
```
### Development
```bash
bun run dev
```
Open [http://localhost:3000](http://localhost:3000) in your browser.
### Build for Production
```bash
bun run build
```
### Preview Production Build
```bash
bun run preview
```
### Lint & Format
```bash
bun run lint      # ESLint
bun run format    # Prettier
```
---
## ☁️ Deployment
This project is configured for **Cloudflare Workers** out of the box via the `@cloudflare/vite-plugin`.
```bash
# Deploy to Cloudflare
bunx wrangler deploy
```
Make sure your `wrangler.jsonc` is configured with your Cloudflare account ID and desired worker name before deploying.
---
## 📄 Pages & Routes
|
 Route 
|
 Description 
|
|
---
|
---
|
|
`/`
|
 Landing page with hero, featured vehicles, value props & testimonials 
|
|
`/cars`
|
 Full fleet browser with search and multi-filter sidebar 
|
|
`/cars/:id`
|
 Individual vehicle detail with specs, features, and booking card 
|
|
`/about`
|
 Brand story and values 
|
|
`/contact`
|
 Concierge contact form 
|
---
## 🎨 Design System
- **Dark mode first** with a gold (`--gold`) accent palette
- **Glassmorphism** cards using `.glass` and `.glass-strong` utility classes
- **Display font** for headings, system sans-serif for body
- **Gold gradient text** via `.text-gradient-gold` utility
- Custom button variants: `.btn-gold` and `.btn-ghost-gold`
---
## 🤝 Contributing
Pull requests are welcome! For major changes, please open an issue first to discuss what you would like to change.
1. Fork the repository
2. Create your feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m 'Add amazing feature'`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request
---
## 📝 License
This project is licensed under the [MIT License](LICENSE).
---
<div align="center">
  Made with ❤️ by <strong>Ujjwal Tiwari</strong>
</div>
