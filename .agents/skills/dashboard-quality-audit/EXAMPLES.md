# Dashboard Quality Audit - Applied Examples

This document shows real examples of how to apply the dashboard-quality-audit skill to the Financial Metrics Dashboard project.

## Scenario 1: Reviewing a Frontend Component Change

**PR Title:** "Add profit margin indicator to KPI cards"

### Step 1: Run Frontend Build Check
```bash
cd frontend && npm run build
```
Expected output:
```
> frontend@0.0.0 build
> tsc -b && vite build
✓ built in 882ms
```

### Step 2: Verify Component Uses Card Pattern
```bash
# Check if new component uses Card
grep -A 20 "export function ProfitMarginCard" frontend/src/components/dashboard/profit-margin-card.tsx

# Expected pattern:
# <Card className="border-border/60">
#   <CardHeader>
#     <CardTitle>Profit Margin</CardTitle>
#   </CardHeader>
#   <CardContent>
#     {/* ... */}
#   </CardContent>
# </Card>
```

### Step 3: Accessibility Check
```bash
# Verify all icons have aria-label
grep -n "aria-label\|aria-hidden" frontend/src/components/dashboard/profit-margin-card.tsx

# Expected:
# <span aria-label="Profit margin percentage">
#   <TrendingUp aria-hidden="true" size={16} />
# </span>
```

### Step 4: Type Safety Check
```bash
# Verify component props are typed
grep -B 5 "export function ProfitMarginCard" frontend/src/components/dashboard/profit-margin-card.tsx

# Expected pattern:
# interface ProfitMarginCardProps {
#   value: number;
#   trend: 'up' | 'down' | 'neutral';
#   loading?: boolean;
# }
# export function ProfitMarginCard({ value, trend, loading }: ProfitMarginCardProps) {
```

**Verdict:** ✅ Change is acceptable if all checks pass

---

## Scenario 2: Reviewing a Backend Calculation Change

**PR Title:** "Fix profit margin calculation to handle negative income edge case"

### Step 1: Identify the Changed Function
In `backend/app/routes.py`, locate `computeKPIs()` or `computeMonthlyData()`.

### Step 2: Review the Math
```python
# BEFORE (buggy):
profit_margin = (profit / income) * 100

# AFTER (fixed):
profit_margin = (profit / income) * 100 if income > 0 else 0
```

### Step 3: Test the Edge Case Locally
```bash
cd backend
python -c "
from app.routes import summarize_movements, FinancialMovement
from datetime import date

# Create edge case: negative income scenario
movements = [
    FinancialMovement(
        create_date=date(2024, 1, 15),
        amount=1000,
        operation_type='outcome',
        category='suppliers',
        business_type='B2B'
    )
]

summary = summarize_movements(movements, 'month')
print(f'Monthly summary: {summary}')
# Expected: net = -1000, profit_margin = 0 (not NaN)
"
```

### Step 4: Verify Frontend Handles It
```bash
# Check frontend's computeKPIs() also guards divide-by-zero
grep -A 10 "profitPercent:" frontend/src/lib/financial-utils.ts

# Expected:
# profitPercent: totalIncome > 0 ? (profit / totalIncome) * 100 : 0
```

**Verdict:** ✅ Change is safe if edge case is handled in both backend and frontend

---

## Scenario 3: Reviewing a Data Integration Change

**PR Title:** "Add business_type filtering to dashboard"

### Step 1: Check Backend Endpoints Exist
```bash
# Backend should have /api/metrics/b2b and /api/metrics/b2c
grep -n "@router.get.*b2b\|@router.get.*b2c" backend/app/routes.py

# Expected:
# Line 234: @router.get("/api/metrics/b2b", ...)
# Line 253: @router.get("/api/metrics/b2c", ...)
```

### Step 2: Check Frontend Types Include business_type
```bash
# Frontend type should match backend
grep -A 8 "interface FinancialMovement" frontend/src/lib/financial-types.ts

# Expected:
# export interface FinancialMovement {
#   create_date: string;
#   amount: number;
#   operation_type: 'income' | 'outcome';
#   category: ...;
#   business_type: 'B2B' | 'B2C';  ← MUST BE PRESENT
# }
```

