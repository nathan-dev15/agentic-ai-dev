# Koobrain — Typography Guide

## Font Setup
```css
/* Import in globals.css */
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');
```

## Heading Hierarchy
```
H1: text-2xl font-semibold text-gray-900    → Page titles ("Customers", "Dashboard")
H2: text-lg font-semibold text-gray-900     → Section titles ("Recent Quotations")
H3: text-base font-medium text-gray-900     → Card titles, subsections
H4: text-sm font-medium text-gray-700       → Form section labels

Body: text-sm text-gray-700                  → Default text
Caption: text-xs text-gray-500               → Helper text, timestamps
KPI: text-3xl font-bold text-gray-900       → Dashboard numbers
```

## Rules
- Never use more than 2 font weights on same screen
- Page title is always H1, never more than 1 per page
- Table headers: text-xs uppercase tracking-wider text-gray-500
- Don't use font-light (poor readability at small sizes)
- Monospace (JetBrains Mono) only for: code, API keys, IDs, correlation IDs
