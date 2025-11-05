# Magento Enhanced Product Schema Integration - Project Summary

**Project:** TEST-PRODUCT-SUITE v4.3.1 - Magento Schema Enhancement
**Owner:** @project-orchestrator-180
**Status:** READY TO START
**Created:** 2025-11-03
**Target Completion:** 20-27 hours (3-4 days)

---

## Executive Overview

### Mission
Add regulatory, clinical, and compliance information (Magento product schema) to all 2,815 products in the TEST-PRODUCT-SUITE v4.3.1 to enable comprehensive QA testing of Magento-specific product attributes.

### Business Value
- **QA Engineers** can quickly access medicine classifications, age restrictions, and stock status
- **Compliance Team** can validate regulatory data (POM/P/GSL, prescription requirements)
- **Magento Developers** have comprehensive test data for product attribute testing
- **Product Team** can verify business rules (gender restrictions, BMI checks, controlled drugs)

### Success Metrics
- ✅ All 2,815 products have Magento fields populated
- ✅ Data accuracy >90% (validated by spot checks)
- ✅ Page load time remains <2 seconds
- ✅ WCAG 2.1 AA accessibility compliance
- ✅ Zero JavaScript errors

---

## Scope

### In Scope
- Add 15+ Magento product schema fields (Priority 1, 2, 3)
- Create collapsible "Magento Product Information" UI section
- Position above "Test Actions" section
- Implement responsive design with badges and icons
- Apply intelligent defaults based on existing data
- Validate data consistency and accuracy
- Comprehensive QA testing (functional, performance, accessibility)

### Out of Scope
- Backend Magento API integration (mock data only)
- Real-time stock synchronization
- Product image enhancements
- New test scenarios beyond Magento field display
- Changes to existing core product fields
- Search/filter functionality changes

---

## Phases & Timeline

| Phase | Owner | Duration | Status | Deliverables |
|-------|-------|----------|--------|--------------|
| **P1: Schema Design & Mock Data** | @agent-magento-expert | 4-6 hours | 🟡 PENDING | Schema definition, sample data, mapping rules |
| **P2: UI/UX Design & Implementation** | @agent-frontend-docs-writer | 6-8 hours | ⚪ PENDING | HTML with Magento sections, badges, responsive layout |
| **P3: Data Population & Validation** | @agent-magento-expert | 8-10 hours | ⚪ PENDING | Enhanced products-data.js, validation report |
| **P4: Testing & QA** | @agent-validation-truth-auditor-180 | 2-3 hours | ⚪ PENDING | QA report, accessibility audit, performance metrics |

**Total Estimated Duration:** 20-27 hours

---

## Phase Dependencies

```
P1 (Schema Design)
  ├─> P2 (UI Design) ─┐
  └─> P3 (Data Population) ─┘
         └─> P4 (QA Testing)
```

- **P1 → P2:** Schema definition required for UI field groupings and badge design
- **P1 → P3:** Mapping rules required for data population script
- **P2 → P3:** UI structure defines which fields to populate
- **P3 → P4:** Complete implementation required before QA can begin

**Critical Path:** P1 → P3 → P4 (16-19 hours)
**Parallel Opportunity:** P2 can start after P1 completes (overlaps with P3)

---

## Specialist Agents & Responsibilities

### @agent-magento-expert
**Phases:** P1 (Schema Design), P3 (Data Population)
**Expertise:** Magento product attributes, medicine classifications, data validation

**Key Deliverables:**
- MAGENTO-SCHEMA-DEFINITION.md (field names, types, enums, defaults)
- sample-products-with-magento-fields.js (10 reference products)
- data-mapping-rules.md (intelligent default rules)
- populate-magento-fields.js (data population script)
- products-data.js (all 2,815 products enhanced)
- validation-report.md (data consistency checks)

**Coordination Points:**
- Handoff to @agent-frontend-docs-writer after P1 (schema definition)
- Handoff to @agent-validation-truth-auditor-180 after P3 (complete implementation)