### Step 3: Check Frontend Component Receives Filter
```bash
# Check if App.tsx or new filter component passes business_type
grep -n "business_type" frontend/src/App.tsx frontend/src/components/dashboard/*.tsx

# Expected:
# const [businessType, setBusinessType] = useState<'B2B' | 'B2C' | null>(null);
# fetch(`/api/metrics?business_type=${businessType}`)
```

### Step 4: Test Data Flow Locally
```bash
# Start services
docker compose up --build

# Test B2B endpoint
curl -s http://localhost:8000/api/metrics/b2b | jq '.[0]'

# Test B2C endpoint
curl -s http://localhost:8000/api/metrics/b2c | jq '.[0]'

# Both should return only their respective business_type
```

**Verdict:** ✅ Change is acceptable if types align and endpoints work

---

## Scenario 4: Reviewing a Styling/Spacing Change

**PR Title:** "Improve dark mode contrast and spacing consistency"

### Step 1: Check CSS Variables Are Used
```bash
# All colors should use variables, not hex/rgb
grep -n "text-\|bg-\|border-" frontend/src/components/dashboard/kpi-card.tsx

# Expected pattern:
# className="text-foreground"  ✓ (uses CSS var)
# className="text-#333333"     ✗ (hardcoded, should be var-based)
```

### Step 2: Verify Contrast Ratio
```bash
# Check KPICard uses semantic color classes
grep -A 2 "text-muted-foreground\|text-foreground" frontend/src/components/dashboard/kpi-card.tsx

# Dark mode contrast check:
# - text-foreground on bg-background: should be ~15:1 (excellent)
# - text-muted-foreground on bg-background: should be ~7:1 (good)
# - text-muted-foreground on bg-card: should be ~6:1 (acceptable)

# If contrast is questionable, use Contrast Checker:
# https://www.tpgi.com/color-contrast-checker/
```

### Step 3: Verify Spacing Is Consistent
```bash
# All gaps should use Tailwind gap-* classes
grep -n "gap-" frontend/src/components/dashboard/*.tsx

# Expected pattern (consistent):
# gap-3  (12px)   - header spacing
# gap-4  (16px)   - grid gaps, card row gaps
# gap-6  (24px)   - section gaps
# gap-8  (32px)   - main layout gaps

# Avoid:
# gap-2, gap-5, gap-7 (non-standard values)
```

### Step 4: Test in Dark Mode
```bash
# Frontend already has .dark class applied
# Just verify visually:
# 1. Open http://localhost:5173
# 2. Inspect <html class="dark">
# 3. Check all text is readable against background
# 4. Hover states are visible
# 5. Focus indicators are clear
```

**Verdict:** ✅ Change is acceptable if contrast ≥4.5:1 and spacing is consistent

---

## Scenario 5: Pre-PR Validation Script

Before opening ANY pull request, run this script:

