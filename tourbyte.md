# Tour Byte Project Context 🏔️

Updated: 2026-01-31

## 📋 Project Overview
**Tour Byte** is a premium, high-conversion travel website dedicated to curated tour packages in **Kashmir & Ladakh**. The project focuses on providing an immersive user experience through modern design (glassmorphism), smooth animations, and direct lead generation via WhatsApp.

- **Live URL**: [https://tourbyte.in](https://tourbyte.in)
- **Primary Goal**: Showcase Himalayan travel expertise and capture high-intent leads.
- **Design Philosophy**: Premium, emerald & lime color palette, glassmorphism, responsive, and performance-oriented.

---

## 🛠️ Tech Stack
| Category | Technology |
|----------|------------|
| **Core** | React 19 (Latest) |
| **Language** | TypeScript 5.9 |
| **Styling** | Tailwind CSS 4 (Latest) |
| **Animations** | Framer Motion 12 |
| **Routing** | React Router DOM 7 |
| **Icons** | Lucide React |
| **Forms** | React Hook Form |
| **Build Tool** | Vite 7 |
| **Linting** | ESLint 9 |

---

## 📁 Project Architecture & Files

### Root Configuration
- `package.json`: Manages dependencies and scripts (`dev`, `build`, `lint`).
- `vite.config.ts`: Vite configuration with React plugin.
- `index.html`: Contains primary SEO meta tags, OG tags, and Font imports (Inter & Outfit).
- `tsconfig.json`: TypeScript configuration (split into `tsconfig.app.json` and `tsconfig.node.json`).
- `postcss.config.js`: PostCSS configuration for Tailwind.

### Source Code (`src/`)
- `main.tsx`: Application entry point wrapped in `StrictMode` and `BrowserRouter`.
- `App.tsx`: Central routing component with lazy loading for non-critical pages.
- `index.css`: Global styles, Tailwind theme overrides, and glassmorphism utility classes.
- `App.css`: (Legacy/Minimal) root container styles.

### Data Layer (`src/data/`)
- `packages.ts`: Central source of truth for all tour packages (ID, Title, Category, Price, Itinerary, etc.).

### UI Components (`src/components/`)
| Component | Responsibility |
|-----------|----------------|
| `Navbar.tsx` | Sticky navigation with scroll detection and mobile menu. |
| `Hero.tsx` | High-impact above-the-fold section with parallax background. |
| `Destinations.tsx` | Grid display of featured destinations on the homepage. |
| `DestinationsPage.tsx` | Dedicated page listing all available destinations. |
| `DestinationDetails.tsx` | Detailed view for a specific destination with facts and attractions. |
| `Packages.tsx` | Full listing of packages with category filtering. |
| `PackageDetails.tsx` | Deep dive into a package with timeline-style itinerary. |
| `HomePackages.tsx` | Bestsellers preview for the homepage. |
| `WhyUs.tsx` | Value proposition and testimonials grid. |
| `Testimonials.tsx` | Carousel-style traveler reviews. |
| `BookingModal.tsx` | Multi-mode form (Booking, Customize, Lead) that redirects to WhatsApp. |
| `Contact.tsx` | Contact page with info cards and a standard contact form. |
| `FAQ.tsx` | Categorized accordion for common queries. |
| `Footer.tsx` | Comprehensive footer with links, brand info, and newsletter. |
| `FloatingWhatsApp.tsx` | Persistent ping-animation button for instant chat. |
| `About.tsx` | "Our Journey" page with founder bios and stats. |
| `Terms.tsx` / `Privacy.tsx` | Legal documentation pages. |

---

## 🚀 Key Features & Flow

1. **Lead Generation**: The site uses `BookingModal.tsx` to collect user intent (Destination, Date, Group Size) and formats it into a WhatsApp message sent to `+91 9596125726`.
2. **SEO**: Pre-configured in `index.html` with relevant keywords for "Kashmir tours" and "Ladakh travel".
3. **Performance**: Lazy loading implemented in `App.tsx` for all route components.
4. **Responsive Integrity**: Mobile-first design ensures compatibility from small screens to large desktops.

---

## 📝 Change Log & Updates

### 2026-01-31
- **Status Check**: Verified project runs on Vite 7 and React 19.
- **Cleanup**: Fixed branding inconsistency in `WhyUs.tsx` where "Kashmir Travels" was mentioned instead of "Tour Byte".
- **Feature**: Replaced Footer Newsletter with an embedded Google Map at `34.296476, 74.438987` for exact office location.
- **Config**: Updated primary WhatsApp contact number to `9596125726` across all components (`BookingModal`, `FloatingWhatsApp`, `Contact`, `README`).
- **Documentation**: Created `tourbyte.md` context file for persistent tracking.

---

## 🗺️ Roadmap & Planned Changes
- [ ] **Data Centralization**: Move destination static data from `DestinationDetails.tsx` to a dedicated `data/destinations.ts` file.
- [ ] **Testimonial Sync**: Consolidate testimonials from `WhyUs.tsx` and `Testimonials.tsx` into a central `data/testimonials.ts`.
- [ ] **Contact Form Refinement**: Make the `Contact.tsx` form submission consistent with the `BookingModal` (redirect to WhatsApp or handle properly).
- [ ] **Asset Optimization**: Check for large image files and implement better lazy loading or WebP formats.
- [ ] **Form Validation**: Enhance `BookingModal` with better field validation.
- [ ] **Interactive Map**: Potentially add a visual map for tour routes.
- [ ] **Dynamic SEO**: Use `React Helmet` or similar to update titles and descriptions per package/destination page.

---

*Note: This file is a living document and will be updated as the project evolves.*
