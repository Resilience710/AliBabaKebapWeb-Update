# Ali Baba Kebapçısı - Website Guide

## Project Overview
A high-end, responsive restaurant website for "Ali Baba Kebapçısı" in Karaköy, Istanbul. The design is **"Rustic Modern Ocakbaşı"** — blending traditional Turkish grill culture with the industrial-chic energy of Karaköy.

---

## Build & Development Commands
- **Install dependencies:** `npm install`
- **Start dev server:** `npm run dev`
- **Build for production:** `npm run build`
- **Lint code:** `npm run lint`

---

## Technical Stack & Architecture
- **Frontend:** React (TypeScript) + Vite
- **Styling:** Tailwind CSS (primary) + Custom CSS in `index.css` for textures/gradients
- **State:** React hooks (`useState`, `useEffect`, `useContext`)
- **Auth & DB:** Firebase (Firestore + Auth)
- **Routing:** React Router
- **Components:** Modular, functional components using hooks
- **Images:** Lazy-loaded with `loading="lazy"` for mobile performance

---

## UI Redesign Goals
This is a **complete UI overhaul**. Every component must be rebuilt or restyled to match the new design direction below. Do not preserve old styles — start fresh using the updated design tokens.

### Design Direction: "Rustic Modern Ocakbaşı"
- **Mood:** Warm, cinematic, high-end. Think fire, smoke, copper, aged wood.
- **Feel:** Premium Istanbul restaurant — not tourist trap, not overly formal. Confident and inviting.
- **Inspiration:** Dark moody interiors, glowing ember tones, artisan craftsmanship.

---

## Design System

### Color Palette (CSS Variables in `index.css`)
```css
:root {
  /* Core */
  --color-charcoal:     #1C1C1C;  /* Primary background */
  --color-charcoal-mid: #2A2A2A;  /* Card/section backgrounds */
  --color-charcoal-soft:#3A3A3A;  /* Borders, dividers */

  /* Brand */
  --color-terracotta:   #C0522A;  /* Primary accent, CTAs */
  --color-terracotta-light: #D96B3A; /* Hover states */
  --color-ember:        #E8873A;  /* Highlight, icon accents */
  --color-gold:         #C9A84C;  /* Premium labels, headings */

  /* Neutral */
  --color-cream:        #F5ECD7;  /* Primary text on dark */
  --color-cream-muted:  #BFB49A;  /* Secondary text, captions */
  --color-smoke:        #8A8070;  /* Placeholder, disabled */

  /* Functional */
  --color-success:      #4CAF50;
  --color-error:        #E53935;
}
```

### Tailwind Custom Tokens (`tailwind.config.js`)
Extend Tailwind with the above palette so classes like `bg-charcoal`, `text-terracotta`, `border-gold` are available everywhere.

### Typography
| Role | Font | Tailwind Class |
|---|---|---|
| Display / Hero headings | Playfair Display (Serif) | `font-serif` |
| Section headings | Playfair Display (Serif) | `font-serif` |
| Body / UI text | Inter or DM Sans (Sans-Serif) | `font-sans` |
| Menu item names | Playfair Display | `font-serif` |
| Menu prices / labels | Inter | `font-sans font-medium` |
| Nav links | Inter, uppercase, tracked | `font-sans tracking-widest` |

Load both fonts via Google Fonts in `index.html`.

### Spacing & Layout
- **Max content width:** `max-w-7xl mx-auto px-4 sm:px-6 lg:px-8`
- **Section vertical padding:** `py-20 md:py-28`
- **Card gap:** `gap-6 md:gap-8`

### Shadows & Depth
- Cards: `shadow-[0_4px_24px_rgba(0,0,0,0.4)]`
- Glow accent (ember/terracotta): `shadow-[0_0_24px_rgba(192,82,42,0.25)]`
- Image overlay: `bg-gradient-to-t from-charcoal via-charcoal/60 to-transparent`

### Border Radius
- Cards & images: `rounded-2xl`
- Buttons: `rounded-full`
- Badges / tags: `rounded-md`

### Motion & Animation
- Page transitions: fade + slight upward translate (`PageTransition.tsx`)
- Scroll reveals: fade-in-up with staggered delay (`ScrollReveal.tsx`)
- Hover on cards: `hover:scale-[1.02] transition-transform duration-300`
- CTA buttons: `hover:brightness-110 active:scale-95 transition-all duration-200`
- Nav underline: animated bottom border on hover

---

## Component Map & Redesign Notes

### Pages (`/src/pages/`)
| File | Redesign Priority | Notes |
|---|---|---|
| `HomePage.tsx` | HIGH | Assemble all sections in order |
| `MenuPage.tsx` | HIGH | Full menu with category filters |
| `GalleryPage.tsx` | HIGH | Masonry or grid photo/video gallery |
| `StoryPage.tsx` | MEDIUM | Brand story, timeline, team |
| `ReservationsPage.tsx` | HIGH | Full-page reservation form |
| `ContactPage.tsx` | MEDIUM | Map + contact info + form |

