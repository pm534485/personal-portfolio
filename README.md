# Modern Interactive Portfolio & DevStudio 🚀
> **SkillMe Remote Web Development Internship — Week 1 Milestone**

A responsive, single-page developer portfolio built from scratch focusing on semantic HTML5 structure, clean CSS3 styling, CSS custom properties (variables), and Flexbox layouts.

---

## 🌟 Features & Highlights

- **Semantic HTML5 Architecture**: Fully structured using `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, and `<footer>` elements without unnecessary container divs.
- **Modern Flexbox Layouts**:
  - Sticky glassmorphic navigation header with smooth section jumping.
  - Responsive Hero / About layout with profile card and stats.
  - Multi-card project showcase with uniform alignment and responsiveness.
- **CSS Variables Design System**: All design tokens (palette, typography, shadows, borders, transitions) are configured in `:root` for consistency.
- **Stretch Goal Completed**: Interactive card hover effects featuring smooth elevation (`transform: translateY(-6px)` and glowing drop shadows).
- **Smooth Navigation**: Native smooth scrolling enabled with `html { scroll-behavior: smooth; }` and offset scroll padding for sticky navigation.
- **Accessibility & SEO**: Meaningful `alt` attributes on all images, semantic headings (`h1` through `h4`), and responsive viewport settings.

---

## 📂 Project Structure

```text
Month 01 Internship/
├── index.html        # Main HTML5 semantic structure
├── style.css         # CSS variables, Flexbox layouts & responsive design
├── images/
│   ├── profile.svg   # Custom developer avatar with tech badges
│   ├── project1.svg  # DevStudio Portfolio preview graphic
│   ├── project2.svg  # SaaS Landing Page preview graphic
│   └── project3.svg  # Analytics Dashboard preview graphic
└── README.md         # Documentation & submission details
```

---

## 🎨 Color Palette & CSS Variables

| Variable | Value | Usage |
| :--- | :--- | :--- |
| `--color-primary` | `#4f46e5` | Primary brand accent (Indigo) |
| `--color-secondary`| `#06b6d4` | Cyan highlight accents |
| `--color-bg-main`  | `#0b0f19` | Modern dark background |
| `--color-bg-surface`| `#111827`| Surface & section contrast |
| `--color-bg-card`  | `#1f2937` | Elevated card container |
| `--color-text-main`| `#f9fafb` | Primary text |
| `--color-text-muted`| `#9ca3af`| Subtitles & descriptions |

---

## 🚀 How to Run Locally

1. Clone or download this repository.
2. Open `index.html` in any modern web browser (Google Chrome, Firefox, Edge, Safari).
3. Alternatively, launch with VS Code Live Server or run:
   ```bash
   # In terminal
   start index.html
   ```

---

## 👨‍💻 Author

- **Intern**: Alex Rivera (SkillMe Web Development Intern)
- **Track**: Full-Stack Web Development