---

### @agent-frontend-docs-writer
**Phases:** P2 (UI/UX Design & Implementation)
**Expertise:** HTML/Tailwind/Alpine.js, responsive design, accessibility

**Key Deliverables:**
- Collapsible Magento section component (HTML/Tailwind/Alpine)
- Badge system (medicine classifications, stock status, restrictions)
- Responsive grid layout (1 col mobile, 2 cols desktop)
- TEST-PRODUCT-SUITE-v4.3.1.html (updated with Magento sections)
- field-grouping-design.md (information architecture)
- badge-accessibility-report.md (contrast ratios)

**Coordination Points:**
- Receive schema definition from @agent-magento-expert (P1 → P2)
- Provide UI structure to @agent-magento-expert for data population (P2 → P3)

---

### @agent-validation-truth-auditor-180
**Phases:** P4 (Testing & QA)
**Expertise:** Functional testing, data validation, performance audits, accessibility compliance

**Key Deliverables:**
- functional-test-report.md (collapsible sections, data display, responsiveness)
- data-accuracy-report.md (50 product spot checks)
- performance-report.md (LCP, TBT, CLS metrics)
- accessibility-audit-report.md (WCAG 2.1 AA compliance)
- FINAL-QA-REPORT.md (comprehensive summary with sign-off)

**Coordination Points:**
- Receive complete implementation from @agent-magento-expert (P3 → P4)
- Escalate critical defects to @project-orchestrator-180
- Provide feedback to @agent-frontend-docs-writer or @agent-magento-expert for fixes

---

## Key Files & Locations

### Input Files (Existing)
- `/Users/carlsimpson/Documents/ukmeds-m2/frontend/docs/test-suite-v4.3.1/TEST-PRODUCT-SUITE-v4.3.1.html`
- `/Users/carlsimpson/Documents/ukmeds-m2/frontend/docs/test-suite-v4.3.1/products-data.js` (2.6 MB, 79,044 lines, 2,815 products)

### Output Files (New/Modified)
- `MAGENTO-SCHEMA-DEFINITION.md` (P1)
- `sample-products-with-magento-fields.js` (P1)
- `data-mapping-rules.md` (P1)
- `TEST-PRODUCT-SUITE-v4.3.1.html` (P2 - modified)
- `products-data.js` (P3 - enhanced)
- `products-data.json` (P3 - backup)
- `validation-report.md` (P3)
- `FINAL-QA-REPORT.md` (P4)

### Project Artifacts
- `MAGENTO-SCHEMA-DELIVERY-PLAN.yaml` (this file - comprehensive plan)
- `PROJECT-SUMMARY.md` (this file - executive overview)
- `handoffs/P1-to-P2-handoff.md` (Phase 1 → 2 coordination)
- `handoffs/P3-to-P4-QA-handoff.md` (Phase 3 → 4 coordination)
- `task-cards/P1-T1-schema-definition.json` (detailed task specification)

---

## Magento Fields Overview

### Priority 1 (Must-Have) - 5 Fields
1. **product_type** (enum): simple | configurable | virtual | bundle | grouped
2. **medicine_classification** (enum): POM | P | GSL | null
3. **requires_prescription** (boolean): true | false
4. **minimum_age** (number): 16 | 18 | 21 | null
5. **stock_status** (enum): in_stock | out_of_stock | on_backorder

### Priority 2 (Should-Have) - 5 Fields
6. **active_ingredient** (string): e.g., "Sildenafil", "Orlistat"
7. **strength** (string): e.g., "50mg", "120mg"
8. **dosage_form** (string): tablet | capsule | cream | gel | patch
9. **gender_restriction** (enum): male | female | none
10. **tax_class_id** (enum): exempt | standard_rate | zero_rate

