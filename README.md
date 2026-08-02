# 🌌 New Portfolio Template

A modern, fully responsive personal developer portfolio built with **React 19**, **Tailwind CSS 4**, **Framer Motion**, **GSAP**, and **EmailJS**. The portfolio presents a complete professional profile — a typewriter-role hero, an about section with animated capability cards, a filterable skills grid with progress bars, a project showcase with live demo and GitHub links, and a functional contact form that sends real emails via EmailJS. The site features a dark theme, a custom elastic cursor follower, a procedurally generated animated star and meteor background, dark/light mode support, and smooth scroll navigation — all built without a backend.

---

## ⏩ What This Project Does

The app renders a single-page portfolio for a MERN stack developer. `App.jsx` is the root component that wraps the entire application in `BrowserRouter`, mounts a global `ElasticCursor`, and defines two routes: the `Home` page and a `Notfound` fallback. The `Home` page (`src/pages/Home.jsx`) composes all portfolio sections in order: `Navbar`, `StarBackground`, `HeroSection`, `AboutSection`, `SkillsSection`, `ProjectsSection`, and `ContactSection`. A `ThemeContext` provides dark/light mode state across the application, and a `ThemeToggle` component exposes the toggle control.

---

## ⏩ Features

**1. Typewriter Role Animation** — `HeroSection.jsx` implements a custom `useTypewriter` hook that cycles through four role strings: `"Full-Stack Developer"`, `"React Enthusiast"`, `"DSA Problem Solver"`, and `"UI/UX Craftsman"`. The hook maintains `display`, `wordIdx`, `charIdx`, and `deleting` state, and uses `setTimeout` recursion to type forward at 80ms per character, pause for 1800ms at full length, then delete at 40ms per character before advancing to the next word. A blinking vertical cursor is rendered inline using a CSS `@keyframes blink` animation.

**2. Floating Particle Field** — The hero background renders 22 floating dot particles generated from a static `PARTICLES` array. Each particle is assigned a deterministic size (1.5px, 2px, or 3px), left/top position, animation duration (6–14s), delay, and color (`#818cf8`, `#22d3ee`, or `#a78bfa`) based on its array index. A custom `@keyframes floatDot` animation moves each particle 18px upward and scales it to 1.3× in an alternating infinite loop.

**3. Elastic Cursor Follower** — `ElasticCursor.jsx` uses `requestAnimationFrame` to lerp a `cursor-follower` div toward the actual mouse position. The `speed` constant is `0.12`, meaning the cursor div closes 12% of the remaining distance on each frame — creating a smooth elastic lag effect. The cursor is disabled on mobile (`window.innerWidth < 768`) to avoid interfering with touch input.

**4. Star & Meteor Background** — `StarBackground.jsx` procedurally generates stars and meteors based on viewport dimensions. Stars are categorized into small, medium, and large groups with counts derived from `(width * height) / N`, capped at 120, 60, and 25 respectively. Each star is assigned a random `x`, `y`, `opacity`, `size`, and `animationDuration`. Meteors are regenerated every 12 seconds via `setInterval`, and the star count is recalculated on `window.resize`.

**5. Animated About Section** — `AboutSection.jsx` uses Framer Motion variants for entrance animations. The heading uses `fadeUp` (`y: 32 → 0`), the left text column uses `fadeLeft` (`x: -36 → 0`), and the right card column uses a `stagger` variant with `staggerChildren: 0.14`. Each `AboutCard` animates with `fadeRight` on mount and lifts with a `spring` on hover (`y: -5`). Cards feature an accent left-border strip, an icon orb with hover scale, and an inner glow overlay that appears on hover.

**6. Filterable Skills Grid** — `SkillsSection.jsx` maintains `activeCategory` state initialized to `"all"`. Six filter buttons (All, Frontend, Backend, DSA, Languages, Tools) use `cn()` (clsx + tailwind-merge) to apply active vs. inactive styles. The filtered skills array is derived by `.filter()` on every render. Each skill card shows a Lucide icon, a category badge, the skill name, and a progress bar — the bar's `width` CSS property is set directly to `skill.level + "%"`. On hover, the icon background swaps from `bg-primary/10` to `bg-primary`, and two pulsing sparkle dots appear in the corners.

