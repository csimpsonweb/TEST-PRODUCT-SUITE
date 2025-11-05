# Phase 1 to Phase 2 Handoff Package

**From:** @agent-magento-expert
**To:** @agent-frontend-docs-writer
**Date:** [To be completed after P1]
**Status:** PENDING

---

## Handoff Context

Phase 1 (Schema Design & Mock Data) has completed the Magento product schema definition with field names, types, validation rules, and sample data for 10 representative products. Phase 2 will use this schema to design and implement the UI components.

---

## Package Contents

### 1. MAGENTO-SCHEMA-DEFINITION.md
**Purpose:** Comprehensive documentation of all Magento fields
**Location:** `/Users/carlsimpson/Documents/ukmeds-m2/frontend/docs/test-suite-v4.3.1/MAGENTO-SCHEMA-DEFINITION.md`

**Contains:**
- Field names (snake_case): `product_type`, `medicine_classification`, `requires_prescription`, etc.
- Data types: string, number, boolean, enum, array, null
- Enum values: `medicine_classification: 'POM' | 'P' | 'GSL' | null`
- Validation rules: required fields, ranges, conditional logic
- Default values based on `consultation_type`
- Field interdependencies (e.g., POM → `requires_prescription=true`)
- Examples for each field

**Use for:**
- Understanding which fields to display in UI
- Determining field groupings (Product Type, Regulatory, Clinical, Restrictions, Stock)
- Designing badges (medicine classifications, stock status)
- Creating conditional rendering logic (x-if for nullable fields)

---

### 2. sample-products-with-magento-fields.js
**Purpose:** Reference implementation with 10 enhanced products
**Location:** `/Users/carlsimpson/Documents/ukmeds-m2/frontend/docs/test-suite-v4.3.1/sample-products-with-magento-fields.js`

**Contains:**
- 10 products with complete Magento data structure:
  - 3 prescription (Viagra, Finasteride, Orlistat)
  - 3 general consultations
  - 2 OTC
  - 2 edge cases (controlled drugs, BMI restrictions)
- Nested `magento` object with all Priority 1, 2, 3 fields
- Realistic values for testing UI components

**Use for:**
- Testing UI components with real data
- Validating field bindings: `x-text="product.magento.medicine_classification"`
- Designing badge logic based on actual enum values
- Testing responsive layouts with varying field content lengths

---

### 3. schema-validation-rules.json
**Purpose:** Machine-readable validation rules
**Location:** `/Users/carlsimpson/Documents/ukmeds-m2/frontend/docs/test-suite-v4.3.1/schema-validation-rules.json`

**Contains:**
- Required fields list
- Field dependencies (if controlled_drug_schedule exists → requires_prescription must be true)
- Enum value lists for dropdowns/badges
- Validation patterns (age ranges, BMI constraints)

**Use for:**
- Understanding conditional rendering logic
- Designing validation feedback in UI
- Creating tooltip/help text for complex fields

---

## Key Schema Highlights for UI Design

### Priority 1 Fields (Must Display)
1. **product_type** (enum): simple, configurable, virtual, bundle, grouped
   - Display as badge with icon
2. **medicine_classification** (enum): POM, P, GSL, null
   - Display as prominent badge (purple=POM, blue=P, green=GSL)
3. **requires_prescription** (boolean): true, false
   - Display as badge with Rx icon
4. **minimum_age** (number): 16, 18, 21, null
   - Display with warning icon if set
5. **stock_status** (enum): in_stock, out_of_stock, on_backorder
   - Display as colored badge (green, red, amber)

### Priority 2 Fields (Should Display)
6. **active_ingredient** (string): e.g., "Sildenafil", "Orlistat"
7. **strength** (string): e.g., "50mg", "120mg"
8. **dosage_form** (string): tablet, capsule, cream, gel, patch
9. **gender_restriction** (enum): male, female, none
10. **tax_class_id** (enum): exempt, standard_rate, zero_rate

### Priority 3 Fields (Nice-to-Have)
11. **pregnancy_category** (enum): safe, caution, contraindicated, unknown
12. **atc_code** (string): WHO classification (e.g., "A08AB01")
13. **max_order_qty** (number): maximum units per order
14. **controlled_drug_schedule** (enum): CD2, CD3, CD4, CD5, null
15. **bmi_minimum/maximum** (number): for weight loss products

---

## Field Grouping Recommendations

### Group 1: Product Type & Catalog (Gray background)
- product_type
- visibility
- status

### Group 2: Regulatory Classification (Blue background)
- medicine_classification (PROMINENT)
- requires_prescription (PROMINENT)
- controlled_drug_schedule

### Group 3: Clinical Information (Purple background)
- active_ingredient
- strength
- dosage_form
- pack_size
- atc_code
- therapeutic_class

### Group 4: Restrictions & Compliance (Amber background)
- minimum_age (with warning icon)
- maximum_age
- gender_restriction
- pregnancy_category
- breastfeeding_safe
- requires_bmi_check
- bmi_minimum/maximum
- contraindications
- drug_interactions

### Group 5: Stock & Inventory (Green background)
- stock_status (PROMINENT)
- qty
- manage_stock
- max_order_qty
- tax_class_id
- repeat_supply_interval_days

---

## Badge Design Requirements

### Medicine Classification Badges
- **POM**: Purple background, white text, Rx icon, `bg-purple-100 text-purple-800`
- **P**: Blue background, white text, pill icon, `bg-blue-100 text-blue-800`
- **GSL**: Green background, white text, shopping cart icon, `bg-green-100 text-green-800`

