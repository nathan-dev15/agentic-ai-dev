# Koobrain — Design System

**Version:** 1.0 | **Date:** July 20, 2026

---

## 1. Design Philosophy

**Inspiration:** Notion (simplicity) + Linear (speed) + Stripe (polish) + Vercel (dark mode)

**Principles:**
- AI-first interface — chat and AI actions are primary, not buried
- Information density without clutter — show data, not decoration
- Speed over animation — every interaction feels instant
- Consistency — same patterns everywhere, learn once

---

## 2. Color System

### Light Mode

```css
:root {
  /* Primary */
  --primary:          #2563EB;    /* Blue 600 — buttons, links, active states */
  --primary-hover:    #1D4ED8;    /* Blue 700 */
  --primary-light:    #EFF6FF;    /* Blue 50 — subtle backgrounds */

  /* Neutral */
  --bg-primary:       #FFFFFF;    /* Main background */
  --bg-secondary:     #F9FAFB;    /* Cards, sidebar */
  --bg-tertiary:      #F3F4F6;    /* Table rows, hover */
  --border:           #E5E7EB;    /* Borders, dividers */
  --border-strong:    #D1D5DB;    /* Input borders */

  /* Text */
  --text-primary:     #111827;    /* Headings, body */
  --text-secondary:   #6B7280;    /* Labels, captions */
  --text-tertiary:    #9CA3AF;    /* Placeholders, disabled */

  /* Status */
  --success:          #059669;    /* Green — paid, active, completed */
  --success-light:    #ECFDF5;
  --warning:          #D97706;    /* Amber — expiring, low stock */
  --warning-light:    #FFFBEB;
  --danger:           #DC2626;    /* Red — overdue, critical, failed */
  --danger-light:     #FEF2F2;
  --info:             #2563EB;    /* Blue — information */
  --info-light:       #EFF6FF;

  /* AI */
  --ai-primary:       #8B5CF6;    /* Purple — AI actions, badges */
  --ai-light:         #F5F3FF;
  --ai-gradient:      linear-gradient(135deg, #8B5CF6, #6366F1);
}
```

### Dark Mode

```css
[data-theme="dark"] {
  --bg-primary:       #0F172A;
  --bg-secondary:     #1E293B;
  --bg-tertiary:      #334155;
  --border:           #334155;
  --border-strong:    #475569;
  --text-primary:     #F1F5F9;
  --text-secondary:   #94A3B8;
  --text-tertiary:    #64748B;
  --primary:          #3B82F6;
  --primary-hover:    #60A5FA;
  --primary-light:    #1E293B;
}
```

---

## 3. Typography

```css
:root {
  --font-sans:    'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
  --font-mono:    'JetBrains Mono', 'Fira Code', monospace;

  /* Scale */
  --text-xs:      0.75rem;     /* 12px — captions, badges */
  --text-sm:      0.875rem;    /* 14px — body text, table cells */
  --text-base:    1rem;        /* 16px — default */
  --text-lg:      1.125rem;    /* 18px — section titles */
  --text-xl:      1.25rem;     /* 20px — page subtitles */
  --text-2xl:     1.5rem;      /* 24px — page titles */
  --text-3xl:     1.875rem;    /* 30px — dashboard numbers */

  /* Weights */
  --font-normal:  400;
  --font-medium:  500;
  --font-semibold: 600;
  --font-bold:    700;

  /* Line Heights */
  --leading-tight:   1.25;
  --leading-normal:  1.5;
  --leading-relaxed: 1.75;
}
```

### Usage Rules

| Context | Size | Weight | Color |
|---|---|---|---|
| Page title | text-2xl | semibold | text-primary |
| Section heading | text-lg | semibold | text-primary |
| Body text | text-sm | normal | text-primary |
| Table header | text-xs | medium | text-secondary (uppercase) |
| Table cell | text-sm | normal | text-primary |
| Label | text-sm | medium | text-secondary |
| Caption/helper | text-xs | normal | text-tertiary |
| KPI number | text-3xl | bold | text-primary |
| Badge | text-xs | medium | varies |

---

## 4. Spacing Scale

```css
:root {
  --space-0:   0;
  --space-1:   0.25rem;   /* 4px */
  --space-2:   0.5rem;    /* 8px */
  --space-3:   0.75rem;   /* 12px */
  --space-4:   1rem;      /* 16px */
  --space-5:   1.25rem;   /* 20px */
  --space-6:   1.5rem;    /* 24px */
  --space-8:   2rem;      /* 32px */
  --space-10:  2.5rem;    /* 40px */
  --space-12:  3rem;      /* 48px */
}
```

| Context | Spacing |
|---|---|
| Inside card padding | space-4 (16px) |
| Between cards | space-4 (16px) |
| Page padding | space-6 (24px) |
| Between form fields | space-4 (16px) |
| Between sections | space-8 (32px) |
| Sidebar width | 256px (collapsed: 64px) |
| Header height | 64px |

---

## 5. Border Radius

```css
:root {
  --radius-sm:    0.25rem;   /* 4px — badges, small elements */
  --radius-md:    0.375rem;  /* 6px — inputs, buttons */
  --radius-lg:    0.5rem;    /* 8px — cards, dialogs */
  --radius-xl:    0.75rem;   /* 12px — large cards */
  --radius-full:  9999px;    /* pills, avatars */
}
```

---

## 6. Shadows

