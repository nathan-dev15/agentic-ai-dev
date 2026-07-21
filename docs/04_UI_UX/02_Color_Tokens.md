# Koobrain — Color Tokens (Tailwind Config)

```javascript
// tailwind.config.ts
module.exports = {
  theme: {
    extend: {
      colors: {
        brand:    { 50: '#EFF6FF', 100: '#DBEAFE', 500: '#3B82F6', 600: '#2563EB', 700: '#1D4ED8', 900: '#1E3A8A' },
        success:  { 50: '#ECFDF5', 500: '#059669', 700: '#047857' },
        warning:  { 50: '#FFFBEB', 500: '#D97706', 700: '#B45309' },
        danger:   { 50: '#FEF2F2', 500: '#DC2626', 700: '#B91C1C' },
        ai:       { 50: '#F5F3FF', 500: '#8B5CF6', 700: '#6D28D9' },
      }
    }
  }
}

// Status color mapping
const STATUS_COLORS = {
  active: 'success', paid: 'success', completed: 'success', won: 'success',
  pending: 'warning', draft: 'warning', expiring: 'warning', low_stock: 'warning',
  overdue: 'danger', failed: 'danger', lost: 'danger', out_of_stock: 'danger', critical: 'danger',
  ai_generated: 'ai', ai_action: 'ai',
}
```