### Stock Status Badges
- **in_stock**: Green `bg-green-100 text-green-800` with checkmark icon
- **out_of_stock**: Red `bg-red-100 text-red-800` with X icon
- **on_backorder**: Amber `bg-amber-100 text-amber-800` with clock icon

### Controlled Drug Badges
- **CD2/CD3/CD4/CD5**: Red `bg-red-100 text-red-800` with shield icon

### Restriction Badges
- **Age restriction**: Amber `bg-amber-100 text-amber-800` with warning triangle icon
- **Gender restriction**: Blue/Pink with gender icons
- **Pregnancy contraindicated**: Red with warning icon

---

## UI/UX Requirements

### Positioning
- Magento section MUST appear ABOVE "Test Actions" section
- Insert before line ~861, ~1130, ~1399, ~1668 in HTML (all 4 product categories)

### Interaction
- Default state: **COLLAPSED** (magentoInfoExpanded = false)
- Collapsible button with heading "Magento Product Information"
- Database/server icon next to heading
- Chevron icon rotates 180° on expand
- Alpine.js x-collapse for smooth animation (<100ms)

### Responsive Layout
- Mobile (<768px): 1 column, stacked groups
- Desktop (≥768px): 2 columns, grid layout

### Accessibility
- Collapsible button: `aria-expanded`, `aria-label="Toggle Magento product information"`
- Keyboard navigation: Tab to button, Enter/Space to toggle
- Color contrast: All badges meet 4.5:1 ratio
- Non-color indicators: Icons in badges for accessibility

### Visual Hierarchy
- Use h5 for section heading: "Magento Product Information"
- Use h6 for group headings: "Product Type & Catalog", "Regulatory Classification", etc.
- Prominent fields (medicine_classification, stock_status) should be larger/bolder
- Subtle borders between groups: `border border-gray-200`

---

## Technical Implementation Notes

### Alpine.js Data Binding
```javascript
// Add to Alpine.js x-data
magentoInfoExpanded: false

// Field bindings
x-text="product.magento.medicine_classification"
x-text="product.magento.active_ingredient"
x-text="product.magento.minimum_age + '+'"
```

### Conditional Rendering
```html
<!-- Only show if field exists -->
<div x-show="product.magento.controlled_drug_schedule">
  <span x-text="product.magento.controlled_drug_schedule"></span>
</div>

<!-- Badge with conditional color -->
<span
  :class="{
    'bg-purple-100 text-purple-800': product.magento.medicine_classification === 'POM',
    'bg-blue-100 text-blue-800': product.magento.medicine_classification === 'P',
    'bg-green-100 text-green-800': product.magento.medicine_classification === 'GSL'
  }"
  x-text="product.magento.medicine_classification"
></span>
```

### Responsive Grid
```html
<div class="grid grid-cols-1 md:grid-cols-2 gap-4">
  <!-- Groups -->
</div>
```

---

## Acceptance Criteria for Phase 2

Your UI implementation will be considered complete when:

1. **Structural**
   - Magento section present in all 4 product categories (General, Prescription, OTC, Edge Cases)
   - Section positioned ABOVE Test Actions section
   - Collapsible button with heading and icon

2. **Functional**
   - Expand/collapse works with x-collapse animation
   - Default state is collapsed
   - All field bindings display product.magento.* data correctly
   - Conditional rendering (x-if, x-show) works for nullable fields

3. **Visual**
   - Fields grouped into 5 logical categories with distinct backgrounds
   - Badges render with correct colors and icons
   - Responsive layout: 1 col mobile, 2 cols desktop
   - Visual hierarchy clear (h5, h6, bold for prominent fields)

4. **Accessibility**
   - aria-expanded and aria-label present on collapsible button
   - Keyboard navigation works (Tab, Enter/Space)
   - Color contrast meets WCAG 2.1 AA (4.5:1)
   - Non-color indicators (icons) in badges

5. **Quality**
   - No JavaScript errors in browser console
   - Smooth animation (<100ms)
   - Works in Chrome, Firefox, Safari, Edge
   - Mobile responsive (320px to 1920px)

---

## Questions for @agent-frontend-docs-writer

Before starting implementation, please confirm:

1. Are the field groupings logical and clear?
2. Do badge color schemes work for color-blind users (with icons)?
3. Should any fields have tooltips/help text for complex terminology (e.g., ATC codes)?
4. Are there any fields that should be hidden by default (too technical)?
5. Should Priority 3 fields be in a separate sub-collapsible section?

---

## Next Steps

1. Review this handoff package thoroughly
2. Design UI component structure (HTML/Tailwind/Alpine)
3. Create badge system with accessibility considerations
4. Implement in TEST-PRODUCT-SUITE-v4.3.1.html (all 4 sections)
5. Test with sample products from sample-products-with-magento-fields.js
6. Generate deliverables: field-grouping-design.md, badge-components.html, html-diff.patch
7. Handoff to @agent-magento-expert for data population (Phase 3)

---

## Support & Contact

For questions or clarifications during implementation:
- Schema questions → @agent-magento-expert
- Project coordination → @project-orchestrator-180
- Accessibility concerns → @agent-validation-truth-auditor-180 (early feedback)

**Target Completion:** Phase 2 should complete within 6-8 hours of starting.

---

**Handoff Status:** ⏸️ PENDING (will be marked COMPLETE after P1 deliverables approved)
