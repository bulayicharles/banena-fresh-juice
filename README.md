# 🍹 Banena Juice Supply — Website

> **100% natural, farm-fresh tropical juices — served in Inyara, Mbeya, Tanzania.**
> No preservatives. No artificial additives. Pure taste, straight from the farm.

---

## 📖 Overview

**Banena Juice Supply** is a static, single-page marketing website for a local juice business based in Inyara, Mbeya, Tanzania. The site showcases the brand's product range — Mango, Banana, Avocado, and Custom Blends — and provides customers with an easy way to browse the menu and place orders directly.

The project is delivered as a single self-contained `banena-juice-supply.html` file with all CSS and JavaScript inlined, making it trivially easy to deploy or share.

---

## ✨ Features

| Feature | Details |
|---|---|
| **Responsive Layout** | Fully optimised for mobile (≤ 480px), tablet (≤ 768px), and desktop viewports |
| **Modern Typography** | Premium Google Fonts — `Playfair Display` (headings) + `DM Sans` (body) |
| **Interactive Menu** | Product cards with tags, dynamic badges (Bestseller, New, Premium, Custom), prices, and order buttons |
| **Quick Order Form** | In-page form with WhatsApp confirmation toast notification |
| **Performance Optimised** | `loading="lazy"` on all secondary images; inlined CSS/JS for zero extra HTTP requests |
| **Image Fallbacks** | Emoji fallbacks render gracefully when image assets are absent |
| **Scroll Animations** | IntersectionObserver-driven reveal animations on cards and sections |
| **Animated Hero** | Organic morphing blob backgrounds + floating image frame built in pure CSS |
| **FontAwesome Icons** | Vector icons via CDN for crisp rendering on all DPI levels |
| **Accessible Nav** | Fixed navbar with frosted-glass scroll effect and mobile hamburger menu |

---

## 📁 Project Structure

```
banena-juice-supply/
├── banena-juice-supply.html   # ★ Self-contained deliverable (CSS + JS inlined)
│
├── index.html                 # Source HTML — semantic layout with organised content blocks
├── style.css                  # Core stylesheet — custom variables, grids, animations
├── script.js                  # Behaviour — nav scroll, reveal animations, order form
│
├── image2.jpeg                # Hero header splash asset
├── image4.jpeg                # Product image — Mango Delight
├── image5.jpeg                # About section / Tropical Mix visual
├── image8.jpeg                # Product image — Banana Bliss smoothie
└── avocado.jpeg               # Product image — Avocado Dream
```

> **Deployment note:** Place all `.jpeg` image files in the same folder as `banena-juice-supply.html`. The site renders fully without them (emoji fallbacks), but images enhance the visual experience.

---

## 🛠️ Technology Stack

| Layer | Technology |
|---|---|
| **Markup** | HTML5 — semantic elements (`nav`, `header`, `section`, `article`, `footer`) |
| **Styling** | CSS3 — custom properties, CSS Grid, Flexbox, keyframe animations |
| **Behaviour** | Vanilla JavaScript (ES6+) — no frameworks or build tools required |
| **Typography** | Google Fonts API — `Playfair Display` & `DM Sans` |
| **Icons** | FontAwesome 6.5 CDN — scalable vector icons |
| **Fonts CDN** | `fonts.googleapis.com` + `fonts.gstatic.com` |

---

## 🧭 Page Sections

| Section | Description |
|---|---|
| **Nav** | Fixed top bar; turns frosted-glass on scroll; mobile hamburger menu |
| **Hero** | Full-viewport header with animated blobs, floating product image, badges, and CTAs |
| **Ticker** | Auto-scrolling marquee strip listing all products and brand values |
| **About** | Brand story, stat cards (100% Natural / 0 Preservatives), and brand pillars |
| **Menu** | 4-item product grid — Mango Delight, Banana Bliss, Avocado Dream, Custom Blend |
| **Process** | 4-step "Farm to Glass" process walkthrough |
| **Testimonials** | 3 customer quotes from Inyara and Mbeya Town |
| **Order** | Click-to-call + WhatsApp buttons; Quick Order form with success toast |
| **Contact** | Address, hours, social links, and Google Maps deep link |
| **Footer** | Brand mark, tagline, copyright |

---

## 🚀 Getting Started

### Option A — Open Directly (Simplest)

Download `banena-juice-supply.html`, double-click it. Done. No server required.

### Option B — With Image Assets

1. Place `banena-juice-supply.html` and all `.jpeg` files in the same folder.
2. Open the HTML file in any modern browser.

### Option C — Deploy to Hosting

Upload `banena-juice-supply.html` (and optionally the image files) to any static host:

- **Netlify Drop** — drag-and-drop at [netlify.com/drop](https://app.netlify.com/drop)
- **GitHub Pages** — commit to a repo, enable Pages in settings
- **Hostinger / cPanel** — upload via File Manager to `public_html/`
- **Vercel** — `vercel deploy` in the project folder

---

## 🎨 Design System

### Colour Palette

| Role | Variable | Value |
|---|---|---|
| Primary Dark | `--green-dark` | `#1a3a2a` |
| Primary | `--green` | `#2d5a3d` |
| Primary Mid | `--green-mid` | `#3d7a52` |
| Accent | `--amber` | `#e8a020` |
| Accent Light | `--amber-light` | `#f5c84a` |
| Background | `--cream` | `#fdf6e8` |
| Background Alt | `--cream-dark` | `#f0e4c8` |

### Typography Scale

| Style | Font | Weight | Usage |
|---|---|---|---|
| Display | Playfair Display | 800 | Section headings, hero title |
| Italic Accent | Playfair Display Italic | 700 | Highlighted words in headings |
| Body | DM Sans | 400 / 500 | Paragraphs, labels, UI text |
| Bold Body | DM Sans | 600 / 700 | Buttons, tags, badges |

---

## 🛒 Menu & Pricing

| Product | Size | Price (TZS) | Badge |
|---|---|---|---|
| Mango Delight | 350 ml | 2,500 | Bestseller |
| Banana Bliss | 400 ml | 3,000 | New |
| Avocado Dream | 350 ml | 3,500 | Premium |
| Custom Blend | 400 ml+ | From 3,000 | Custom |

*All products are vegan, cold-pressed, and contain zero preservatives or artificial additives.*

---

## 📞 Business Information

| | |
|---|---|
| **Business Name** | Banena Juice Supply |
| **Location** | Inyara, Mbeya, Tanzania |
| **Operating Hours** | Daily · 7:00 AM – 7:00 PM |
| **Order Channels** | Phone call · WhatsApp · In-page order form |

---

## 🔧 Customisation Guide

### Update contact details

Search for `+255 XXX XXX XXX` in the HTML and replace with the real phone number.

### Update prices

Prices appear inside the `<span class="juice-card__price">` elements in the Menu section.

### Add real images

Replace the `src` attributes on `<img>` tags with your actual file paths or hosted image URLs.

### Change colours

All colours are defined as CSS custom properties at the top of the `<style>` block — edit `--green`, `--amber`, or `--cream` to rebrand instantly.

### Embed a real map

In the Contact section, replace the `.contact__map-placeholder` div with a Google Maps `<iframe>` embed code for Inyara, Mbeya.

---

## 📄 Licence

This project was created for **Banena Juice Supply**, Inyara, Mbeya, Tanzania. All rights reserved by the business owner.

---

*Made with 🍃 for Inyara, Mbeya — Tanzania's tropical heartland.*
