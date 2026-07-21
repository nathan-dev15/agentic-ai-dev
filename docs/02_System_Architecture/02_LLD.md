# Koobrain — Low Level Design (LLD)

**Version:** 1.0 | **Date:** July 20, 2026

---

## 1. Backend Project Structure

```
backend/
├── app/
│   ├── __init__.py
│   ├── main.py                      # FastAPI app initialization
│   ├── config.py                    # Environment configuration
│   │
│   ├── api/
│   │   └── v1/
│   │       ├── __init__.py
│   │       ├── router.py            # Main API router
│   │       └── endpoints/
│   │           ├── auth.py          # /auth/*
│   │           ├── customers.py     # /customers/*
│   │           ├── leads.py         # /leads/*
│   │           ├── products.py      # /products/*
│   │           ├── stock.py         # /stock/*
│   │           ├── quotations.py    # /quotations/*
│   │           ├── sales_orders.py  # /sales-orders/*
│   │           ├── invoices.py      # /invoices/*
│   │           ├── expenses.py      # /expenses/*
│   │           ├── ai.py            # /ai/*
│   │           ├── dashboard.py     # /dashboard/*
│   │           ├── reports.py       # /reports/*
│   │           ├── settings.py      # /settings/*
│   │           └── admin.py         # /admin/*
│   │
│   ├── core/
│   │   ├── security.py              # JWT, password hashing, token management
│   │   ├── config.py                # Pydantic settings
│   │   ├── database.py              # SQLAlchemy engine, session factory
│   │   ├── dependencies.py          # Dependency injection (get_db, get_current_user, get_tenant)
│   │   ├── exceptions.py            # Custom exception classes
│   │   └── constants.py             # Enums, status codes, role names
│   │
│   ├── middleware/
│   │   ├── correlation.py           # Generate/propagate Correlation ID
│   │   ├── tenant.py                # Extract and set tenant context
│   │   ├── auth.py                  # JWT validation middleware
│   │   ├── rbac.py                  # Permission checking
│   │   ├── logging.py               # Request/response logging
│   │   └── rate_limit.py            # Rate limiting per tenant/IP
│   │
│   ├── models/                      # SQLAlchemy ORM models
│   │   ├── base.py                  # BaseModel with tenant_id, timestamps
│   │   ├── tenant.py                # Tenant, Company, Branch
│   │   ├── user.py                  # User, Role, Permission, Session
│   │   ├── customer.py              # Customer, Lead, Activity, FollowUp
│   │   ├── product.py               # Product, Category, Warehouse, Stock
│   │   ├── quotation.py             # Quotation, QuotationItem
│   │   ├── order.py                 # SalesOrder, Invoice, Payment
│   │   ├── purchase.py              # PurchaseOrder, GoodsReceipt
│   │   ├── finance.py               # Expense, Ledger, Transaction
│   │   ├── ai.py                    # AIAgent, AIConversation, AITask, AIMemory
│   │   └── logs.py                  # ErrorLog, AuditLog, APILog, etc.
│   │
│   ├── schemas/                     # Pydantic request/response schemas
│   │   ├── auth.py                  # LoginRequest, RegisterRequest, TokenResponse
│   │   ├── customer.py              # CustomerCreate, CustomerUpdate, CustomerResponse
│   │   ├── product.py
│   │   ├── quotation.py
│   │   ├── ai.py                    # ChatRequest, ChatResponse, TaskResponse
│   │   ├── common.py                # PaginatedResponse, ErrorResponse
│   │   └── ...
│   │
│   ├── services/                    # Business logic layer
│   │   ├── auth_service.py          # Login, register, token management
│   │   ├── customer_service.py      # Customer CRUD + business rules
│   │   ├── quotation_service.py     # Quotation creation, PDF generation
│   │   ├── inventory_service.py     # Stock management, alerts
│   │   ├── finance_service.py       # Expense tracking, cash flow
│   │   ├── ai_service.py            # AI orchestration, chat handling
│   │   ├── notification_service.py  # Send emails, SMS, push
│   │   ├── report_service.py        # Report generation, export
│   │   └── audit_service.py         # Audit logging
│   │
│   ├── tasks/                       # Async background tasks (Celery)
│   │   ├── email_tasks.py           # Send transactional emails
│   │   ├── ai_tasks.py              # AI batch processing
│   │   ├── report_tasks.py          # Scheduled report generation
│   │   ├── followup_tasks.py        # Automated follow-up sending
│   │   ├── stock_alert_tasks.py     # Check stock levels, send alerts
│   │   └── cleanup_tasks.py         # Log rotation, temp file cleanup
│   │
│   └── utils/
│       ├── pdf.py                   # PDF generation (quotations, invoices)
│       ├── csv.py                   # CSV import/export
│       ├── email.py                 # Email template rendering
│       ├── correlation.py           # Correlation ID helpers
│       └── helpers.py               # Pagination, date helpers
│
├── migrations/                      # Alembic migrations
│   ├── env.py
│   ├── alembic.ini
│   └── versions/
│
├── tests/
│   ├── conftest.py
│   ├── test_auth.py
│   ├── test_customers.py
│   ├── test_quotations.py
│   └── test_ai.py
│
├── requirements.txt
├── Dockerfile
└── docker-compose.yml
```

