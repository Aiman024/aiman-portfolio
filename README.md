# Aiman Salahuddin — UI/UX Designer Portfolio

> Clear, human, accessible interfaces for complex problems.
> **Live site → https://aiman024.github.io/aiman-portfolio/**

A hand-built portfolio (no page builder, no framework) showcasing three end-to-end UX case studies, plus a downloadable one-page resume. Built as a single self-contained `index.html` so it deploys anywhere in seconds.

---

## ✦ Case studies

| Project | Domain | What it shows |
|--------|--------|---------------|
| **Meridian** | Healthcare · mobile | End-to-end product design: research → persona → 3-step booking flow |
| **Verdant** | E-commerce · mobile | Conversion-focused UX redesign, before/after, design system |
| **Vantage** | B2B SaaS · web | Information design, light + dark themes, responsive dashboard |

Each case study covers the full process — problem, research, persona, design decisions, high-fidelity screens, and tested outcomes — and can be **downloaded as a PDF** from the site.

## ✦ What's in this repo

```
aiman-portfolio/
├── index.html                     # The portfolio site (open this)
├── cv.html                        # On-screen resume view
├── cv-print.html                  # Print-only source used to generate the resume PDF
├── Aiman_Salahuddin_UIUX_CV.pdf   # ← the downloadable one-page resume
├── Aiman_Salahuddin_UIUX_CV.docx  # Editable, ATS-friendly Word resume
├── case-studies/                  # Downloadable case-study PDFs
│   ├── Meridian_Telehealth_Case_Study.pdf
│   ├── Verdant_Checkout_Case_Study.pdf
│   └── Vantage_Dashboard_Case_Study.pdf
├── README.md                      # You are here
├── profile-README.md              # Content for your GitHub *profile* page
└── PUBLISHING.md                  # How to go live on GitHub Pages in ~5 minutes
```

**Deep links** — the site opens a case study straight from the URL:
`…/#meridian`, `…/#verdant`, `…/#vantage` (the resume links use these).

## ✦ Run it locally

No build step, no dependencies. Either **double-click `index.html`**, or serve the folder:

```bash
python3 -m http.server 8000
```

## ✦ Regenerating the PDFs

The PDFs are checked in, so you only need this if you edit the content. Requires Chrome:

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --no-pdf-header-footer --virtual-time-budget=12000 --print-to-pdf="Aiman_Salahuddin_UIUX_CV.pdf" "cv-print.html"
```

Edit resume content in **both** `cv.html` (screen) and `cv-print.html` (PDF) to keep them in sync.

## ✦ Craft notes

- **Light & dark mode** with a persistent toggle (respects your system preference).
- **Accessible:** semantic HTML, keyboard-navigable dialogs with focus trapping and an inert background, visible focus states, `prefers-reduced-motion`, WCAG-AA contrast.
- **Resilient:** the page still works if JavaScript fails to load (progressive enhancement).
- **Self-contained:** every UI mockup is hand-built in HTML/CSS/SVG — no image assets to break.

## ✦ Tech

Plain HTML, CSS (custom properties, grid/flex), and a little vanilla JavaScript. Type set in [Fraunces](https://fonts.google.com/specimen/Fraunces) + [Inter](https://fonts.google.com/specimen/Inter).

---

**Aiman Salahuddin** · Karachi, Pakistan
[LinkedIn](https://www.linkedin.com/in/aiman-salahuddin-228714332/) · [Email](mailto:aiman97dd@gmail.com) · [Portfolio](https://aiman024.github.io/aiman-portfolio/)