### Priority 3 (Nice-to-Have) - 5+ Fields
11. **pregnancy_category** (enum): safe | caution | contraindicated | unknown
12. **atc_code** (string): WHO classification (e.g., "A08AB01")
13. **max_order_qty** (number): maximum units per order
14. **controlled_drug_schedule** (enum): CD2 | CD3 | CD4 | CD5 | null
15. **bmi_minimum** / **bmi_maximum** (number): for weight loss products

---

## Intelligent Defaults (Mapping Rules)

### consultation_type → Magento Fields

| consultation_type | medicine_classification | requires_prescription | minimum_age | tax_class_id |
|------------------|------------------------|---------------------|-------------|--------------|
| 'prescription' | POM | true | 18 | exempt |
| 'general' | POM or P | true | 18 | exempt |
| 'otc' | GSL | false | null | standard_rate |

### Product Category → Additional Fields

| Product Category | gender_restriction | requires_bmi_check | bmi_minimum |
|-----------------|-------------------|-------------------|-------------|
| Hair Loss | male | false | null |
| Weight Loss | none | true | 28 |
| Contraception | female | false | null |
| ED Treatment | male | false | null |
| HRT | female | false | null |

### Default Values
- **stock_status:** 'in_stock' (unless product name contains 'discontinued' or 'unavailable')
- **product_type:** 'configurable' (most common)
- **visibility:** 'catalog_search'
- **status:** 'enabled'

---

## UI Design Requirements

### Positioning
- Magento section appears **ABOVE** "Test Actions" section
- Insert before lines ~861, ~1130, ~1399, ~1668 in HTML (all 4 product categories)

### Interaction
- **Default state:** Collapsed (magentoInfoExpanded = false)
- **Toggle:** Click heading to expand/collapse
- **Animation:** Alpine.js x-collapse (<100ms smooth)

### Field Grouping (5 Groups)
1. **Product Type & Catalog** (Gray bg): product_type, visibility, status
2. **Regulatory Classification** (Blue bg): medicine_classification, requires_prescription, controlled_drug_schedule
3. **Clinical Information** (Purple bg): active_ingredient, strength, dosage_form, pack_size, atc_code
4. **Restrictions & Compliance** (Amber bg): minimum_age, gender_restriction, pregnancy_category, BMI constraints
5. **Stock & Inventory** (Green bg): stock_status, qty, max_order_qty, tax_class_id

### Responsive Layout
- **Mobile (<768px):** 1 column, stacked groups
- **Desktop (≥768px):** 2 columns, grid layout

### Badge System
- **POM:** Purple badge with Rx icon
- **P:** Blue badge with pill icon
- **GSL:** Green badge with shopping cart icon
- **in_stock:** Green badge with checkmark icon
- **out_of_stock:** Red badge with X icon
- **CD2/CD3/CD4/CD5:** Red badge with shield icon

---

## Quality Bars

### Performance
- **Page Load Time:** <2 seconds (target: <2000ms LCP)
- **Total Blocking Time:** <200ms
- **Cumulative Layout Shift:** <0.1
- **Memory Usage:** No leaks (stable after 20 expand/collapse cycles)

### Data Quality
- **Coverage:** 100% of products have Priority 1 fields
- **Accuracy:** >90% data accuracy (spot checks)
- **Consistency:** POM products have requires_prescription=true, correct age/gender restrictions

### Accessibility
- **Standard:** WCAG 2.1 AA compliance
- **Keyboard:** Full keyboard navigation (Tab, Enter/Space)
- **Screen Reader:** Section state announced correctly
- **Contrast:** All text meets 4.5:1 ratio
- **Non-Color Indicators:** Icons in badges

### Browser Compatibility
- **Chrome:** Latest (required)
- **Firefox:** Latest (required)
- **Safari:** Latest (required)
- **Edge:** Latest (required)

---

## Risk Management

### High-Severity Risks

