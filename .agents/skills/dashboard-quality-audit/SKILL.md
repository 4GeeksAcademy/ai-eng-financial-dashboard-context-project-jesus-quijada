---
name: dashboard-quality-audit
description: Quality assurance workflow for Financial Metrics Dashboard. Validates frontend/backend integration, type safety, build status, and financial metrics accuracy before each PR.
metadata:
  author: 4GeeksAcademy
  version: "1.0"
  domain: financial-dashboard
  applicable_to: ["frontend", "backend", "integration"]
---

# Dashboard Quality Audit Skill

Comprehensive quality gates for the Financial Metrics Dashboard project. Use when validating changes before pull requests, reviewing integration points, or auditing data consistency.

## Workflow Overview

The dashboard connects a **React + TypeScript frontend** to a **FastAPI backend** that generates financial metrics. This skill ensures:

1. **Frontend type safety**: TypeScript compilation, accessibility, UI consistency
2. **Backend correctness**: Financial calculations, API contracts, data integrity
3. **Integration health**: Frontend ↔ Backend data flow, mock data consistency
4. **Build validation**: Both services compile/build without warnings
5. **Financial metrics accuracy**: Income/outcome calculations, net values, profit margins

---

## Part 1: Frontend Validation

### 1.1 TypeScript Compilation

**Check:** Frontend compiles without errors or type warnings.

```bash
cd frontend && npm run build
```

**Success criteria:**
- `tsc -b` completes with exit code 0
- No type errors in `src/` directory
- Vite build completes successfully
- Output: `dist/` folder with HTML, CSS, JS bundles

**Common issues to fix:**
- Missing type annotations in component props
- Incorrect prop types in charts (recharts types)
- Untyped library imports (add `@types/*` packages)
- API response type mismatches

### 1.2 UI Component Hierarchy & Consistency

**Check:** Components follow established patterns and maintain visual hierarchy.

**Rules:**
- **Card components**: All KPI and chart displays use the `Card` component (not divs)
  - Verify: `src/components/dashboard/*.tsx` import and use `Card`
  - Structure: `<Card><CardHeader><CardTitle>…</CardTitle></CardHeader><CardContent>…</CardContent></Card>`
- **Headings**: Semantic hierarchy (`<h1>` for page title, correct nesting)
  - `DashboardHeader` contains `<h1>Financial Overview</h1>`
  - Chart titles use `<CardTitle>` (not bare `<h3>`)
- **Color consistency**: Use CSS variables (`--income-badge`, `--outcome-badge`, `--profit-badge`)
  - Check: `index.css` defines all theme colors
  - Charts use `var(--chart-income)`, `var(--chart-outcome)`, `var(--chart-profit)`
- **Spacing**: Consistent gaps between sections
  - App layout: `gap-8` between header, KPIs, charts
  - Card content: `gap-4` or `gap-6` internally
  - Grid gaps: `gap-4` in KPI row

**Validation:**
```bash
# Check imports
grep -r "Card\|CardHeader\|CardTitle\|CardContent" frontend/src/components/

# Check color usage
grep -r "var(--chart-\|var(--income-\|var(--outcome-" frontend/src/
```

### 1.3 Accessibility (WCAG 2.2)

**Check:** Frontend meets WCAG 2.2 AA accessibility standards.

**Critical items (must pass):**
- ✅ All icon-only elements have `aria-label` or visually-hidden text
  - `<Icon aria-hidden="true" />` with parent `aria-label={label}`
- ✅ Error messages have `role="alert"` for screen readers
  - Check: App.tsx error div
- ✅ Root element has accessible role: `<div id="root" role="application" aria-label="…">`
- ✅ HTML has language: `<html lang="en">`
- ✅ Focus states are visible: `:focus-visible` with 2px outline
- ✅ Charts wrapped in `<figure><figcaption class="sr-only">…</figcaption></figure>`

**Nice to have:**
- Semantic sections with `aria-label` attributes
- Skip link to main content (if nav added later)
- Keyboard navigation support in charts (tooltips on arrow keys)
- `prefers-reduced-motion` media query for animations

**Test manually:**
1. Tab through the entire page — all interactive elements should be reachable
2. Check focus order is logical (left-to-right, top-to-bottom)
3. Focus indicators must be visible (not `outline: none`)

### 1.4 Data Type Alignment