---

## 2. Frontend Project Structure

```
frontend/
├── src/
│   ├── app/                         # Next.js App Router
│   │   ├── (auth)/                  # Auth layout group
│   │   │   ├── login/page.tsx
│   │   │   ├── register/page.tsx
│   │   │   └── forgot-password/page.tsx
│   │   ├── (dashboard)/             # Main app layout group
│   │   │   ├── layout.tsx           # Sidebar + header
│   │   │   ├── page.tsx             # Dashboard
│   │   │   ├── customers/
│   │   │   │   ├── page.tsx         # Customer list
│   │   │   │   └── [id]/page.tsx    # Customer detail
│   │   │   ├── leads/page.tsx
│   │   │   ├── quotations/
│   │   │   │   ├── page.tsx
│   │   │   │   ├── new/page.tsx
│   │   │   │   └── [id]/page.tsx
│   │   │   ├── products/page.tsx
│   │   │   ├── inventory/page.tsx
│   │   │   ├── invoices/page.tsx
│   │   │   ├── expenses/page.tsx
│   │   │   ├── reports/page.tsx
│   │   │   ├── ai/
│   │   │   │   ├── chat/page.tsx
│   │   │   │   └── settings/page.tsx
│   │   │   └── settings/
│   │   │       ├── page.tsx
│   │   │       ├── users/page.tsx
│   │   │       └── roles/page.tsx
│   │   ├── admin/                   # Super Admin
│   │   │   ├── layout.tsx
│   │   │   ├── page.tsx
│   │   │   ├── tenants/page.tsx
│   │   │   └── monitoring/page.tsx
│   │   ├── layout.tsx               # Root layout
│   │   └── globals.css
│   │
│   ├── components/
│   │   ├── ui/                      # shadcn/ui base components
│   │   │   ├── button.tsx
│   │   │   ├── input.tsx
│   │   │   ├── dialog.tsx
│   │   │   ├── table.tsx
│   │   │   ├── card.tsx
│   │   │   ├── toast.tsx
│   │   │   ├── skeleton.tsx
│   │   │   └── ...
│   │   ├── layout/
│   │   │   ├── sidebar.tsx
│   │   │   ├── header.tsx
│   │   │   ├── breadcrumb.tsx
│   │   │   └── page-header.tsx
│   │   └── modules/
│   │       ├── customer-table.tsx
│   │       ├── lead-kanban.tsx
│   │       ├── quotation-builder.tsx
│   │       ├── stock-alert-card.tsx
│   │       ├── ai-chat.tsx
│   │       ├── dashboard-widgets.tsx
│   │       └── ...
│   │
│   ├── hooks/
│   │   ├── use-auth.ts
│   │   ├── use-customers.ts
│   │   ├── use-quotations.ts
│   │   ├── use-ai-chat.ts
│   │   └── use-debounce.ts
│   │
│   ├── store/                       # Redux Toolkit
│   │   ├── store.ts
│   │   ├── slices/
│   │   │   ├── auth-slice.ts
│   │   │   ├── ui-slice.ts
│   │   │   └── ai-slice.ts
│   │   └── api/                     # RTK Query
│   │       ├── base-api.ts
│   │       ├── customer-api.ts
│   │       ├── quotation-api.ts
│   │       └── ai-api.ts
│   │
│   ├── services/
│   │   ├── api-client.ts            # Axios instance with interceptors
│   │   └── auth-service.ts
│   │
│   ├── types/
│   │   ├── customer.ts
│   │   ├── quotation.ts
│   │   ├── product.ts
│   │   ├── ai.ts
│   │   └── common.ts
│   │
│   ├── utils/
│   │   ├── format.ts                # Date, currency, number formatting
│   │   ├── validation.ts            # Zod schemas
│   │   └── constants.ts
│   │
│   └── styles/
│       └── globals.css              # Tailwind + CSS variables
│
├── public/
├── next.config.js
├── tailwind.config.ts
├── tsconfig.json
├── package.json
└── Dockerfile
```