**R1: Automated script corrupts products-data.js**
- **Probability:** Medium
- **Impact:** Critical (data loss)
- **Mitigation:** Test script on 10 sample products first; create backup before full run; validate output with JSON linter
- **Contingency:** Restore from git/backup; manual data entry for critical products

**R2: Data volume impacts performance (page load >2s)**
- **Probability:** Medium
- **Impact:** High (poor UX)
- **Mitigation:** Default collapsed state; lazy rendering if needed; performance testing in P4
- **Contingency:** Implement pagination or virtualization; defer non-critical fields to sub-collapsible

### Medium-Severity Risks

**R3: Intelligent defaults inaccurate for >10% of products**
- **Probability:** Medium
- **Impact:** Medium (requires manual correction)
- **Mitigation:** Manual review of P0 products and edge cases; validation warnings for human review
- **Contingency:** Accept 5-10% manual correction rate; document known inaccuracies

**R4: Alpine.js reactivity breaks with nested magento object**
- **Probability:** Low
- **Impact:** High (UI broken)
- **Mitigation:** Test early with sample data; use product.magento?.field syntax for safety
- **Contingency:** Flatten magento fields to top level (breaking change, requires coordination)

### Low-Severity Risks

**R5: UI becomes cluttered with 15+ fields**
- **Probability:** Medium
- **Impact:** Low (minor UX issue)
- **Mitigation:** Logical field grouping; collapsible sections; visual hierarchy
- **Contingency:** Move Priority 3 fields to sub-collapsible; add filter/toggle for advanced fields

**R6: Schema changes during implementation**
- **Probability:** Low
- **Impact:** Medium (rework required)
- **Mitigation:** Early validation with stakeholders; locked schema after P1
- **Contingency:** Add new fields incrementally; maintain backward compatibility

---

## Decision Log

| Date | Decision | Rationale | Owner | Impact |
|------|----------|-----------|-------|--------|
| 2025-11-03 | Use nested `magento` object structure | Avoids namespace collisions with existing product fields; clear separation of concerns | @project-orchestrator-180 | Low |
| 2025-11-03 | Default state: collapsed | Reduces initial page load complexity; users opt-in to detailed info | @project-orchestrator-180 | Low |
| 2025-11-03 | 5 field groups vs. flat list | Improves scannability and cognitive load; clear information architecture | @project-orchestrator-180 | Medium |
| 2025-11-03 | Priority 1/2/3 tiering | Focuses effort on critical fields; allows graceful degradation if time-constrained | @project-orchestrator-180 | Medium |

---

## Communication Plan

### Daily Briefs (≤7 bullets)
- **Frequency:** After each phase completion or daily if phase >1 day
- **Format:** Markdown list (see template in DELIVERY-PLAN.yaml)
- **Audience:** @project-orchestrator-180, specialist agents

### Phase Readouts
- **Frequency:** End of each phase
- **Format:** Formal document (see deliverables)
- **Content:** What completed, evidence, blockers, risks, next steps

### Escalations
- **Critical issues:** Immediate (within 2 hours)
- **Blockers:** Same day
- **Minor issues:** Include in next daily brief

---

## Success Criteria (Project Sign-Off)

### Phase Completion Criteria
- ✅ **P1 Complete:** Schema definition approved, sample data validated, mapping rules documented
- ✅ **P2 Complete:** HTML sections implemented, badges render, responsive layout works, accessibility audit passes
- ✅ **P3 Complete:** All 2,815 products enhanced, validation report shows >98% consistency, backups created
- ✅ **P4 Complete:** QA report approved, all critical tests pass, no blockers

### Final Project Criteria
- ✅ All 2,815 products have Magento fields populated
- ✅ Magento section visible in all 4 product categories (General, Prescription, OTC, Edge Cases)
- ✅ Section positioned above Test Actions
- ✅ Collapsible with smooth animation
- ✅ Data accuracy >90%
- ✅ Page load time <2 seconds
- ✅ WCAG 2.1 AA compliance
- ✅ Zero JavaScript errors
- ✅ All specialist agents sign-off