**Check:** Frontend types match backend API contracts.

**Files to compare:**
- Frontend: `frontend/src/lib/financial-types.ts`
- Backend: `backend/app/routes.py` (Pydantic models)

**Types that must align:**
```typescript
// frontend/src/lib/financial-types.ts
export interface FinancialMovement {
  create_date: string;        // matches backend: date
  amount: number;              // matches backend: float
  operation_type: 'income' | 'outcome';  // matches backend: Literal["income", "outcome"]
  category: 'sales' | 'suppliers' | …;  // matches backend categories
  business_type: 'B2B' | 'B2C';          // matches backend: Literal["B2B", "B2C"]
}

export interface KPIMetrics {
  totalIncome: number;
  totalOutcome: number;
  profit: number;
  profitPercent: number;
}

export interface MonthlyDataPoint {
  month: string;
  income: number;
  outcome: number;
  profitPercent: number;
}
```

**Validation:**
```bash
# Check if TypeScript catches API response mismatches
# (Enable strict mode in tsconfig.json if not already)
grep -A 5 "interface FinancialMovement\|interface KPIMetrics\|interface MonthlyDataPoint" \
  frontend/src/lib/financial-types.ts
```

---

## Part 2: Backend Validation

### 2.1 Python Type Checking & Linting

**Check:** Backend code has consistent types and no obvious errors.

```bash
cd backend
# Install dev dependencies if needed
pip install -r requirements.txt

# Type check (if available; fastapi/pydantic are typed)
python -m mypy app/ --no-error-summary 2>/dev/null || true

# Lint (if linter available)
python -m pylint app/ 2>/dev/null || true
```

**Success criteria:**
- `app/main.py`: FastAPI app initialized correctly, middleware configured
- `app/routes.py`: All endpoints defined with correct signatures
- Pydantic models have proper type hints
- No unused imports or obvious bugs

### 2.2 Financial Calculations Accuracy

**Check:** Income, outcome, and profit calculations are correct.

**Formulas that must be verified:**
```
income        = sum of all movements where operation_type == "income"
outcome       = sum of all movements where operation_type == "outcome"
profit        = income - outcome
profit_margin = (profit / income) * 100  [handle divide-by-zero]
net_value     = profit                   [alias]
```

**Key functions in `backend/app/routes.py`:**
1. `calculate_net_value(movements)` → returns `income - outcome`
2. `summarize_movements(movements, group_by)` → returns MetricsSummaryItem with `income`, `outcome`, `net`
3. Frontend `financial-utils.ts`:
   - `computeKPIs(movements)` → calculates totals
   - `computeMonthlyData(movements)` → groups by month, calculates margins

**Validation script:**
```bash
# Spot-check calculation logic in routes.py
grep -A 10 "def calculate_net_value\|def summarize_movements" backend/app/routes.py

# Check frontend utility
grep -A 15 "export function computeKPIs" frontend/src/lib/financial-utils.ts
```

**Manual test:**
Create a simple dataset:
- 1 income movement: $1000
- 1 outcome movement: $300
- Expected: profit = $700, margin = 70%

Verify both frontend and backend return these values.

### 2.3 API Endpoints Contract

**Check:** All endpoints return expected schemas and status codes.

**Endpoints:**
| Endpoint | Method | Response | Purpose |
|----------|--------|----------|---------|
| `/health` | GET | `{status: "ok"}` | Health check |
| `/api/metrics` | GET | `FinancialMovement[]` | Raw movements (filterable) |
| `/api/metrics/facets` | GET | `MetricsFacets` | Available filters (operation types, categories, date range) |
| `/api/metrics/summary` | GET | `MetricsSummaryItem[]` | Aggregated data by time period |
| `/api/metrics/categories/top` | GET | `TopCategoryItem[]` | Top spending categories |
| `/api/metrics/comparison` | GET | `MetricsComparison` | Current vs previous period |
| `/api/metrics/alerts` | GET | `MetricsAlert[]` | Spending spike alerts |
| `/api/metrics/b2b` | GET | `FinancialMovement[]` | B2B-only movements |
| `/api/metrics/b2c` | GET | `FinancialMovement[]` | B2C-only movements |