**7. Project Cards with Intersection Observer** — `ProjectsSection.jsx` uses a `useRef` and `IntersectionObserver` with a `0.12` threshold to set `visible` state to `true` once the section enters the viewport. The grid and heading start with `opacity: 0 translate-y-10` and transition to `opacity-100 translate-y-0` with staggered `transitionDelay` values (150ms + 160ms × index). Each `ProjectCard` detects the current dark/light theme via `document.documentElement.classList.contains("dark")` and switches between `project.accent` (dark) and `project.accentLight` (light) for badge and link colors. On hover, a CTA overlay with "Live Demo" and "Code" buttons fades in over the project image. An accent sweep bar (`width: 0 → 100%`) animates along the card's bottom edge on hover.

**8. Functional Contact Form with EmailJS** — `ContactSection.jsx` integrates `@emailjs/browser` to send form submissions without a backend. Service ID, Template ID, and Public Key are read from `import.meta.env` variables (`VITE_EMAILJS_SERVICE_ID`, `VITE_EMAILJS_TEMPLATE_ID`, `VITE_EMAILJS_PUBLIC_KEY`). On submit, `emailjs.sendForm()` is called with the raw HTML `form` element — EmailJS reads the `name` attributes (`name`, `email`, `message`, and a hidden `title` field) directly. A spinner state disables the button during submission and shows an animated border-t spinner. The `useToast` hook (Radix UI toast) fires a success or error notification on completion. The custom `Field` component manages focused/blur state to animate border color, box shadow, and background on focus.

**9. Responsive Navbar** — `Navbar.jsx` uses a `scroll` event listener to set `isScrolled` state, which conditionally applies `bg-background/80 backdrop-blur-md shadow-md` to the nav. Desktop links are a flex row; mobile shows a hamburger/X icon that toggles a full-screen overlay menu. Clicking any mobile nav item closes the menu via `setIsMenuOpen(false)` and smooth-scrolls to the target section with `scrollIntoView({ behavior: "smooth" })`.

**10. Dark/Light Mode** — A `ThemeContext.jsx` provider wraps the app and exposes a theme toggle. `ThemeToggle.jsx` provides the UI control. Tailwind's `dark:` utility prefix handles all color variants across sections — cards, text, borders, and backgrounds all adapt. The dark theme is the default.

