# Magento Schema Integration - Quick Start Guide

**Project:** TEST-PRODUCT-SUITE v4.3.1 Enhancement
**Status:** Ready to Start
**Estimated Duration:** 20-27 hours (3-4 days)

---

## What We're Building

Adding Magento product information (medicine classifications, age restrictions, stock status, clinical data) to all 2,815 products with a collapsible UI section positioned above "Test Actions".

**Visual Preview:**
```
[Product Dropdown Expanded]
├── [Product Details] (existing)
├── [Checkout Flow] (existing)
├── [▶ Magento Product Information] ← NEW! (Collapsible)
│   ├── Product Type & Catalog (gray cards)
│   ├── Regulatory Classification (blue cards with badges)
│   ├── Clinical Information (purple cards)
│   ├── Restrictions & Compliance (amber cards with warnings)
│   └── Stock & Inventory (green cards)
└── [Test Actions] (existing - now below Magento section)
```

---

## Start Here

### 1. Review Core Documents (15 minutes)
Read these in order:
1. **PROJECT-SUMMARY.md** - Executive overview, scope, phases
2. **MAGENTO-SCHEMA-DELIVERY-PLAN.yaml** - Detailed plan with tasks and acceptance criteria
3. **DEPENDENCY-DIAGRAM.md** - Phase flow, dependencies, timeline scenarios

### 2. Understand File Locations
All files in: `/Users/carlsimpson/Documents/ukmeds-m2/frontend/docs/test-suite-v4.3.1/`

**Input Files:**
- `TEST-PRODUCT-SUITE-v4.3.1.html` (will be modified)
- `products-data.js` (will be enhanced)

**Project Files:**
- `MAGENTO-SCHEMA-DELIVERY-PLAN.yaml` (comprehensive plan)
- `PROJECT-SUMMARY.md` (executive overview)
- `DEPENDENCY-DIAGRAM.md` (timeline and dependencies)
- `handoffs/P1-to-P2-handoff.md` (coordination)
- `handoffs/P3-to-P4-QA-handoff.md` (QA coordination)

---

## Phase Kickoff Instructions

### Phase 1: Schema Design (Start First)
**Owner:** @agent-magento-expert
**Duration:** 4-6 hours
**Start Command:** "Begin Phase 1 - Define Magento product schema"

**Your Tasks:**
1. Review existing products-data.js structure
2. Define 15+ Magento fields (Priority 1/2/3)
3. Create 10 sample enhanced products
4. Document mapping rules (consultation_type → Magento fields)

**Deliverables:**
- MAGENTO-SCHEMA-DEFINITION.md
- sample-products-with-magento-fields.js
- data-mapping-rules.md

**Exit Criteria:**
- All fields documented with types, enums, examples
- 10 sample products validated
- Schema approved by @project-orchestrator-180

---

### Phase 2: UI/UX Implementation (Starts After P1)
**Owner:** @agent-frontend-docs-writer
**Duration:** 6-8 hours
**Start Command:** "Begin Phase 2 - Implement Magento UI section"

**Your Tasks:**
1. Design collapsible section component (Alpine.js x-collapse)
2. Create badge system (medicine classifications, stock status)
3. Group fields into 5 logical categories with colored backgrounds
4. Insert section ABOVE Test Actions in all 4 product categories

**Deliverables:**
- TEST-PRODUCT-SUITE-v4.3.1.html (updated)
- badge-components.html (reference)
- field-grouping-design.md

**Exit Criteria:**
- Magento section in all 4 categories (General, Prescription, OTC, Edge)
- Positioned above Test Actions
- Smooth expand/collapse animation
- Responsive layout (1 col mobile, 2 cols desktop)
- Zero JavaScript errors

---

### Phase 3: Data Population (Starts After P2)
**Owner:** @agent-magento-expert
**Duration:** 8-10 hours
**Start Command:** "Begin Phase 3 - Populate Magento fields for all products"

**Your Tasks:**
1. Create data population script (Node.js or Python)
2. Apply intelligent defaults based on mapping rules
3. Manually review edge cases and P0 products
4. Run validation checks (>95% consistency target)
5. Create backup files and git commit

**Deliverables:**
- products-data.js (all 2,815 products enhanced)
- populate-magento-fields.js (script)
- validation-report.md
- products-data.json (backup)

**Exit Criteria:**
- All 2,815 products have magento object
- Validation shows >95% consistency
- Edge cases manually corrected
- Backups created

---

### Phase 4: QA Testing (Starts After P3)
**Owner:** @agent-validation-truth-auditor-180
**Duration:** 2-3 hours
**Start Command:** "Begin Phase 4 - QA validation of Magento integration"

**Your Tasks:**
1. Functional testing (collapsible works, data displays)
2. Data accuracy spot checks (50 random products)
3. Performance testing (LCP <2500ms, no memory leaks)
4. Accessibility audit (WCAG 2.1 AA compliance)

**Deliverables:**
- FINAL-QA-REPORT.md
- functional-test-report.md
- performance-report.md
- accessibility-audit-report.md

**Exit Criteria:**
- All P0 tests pass
- Data accuracy >90%
- Performance targets met
- WCAG 2.1 AA compliant
- Zero JavaScript errors

---

## Key Magento Fields (Priority 1 - Must-Have)