---

## Next Steps

### Immediate Actions (Start P1)
1. **@agent-magento-expert:** Review user requirements and existing products-data.js structure
2. **@agent-magento-expert:** Begin P1-T1 (Define Magento Schema)
3. **@project-orchestrator-180:** Prepare P1-to-P2 handoff package
4. **All agents:** Review MAGENTO-SCHEMA-DELIVERY-PLAN.yaml for questions/clarifications

### Coordination
- **P1 Kickoff:** @agent-magento-expert to confirm start time and estimated completion
- **P1 → P2 Handoff:** Schedule review meeting after P1-T3 completes
- **Weekly Sync:** Optional if project spans >5 days

---

## Appendix: File Structure

```
/Users/carlsimpson/Documents/ukmeds-m2/frontend/docs/test-suite-v4.3.1/
├── TEST-PRODUCT-SUITE-v4.3.1.html (INPUT/OUTPUT - modified in P2)
├── products-data.js (INPUT/OUTPUT - enhanced in P3)
├── products-data.json (OUTPUT - backup in P3)
│
├── MAGENTO-SCHEMA-DELIVERY-PLAN.yaml (PROJECT - comprehensive plan)
├── PROJECT-SUMMARY.md (PROJECT - this file)
│
├── task-cards/
│   ├── P1-T1-schema-definition.json
│   ├── P1-T2-mock-data.json
│   ├── P1-T3-mapping-rules.json
│   ├── P2-T1-collapsible-component.json
│   ├── P2-T2-field-grouping.json
│   ├── P2-T3-badge-system.json
│   ├── P2-T4-html-implementation.json
│   ├── P3-T1-data-population-script.json
│   ├── P3-T2-manual-review.json
│   ├── P3-T3-validation.json
│   ├── P3-T4-backups.json
│   ├── P4-T1-functional-testing.json
│   ├── P4-T2-data-accuracy.json
│   ├── P4-T3-performance-testing.json
│   └── P4-T4-accessibility-audit.json
│
├── handoffs/
│   ├── P1-to-P2-handoff.md (Schema → UI Design)
│   ├── P2-to-P3-handoff.md (UI → Data Population)
│   └── P3-to-P4-QA-handoff.md (Implementation → QA)
│
├── deliverables/
│   ├── P1/
│   │   ├── MAGENTO-SCHEMA-DEFINITION.md
│   │   ├── schema-validation-rules.json
│   │   ├── sample-products-with-magento-fields.js
│   │   ├── data-mapping-rules.md
│   │   └── mapping-rules.json
│   │
│   ├── P2/
│   │   ├── magento-section-component.html
│   │   ├── badge-components.html
│   │   ├── field-grouping-design.md
│   │   ├── badge-accessibility-report.md
│   │   └── html-diff.patch
│   │
│   ├── P3/
│   │   ├── populate-magento-fields.js
│   │   ├── validate-magento-data.js
│   │   ├── validation-report.md
│   │   ├── manual-corrections-log.md
│   │   ├── validation-warnings.txt
│   │   └── data-enhancement-diff.patch
│   │
│   └── P4/
│       ├── functional-test-report.md
│       ├── data-accuracy-report.md
│       ├── performance-report.md
│       ├── accessibility-audit-report.md
│       ├── screenshots/
│       ├── lighthouse-report.json
│       ├── axe-results.json
│       └── FINAL-QA-REPORT.md
│
└── evidence/
    ├── logs/
    ├── screenshots/
    └── videos/
```

---

**Project Status:** 🟢 READY TO START
**Next Action:** @agent-magento-expert to begin P1-T1 (Schema Definition)
**Est. Completion:** 20-27 hours from start (3-4 days)

---

*Document maintained by @project-orchestrator-180*
*Last Updated: 2025-11-03*