### Core Components (`/src/components/`)
| File | Redesign Notes |
|---|---|
| `Navigation.tsx` | Dark glass nav (`backdrop-blur`), logo centered or left, TR/EN toggle right, sticky with scroll shrink |
| `HeroSection.tsx` | Full-viewport dark hero, large serif headline, ember-glow overlay on background image, animated scroll indicator |
| `MenuPreview.tsx` | Horizontal scroll or 3-col grid, card per item with image, name (serif), price (gold), category badge |
| `AboutSection.tsx` | Split layout: large image left, story text right, Terracotta accent line |
| `PhotoGallery.tsx` | Masonry grid, hover zoom + overlay with caption, lightbox on click |
| `VideoGallery.tsx` | Custom play/pause overlays, cinematic 16:9 cards, ember-glow on hover |
| `ReviewsSlider.tsx` | Dark card carousel, star rating in gold, reviewer name, smooth drag/swipe |
| `GoogleReviewsSection.tsx` | Google rating badge, review cards, subtle animation |
| `ReservationForm.tsx` | Dark-themed form, full field validation, WhatsApp CTA fallback |
| `MapSection.tsx` | Full-width map embed, floating "Get Directions" button linking to Google Maps |
| `CTASection.tsx` | Full-bleed dark section, large serif headline, dual CTA buttons (Reserve + Menu) |
| `FloatingCTA.tsx` | Bottom-right persistent "Book Now" button, only visible on scroll |
| `Footer.tsx` | Dark footer, 3-col layout: logo/tagline, nav links, contact + social icons |
| `WhatsAppModal.tsx` | Slide-up modal, WhatsApp green, quick message templates |
| `ScrollToTop.tsx` | Small circular button, terracotta, appears after scroll |
| `DatePicker.tsx` | Dark-styled calendar, gold selected date, disabled past dates |
| `PageTransition.tsx` | Wrap route content, fade + translate on mount/unmount |
| `ScrollReveal.tsx` | IntersectionObserver-based fade-in-up with configurable delay |

### Admin Components (`/src/components/admin/`)
Admin UI should use the same dark design system but with a cleaner, data-focused layout.

---

## Coding Standards & Patterns

- **Language:** TypeScript — strict types required. Define interfaces for all data shapes.
- **Naming:** PascalCase for components, camelCase for hooks/utils/services.
- **Styles:** Tailwind utility classes first. Custom CSS only for complex gradients, textures, or animations not achievable in Tailwind.
- **Responsiveness:** Mobile-first. Every component must work at 375px width.
- **SEO:** Semantic HTML everywhere — `<header>`, `<main>`, `<section>`, `<footer>`, `<nav>`. All images require descriptive `alt` tags.
- **Accessibility:** Focus states visible. Sufficient color contrast. ARIA labels on icon-only buttons.
- **No inline styles** unless dynamically computed (e.g., progress bar widths).

---

## Domain-Specific Rules (The "Karaköy" Vibe)

1. **Multilingual:** All user-facing text must support TR (Turkish) and EN (English). Use `LanguageContext` for switching. Never hardcode display strings — always pull from the language context or a translations map.
2. **Photography:** High-contrast, warm-toned food shots. Use Unsplash placeholders with keywords: `kebab`, `istanbul`, `meze`, `grill`, `turkish food`.
3. **Typography:** Serif (`Playfair Display`) for headings — it communicates heritage. Sans-serif (`Inter`) for all UI, prices, and descriptions — it communicates modernity.
4. **Interactive Elements:**
   - Menu: Filterable by category. Active filter has terracotta underline/background.
   - Map: "Get Directions" button links directly to Google Maps.
   - Video Gallery: Custom play/pause overlays. No browser-default controls visible.
   - Reservation: Show WhatsApp fallback if form is unavailable.

---

## Key File Locations
- `/src/components` — All UI components
- `/src/components/admin` — Admin-only components
- `/src/pages` — Page-level components (route targets)
- `/src/pages/admin` — Admin dashboard pages
- `/src/contexts` — `AuthContext.tsx`, `LanguageContext.tsx`
- `/src/data` — Static data: `menuData.ts`, `reviewsData.ts`
- `/src/hooks` — Custom hooks: reservations, menu items, Google reviews, booked slots
- `/src/services` — Firebase services: `menuService.ts`, `reservationService.ts`, `analytics.ts`
- `/src/utils` — `security.ts`, `whatsapp.ts`, `seedMenu.ts`
- `/src/lib/firebase.ts` — Firebase config
- `/src/index.css` — CSS variables and global base styles
- `tailwind.config.js` — Extend with custom color tokens

---

## UI Redesign Checklist
- [ ] Update `tailwind.config.js` with full color palette
- [ ] Update `index.css` with CSS variables and Google Font imports
- [ ] Redesign `Navigation.tsx` — dark glass, sticky, language toggle
- [ ] Redesign `HeroSection.tsx` — full-viewport, cinematic
- [ ] Redesign `MenuPreview.tsx` — card grid, filterable
- [ ] Redesign `AboutSection.tsx` — split layout
- [ ] Redesign `PhotoGallery.tsx` — masonry, lightbox
- [ ] Redesign `VideoGallery.tsx` — custom controls
- [ ] Redesign `ReviewsSlider.tsx` — dark carousel
- [ ] Redesign `CTASection.tsx` — full-bleed
- [ ] Redesign `ReservationForm.tsx` — dark form
- [ ] Redesign `MapSection.tsx` — full-width
- [ ] Redesign `Footer.tsx` — 3-col dark footer
- [ ] Update all pages to use new layout structure