**11. Projects Showcase — Five Live Projects** — The `projects` array in `ProjectsSection.jsx` references real deployed applications:
- Authentication System (MERN) — [atg-proj.vercel.app](https://atg-proj.vercel.app/)
- SkyCast Weather App — [sky-cast-swart-chi.vercel.app](https://sky-cast-swart-chi.vercel.app/)
- E-Commerce Clone — [e-commerce-clone-j1kv.vercel.app](https://e-commerce-clone-j1kv.vercel.app/)
- Note Harbor (notes management) — React + Node.js + MongoDB
- Portfolio Website — [portfolio-2tkm.vercel.app](https://portfolio-2tkm.vercel.app/)

---

## ⏩ Tech Stack

| Technology | Version | Role |
|---|---|---|
| React | 19.2.0 | Component architecture, routing, `useState`, `useEffect`, `useRef`, `useContext` |
| Tailwind CSS | 4.1.18 | All utility-class styling, dark mode, responsive breakpoints |
| Framer Motion | 12.38.0 | `motion.div` variants for About and Contact section entrance animations |
| GSAP | 3.14.2 | Available for animation use across the project |
| EmailJS (`@emailjs/browser`) | 4.4.1 | Client-side email sending for the contact form — no backend required |
| `emailjs-com` | 3.2.0 | Secondary EmailJS SDK |
| react-router-dom | 7.13.2 | `BrowserRouter`, `Routes`, `Route` — handles `/` and `*` (404) routes |
| lucide-react | 0.562.0 | All icons — `ArrowDown`, `Github`, `Linkedin`, `Mail`, `Code2`, `Server`, `Database`, `GitBranch`, etc. |
| lottie-react | 2.4.1 | Lottie animation support (available for use) |
| @studio-freight/lenis | 1.0.42 | Smooth scroll library (available for use) |
| @radix-ui/react-toast | 1.2.15 | Accessible toast notifications for form submission feedback |
| @radix-ui/react-dialog | 1.1.15 | Accessible dialog primitive |
| class-variance-authority | 0.7.1 | Variant-based className composition |
| clsx + tailwind-merge | 2.1.1 / 3.5.0 | Conditional className merging via `cn()` utility |
| Vite | 7.2.4 | Build tool and development server |
| ESLint | 9.39.1 | Linting with react-hooks and react-refresh plugins |

---

## ⏩ Project Structure

```
New-Portfolio-template/
├── index.html                          # Vite entry point — div#root mount target
├── package.json                        # All dependencies listed above
├── package-lock.json                   # Exact lockfile
├── vite.config.js                      # Vite config — React plugin, path alias @/ → src/
├── jsconfig.json                       # Path alias config for editor IntelliSense
├── components.json                     # shadcn/ui component config (Radix UI base)
├── eslint.config.js                    # ESLint flat config
├── .gitignore                          # node_modules, dist, .env excluded
├── public/
│   ├── Lalit_Mehra_Resume.pdf          # Downloadable resume (linked from About section)
│   ├── Leetcode.svg                    # LeetCode icon asset
│   └── vite.svg
└── src/
    ├── main.jsx                        # React DOM root — mounts <App /> into #root
    ├── App.jsx                         # BrowserRouter + ElasticCursor + Routes (Home, Notfound)
    ├── index.css                       # Global styles, CSS custom properties, cosmic-button class, cursor-follower
    ├── lib/
    │   └── utils.js                    # cn() utility — combines clsx + tailwind-merge
    ├── context/
    │   ├── ThemeContext.jsx             # React Context — provides dark/light mode state and toggle function
    │   └── ThemeToggle.jsx             # UI toggle button — consumes ThemeContext
    ├── hooks/
    │   └── use-toast.js                # Custom hook — wraps Radix UI toast with reducer state management
    ├── pages/
    │   ├── Home.jsx                    # Composes all sections: Navbar → StarBackground → Hero → About → Skills → Projects → Contact
    │   └── Notfound.jsx                # 404 fallback route
    ├── assets/
    │   └── projects/
    │       ├── davsas_cover.png        # Authentication System project screenshot
    │       ├── e-commerce.png          # E-Commerce Clone screenshot
    │       ├── note-harbor.png         # Note Harbor screenshot
    │       ├── portfolio.png           # Portfolio Website screenshot
    │       └── sky-cast.png            # SkyCast Weather App screenshot
    └── components/
        ├── Navbar.jsx                  # Fixed nav — scroll-aware background, smooth scroll, mobile overlay menu
        ├── StarBackground.jsx          # Procedural star field + meteor shower — canvas-free, pure React state
        ├── ElasticCursor.jsx           # rAF lerp cursor follower — disabled on mobile
        ├── HeroSection.jsx             # Typewriter roles, floating particles, social links, scroll indicator
        ├── AboutSection.jsx            # Framer Motion animated capability cards + stats + resume download
        ├── SkillsSection.jsx           # Category filter buttons + skill cards with progress bars
        ├── ProjectsSection.jsx         # IntersectionObserver scroll reveal + project cards with hover overlays
        ├── ContactSection.jsx          # EmailJS form + info cards + social links + Framer Motion animations
        └── ui/
            ├── toast.jsx               # Radix UI toast component with Tailwind variants
            └── toaster.jsx             # Toast viewport provider — renders toast stack in the DOM
```

---

## ⏩ Environment Variables

The contact form requires three environment variables. Create a `.env` file in the project root:

```env
VITE_EMAILJS_SERVICE_ID=your_service_id
VITE_EMAILJS_TEMPLATE_ID=your_template_id
VITE_EMAILJS_PUBLIC_KEY=your_public_key
```

These are read at build time via `import.meta.env`. You can get these values from your [EmailJS dashboard](https://www.emailjs.com/).

---

## ⏩ How to Run

1. Clone the repository
   ```bash
   git clone https://github.com/tripathipawan/New-Portfolio-template.git
   ```

2. Move into the project directory
   ```bash
   cd New-Portfolio-template
   ```

3. Install dependencies
   ```bash
   npm install
   ```

4. Create a `.env` file and add your EmailJS credentials (see above). The form will silently fail without them, but the rest of the site works without any env vars.

5. Start the development server
   ```bash
   npm run dev
   ```

6. Open `http://localhost:5173` in your browser

7. To build for production
   ```bash
   npm run build
   ```
   The compiled output goes into `dist/`, ready for Vercel, Netlify, or any static hosting platform.

---

## ⏩ Repository

[https://github.com/tripathipawan/New-Portfolio-template](https://github.com/tripathipawan/New-Portfolio-template/tree/main)
