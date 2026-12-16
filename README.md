# Gruppo Parpas — Interactive Machine Catalog

Responsive static web catalog showcasing **Gruppo Parpas** Horizontal and Vertical Milling machines with instant category filtering, live search, and image fallback handling.

## Features

- **Horizontal & Vertical Milling Catalog**: Organized across Boring, Moving Column, MC & Fixed Table, Multi-Axis, Blisk/Blade, Gantry, and Fixed Portal product lines.
- **Composed Category & Search Filtering**: Filter by machine family while simultaneously searching by model name or specification summary.
- **Accessible Controls & Empty State**: Keyboard-accessible `type="button"` filters with `aria-pressed` state, `role="status"` empty-state banner with quick filter reset, and `rel="noopener noreferrer"` on external product links.
- **Resilient Image Fallbacks**: Graceful visual placeholder tiles when remote product images cannot load.

## Repository Structure

```text
├── .github/workflows/ci.yml   # GitHub Actions HTML/link/security verification
├── .gitignore
├── Improvements/
│   └── Layout.html            # Reserved layout draft placeholder
├── index.html                 # Single-page catalog UI, styling, and filtering script
└── style.css                  # Reserved stylesheet placeholder
```

## Local Preview

Open `index.html` directly in any browser or serve locally:

```bash
python -m http.server 8080
```
