# Koobrain — Component Specifications

## shadcn/ui Base Components

All components built on shadcn/ui with Koobrain customizations.

### Button Variants
```tsx
<Button variant="default">Primary Action</Button>      // Blue filled
<Button variant="secondary">Secondary</Button>          // Gray outlined
<Button variant="destructive">Delete</Button>           // Red
<Button variant="ghost">Cancel</Button>                 // Transparent
<Button variant="outline">Export</Button>                // Border only
<Button size="sm">Small</Button>                         // 32px height
<Button size="default">Default</Button>                  // 36px height
<Button size="lg">Large</Button>                         // 40px height
<Button disabled loading>Saving...</Button>              // Spinner + disabled
```

### Table Component
```tsx
<DataTable
  columns={columns}
  data={customers}
  searchable={true}                    // Search bar
  searchPlaceholder="Search customers..."
  filterable={["status", "assigned_to"]}  // Filter dropdowns
  sortable={true}                      // Column sort
  selectable={true}                    // Row checkboxes
  pagination={{ page, limit, total }}  // Server-side pagination
  onRowClick={(row) => navigate(`/customers/${row.id}`)}
  emptyState={<EmptyCustomers />}      // Custom empty view
  loading={isLoading}                  // Skeleton rows
/>
```

### Stat Card
```tsx
<StatCard
  title="Revenue"
  value="₹2,50,000"
  change={+12.5}                       // Shows green ↑12.5%
  period="vs last week"
  icon={<DollarSign />}
/>
```

### AI Chat Bubble
```tsx
// User message
<ChatBubble role="user" message="Create quotation for Vikram..." timestamp="10:30 AM" />

// AI message
<ChatBubble role="assistant" message="Here's the quotation..." timestamp="10:31 AM"
  agent="sales_ai" confidence={0.95}
  actions={[{ type: "quotation_draft", label: "View Draft", id: "uuid" }]}
/>
```

### Status Badge
```tsx
<Badge variant="success">Paid</Badge>
<Badge variant="warning">Pending</Badge>
<Badge variant="danger">Overdue</Badge>
<Badge variant="ai"><Sparkles size={12} /> AI Generated</Badge>
```

### Empty State
```tsx
<EmptyState
  icon={<Users size={48} />}
  title="No customers yet"
  description="Add your first customer to get started with Koobrain."
  action={<Button>Add Customer</Button>}
/>
```

### Toast Notifications
```tsx
toast.success("Quotation sent successfully")
toast.error("Failed to save customer")
toast.warning("Stock for Widget X is running low")
toast.info("AI is scoring your leads...")
toast.ai("Sales AI generated 3 follow-ups")    // Purple AI toast
```

### Confirmation Dialog
```tsx
<ConfirmDialog
  title="Delete Customer"
  description="This will deactivate the customer and hide them from lists. This can be undone."
  confirmLabel="Delete"
  variant="destructive"
  onConfirm={handleDelete}
/>
```

### Skeleton Loader
```tsx
// Table skeleton (shows pulsing rows)
<TableSkeleton rows={5} columns={6} />

// Card skeleton
<CardSkeleton />

// Dashboard skeleton
<DashboardSkeleton />
```

### Command Palette (Cmd+K)
```tsx
<CommandPalette
  groups={[
    { label: "Navigation", items: ["Dashboard", "Customers", "Quotations", "AI Chat"] },
    { label: "Actions", items: ["New Customer", "New Quotation", "Export Report"] },
    { label: "AI", items: ["Ask AI", "Score Leads", "Generate Follow-ups"] }
  ]}
/>
```