---

## 3. Key Design Patterns

### Base Model (All Tables)

```python
class BaseModel(SQLAlchemyBase):
    __abstract__ = True
    
    id = Column(UUID, primary_key=True, default=uuid4)
    tenant_id = Column(UUID, ForeignKey("tenants.id"), nullable=False, index=True)
    created_at = Column(DateTime(timezone=True), default=func.now())
    updated_at = Column(DateTime(timezone=True), default=func.now(), onupdate=func.now())
```

### Tenant Middleware

```python
class TenantMiddleware:
    async def __call__(self, request, call_next):
        tenant_id = extract_tenant_from_token(request)
        request.state.tenant_id = tenant_id
        
        # Set PostgreSQL session variable for RLS
        db.execute(text(f"SET app.current_tenant = '{tenant_id}'"))
        
        response = await call_next(request)
        return response
```

### Correlation ID Middleware

```python
class CorrelationMiddleware:
    async def __call__(self, request, call_next):
        correlation_id = request.headers.get("X-Correlation-ID", f"corr_{uuid4().hex[:12]}")
        request.state.correlation_id = correlation_id
        
        # Attach to all log entries
        structlog.contextvars.bind_contextvars(correlation_id=correlation_id)
        
        response = await call_next(request)
        response.headers["X-Correlation-ID"] = correlation_id
        return response
```

### RBAC Dependency

```python
def require_permission(module: str, action: str):
    async def check(current_user: User = Depends(get_current_user)):
        if not current_user.has_permission(module, action):
            raise HTTPException(403, "Insufficient permissions")
        return current_user
    return check

# Usage
@router.post("/quotations")
async def create_quotation(
    data: QuotationCreate,
    user: User = Depends(require_permission("sales", "create"))
):
    ...
```

### Service Layer Pattern

```python
class QuotationService:
    def __init__(self, db: Session, tenant_id: UUID, correlation_id: str):
        self.db = db
        self.tenant_id = tenant_id
        self.correlation_id = correlation_id
    
    async def create(self, data: QuotationCreate, user_id: UUID) -> Quotation:
        # 1. Validate customer exists
        # 2. Validate products exist and have stock
        # 3. Calculate totals with tax
        # 4. Save quotation + items
        # 5. Write audit log
        # 6. Return quotation
        ...
    
    async def generate_pdf(self, quotation_id: UUID) -> str:
        # Generate branded PDF, upload to MinIO, return URL
        ...
```

---

## 4. Caching Strategy

```
CACHE LAYER (Valkey):

  Session Cache:     user:{user_id}:session → {user data, permissions}     TTL: 1 hour
  Tenant Config:     tenant:{tenant_id}:config → {settings, plan, flags}   TTL: 5 min
  Dashboard:         tenant:{tenant_id}:dashboard → {aggregated KPIs}      TTL: 30 sec
  Product Catalog:   tenant:{tenant_id}:products → {product list}          TTL: 5 min
  AI Prompt Cache:   ai:prompt:{agent}:{hash} → {cached LLM response}     TTL: 1 hour
  Rate Limit:        rate:{tenant_id}:{endpoint} → {counter}              TTL: 60 sec

  INVALIDATION:
  - On data write → delete related cache keys
  - On settings change → delete tenant config cache
  - Time-based expiry for all keys
```

---

## 5. Error Handling

```python
# Custom exceptions
class KoobrainException(Exception):
    def __init__(self, code: str, message: str, status_code: int = 400):
        self.code = code
        self.message = message
        self.status_code = status_code

class NotFoundError(KoobrainException):
    def __init__(self, entity: str, id: str):
        super().__init__("NOT_FOUND", f"{entity} with id {id} not found", 404)

class PermissionDenied(KoobrainException):
    def __init__(self):
        super().__init__("FORBIDDEN", "You don't have permission", 403)

class TenantIsolationError(KoobrainException):
    def __init__(self):
        super().__init__("TENANT_VIOLATION", "Access denied", 403)

# Global exception handler
@app.exception_handler(KoobrainException)
async def handle_koobrain_error(request, exc):
    log_error(exc, request.state.correlation_id)
    return JSONResponse(
        status_code=exc.status_code,
        content={"error": {"code": exc.code, "message": exc.message},
                 "correlation_id": request.state.correlation_id}
    )
```
