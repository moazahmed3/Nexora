# Nexora — Modern Landing Page (HTML5 & CSS3)

A fully responsive, modern company landing page built with **pure HTML5 and CSS3**.
No Bootstrap, no Tailwind, no JavaScript frameworks — just clean, well-commented,
beginner-friendly code. The only "script" used is the Font Awesome icon library.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![No JS](https://img.shields.io/badge/JavaScript-Not%20Used-lightgrey?style=flat)
![Responsive](https://img.shields.io/badge/Responsive-Yes-2563EB?style=flat)

---

## ✨ Features

- **Mobile-first & fully responsive** — built with Flexbox and `min-width` media queries only (no CSS Grid)
- **Sticky navbar** with a CSS-only hamburger menu on mobile
- **Dark / Light mode toggle** — built entirely with CSS (checkbox hack), no JavaScript required
- **Full-screen hero section** with background image and gradient overlay
- **About section** that reflows from stacked (mobile) to side-by-side (tablet/desktop)
- **Service cards** with hover lift + image zoom effects, 1 → 2 → 3 columns as the screen grows
- **Modern contact form** card with labeled inputs
- **Footer** with logo, social icons, and copyright
- Organized with **CSS variables** for colors, spacing, radius, and shadows
- Clean, **commented, section-by-section CSS** — great for learning or teaching

---

## 🗂 Project Structure

```
company-site/
├── index.html      # All page markup/sections
├── style.css       # All styling, organized in numbered sections
└── README.md       # This file
```

---

## 🎨 Tech Stack

| Tool               | Purpose                          |
|--------------------|-----------------------------------|
| HTML5              | Page structure & semantics        |
| CSS3 (Flexbox)     | Layout & responsiveness           |
| CSS Variables      | Theming (colors, spacing, shadows)|
| Google Fonts       | Typography (Poppins)              |
| Font Awesome 6     | Icons (via CDN)                   |
| Picsum Photos      | Placeholder images                |

---

## 📱 Responsive Breakpoints

| Breakpoint         | Behavior                                             |
|--------------------|-------------------------------------------------------|
| `< 768px` (mobile)  | Column navbar with hamburger menu, stacked About, 1 card/row |
| `≥ 768px` (tablet)  | Horizontal navbar, side-by-side About, 2 cards/row    |
| `≥ 992px` (desktop) | Larger hero heading, 3 cards/row                      |
| `≥ 1200px` (large)  | Refined typography & image sizing                     |

---

## 🌗 Dark Mode (How It Works)

The dark/light toggle uses the classic **"checkbox hack"** — a hidden
`<input type="checkbox">` placed as the first element in `<body>`, paired
with a `<label>` styled as a button. CSS's `:checked` pseudo-class and the
`~` sibling selector then re-declare the color variables for the whole page:

```css
#theme-toggle:checked ~ * {
  --color-bg: #0F172A;
  --color-white: #1E293B;
  --color-text: #CBD5E1;
  --color-border: #334155;
  --color-dark: #F1F5F9;
}
```

Because every component already uses these variables, the entire page
re-themes instantly — with **zero JavaScript**.

---

## 🚀 Getting Started

No build tools or dependencies required.

```bash
# 1. Clone the repository
git clone https://github.com/your-username/nexora-landing-page.git

# 2. Move into the project folder
cd nexora-landing-page

# 3. Open index.html in your browser
#    (or use a tool like VS Code Live Server)
```

---

## 📸 Preview

| Section   | Preview                              |
|-----------|----------------------------------------|
| Hero      | Full-screen image with overlay & CTA  |
| About     | Image + text, reflows on tablet/desktop |
| Services  | Hover-animated cards                  |
| Contact   | Modern card-style form                |
| Footer    | Logo, socials, copyright              |

*(Add your own screenshots here — take a screenshot of each section and drop the images into a `/screenshots` folder, then link them above.)*

---

## 📄 License

This project is open-source and free to use for learning, portfolios, or as a
starter template. Attribution is appreciated but not required.