```css
:root {
  --shadow-sm:   0 1px 2px rgba(0,0,0,0.05);
  --shadow-md:   0 4px 6px -1px rgba(0,0,0,0.1);
  --shadow-lg:   0 10px 15px -3px rgba(0,0,0,0.1);
  --shadow-xl:   0 20px 25px -5px rgba(0,0,0,0.1);
}
```

| Component | Shadow |
|---|---|
| Cards | shadow-sm |
| Dropdowns | shadow-lg |
| Dialogs/Modals | shadow-xl |
| Sidebar | shadow-md (when floating) |
| Buttons | none (use border instead) |

---

## 7. Icons

**Library:** Lucide Icons (https://lucide.dev)

| Context | Icons |
|---|---|
| Navigation | Home, Users, Package, FileText, DollarSign, Bot, BarChart3, Settings |
| Actions | Plus, Edit, Trash2, Download, Upload, Send, Copy, ExternalLink |
| Status | CheckCircle (success), AlertTriangle (warning), XCircle (error), Clock (pending) |
| AI | Bot, Sparkles, Brain, Zap, MessageSquare |
| Size | 16px (inline), 20px (buttons), 24px (navigation), 32px (empty states) |

---

## 8. Component Inventory

### Inputs
- Text input (with label, helper, error state)
- Textarea
- Select / Dropdown
- Date picker
- Number input
- Search input (with icon)
- File upload
- Toggle switch
- Checkbox
- Radio group

### Buttons
- Primary (blue, filled)
- Secondary (gray, outlined)
- Danger (red, for destructive actions)
- Ghost (transparent, for tertiary actions)
- Icon button (square, icon only)
- Loading state (spinner + disabled)
- Sizes: sm (32px), md (36px), lg (40px)

### Data Display
- Table (sortable, filterable, paginated, selectable rows)
- Card (info card, stat card, action card)
- Badge (status: success/warning/danger/info/ai)
- Avatar (user initials or image)
- Stat widget (number + label + trend arrow)
- Empty state (illustration + message + action)
- Skeleton loader (pulsing placeholder)

### Feedback
- Toast notification (success/error/warning/info, auto-dismiss 5s)
- Alert banner (inline, dismissible)
- Dialog / Modal (confirm, form, info)
- Tooltip (hover, 200ms delay)
- Progress bar

### Navigation
- Sidebar (collapsible, icon + text, active state, nested groups)
- Breadcrumb
- Tabs
- Pagination
- Command palette (Cmd+K, search anything)

### AI-Specific
- AI Chat bubble (user vs AI styling)
- AI Action card (action + reasoning + approve/reject buttons)
- AI Score badge (0-100 with color gradient)
- AI Sparkle indicator (marks AI-generated content)
- Typing indicator (AI is thinking...)

---

## 9. Layout Templates

### Main Layout
```
┌─────────────────────────────────────────────────┐
│  Header (64px)                     User Menu    │
├──────────┬──────────────────────────────────────┤
│          │                                      │
│ Sidebar  │         Page Content                 │
│ (256px)  │         (padding: 24px)              │
│          │                                      │
│ - Home   │  ┌─────────────────────────────────┐ │
│ - CRM    │  │  Page Header                    │ │
│ - Sales  │  │  Title + Actions                │ │
│ - Stock  │  └─────────────────────────────────┘ │
│ - Finance│                                      │
│ - AI     │  ┌─────────────────────────────────┐ │
│ - Reports│  │  Content                        │ │
│ - Settings│ │  (Tables, Cards, Forms)         │ │
│          │  │                                  │ │
│          │  └─────────────────────────────────┘ │
└──────────┴──────────────────────────────────────┘
```

### Dashboard Layout
```
┌─────────────────────────────────────────────────┐
│  Stat Cards (4 columns)                         │
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐             │
│  │Rev  │ │Leads│ │Stock│ │AI   │              │
│  │₹2.5L│ │12   │ │3 ⚠ │ │42   │              │
│  └─────┘ └─────┘ └─────┘ └─────┘             │
├─────────────────────┬───────────────────────────┤
│  Revenue Chart      │  AI Recommendations       │
│  (Line/Bar)         │  (Card list)              │
├─────────────────────┼───────────────────────────┤
│  Recent Quotations  │  Stock Alerts              │
│  (Table)            │  (Alert cards)             │
└─────────────────────┴───────────────────────────┘
```

---

## 10. Responsive Breakpoints

```css
/* Tailwind defaults */
sm:   640px    /* Mobile landscape */
md:   768px    /* Tablet */
lg:   1024px   /* Desktop */
xl:   1280px   /* Large desktop */
2xl:  1536px   /* Ultra-wide */
```

| Breakpoint | Sidebar | Layout | Table |
|---|---|---|---|
| < 768px | Hidden (hamburger) | Single column | Horizontal scroll |
| 768–1024px | Collapsed (icons only) | Two column | Reduced columns |
| > 1024px | Full (icon + text) | Full layout | All columns |

---

## 11. Animation & Motion

**Library:** Framer Motion

```
PRINCIPLES:
- Duration: 150-200ms for micro-interactions
- Duration: 300ms for page transitions
- Easing: ease-out for enter, ease-in for exit
- No animation on data tables (speed > delight)
- Skeleton loaders instead of spinners for content

SPECIFIC:
- Sidebar collapse: 200ms ease-out
- Modal open: 200ms scale(0.95→1) + fade
- Toast enter: 300ms slide from right
- Toast exit: 200ms fade out
- Dropdown: 150ms scale-y(0→1) from top
- Page transition: 150ms fade
- Kanban drag: real-time, no delay
```