**Validation:**
```bash
# Start backend
cd backend && uvicorn app.main:app --reload &

# Test endpoints
curl -s http://localhost:8000/health | jq .
curl -s http://localhost:8000/api/metrics | jq '.[0]'
curl -s http://localhost:8000/api/metrics/summary | jq '.[0]'

# Check response types match schema
curl -s http://localhost:8000/api/metrics/facets | jq 'keys'
# Expected: ["categories", "operation_types", "business_types", "min_date", "max_date"]
```

### 2.4 Mock Data Consistency

**Check:** Backend mock data is realistic and stable.

**Rules:**
- Seed is fixed (`seed=42`) so data is reproducible
- 12 months of data generated (Jan–Dec)
- ~30 movements per month (~360 total)
- Income: $800–$12,000, mostly "sales" (90%)
- Outcome: $500–$9,000, distributed across categories
- Income probability varies 45–70% per month

**Validation:**
```bash
# Count movements by operation type
python -c "
from app.routes import generate_mock_movements
movements = generate_mock_movements(seed=42)
income = sum(1 for m in movements if m.operation_type == 'income')
outcome = sum(1 for m in movements if m.operation_type == 'outcome')
print(f'Income: {income}, Outcome: {outcome}, Total: {len(movements)}')
print(f'Date range: {movements[0].create_date} to {movements[-1].create_date}')
"
```

**Expected output:**
- Total ~360 movements
- Roughly 60% income, 40% outcome
- Date range spans full year

---

## Part 3: Integration Validation

### 3.1 Frontend ↔ Backend Data Flow

**Check:** Frontend correctly consumes backend API responses.

**Flow diagram:**
```
Backend /api/metrics
   ↓ (FinancialMovement[])
Frontend fetchFinancialData()
   ↓
App.tsx useEffect + computeKPIs/computeMonthlyData
   ↓
state: metrics (KPIMetrics), monthlyData (MonthlyDataPoint[])
   ↓
Render: <KPIRow /> + <IncomeOutcomeChart /> + <ProfitPercentChart />
```

**Validation checklist:**
1. ✅ Frontend `App.tsx` calls correct endpoint: `${API_BASE_URL}/api/metrics`
2. ✅ Response is typed as `FinancialMovement[]`
3. ✅ `computeKPIs()` correctly aggregates to `KPIMetrics`
4. ✅ `computeMonthlyData()` correctly groups by month to `MonthlyDataPoint[]`
5. ✅ Charts render all months from Jan–Dec
6. ✅ KPI values match calculated totals
7. ✅ Error state shows user-friendly message if API fails

**Test locally:**
```bash
# Terminal 1: Backend
cd backend
python -m uvicorn app.main:app --reload

# Terminal 2: Frontend dev server
cd frontend
npm run dev

# Open http://localhost:5173
# Verify KPI numbers appear
# Check browser DevTools Network tab:
#   - Request to http://localhost:5173/api/metrics succeeds (Vite proxy)
#   - Response shows ~360 movements with correct structure
```

### 3.2 Build + Docker Integration

**Check:** Both services build in Docker as expected (for CI/CD).

```bash
# From repo root
docker compose build
docker compose up --build

# Wait for containers to start
sleep 5

# Test services
curl -s http://localhost:8000/health        # Backend health
curl -s http://localhost:5173               # Frontend loads
```

**Success criteria:**
- Both services start without errors
- Frontend accessible at http://localhost:5173
- Backend API accessible at http://localhost:8000/api/metrics
- Vite proxy forwards `/api` requests to backend

---

## Part 4: Pre-PR Checklist

### Full Validation Command

Run before opening a pull request:

