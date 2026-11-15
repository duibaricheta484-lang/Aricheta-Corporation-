# Aricheta Corporation Unified UI & UX Design System

This document outlines the master design tokens, typography rules, component standards, and user experience guidelines for all websites and applications across the Aricheta Corporation ecosystem (including Luma and associated client tools).

---

## 1. Core Philosophy
* **Cohesion:** Every user touchpoint—whether web, mobile, or desktop—must feel like part of the same seamless ecosystem.
* **Speed & Performance:** Zero-latency UI updates, instant optimistic state rendering, and fluid transitions.
* **Accessibility:** High-contrast text readability, clear touch targets (`>= 44px` mobile), and robust keyboard navigation support.

---

## 2. Color Palette & Theming Tokens

All applications must dynamically support synchronized Dark and Light modes using these standardized CSS custom properties:

```css
:root {
  /* Light Mode Base */
  --aricheta-bg-primary: #F8FAFC;
  --aricheta-bg-surface: #FFFFFF;
  --aricheta-bg-elevated: #F1F5F9;
  --aricheta-border: #E2E8F0;
  --aricheta-text-primary: #0F172A;
  --aricheta-text-secondary: #475569;
  --aricheta-brand: #2563EB;
  --aricheta-brand-hover: #1D4ED8;
  --aricheta-error: #DC2626;
  --aricheta-success: #059669;
  --aricheta-radius-md: 8px;
}

@media (prefers-color-scheme: dark) {
  :root {
    /* Dark Mode Base */
    --aricheta-bg-primary: #0B0F17;
    --aricheta-bg-surface: #161F2C;
    --aricheta-bg-elevated: #1E293B;
    --aricheta-border: #334155;
    --aricheta-text-primary: #F8FAFC;
    --aricheta-text-secondary: #94A3B8;
    --aricheta-brand: #3B82F6;
    --aricheta-brand-hover: #60A5FA;
    --aricheta-error: #EF4444;
    --aricheta-success: #10B981;
  }
}
```

---

## 3. Typography Hierarchy

* **Font Stack:** `Inter, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif`
* **Scale:**
  * **Hero / Page Title:** `24px` / `32px` line-height, **Bold (`700`)**
  * **Section Header:** `18px` / `24px` line-height, **Semi-bold (`600`)**
  * **Card Title:** `15px` / `20px` line-height, **Medium (`500`)**
  * **Body Text:** `14px` / `20px` line-height, **Regular (`400`)**
  * **Metadata / Captions:** `12px` / `16px` line-height, `--aricheta-text-secondary`

---

## 4. Component Standards

* **Buttons & CTAs:**
  * Minimum touch target: `44px` on mobile, `36px` on desktop.
  * Border radius: `--aricheta-radius-md` (`8px`).
  * Immediate active tactile feedback (`transform: scale(0.98)`).
* **Inputs & Forms:**
  * Persistent top-aligned labels (no disappearing placeholder text).
  * Real-time validation with `--aricheta-error` borders.
  * Full autocomplete tag integration.
* **Layout Grid:**
  * Fluid multi-column desktop grids collapsing gracefully into single-column thumb-friendly vertical stacks on mobile screens.

---

## 5. Offline & State Management

* **Optimistic UI:** State changes update instantly in the local UI; network synchronization occurs asynchronously in the background.
* **Offline Banner:** Non-intrusive status indicators appear automatically if network connectivity is lost, backed by local IndexedDB / OPFS persistence.