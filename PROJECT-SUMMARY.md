# PROJECT SUMMARY: Muhammad Yahya Portfolio

## Overview

A personal portfolio website for **Muhammad Yahya**, Full Stack Engineer / Backend & DevOps Engineer. Built using the **Kelly** free Bootstrap CV/Resume HTML template from [BootstrapMade.com](https://bootstrapmade.com/kelly-free-bootstrap-cv-resume-html-template/). Updated Aug 07 2024 with Bootstrap v5.3.3.

The site showcases skills, projects, certificates, education, and provides contact and pricing information. All pages share a consistent navigation, header/footer, and design language (light‑blue theme `#ADD8E6`, heading color `#0077b6`, accent orange `#F87B1B`).

---

## 1. Pages & Navigation

| Page | Path | Primary Content |
|------|------|-----------------|
| **Home (index)** | `index.html` | Hero with typing effect, welcome message, CTA buttons (About, Portfolio, Resume), social icons, scroll‑indicator. |
| **About** | `about.html` | Profile image, personal bio, contact info (phone, email, location), resume download & contact CTA, skill/info cards. |
| **Resume** | `resume.html` | Profile section with 3‑D rotate effect, work experience (3 entries), technical skills (Django, Laravel, Golang, etc.), education, languages, download PDF CTA. |
| **Portfolio** | `portfolio.html` | Isotope masonry layout with filters (Backend / DevOps / Frontend). Dynamic items loaded from `assets/js/project-data.js`. Each item has category badge, title, description, preview links (glightbox + details). |
| **Portfolio Details** | `portfolio-details.html` | Swiper image carousel, project info panel (category, client, date, URL), project description. |
| **Certificates / Services** | `services.html` | Certificate cards (Python, Full‑Stack Web Dev, AI Fundamentals, Cloud Computing) with meta (date, credential ID). Skills‑badge tags grid. |
| **Pricing** | `pricing.html` | Tiered pricing cards (Basic/Medium/Complex) for three service categories: Backend Development, Frontend Mobile (React Native), Full‑Stack Development, System Administration & DevOps. Popular badge highlights. |
| **Contact** | `contact.html` | Contact card with location, phone, email, GitHub/LinkedIn/Twitter/Instagram social icons. PHP‑email‑form with validate.js (name, email, subject, message). |
| **Starter Page** | `starter-page.html` | Blank starter section, can be used as custom landing page. |
| **Admin Dashboard** | `aku/admin.html` | Auth‑required (login → sessionStorage) dashboard to add/edit portfolio projects & certificates. Includes GitHub save integration (token + repo). |
| **Login** | `aku/login.html` | Simple form (username `sajakcodingan`, password `password`). On success sets `sessionStorage.isLoggedIn=true` and redirects to `admin.html`. |

**Common header** appears on every page with:
- Logo (`assets/img/aku.png`)
- Main navigation (Home, About, Resume, Portfolio, Certificates/Pricing, Contact)
- Dropdown “experience” (cloud & devops, Backend Engineer, mentoring)
- Mobile hamburger toggle (`mobile-nav-toggle`)
- Social links (Twitter, Facebook, Instagram, LinkedIn)
- YouTube channel link in the logo area

**Footer** (common) shows copyright, social icons, and “Designed by BootstrapMade”.

---

## 2. Tech Stack & Libraries

| Category | Files / CDNs |
|----------|--------------|
| **HTML** | 11 HTML files (`.html`) |
| **CSS** | `assets/css/main.css` (custom, color vars, responsive overrides) + Bootstrap 5.3.3 CDN + Bootstrap icon fonts |
| **JS (vendor)** | `assets/vendor/bootstrap/js/bootstrap.bundle.min.js` <br>`assets/vendor/aos/aos.js` <br>`assets/vendor/waypoints/noframework.waypoints.js` <br>`assets/vendor/purecounter/purecounter_vanilla.js` <br>`assets/vendor/swiper/swiper-bundle.min.js` <br>`assets/vendor/glightbox/js/glightbox.min.js` <br>`assets/vendor/imagesloaded/imagesloaded.pkgd.min.js` <br>`assets/vendor/isotope-layout/isotope.pkgd.min.js` <br>`assets/vendor/php-email-form/validate.js` |
| **Google Fonts (CSS)** | `https://fonts.googleapis.com/css2?family=Roboto:wght@100;300;400;500;700;900&family=Poppins:wght@100;200;300;400;500;600;700;800;900&family=Raleway:wght@100;200;300;400;500;600;700;800;900` (preconnect + stylesheet) |
| **Custom JS** | `assets/js/main.js` (toggleScrolled, mobile nav, preloader, scroll‑top, AOS init, PureCounter, Swiper init, GLightbox, isotope layout, custom animations, mobile‑enhancement, touch interactions, performance) <br>`assets/js/project-data.js` (window.projectData with `portfolio` array of 9 items and `certificates` array of 4 items) |

**Key vanilla JS plugins**: AOS (animate‑on‑scroll), PureCounter, Swiper (carousels/grids), Isotope (masonry + filters), GLightbox (lightbox preview), Waypoint (progress‑bar animation on scroll), php-email-form validate.

---

## 3. Data Source (`assets/js/project-data.js`)

```js
window.projectData = {
  portfolio: [   // 9 projects, each with id, title, category, image, description
    {id:1, title:"E-Commerce App", category:"filter-app", image:"assets/img/masonry-portfolio/masonry-portfolio-1.jpg", description:"..."},
    {id:2, title:"Corporate Website", category:"filter-product", image:"...masonry-portfolio-2.jpg", description:"..."},
    // … up to id 9 (Social Media Graphics)
  ],
  certificates: [   // 4 certificates
    {id:1, title:"Python Programming Fundamentals", description:"...", date:"Jan 2024", credentialId:"PY2024-001", image:"assets/img/sertifikat/py.png"},
    {id:2, title:"Full Stack Web Development", description:"...", date:"Mar 2024", credentialId:"FS2024-002", image:"..."},
    {id:3, title:"Artificial Intelligence Fundamentals", date:"May 2024", credentialId:"AI2024-003", image:"..."},
    {id:4, title:"Cloud Computing Essentials", date:"Jul 2024", credentialId:"CC2024-004", image:"..."}
  ]
};
```

- **Portfolio page** (`portfolio.html`): On `DOMContentLoaded`, the script clears `.isotope-container` and re‑populates it with `<div class="portfolio-item">` elements generated from `projectData.portfolio`. Each item gets a category badge (App/Website/Design), image, title, description, and preview/details links.

- **Services page** (`services.html`): Similarly clears `.row.gy-4` and injects certificate cards from `projectData.certificates`. Each card shows image, title, description, meta (date + credential ID), and a “View Certificate” link.

---

## 4. Per‑Page Features

### index.html
- **Typing effect** (script on page): cycles through 4 phrases (`"Crafting Digital Experiences That Think…", "Building Scalable Systems With Precision…", …`) in `.typing-text` element.
- **Hero background**: fixed `dark.jpg` overlay, `background-blend-mode: overlay`, animated `float` keyframe.
- **AOS** (`data-aos="fade-up"` on containers) with custom per‑page delays.
- **Custom CSS** overrides: `#header` `transparent`, `#nav-menu` white, hero `position:fixed`, hero‑content blur, button styles, mobile media queries down to 400px.

### about.html
- Background image `assets/img/bg/ok.jpg` with `rgba(255,255,255,0.3)` card overlay.
- Profile image (`fotoku.png`) with hover‑scale effect.
- Info cards with left‑accent bar (`#F87B1B` → `#0077b6`).
- Stats / skill bars, testimonial carousel (not fully implemented in the static version).
- Mobile media queries down to 320px.

### resume.html
- Profile section with **3‑D rotate** on hover (`transform: rotateX(10deg) rotateY(-10deg)`).
- Profile picture with radial‑gradient `:before` pseudo‑element.
- Work experience cards (3 entries) with period badges (`Present`, `April 2025‑Present`).
- Skills grid: Backend & Frameworks, Database, Frontend/Mobile, DevOps & Infrastructure (skill‑tags with hover color change).
- Education & Languages sections.
- Download‑resume pulse animation.
- Mobile media queries down to 320px; on ≤576px the skills grid becomes 1‑column.

### portfolio.html
- **Isotope masonry** layout.
- Filter pills: All, Backend, DevOps, Frontend (categories map to `filter-app`, `filter-product`, `filter-branding`).
- Dynamic population from `projectData.portfolio` (see data section).
- Each portfolio item: category badge, image (height 300px), title, description, two action links:
  - **Preview** (glightbox lightbox, `data-gallery` set per category).
  - **Details** (opens `portfolio-details.html`).
- Swiper init (`initSwiper`) for any `.init-swiper` elements.
- GLightbox initialized globally (`GLightbox({selector: '.glightbox'})`).

### portfolio-details.html
- Swiper image carousel (4 slides: `app-1.jpg`, `product-1.jpg`, `branding-1.jpg`, `books-1.jpg`) with pagination, autoplay (5 s delay).
- Right‑hand panel: project info (category = Web design, client = ASU Company, date = 01 Mar 2020, URL = `www.example.com`), description text.
- Standard footer, scroll‑top, preloader.

### services.html (Certificates)
- 4 certificate cards in a 2‑row grid (col‑lg‑6). Each card: certificate image (`py.png`), title, description, meta (date + credential ID), “View Certificate” button.
- Below grid: skills‑badge tags grid listing HTML5, CSS3, JavaScript, Python, PHP, React, Node.js, SQL, MongoDB, Git, AWS, Docker, WordPress, UI/UX Design, Responsive Design.
- JavaScript on load: clears `.row.gy-4` and rebuilds cards from `projectData.certificates`.

### pricing.html
- Three service categories with tiered pricing:
  1. **Backend Development** (Basic Rp 5 M, Medium Rp 15 M, Complex Rp 30 M+).
  2. **Frontend Mobile (React Native)** (Starter Rp 1.5 M, Medium Rp 12 M, Complex Rp 25 M+).
  3. **Full‑Stack Development** (Basic Rp 18 M, Medium Rp 35 M, Complex Rp 60 M+).
  4. **System Administration & DevOps** (Basic Rp 1 M, Medium Rp 3 M, Complex Rp 7 M+).
- Each tier lists features as `<li>` bullet points.
- “Popular” cards get a yellow‑red rotated badge.
- Notes section at bottom (budget disclaimer, troubleshooting expertise).
- Mobile queries down to 320px.

### contact.html
- Left column: contact card with icon + text for location (+62 851 8464 7793), email (`sajakcodingan@gmail.com`), social icons (GitHub, LinkedIn, Twitter, Instagram, YouTube).
- Right column: PHP‑email‑form (`validate.js`) with fields: name, email, subject, message + send button.
- Form validation handled by `validate.js`; on success shows “sent-message”, on error shows “error-message”.
- Map container placeholder (empty `div.map-container`; no actual map embed in static version).
- Mobile media queries.

### starter-page.html
- Minimal blank starter section (“Use this page as a starter for your own custom pages.”).
- Same header/footer as other pages.

### aku/admin.html (protected)
- **Authentication**: checks `sessionStorage.getItem('isLoggedIn') !== 'true'` → redirect to `login.html`.
- **Login credentials**: `username === 'sajakcodingan'` && `password === 'password'`.
- **Sidebar navigation** to switch between Portfolio, Certificates, Settings sections.
- **Add Project** form: title, category (`filter-app`/`filter-product`/`filter-branding`), image URL, description. On submit pushes to `window.projectData.portfolio` and shows alert.
- **Add Certificate** form: title, description, issue date, credential ID, image URL. Pushes to `window.projectData.certificates`.
- **Download Data** button: creates a `Blob` of `window.projectData` and triggers `project-data.js` download.
- **GitHub Save** (`saveToGitHub`): uses GitHub API (`fetch` PUT) to update `assets/js/project-data.js` in a repo specified by token + repo name. Requires prior config via **Settings** section.
- **Settings** form: saves GitHub token + repo to `localStorage` (persisted across sessions).
- All forms use Bootstrap styling; JavaScript lives inline (no separate file).

### aku/login.html
- Simple centered login form on gradient background.
- On successful submit: stores `sessionStorage.isLoggedIn='true'`, redirects to `admin.html`.
- On failure: shows error message + shake animation on container.

---

## 5. Assets & Media

| Category | Files |
|----------|-------|
| **Images (bg)** | `assets/img/bg/dark.jpg`, `abt.png`, `dark.jpg`, `index.avif`, `kalahari.jpg`, `ok.jpg`, `sakura.jpg`, `sungai.jpg` |
| **Profile / Logo** | `assets/img/aku.png` (used as favicon & logo on all pages), `assets/img/apple-touch-icon.png`, `assets/img/logo.png` (unused commented) |
| **Portfolio thumbnails** | `assets/img/masonry-portfolio/` (9 images, 1‑9). Also `assets/img/portfolio/` (studora.png, books-1.jpg, branding-1.jpg, product-1.jpg). |
| **Certificates** | `assets/img/sertifikat/py.png` (used for all 4 certificate cards). |
| **Testimonials** | `assets/img/testimonials/` (5 images, not fully wired in static version). |
| **SVG / Icons** | Bootstrap icon fonts (`bootstrap-icons/fonts/`) + inline `bi-*` classes throughout. |
| **Vendor CSS/JS** | Bootstrap 5, AOS, Swiper, GLightbox, Waypoints, PureCounter, imagesLoaded, Isotope, php-email-form validate (see §2). |
| **SCSS** | None – all custom CSS written in `main.css` (plain CSS). |

---

## 6. Design System (Color & Typography)

**Root CSS variables** (`assets/css/main.css:14‑34`):

| Variable | Value | Usage |
|----------|-------|-------|
| `--default-font` | `"Roboto", system-ui, ...` | Body text |
| `--heading-font` | `"Raleway", sans-serif` | Headings (h1‑h6) |
| `--nav-font` | `"Poppins", sans-serif` | Navigation links |
| `--background-color` | `#ADD8E6` (light blue) | Page background (per‑page overrides) |
| `--default-color` | `#333333` | Body text color |
| `--heading-color` | `#0077b6` | Headings |
| `--accent-color` | `#F87B1B` (orange) | Buttons, active states, links |
| `--surface-color` | `#ADD8E6` | Card/section backgrounds |
| `--contrast-color` | `#ffffff` | Text on accent |
| `--nav-color` | `#fff` | Nav background |
| `--nav-hover-color` | `#F87B1B` | Nav hover |

**Per‑page color overrides** (in each page’s `<style>` block):
- `index.html`: hero overlay orange `#F87B1B`, welcome msg orange, buttons `#0077b6` / orange border.
- `about.html`: header `background-color: teal`, about section bg image `ok.jpg`, cards teal/white.
- `resume.html`: header `pink`, background `sakura.jpg`, profile rotate, contact info pink/antiquewhite.
- `services.html`: certificate cards `rgba(255,255,255,0.9)`, badge gradient `#F87B1B` → `#0077b6`.
- `pricing.html`: service‑offers bg `#ADD8E6`, pricing cards white with `#add8e6` border, popular badge yellow/red.
- `contact.html`: contact card white, icons gradient `#F87B1B` → `#0077b6`, form controls `#e9ecef`, submit button gradient.
- `portfolio.html`: portfolio filters `#0077b6` / gradient `#F87B1B` / white text; portfolio items shadow.
- `portfolio-details.html`: header black, section black background.

---

## 7. Responsiveness

Breakpoints (all media queries in `main.css`):

| Width | Changes |
|-------|---------|
| ≤1200px | Container max‑width 960px → 720px; hero h1 3rem → 2.5rem; hero p 1.5rem → 1.3rem; services cards padding adjustments. |
| ≤992px | Container 720px → 540px; section padding 60px → 50px; hero min‑height auto; background‑attachment scroll; portfolio item img height 250px → 200px → 180px → 150px progressively. |
| ≤768px | Container 540px → 100% (full width); hero `min-height: 100vh` with `background-attachment: scroll`; hero‑content padding 1.5rem 1rem; buttons full‑width (`width: 100%`); social icons `margin-left: 0`; scroll‑indicator font 0.7rem; hero `::before` gradient changed. |
| ≤576px | Container padding 0 10px; section padding 30px; hero h1 1.8rem → 1.6rem → 1.6rem; p 1rem → 0.9rem → 0.9rem; buttons min‑height 44px / min‑width 44px (touch target). |
| ≤400px | Further reductions: container padding 0 8px; hero h1 1.6rem; p 0.9rem; section‑title h2 22px; portfolio img height 150px; service‑item padding 20px 10px; icon sizes 50px; font sizes 14px→12px etc. |

All pages share the same responsive CSS, with per‑page overrides inside `<style>` blocks for specific visual tweaks (e.g., about teal header, resume pink background).

---

## 8. Scripts & Interactions (main.js)

| Feature | Code Section |
|---------|--------------|
| **Toggle “scrolled” class on header** when past Y > 100 | `toggleScrolled()` (line 15) |
| **Mobile nav toggle** (show/hide `#navmenu`) | `mobileNavToogle()` (line 30) |
| **Hide mobile nav on hash links** | `#navmenu a` click handler (line 40) |
| **Toggle dropdown sub‑menus** in nav | `.navmenu .toggle-dropdown` click (line 52) |
| **Preloader removal** on window load | `preloader.remove()` (line 66) |
| **Scroll‑top button** (show/hide, smooth scroll to top) | `toggleScrollTop()` + click handler (line 76) |
| **AOS initialization** | `AOS.init({duration:600, easing:'ease-in-out', once:true, mirror:false})` (line 95) |
| **Waypoint progress bars** (skills) | Waypoint handler on `.skills-animation` elements (line 108) |
| **PureCounter** | `new PureCounter()` (line 125) |
| **Swiper init** | Loops `.init-swiper`, parses `.swiper-config` JSON, creates `new Swiper()` (line 130) |
| **GLightbox** | `GLightbox({selector: '.glightbox'})` (line 149) |
| **Isotope layout + filters** | On `.isotope-layout`, imagesLoaded → new Isotope, filter/pagination UI (line 156) |
| **Custom animations** | `animateOnScroll()`, `addHoverEffects()`, `initTypingEffect()`, `initParallax()` (line 189) – all called on `window.addEventListener('load', initCustomAnimations)` (line 283) |
| **Mobile enhancements** | Detect mobile UA, add `mobile-device` class, lazy‑load images, `IntersectionObserver` for `img[data-src]`, reduce‑motion class, `orientationchange` scroll‑to‑top (line 288) |
| **Touch interactions** | `touchstart`/`touchend` feedback (`touch-active` class), double‑tap zoom prevention (line 343) |
| **Mobile performance** | `IntersectionObserver` for lazy images, `prefers-reduced-motion` class (line 374) |
| **Admin panel scripts** (in `aku/admin.html` inline) | Form submit → push to `window.projectData.portfolio` / `.certificates`; `downloadData()` Blob export; `saveToGitHub()` GitHub API PUT; `saveSettings()` localStorage; login check (`sessionStorage`); `showSection()` toggle visibility (line 239 +). |
| **Login script** (in `aku/login.html` inline) | On submit: checks `username === 'sajakcodingan' && password === 'password'`; on success sets `sessionStorage.isLoggedIn='true'` and redirects to `admin.html`; on failure triggers CSS `shake` animation (keyframes defined in style tag). |

---

## 9. Known / Quirky Details

- **`portfolio.html`**: The dynamic script (`assets/js/main.js` inline in the page) **clears** `#isotope-container` and re‑builds items from `window.projectData.portfolio`. If the container already has static markup, it will be replaced on `DOMContentLoaded`. This means any hand‑coded portfolio items should be removed or the script will overwrite them.

- **Index hero custom CSS** (inside `<style>` of `index.html`) overrides many global rules (header transparency, nav colour, hero background blend, button styles). These overrides are page‑specific and must be kept in sync if global `main.css` changes.

- **`services.html`** (Certificates) uses the same `window.projectData.certificates` data structure as the portfolio, but builds **certificate cards** with image, title, description, meta, and “View Certificate” links. The skills‑badge grid below is static (hard‑coded list of 16 tags).

- **`pricing.html`** features four tier categories (Backend, Mobile, Full‑Stack, DevOps) each with Basic/Medium/Complex pricing cards. “Popular” cards get a yellow‑red rotated badge (`popular-badge` class). All prices are in Indonesian Rupiah (Rp).

- **`aku/admin.html`** requires a login (`sajakcodingan` / `password`). After login, sessionStorage persists the auth flag; closing the tab resets it (so login is required per session). The “Save to GitHub” feature performs a real HTTP PUT to the GitHub API; it will fail if the token lacks `repo` scope or the repo/path is wrong. The “Download Data” button creates a local `project-data.js` file with the current `window.projectData` pretty‑printed.

- **`aku/login.html`** uses a hard‑coded credential check. The error message is hidden by default and shown only on wrong credentials; a subtle “shake” animation (CSS keyframe) plays on the container.

- **Vendor assets**: Bootstrap’s compiled JS includes all components (carousel, collapse, tooltip, popover, etc.). AOS, Swiper, GLightbox, Isotope, Waypoints, PureCounter are loaded as separate minified files. The php‑email‑form `validate.js` provides client‑side validation for the contact form; server‑side handling would need a PHP endpoint (not included).

- **`.vscode/settings.json`**: Only sets the Live Server port to `5501`.

- **`Readme.txt`** (project root): Brief thanks note, template URL, author, license (BootstrapMade.com license). This is the only text file in the root; no `package.json` or build scripts are present – the site is static HTML/CSS/JS.

- **`assets/img/bg/`** contains background images used across pages (dark, ok, sakura, etc.). Some are used as hero backgrounds, others as section backgrounds (resume, pricing).

- **`assets/vendor/arms_cache/`**: Directory containing Arms trace config files (likely unrelated to the portfolio; may be leftover from another tool). Not part of the public site.

- **`assets/img/masonry-portfolio/`**: 9 project thumbnails (1‑9) used both as fallback images in the static portfolio layout and as sources for the dynamic `projectData.portfolio` entries (each portfolio item’s `image` field references one of these).

- **`assets/img/sertifikat/py.png`**: Used as the certificate image for all 4 certificates; each card shows a different title/description but the same icon.

---

## 10. File Tree (selected)

```
/ (root)
  index.html, about.html, resume.html, portfolio.html,
  portfolio-details.html, services.html, pricing.html,
  contact.html, starter-page.html, Readme.txt
  aku/
    admin.html, login.html
  assets/
    css/ main.css
    js/ main.js, project-data.js
    img/ (bg, portfolio, sertifikat, testimonials, profile, logo, favicon)
    vendor/ (aos, bootstrap, bootstrap-icons, glightbox, imagesloaded,
             isotope-layout, php-email-form, purecounter, swiper, waypoints)
  .vscode/ settings.json
```

---

## 11. Purpose of this Summary

This markdown file is intended as a **project brief for Google Sites** (or any design‑to‑code workflow). It captures:

- Full page map and navigation flow.
- All data structures (`projectData.portfolio`, `projectData.certificates`).
- Design tokens (colors, fonts, breakpoints).
- JavaScript behavior and third‑party library init points.
- Admin/dashboard functionality and auth flow.
- Asset inventory and media references.
- Responsiveness strategy.
- Known caveats (dynamic overwrite of portfolio container, per‑page CSS overrides, login credentials).

Feel free to use this as a reference when extending, refactoring, or converting the template into a different framework / CMS.

---
*Generated from the portfolio codebase on 2026‑12‑31.*