| Field | Type | Values | Example |
|-------|------|--------|---------|
| product_type | enum | simple, configurable, virtual, bundle | 'configurable' |
| medicine_classification | enum | POM, P, GSL, null | 'POM' |
| requires_prescription | boolean | true, false | true |
| minimum_age | number | 16, 18, 21, null | 18 |
| stock_status | enum | in_stock, out_of_stock, on_backorder | 'in_stock' |

**Smart Defaults:**
- consultation_type='prescription' → medicine_classification='POM', requires_prescription=true, minimum_age=18
- consultation_type='general' → medicine_classification='POM' or 'P', requires_prescription=true, minimum_age=18
- consultation_type='otc' → medicine_classification='GSL', requires_prescription=false

---

## Common Questions

### Q: Can I start Phase 2 before Phase 1 finishes?
**A:** No. Phase 2 needs the schema definition from Phase 1 to know which fields to display and how to group them. However, you can start preparing by reviewing the existing HTML structure.

### Q: How do I know if data population is accurate?
**A:** Run the validation script (P3-T3) which checks:
- 100% of products have magento object
- POM products have requires_prescription=true
- Age restrictions match constraints
- Gender restrictions align with product category

### Q: What if I find critical issues during QA?
**A:** Escalate immediately to @project-orchestrator-180. Critical issues (P0 test failures, performance >2.5s, accessibility violations) block deployment.

### Q: Where do I put new files?
**A:** All deliverables go in:
- `/Users/carlsimpson/Documents/ukmeds-m2/frontend/docs/test-suite-v4.3.1/deliverables/P1/` (or P2, P3, P4)
- Evidence (screenshots, logs) in `/Users/carlsimpson/Documents/ukmeds-m2/frontend/docs/test-suite-v4.3.1/evidence/`

---

## Success Checklist

Use this to track overall progress:

**Phase 1 (Schema)**
- [ ] Schema definition approved
- [ ] 10 sample products created
- [ ] Mapping rules documented
- [ ] Handoff to P2 complete

**Phase 2 (UI)**
- [ ] Collapsible section implemented
- [ ] Badges render correctly
- [ ] Responsive layout works
- [ ] Accessibility compliant
- [ ] Handoff to P3 complete

**Phase 3 (Data)**
- [ ] All 2,815 products enhanced
- [ ] Validation >95% consistent
- [ ] Edge cases reviewed
- [ ] Backups created
- [ ] Handoff to P4 complete

**Phase 4 (QA)**
- [ ] Functional tests pass
- [ ] Data accuracy >90%
- [ ] Performance targets met
- [ ] Accessibility audit passes
- [ ] Final report approved

**Project Complete**
- [ ] All phases signed off
- [ ] Zero critical defects
- [ ] Documentation complete
- [ ] @project-orchestrator-180 approval

---

## Emergency Contacts

| Issue Type | Contact |
|------------|---------|
| Schema/data questions | @agent-magento-expert |
| UI/design questions | @agent-frontend-docs-writer |
| QA/testing questions | @agent-validation-truth-auditor-180 |
| Blockers/escalations | @project-orchestrator-180 |
| Scope changes | @project-orchestrator-180 |

---

## Quick Commands

### Check Current Status
```bash
# View project plan
cat /Users/carlsimpson/Documents/ukmeds-m2/frontend/docs/test-suite-v4.3.1/MAGENTO-SCHEMA-DELIVERY-PLAN.yaml

# Check products-data.js size
ls -lh /Users/carlsimpson/Documents/ukmeds-m2/frontend/docs/test-suite-v4.3.1/products-data.js

# Count products
grep -c "sku:" /Users/carlsimpson/Documents/ukmeds-m2/frontend/docs/test-suite-v4.3.1/products-data.js
```

### Backup Before Changes
```bash
# Before modifying files
cp products-data.js products-data.backup.js
cp TEST-PRODUCT-SUITE-v4.3.1.html TEST-PRODUCT-SUITE-v4.3.1.backup.html
```

### Validate JavaScript Syntax
```bash
# Check for syntax errors
node -c products-data.js
```

---

## Timeline at a Glance

```
Day 1: Phase 1 (4-6h) + Phase 2 Start (2-3h)
Day 2: Phase 2 Complete (3-5h) + Phase 3 Start (3-4h)
Day 3: Phase 3 Complete (4-6h) + Phase 4 (2-3h)
Day 4: Buffer for fixes/retesting (if needed)
```

**Best Case:** 17 hours (2-3 days)
**Realistic:** 20-27 hours (3-4 days)
**Worst Case:** 41 hours (5-6 days with major issues)

---

## Next Action

**RIGHT NOW:** @agent-magento-expert should begin Phase 1 by reviewing the handoff package:
1. Read `/Users/carlsimpson/Documents/ukmeds-m2/frontend/docs/test-suite-v4.3.1/handoffs/P1-to-P2-handoff.md`
2. Examine existing products-data.js structure (first 100 lines)
3. Start P1-T1: Define Magento Schema

**Command:** "I'm ready to start Phase 1. Show me the first 50 products in products-data.js so I can understand the current structure."

---

**Good luck! This is a well-defined project with clear deliverables and acceptance criteria. Follow the plan, coordinate at handoffs, and escalate blockers early.**

---

*Document maintained by @project-orchestrator-180*
*Last Updated: 2025-11-03*