```bash
#!/bin/bash
set -e

cd /path/to/repo

echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
echo "🔍 Dashboard Quality Audit - Pre-PR Validation"
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
echo ""

# 1. FRONTEND BUILD CHECK
echo "📦 1. Frontend TypeScript Build…"
cd frontend
if npm run build > /tmp/build.log 2>&1; then
    echo "✅ Frontend build passed"
else
    echo "❌ Frontend build failed:"
    cat /tmp/build.log
    exit 1
fi
cd ..
echo ""

# 2. COMPONENT CONSISTENCY
echo "🎨 2. Component Consistency…"
CARD_COUNT=$(grep -r "Card\>" frontend/src/components/dashboard/ | wc -l)
if [ "$CARD_COUNT" -gt 5 ]; then
    echo "✅ Card components in use ($CARD_COUNT instances)"
else
    echo "⚠️  Few Card instances found ($CARD_COUNT), check for inline styling"
fi
echo ""

# 3. ACCESSIBILITY CHECK
echo "♿ 3. Accessibility…"
ARIA_LABELS=$(grep -r "aria-label\|role=" frontend/src/components/ | wc -l)
if [ "$ARIA_LABELS" -gt 10 ]; then
    echo "✅ ARIA attributes found ($ARIA_LABELS instances)"
else
    echo "⚠️  Few ARIA labels found ($ARIA_LABELS), review icon buttons"
fi
echo ""

# 4. TYPE ALIGNMENT
echo "🔗 4. Frontend/Backend Type Alignment…"
FE_INTERFACE=$(grep -c "interface FinancialMovement\|interface KPIMetrics\|interface MonthlyDataPoint" frontend/src/lib/financial-types.ts)
if [ "$FE_INTERFACE" -ge 3 ]; then
    echo "✅ Frontend types defined ($FE_INTERFACE interfaces)"
else
    echo "❌ Frontend types incomplete"
    exit 1
fi
echo ""

# 5. BACKEND CALCULATION CHECK
echo "🧮 5. Backend Financial Calculations…"
cd backend
python -c "
from app.routes import generate_mock_movements, calculate_net_value
movements = generate_mock_movements(seed=42)
income = sum(m.amount for m in movements if m.operation_type == 'income')
outcome = sum(m.amount for m in movements if m.operation_type == 'outcome')
net = calculate_net_value(movements)
expected = income - outcome
if abs(net - expected) < 0.01:
    print(f'✅ Net calculation correct: \${net:,.2f}')
else:
    print(f'❌ Net calculation error: {net} vs {expected}')
    exit(1)
" || exit 1
cd ..
echo ""

# 6. API ENDPOINTS AVAILABLE
echo "🔌 6. API Endpoints…"
BE_ENDPOINTS=$(grep -c "@router.get" backend/app/routes.py)
echo "✅ Backend endpoints defined ($BE_ENDPOINTS routes)"
echo ""

# 7. LINT CHECK (OPTIONAL)
echo "🧹 7. Code Style (optional)…"
cd frontend
npm run lint 2>/dev/null | head -20 && echo "✅ Lint check passed" || echo "⚠️  Review lint warnings"
cd ..
echo ""

echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
echo "✅ Pre-PR Validation Complete!"
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
echo ""
echo "Next steps:"
echo "  1. Test locally: docker compose up --build"
echo "  2. Verify visually at http://localhost:5173"
echo "  3. Test API: curl http://localhost:8000/api/metrics | jq"
echo "  4. Open pull request with this checklist completed"
echo ""
```

**Usage:**
```bash
chmod +x pre-pr-audit.sh
./pre-pr-audit.sh
```

---

## Summary of Quality Gates

| Gate | File/Command | Pass Criteria | Impact |
|------|--------------|---------------|--------|
| **TypeScript Build** | `frontend/npm run build` | Exit 0, no type errors | High |
| **Card Usage** | `grep Card frontend/src/components/` | >5 instances | Medium |
| **ARIA Labels** | `grep aria-label frontend/src/` | >10 instances | High |
| **Type Alignment** | Frontend ↔ Backend interfaces | 3+ shared types | High |
| **Net Calculation** | Backend `calculate_net_value()` | ±0.01 accuracy | Critical |
| **API Endpoints** | `@router.get` count | ≥9 endpoints | Medium |
| **Dark Mode Contrast** | CSS var usage | 100% | High |
| **Spacing Consistency** | Tailwind `gap-*` values | Std values only | Medium |

---

## Related Documentation

- **Dashboard Architecture:** `.agents/skills/dashboard-quality-audit/SKILL.md` (this file)
- **Web Guidelines:** `.agents/skills/web-design-guidelines/SKILL.md`
- **Accessibility Deep Dive:** `.agents/skills/accessibility/SKILL.md`
- **React Best Practices:** `.agents/skills/vercel-react-best-practices/SKILL.md`

---

## Questions?

If a PR fails a quality gate, refer to the main SKILL.md for detailed fix instructions under "Common Issues & Fixes".