```bash
#!/bin/bash
set -e

echo "🔍 Dashboard Quality Audit"

# 1. Frontend TypeScript
echo "1️⃣  Checking frontend TypeScript…"
cd frontend
npm run build
cd ..

# 2. Backend calculation spot-check
echo "2️⃣  Verifying backend financial calculations…"
python -c "
from backend.app.routes import generate_mock_movements, calculate_net_value, summarize_movements
movements = generate_mock_movements(seed=42)
income = sum(m.amount for m in movements if m.operation_type == 'income')
outcome = sum(m.amount for m in movements if m.operation_type == 'outcome')
net = calculate_net_value(movements)
expected_net = income - outcome
assert abs(net - expected_net) < 0.01, f'Net value mismatch: {net} vs {expected_net}'
print(f'✓ Net value: \${net:,.2f} (income: \${income:,.2f}, outcome: \${outcome:,.2f})')
summary = summarize_movements(movements, 'month')
print(f'✓ Summary months: {len(summary)} (expected 12)')
assert len(summary) == 12, f'Expected 12 months, got {len(summary)}'
"

# 3. Frontend type alignment (requires running services, skip in CI if needed)
echo "3️⃣  Spot-checking data type alignment…"
grep -q "interface FinancialMovement" frontend/src/lib/financial-types.ts && echo "✓ Frontend types defined"
grep -q "class FinancialMovement" backend/app/routes.py && echo "✓ Backend types defined"

# 4. Component consistency
echo "4️⃣  Checking component usage…"
[ "$(grep -c "Card" frontend/src/components/dashboard/*.tsx)" -gt 0 ] && echo "✓ Card components found in dashboard"

echo ""
echo "✅ Pre-PR validation passed!"
echo ""
echo "Next steps:"
echo "  1. Run: npm run lint (frontend)"
echo "  2. Run: npm run test (frontend)"
echo "  3. Test locally: docker compose up --build"
echo "  4. Open PR with checklist items completed"
```

### Manual Inspection Checklist

Before each PR, manually verify:

- [ ] **Frontend changes**: All new/modified components use `Card`, proper heading hierarchy
- [ ] **Backend changes**: Financial calculations reviewed; edge cases (zero income, etc.) handled
- [ ] **Data changes**: If mock data modified, verify frontend displays all 12 months
- [ ] **Styling changes**: Dark mode tested, colors use CSS variables, contrast ≥4.5:1 for text
- [ ] **API changes**: New endpoints have typed responses in Pydantic models
- [ ] **Dependencies**: No unused imports, no circular dependencies

---

## Common Issues & Fixes

### "TypeError: Cannot read property 'income' of undefined"
**Cause:** `computeKPIs()` or `computeMonthlyData()` received empty/null array.
**Fix:** Add guards in frontend:
```typescript
if (!movements || movements.length === 0) {
  setMetrics({ totalIncome: 0, totalOutcome: 0, profit: 0, profitPercent: 0 });
  setMonthlyData([]);
  return;
}
```

### "API request fails: CORS error"
**Cause:** Vite proxy misconfigured or backend not running.
**Fix:** Check `frontend/vite.config.ts` has proxy setup:
```typescript
proxy: {
  '/api': {
    target: 'http://localhost:8000',
    changeOrigin: true,
  },
},
```

### "Chart shows 'No data available'"
**Cause:** Backend returns movements but frontend `computeMonthlyData()` fails to group.
**Fix:** Verify date parsing:
```typescript
// financial-utils.ts
movements.forEach(m => {
  const date = new Date(m.create_date);  // ensure string is parsed
  const month = date.toLocaleDateString('en-US', { month: 'short', year: 'numeric' });
});
```

### "Profit margin shows 'NaN' or 'Infinity'"
**Cause:** Divide-by-zero when income is 0.
**Fix:** Check `computeKPIs()`:
```typescript
profitPercent: metrics.totalIncome > 0
  ? (metrics.profit / metrics.totalIncome) * 100
  : 0,
```

---

## Related Skills & Workflows

- **[web-design-guidelines](../web-design-guidelines/SKILL.md)**: UI consistency, accessibility, hover states
- **[accessibility](../accessibility/SKILL.md)**: WCAG 2.2 deep-dive
- **[vercel-react-best-practices](../vercel-react-best-practices/SKILL.md)**: React performance & patterns

---

## References

- Backend API: `backend/app/routes.py` — 9 endpoints, 7 Pydantic models
- Frontend types: `frontend/src/lib/financial-types.ts` — 3 key interfaces
- Financial utils: `frontend/src/lib/financial-utils.ts` — KPI & monthly aggregation
- Dashboard components: `frontend/src/components/dashboard/` — 5 components
- Mock data seed: Always `seed=42` for reproducibility

---

## Quick Links

- **Local dev:** `docker compose up --build` from repo root
- **Frontend only:** `cd frontend && npm run dev`
- **Backend only:** `cd backend && uvicorn app.main:app --reload`
- **Build check:** `cd frontend && npm run build`
- **API docs:** http://localhost:8000/docs (Swagger)
