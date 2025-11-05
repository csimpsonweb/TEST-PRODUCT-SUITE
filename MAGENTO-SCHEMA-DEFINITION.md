# Magento 2.4.8 Enhanced Product Schema Definition

**Project:** UKMeds TEST-PRODUCT-SUITE v4.3.1 - Magento Schema Enhancement
**Version:** 1.0
**Created:** 2025-11-03
**Target Platform:** Magento 2.4.8 / PHP 8.4
**Healthcare Compliance:** MHRA, GPhC, UK Medicine Regulations

---

## Overview

This document defines the comprehensive Magento product schema for UK healthcare e-commerce. All 2,815 products in the test suite will have a nested `magento` object containing regulatory, clinical, and compliance fields required for:

- **MHRA compliance** (Medicine classification: POM, P, GSL, Controlled Drugs)
- **Clinical safety** (Age restrictions, gender restrictions, pregnancy categories, BMI checks)
- **E-commerce functionality** (Stock status, tax classification, quantity limits)
- **Healthcare workflows** (Prescription requirements, consultation types, regulatory logging)

---

## Schema Structure

```javascript
{
  sku: 'PRODUCT-SKU',
  name: 'Product Name',
  // ... existing fields ...

  magento: {
    // Priority 1 (Essential) - 5 fields
    product_type: 'simple',
    medicine_classification: 'POM',
    requires_prescription: true,
    minimum_age: 18,
    stock_status: 'in_stock',

    // Priority 2 (Important) - 5 fields
    active_ingredient: 'Sildenafil',
    strength: '50mg',
    dosage_form: 'tablet',
    gender_restriction: 'male_only',
    tax_class_id: 0,

    // Priority 3 (Enhanced) - 10+ fields
    pregnancy_category: 'X',
    atc_code: 'G04BE03',
    max_order_qty: 12,
    controlled_drug_schedule: null,
    requires_bmi_check: false,
    bmi_restrictions: null,
    pack_size: '4 tablets',
    therapeutic_class: 'Erectile Dysfunction',
    breastfeeding_safe: false,
    contraindications: ['Nitrate medications', 'Severe heart failure'],
    drug_interactions: ['Nitrates', 'Alpha-blockers'],
    repeat_supply_interval_days: 28
  }
}
```

---

## Field Specifications

### PRIORITY 1: Essential Fields (Required for all products)

#### 1. `product_type`
**Data Type:** `string` (enum)
**Valid Values:**
- `'simple'` - Single product with no variations
- `'configurable'` - Product with size/strength options (e.g., 25mg/50mg/100mg)
- `'virtual'` - Non-physical product (e.g., consultations, digital prescriptions)
- `'bundle'` - Product bundle (e.g., starter pack with multiple items)
- `'grouped'` - Related products grouped together

**Default Value:** `'simple'`

**Description:** Magento product type that determines how the product is displayed and purchased. Most healthcare products are simple (single SKU) or configurable (multiple strengths).

**Validation Rules:**
- Required field (cannot be null)
- Must be one of the valid enum values
- Configurable products must have associated child products

**Examples:**
- `'simple'` - Orlistat 120mg capsules (single strength only)
- `'configurable'` - Viagra (25mg/50mg/100mg strength options)
- `'virtual'` - Weight loss consultation (no physical delivery)
- `'bundle'` - Champix Starter Pack (multiple week supplies)

**Mapping Logic:**
- Products with multiple strength options in name → `'configurable'`
- Consultation-only products → `'virtual'`
- Products with "pack" or "kit" in name → `'bundle'`
- Default → `'simple'`

---

#### 2. `medicine_classification`
**Data Type:** `string` (enum) | `null`
**Valid Values:**
- `'POM'` - Prescription Only Medicine (requires GP authorization)
- `'P'` - Pharmacy Medicine (requires pharmacist consultation)
- `'GSL'` - General Sales List (no professional supervision required)
- `'CD2'` - Controlled Drug Schedule 2 (e.g., morphine, fentanyl)
- `'CD3'` - Controlled Drug Schedule 3 (e.g., tramadol, gabapentin)
- `'CD4'` - Controlled Drug Schedule 4 (e.g., benzodiazepines)
- `'CD5'` - Controlled Drug Schedule 5 (e.g., codeine preparations)
- `null` - Non-medicine products (vitamins, supplements, test kits)

**Default Value:** Derived from `consultation_type`:
- `consultation_type: 'prescription'` → `'POM'`
- `consultation_type: 'general'` → `'P'` (verify based on product name)
- `consultation_type: 'otc'` → `'GSL'`

**Description:** UK MHRA medicine classification that determines legal requirements for supply. This is the most critical regulatory field.

**Validation Rules:**
- Must be valid enum value or null
- If `'POM'` or `'CD*'`, then `requires_prescription` must be `true`
- Controlled drugs (`'CD2'`-`'CD5'`) must have `controlled_drug_schedule` populated
- Cannot change classification without regulatory approval

**Regulatory Notes:**
- **POM:** Requires valid prescription from UK-registered GP or consultation with UKMeds doctor
- **P:** Requires pharmacist consultation (can be online questionnaire reviewed by pharmacist)
- **GSL:** No consultation required, but may have age restrictions
- **CD2-CD5:** Special handling, storage, and record-keeping requirements per Misuse of Drugs Regulations

**Examples:**
- `'POM'` - Sildenafil (Viagra), Finasteride, Orlistat 120mg
- `'P'` - Omeprazole 20mg (OTC version), Cetirizine 10mg
- `'GSL'` - Paracetamol, Ibuprofen, Vitamin D
- `'CD3'` - Tramadol, Gabapentin, Pregabalin
- `null` - Blood pressure monitors, pregnancy tests, supplements

---

#### 3. `requires_prescription`
**Data Type:** `boolean`
**Valid Values:** `true` | `false`

**Default Value:** Derived from `medicine_classification`:
- `'POM'` → `true`
- `'CD*'` → `true`
- `'P'` → `true` (UK law requires consultation for P medicines online)
- `'GSL'` → `false`
- `null` → `false`

**Description:** Whether the product requires a prescription (existing or issued by UKMeds doctor) before dispensing. This drives the consultation workflow.

**Validation Rules:**
- Required field (cannot be null)
- If `medicine_classification` is `'POM'` or `'CD*'`, must be `true`
- If `true`, product must have consultation questions defined

**Clinical Workflow:**
- `true` → Customer completes medical questionnaire → Doctor reviews → Prescription issued/approved → Dispense
- `false` → Customer adds to cart → Checkout directly (may still have age/quantity restrictions)

**Examples:**
- `true` - All POM and P medicines (Viagra, Finasteride, Omeprazole)
- `false` - GSL medicines (Paracetamol), non-medicine products (vitamins)

---

#### 4. `minimum_age`
**Data Type:** `integer` | `null`
**Valid Values:** `6`, `12`, `16`, `18`, `21`, `null`
**Unit:** Years

**Default Value:** Derived from `medicine_classification` and `constraints`:
- `'POM'` → `18` (unless specific medical indication allows younger)
- `'CD*'` → `18` (controlled drugs)
- `'P'` → `16` (unless specific restriction)
- `'GSL'` → `null` or specific age if pediatric use contraindicated
- Parse `constraints` array for age patterns (e.g., 'Age 18+' → `18`)

**Description:** Minimum age (in years) required to purchase the product. Used for age verification during checkout.

**Validation Rules:**
- Must be positive integer or null
- Common values: 6, 12, 16, 18, 21 (align with UK legal age boundaries)
- If set, age verification must be enforced at checkout
- Cannot be lower than legal minimum for medicine classification

**Age Verification Logic:**
- If `minimum_age` is set, require date of birth entry
- Calculate age from DOB
- Block checkout if customer age < `minimum_age`
- Display age restriction badge on product page

**Examples:**
- `18` - Viagra (erectile dysfunction, adult-only)
- `18` - Orlistat (BMI-based weight loss, adult-only)
- `16` - Omeprazole (acid reflux)
- `12` - Salbutamol inhaler (asthma, with parental consent if under 18)
- `6` - Cetirizine (allergy relief, pediatric use allowed)
- `null` - Vitamins, supplements (no age restriction)

---

#### 5. `stock_status`
**Data Type:** `string` (enum)
**Valid Values:**
- `'in_stock'` - Available for immediate dispatch
- `'out_of_stock'` - Not available, show notification signup
- `'on_backorder'` - Temporarily out of stock, expected restock date known
- `'discontinued'` - Product permanently discontinued
- `'preorder'` - Not yet released, accepting pre-orders

**Default Value:** `'in_stock'` (unless product name contains 'discontinued', 'unavailable', or edge case)

**Description:** Current stock availability status. Drives "Add to Cart" button state and customer messaging.

**Validation Rules:**
- Required field (cannot be null)
- Must be one of valid enum values
- If `'out_of_stock'` or `'discontinued'`, disable "Add to Cart" button
- If `'on_backorder'`, show expected restock date

**E-commerce Behavior:**
- `'in_stock'` → Enable "Add to Cart", show "In Stock" badge (green)
- `'out_of_stock'` → Disable "Add to Cart", show "Notify Me" button (red)
- `'on_backorder'` → Enable "Add to Cart", show "Expected: [date]" (amber)
- `'discontinued'` → Disable "Add to Cart", show alternative products (gray)
- `'preorder'` → Enable "Pre-Order" button, show release date (blue)

**Examples:**
- `'in_stock'` - Most products (default)
- `'out_of_stock'` - EDGE-CASE-001 (test out of stock messaging)
- `'discontinued'` - Older medicine formulations being phased out

---

### PRIORITY 2: Important Fields (Should have for complete product data)

#### 6. `active_ingredient`
**Data Type:** `string` | `null`
**Valid Values:** Free text (medication name in generic/chemical form)

**Default Value:** Extract from product name using pattern matching:
- "Viagra" → `'Sildenafil'`
- "Orlistat" → `'Orlistat'`
- "Finasteride" → `'Finasteride'`
- If extraction fails → `null` (requires manual entry)

**Description:** Primary active pharmaceutical ingredient (API) in generic/chemical name. Used for clinical safety checks (drug interactions, allergies).

**Validation Rules:**
- Should be non-empty string for medicine products
- Can be null for non-medicine products (vitamins may have multiple ingredients)
- Use International Nonproprietary Name (INN) where possible
- Single ingredient only (for combinations, use most significant ingredient)

**Clinical Use:**
- Drug interaction checking (cross-reference with customer medication list)
- Allergy screening (flag if customer allergic to ingredient)
- Duplicate therapy prevention (flag if customer already taking same ingredient)

**Examples:**
- `'Sildenafil'` - Viagra, Sildenafil generic
- `'Orlistat'` - Alli, Xenical, Orlistat generic
- `'Finasteride'` - Propecia, Finasteride generic
- `'Omeprazole'` - Losec, Omeprazole generic
- `'Salbutamol'` - Ventolin, Salbutamol generic
- `null` - Multivitamins (multiple active ingredients), medical devices

**Pattern Matching Rules:**
- If product name contains generic drug name → Use that name
- If brand name only → Map to generic (requires lookup table)
- If consultation product → Extract from description or name

---

#### 7. `strength`
**Data Type:** `string` | `null`
**Valid Values:** Dose strength with unit (e.g., "50mg", "10ml", "0.5%")
**Format:** `{number}{unit}` or `{number}{unit}/{number}{unit}` for combinations

**Default Value:** Extract from product name using regex pattern:
- Pattern: `\d+(\.\d+)?\s?(mg|mcg|g|ml|%|iu|units?)`
- "Viagra 50mg" → `'50mg'`
- "Salbutamol 100mcg" → `'100mcg'`
- If not found → `null`

**Description:** Concentration or dose strength of the active ingredient. Critical for dosing instructions and product differentiation.

**Validation Rules:**
- Must include numeric value and unit
- Common units: mg, mcg, g, ml, %, IU, units
- For configurable products, represent as range or options (e.g., "25mg/50mg/100mg")
- Null allowed for products without strength (e.g., medical devices)

**Examples:**
- `'50mg'` - Viagra 50mg tablets
- `'120mg'` - Orlistat 120mg capsules
- `'1mg'` - Finasteride 1mg tablets
- `'20mg'` - Omeprazole 20mg capsules
- `'100mcg'` - Salbutamol 100mcg inhaler
- `'0.025%'` - Tretinoin 0.025% gel
- `'25mg/50mg/100mg'` - Configurable Viagra with multiple strengths
- `null` - Medical devices, test kits, supplements without standardized strength

---

#### 8. `dosage_form`
**Data Type:** `string` (enum) | `null`
**Valid Values:**
- `'tablet'` - Solid oral dosage form, swallowed whole
- `'capsule'` - Gelatin shell containing powder/liquid
- `'cream'` - Semi-solid topical preparation
- `'gel'` - Transparent/translucent topical preparation
- `'ointment'` - Greasy topical preparation
- `'liquid'` - Oral liquid (solution, suspension, syrup)
- `'inhaler'` - Aerosol or powder inhaler for respiratory delivery
- `'injection'` - Parenteral administration (subcutaneous, intramuscular)
- `'patch'` - Transdermal delivery system
- `'spray'` - Nasal or throat spray
- `'suppository'` - Rectal or vaginal dosage form
- `'drops'` - Eye drops, ear drops
- `'lozenge'` - Dissolve in mouth
- `null` - Non-medicine products

**Default Value:** Extract from product name/description:
- Keywords: "tablets" → `'tablet'`, "capsules" → `'capsule'`, "cream" → `'cream'`
- Default for oral medicines → `'tablet'`
- If cannot determine → `null`

**Description:** Physical form of the medicine, determining route of administration and usage instructions.

**Validation Rules:**
- Must be valid enum value or null
- Must align with administration route and usage instructions
- Informs packaging, storage, and dispensing requirements

**Examples:**
- `'tablet'` - Viagra, Finasteride (swallow with water)
- `'capsule'` - Orlistat (swallow whole, do not open)
- `'inhaler'` - Salbutamol (inhale into lungs)
- `'gel'` - Tretinoin (apply topically to skin)
- `'cream'` - Hydrocortisone (apply to affected area)
- `'patch'` - Hyoscine (apply to skin behind ear)
- `'injection'` - Saxenda, Wegovy (subcutaneous self-injection)
- `null` - Medical devices, test kits

---

#### 9. `gender_restriction`
**Data Type:** `string` (enum) | `null`
**Valid Values:**
- `'male_only'` - Product only suitable for males (e.g., erectile dysfunction, male hair loss)
- `'female_only'` - Product only suitable for females (e.g., contraception, HRT, period delay)
- `'none'` - No gender restriction (suitable for any gender)
- `null` - Not applicable (non-medicine products)

**Default Value:** Derived from product type and `constraints`:
- Keywords in name: "erectile dysfunction", "viagra", "finasteride" → `'male_only'`
- Keywords: "contraceptive", "period", "menopause", "HRT" → `'female_only'`
- Parse `constraints` for "Male Only" → `'male_only'`, "Female Only" → `'female_only'`
- Default → `'none'`

**Description:** Gender-based suitability restriction. Some medicines are only licensed for specific genders due to medical/hormonal effects.

**Validation Rules:**
- Must be valid enum value or null
- If set to `'male_only'` or `'female_only'`, enforce gender verification at checkout
- Display gender restriction badge on product page

**Clinical Rationale:**
- **Male only:** Erectile dysfunction treatments (Sildenafil, Tadalafil), male pattern baldness (Finasteride)
- **Female only:** Hormonal contraception, HRT, period delay, pregnancy/breastfeeding products
- **None:** Antibiotics, pain relief, allergy treatments, most general medicines

**Examples:**
- `'male_only'` - Viagra (Sildenafil), Finasteride, Cialis (Tadalafil)
- `'female_only'` - Norethisterone (period delay), Combined pill, HRT patches
- `'none'` - Omeprazole, Cetirizine, Salbutamol, Orlistat (can be used by any gender)
- `null` - Vitamins, supplements, medical devices

---

#### 10. `tax_class_id`
**Data Type:** `integer` (enum)
**Valid Values:**
- `0` - Taxable (20% VAT standard rate)
- `2` - Zero-rated (0% VAT - medicines, medical devices)
- `4` - Exempt (no VAT - education, healthcare services)

**Default Value:** Derived from `medicine_classification`:
- `'POM'` → `2` (zero-rated - prescription medicines exempt from VAT)
- `'P'` → `2` (zero-rated - pharmacy medicines exempt from VAT)
- `'GSL'` → `0` or `2` (depends on product - most GSL medicines are zero-rated)
- `null` → `0` (standard rate for non-medicines like supplements)

**Description:** UK VAT tax classification. Most medicines are zero-rated (0% VAT) under UK tax law, but supplements and non-medicines are standard-rated (20% VAT).

**Validation Rules:**
- Required field (cannot be null)
- Must be valid Magento tax class ID
- POM and P medicines must be zero-rated (legal requirement)
- Display VAT status on product page and invoices

**UK VAT Rules (HMRC):**
- **Zero-rated (0%):** Prescription medicines (POM), pharmacy medicines (P), most GSL medicines, medical devices
- **Standard-rated (20%):** Vitamins, supplements, herbal remedies, cosmetics, non-medical products
- **Exempt:** Healthcare services, education (rarely used in e-commerce)

**Examples:**
- `2` (zero-rated) - Viagra, Finasteride, Orlistat, Omeprazole, Salbutamol
- `0` (standard rate) - Multivitamins, omega-3 supplements, protein powders
- `2` (zero-rated) - Blood pressure monitors, glucose meters (medical devices)

**Implementation Note:**
- Magento tax class IDs are configured in `Stores > Configuration > Tax > Tax Classes`
- Map integer IDs to meaningful names for clarity in test suite
- Include VAT calculation in order totals and invoicing

---

### PRIORITY 3: Enhanced Fields (Nice-to-have for comprehensive product data)

#### 11. `pregnancy_category`
**Data Type:** `string` (enum) | `null`
**Valid Values:**
- `'safe'` - Safe for use during pregnancy
- `'caution'` - Use only if benefit outweighs risk (requires doctor approval)
- `'contraindicated'` - Do not use during pregnancy (teratogenic/harmful)
- `'unknown'` - Safety not established, insufficient data
- `null` - Not applicable (non-medicine, male-only products)

**Default Value:**
- Female-only hormonal products → `'contraindicated'` or `'caution'`
- Finasteride → `'contraindicated'` (teratogenic - Category X)
- Retinoids (Tretinoin) → `'contraindicated'` (teratogenic)
- Most other products → `'unknown'` or `null`

**Description:** Safety classification for use during pregnancy. Critical for female patients of childbearing age. Based on UK SPC (Summary of Product Characteristics) or FDA pregnancy categories.

**Validation Rules:**
- If `'contraindicated'`, must have pregnancy screening question in consultation
- Display warning badge on product page for contraindicated products
- Female customers of childbearing age (16-50) should be asked about pregnancy status

**Clinical Use Cases:**
- **Contraindicated:** Finasteride (teratogenic - causes male fetal abnormalities), Tretinoin, Isotretinoin, some antibiotics
- **Caution:** Some antihypertensives, certain pain medications (doctor must weigh risk/benefit)
- **Safe:** Paracetamol (in recommended doses), some antibiotics (penicillins)

**Examples:**
- `'contraindicated'` - Finasteride (causes birth defects in male fetuses), Tretinoin, Isotretinoin
- `'caution'` - Salbutamol (use if asthma control needed), certain antibiotics
- `'safe'` - Paracetamol, folic acid, prenatal vitamins
- `'unknown'` - Newer medications without pregnancy studies
- `null` - Viagra (male-only), medical devices, vitamins

---

#### 12. `atc_code`
**Data Type:** `string` | `null`
**Valid Values:** WHO Anatomical Therapeutic Chemical (ATC) code (alphanumeric, 7 characters)
**Format:** `{Letter}{2 digits}{Letter}{Letter}{2 digits}` (e.g., "G04BE03")

**Default Value:** `null` (requires manual mapping or API lookup)

**Description:** WHO ATC classification code for systematic categorization of medicines. Used for drug interaction checking, therapeutic grouping, and clinical analytics.

**ATC Code Structure:**
- Level 1 (1st character): Anatomical main group (e.g., G = Genito-urinary system)
- Level 2 (2-3): Therapeutic subgroup (04 = Urologicals)
- Level 3 (4th character): Pharmacological subgroup (B = Urinary antispasmodics)
- Level 4 (4-5): Chemical subgroup (E = Drugs for erectile dysfunction)
- Level 5 (6-7): Chemical substance (03 = Sildenafil)

**Validation Rules:**
- Must be valid ATC code format or null
- Can have multiple ATC codes for combination products (separate with comma)
- Lookup via WHO ATC database: https://www.whocc.no/atc_ddd_index/

**Examples:**
- `'G04BE03'` - Sildenafil (Viagra) - Genito-urinary / Erectile dysfunction
- `'A08AB01'` - Orlistat - Alimentary tract / Anti-obesity preparations
- `'D10AD04'` - Finasteride - Dermatologicals / Anti-acne preparations (when used for hair loss: D11AX10)
- `'A02BC01'` - Omeprazole - Alimentary tract / Proton pump inhibitors
- `'R03AC02'` - Salbutamol - Respiratory / Beta-2 agonists
- `'D10AD01'` - Tretinoin - Dermatologicals / Retinoids for acne
- `null` - Supplements, medical devices (no ATC code assigned)

---

#### 13. `max_order_qty`
**Data Type:** `integer` | `null`
**Valid Values:** Positive integer (maximum units per order)
**Unit:** Number of units (tablets, capsules, packs)

**Default Value:**
- Controlled drugs → Low limit (e.g., 28-30 days supply)
- High-risk medicines → Moderate limit (e.g., 28-84 days supply)
- General medicines → `999` (effectively unlimited)
- Parse `constraints` for quantity limits (e.g., "Max 4 tablets" → `4`)

**Description:** Maximum quantity that can be ordered in a single transaction. Used for:
- **Safety:** Limit overdose risk for dangerous medicines
- **Abuse prevention:** Restrict controlled drugs and high-abuse potential medicines
- **Clinical appropriateness:** Ensure regular doctor review for chronic conditions
- **Regulatory compliance:** Controlled drugs have legal quantity limits

**Validation Rules:**
- Must be positive integer or null
- If set, enforce at cart level (block checkout if quantity exceeds limit)
- Display quantity limit message on product page
- For configurable products, limit applies to total units across all variants

**Quantity Limit Rationale:**
- **4-8 tablets:** Erectile dysfunction medicines (Viagra) - limit to per-occasion use
- **28-30 units:** Controlled drugs, high-risk medicines - monthly supply only
- **84 units:** Chronic condition medicines - 3-month supply
- **999 or null:** General medicines, supplements - no effective limit

**Examples:**
- `4` - Viagra (Sildenafil) - 4 tablets max (UK OTC license limit)
- `12` - Sumatriptan (migraine) - 6 doses max per month (2 tablets per dose)
- `84` - Orlistat - 84 capsules (28 days supply at 3 capsules/day)
- `28` - Tramadol (CD3) - 28 tablets (monthly supply for controlled drug)
- `2` - Salbutamol inhalers - 2 inhalers max (safety limit)
- `999` - Vitamins, supplements - no practical limit
- `null` - Medical devices, test kits - no quantity restriction

---

#### 14. `controlled_drug_schedule`
**Data Type:** `string` (enum) | `null`
**Valid Values:**
- `'CD2'` - Schedule 2 (e.g., morphine, fentanyl, cocaine) - Strictest controls
- `'CD3'` - Schedule 3 (e.g., tramadol, gabapentin, pregabalin) - Moderate controls
- `'CD4'` - Schedule 4 (e.g., benzodiazepines, anabolic steroids) - Light controls
- `'CD5'` - Schedule 5 (e.g., low-dose codeine, pholcodine) - Minimal controls
- `null` - Not a controlled drug (most medicines)

**Default Value:** `null` (requires manual classification based on UK Misuse of Drugs Regulations 2001)

**Description:** UK Controlled Drug schedule under Misuse of Drugs Act 1971 and Misuse of Drugs Regulations 2001. Determines legal requirements for prescribing, dispensing, storage, and record-keeping.

**Validation Rules:**
- If set (not null), `medicine_classification` must be `'CD2'`-`'CD5'` (match schedule number)
- If set, `requires_prescription` must be `true`
- If set, `max_order_qty` should be low (typically 28-30 days supply)
- Display prominent controlled drug warning badge (red with shield icon)

**Legal Requirements by Schedule:**
- **CD2:** Special prescription requirements, safe custody storage, strict record-keeping (28-day supply max)
- **CD3:** Prescription required, record-keeping, 28-day supply limit
- **CD4:** Prescription required, minimal record-keeping (e.g., benzodiazepines)
- **CD5:** Prescription may be required, minimal controls (e.g., codeine linctus)

**UK Controlled Drugs (Examples):**
- **CD2:** Morphine, oxycodone, fentanyl, amphetamines, cocaine (NOT typically in UKMeds product range)
- **CD3:** Tramadol, gabapentin, pregabalin, buprenorphine, temazepam
- **CD4:** Benzodiazepines (diazepam, lorazepam), zaleplon, zolpidem
- **CD5:** Codeine preparations (<12.8mg per dose), pholcodine cough syrup

**Examples (UKMeds Context):**
- `'CD3'` - Tramadol (if in product range - pain relief)
- `'CD3'` - Gabapentin, Pregabalin (if in range - neuropathic pain)
- `'CD4'` - Diazepam (if in range - anxiety, muscle spasms)
- `null` - All POM/P/GSL non-controlled medicines (99% of UKMeds products)

**Implementation Note:**
- UKMeds primarily focuses on POM/P medicines for common conditions (ED, hair loss, acne, weight loss)
- Controlled drugs are generally NOT part of the product range due to special handling requirements
- This field is included for completeness and edge case testing
- If a CD product is added, must implement CD register, safe storage, and enhanced prescription verification

---

#### 15. `requires_bmi_check`
**Data Type:** `boolean`
**Valid Values:** `true` | `false`

**Default Value:** Derived from product type and `constraints`:
- Product name contains "weight loss", "orlistat", "saxenda", "wegovy" → `true`
- `constraints` contains "BMI" → `true`
- Default → `false`

**Description:** Whether the product requires BMI (Body Mass Index) calculation and validation before prescribing. Specific to weight loss medicines with BMI-based eligibility criteria.

**Validation Rules:**
- If `true`, consultation must include height and weight questions
- If `true`, `bmi_restrictions` should be populated with min/max values
- BMI calculation: BMI = weight (kg) / (height (m))²
- Display BMI eligibility criteria on product page

**Clinical Rationale:**
- **Orlistat 120mg:** Licensed for BMI ≥28 with risk factors (diabetes, hypertension) OR BMI ≥30
- **Saxenda (Liraglutide):** Licensed for BMI ≥30 (or ≥27 with comorbidities)
- **Wegovy (Semaglutide):** Licensed for BMI ≥30 (or ≥27 with weight-related conditions)
- Weight loss medicines are only appropriate for patients with clinical obesity

**BMI Categories (WHO):**
- Underweight: BMI <18.5
- Normal: BMI 18.5-24.9
- Overweight: BMI 25-29.9
- Obese Class I: BMI 30-34.9
- Obese Class II: BMI 35-39.9
- Obese Class III: BMI ≥40

**Examples:**
- `true` - Orlistat 120mg (requires BMI ≥28 or ≥30)
- `true` - Saxenda, Wegovy (requires BMI ≥30 or ≥27 with comorbidities)
- `false` - All other medicines (BMI not relevant for eligibility)

---

#### 16. `bmi_restrictions`
**Data Type:** `object` | `null`
**Structure:**
```javascript
{
  minimum: 28,  // Minimum BMI required (integer or float)
  maximum: null, // Maximum BMI allowed (or null for no upper limit)
  notes: 'BMI ≥28 with risk factors OR ≥30 without' // Eligibility details
}
```

**Default Value:**
- If `requires_bmi_check: true` → Populate based on product
- Orlistat → `{ minimum: 28, maximum: null, notes: 'BMI ≥28 with comorbidities OR ≥30' }`
- Otherwise → `null`

**Description:** Specific BMI requirements for eligibility. Only populated if `requires_bmi_check: true`.

**Validation Rules:**
- If `requires_bmi_check: true`, this field should not be null
- `minimum` must be realistic (typically 27-30 for weight loss medicines)
- `maximum` is usually null (no upper BMI limit)
- Display BMI eligibility on product page and in consultation

**Product-Specific BMI Criteria:**
- **Orlistat 120mg (Xenical):** BMI ≥28 with diabetes/hypertension/dyslipidemia OR BMI ≥30
- **Orlistat 60mg (Alli):** BMI ≥28 (OTC version, lower dose)
- **Saxenda (Liraglutide):** BMI ≥30 OR BMI ≥27 with weight-related conditions
- **Wegovy (Semaglutide):** BMI ≥30 OR BMI ≥27 with weight-related comorbidities

**Examples:**
```javascript
// Orlistat 120mg
{
  minimum: 28,
  maximum: null,
  notes: 'BMI ≥28 with type 2 diabetes, hypertension, or high cholesterol; OR BMI ≥30'
}

// Saxenda
{
  minimum: 27,
  maximum: null,
  notes: 'BMI ≥30; OR BMI ≥27 with weight-related comorbidities (type 2 diabetes, pre-diabetes, hypertension, dyslipidemia, obstructive sleep apnea)'
}

// Non-weight-loss product
null
```

---

#### 17. `pack_size`
**Data Type:** `string` | `null`
**Valid Values:** Free text describing pack contents (e.g., "28 tablets", "1 inhaler (200 doses)")

**Default Value:** Extract from product name/description or `null`

**Description:** Number of units (tablets, capsules, doses) in the pack. Used for:
- Days supply calculation (pack_size ÷ daily dose = days supply)
- Pricing comparison (price per unit)
- Refill reminders (alert before running out)

**Examples:**
- `'4 tablets'` - Viagra 50mg 4-pack
- `'28 tablets'` - Finasteride 1mg monthly supply
- `'84 capsules'` - Orlistat 120mg (28 days at 3 capsules/day)
- `'1 inhaler (200 doses)'` - Salbutamol inhaler
- `'30g tube'` - Tretinoin gel
- `'1 pack (5 patches)'` - Hyoscine travel sickness patches
- `null` - Medical devices, consultations

---

#### 18. `therapeutic_class`
**Data Type:** `string` | `null`
**Valid Values:** Free text (therapeutic category for grouping/filtering)

**Default Value:** Derive from product name or ATC code level 2

**Description:** High-level therapeutic category for product grouping, filtering, and clinical safety checks. Less granular than ATC code, more user-friendly.

**Examples:**
- `'Erectile Dysfunction'` - Sildenafil, Tadalafil
- `'Weight Loss'` - Orlistat, Saxenda, Wegovy
- `'Hair Loss (Male Pattern Baldness)'` - Finasteride, Minoxidil
- `'Acne Treatment'` - Tretinoin, Isotretinoin
- `'Asthma & COPD'` - Salbutamol, Beclometasone
- `'Migraine Relief'` - Sumatriptan, Rizatriptan
- `'Acid Reflux (GORD)'` - Omeprazole, Lansoprazole
- `'Allergy Relief'` - Cetirizine, Loratadine
- `'Smoking Cessation'` - Champix (Varenicline), Nicotine replacement
- `'Contraception'` - Combined pill, POP, emergency contraception
- `null` - Medical devices, vitamins

---

#### 19. `breastfeeding_safe`
**Data Type:** `boolean` | `null`
**Valid Values:** `true` (safe), `false` (not safe/avoid), `null` (unknown or not applicable)

**Default Value:**
- Known safe medicines → `true` (e.g., paracetamol, certain antibiotics)
- Known contraindicated → `false` (e.g., finasteride, hormonal contraceptives)
- Most medicines → `null` (case-by-case assessment needed)

**Description:** Whether the medicine is safe during breastfeeding. Based on BNF (British National Formulary) guidance and manufacturer SPC.

**Clinical Use:**
- If `false`, add to consultation screening questions for breastfeeding mothers
- If uncertain (`null`), advise consultation with doctor/pharmacist

**Examples:**
- `true` - Paracetamol, ibuprofen (in normal doses)
- `false` - Finasteride (contraindicated), combined hormonal contraceptives, retinoids
- `null` - Most medicines (individual risk/benefit assessment needed)

---

#### 20. `contraindications`
**Data Type:** `array` of strings | `null`
**Valid Values:** List of medical conditions/medications that make product unsuitable

**Default Value:** `null` (requires manual entry from SPC)

**Description:** Medical conditions or medications that absolutely prohibit use of this product. Used for clinical safety screening in consultation questionnaire.

**Validation Rules:**
- If populated, must be included in consultation questions (screening for contraindications)
- Display as warnings on product information page

**Examples:**
```javascript
// Sildenafil (Viagra)
['Nitrate medications', 'Severe heart failure', 'Recent stroke or heart attack', 'Severe liver impairment', 'Hypotension (<90/50 mmHg)']

// Orlistat
['Chronic malabsorption syndrome', 'Cholestasis', 'Pregnancy', 'Breastfeeding']

// Finasteride
['Women of childbearing age', 'Pregnancy', 'Severe liver impairment']

// Omeprazole
['Allergy to proton pump inhibitors', 'Taking nelfinavir (HIV medication)']

// Most products
null
```

---

#### 21. `drug_interactions`
**Data Type:** `array` of strings | `null`
**Valid Values:** List of medications that interact with this product

**Default Value:** `null` (requires manual entry from SPC/BNF)

**Description:** Medications that may interact with this product, requiring dose adjustment, monitoring, or avoidance. Used for screening customer medication lists.

**Interaction Severity (not stored, but informs clinical review):**
- **Major:** Contraindicated combination (do not prescribe together)
- **Moderate:** Use with caution, may need monitoring or dose adjustment
- **Minor:** Minimal clinical significance, informational only

**Examples:**
```javascript
// Sildenafil (Viagra)
['Nitrates', 'Alpha-blockers', 'Other PDE5 inhibitors', 'Riociguat', 'CYP3A4 inhibitors (ketoconazole, ritonavir)']

// Omeprazole
['Clopidogrel (reduced effectiveness)', 'Warfarin (increased INR)', 'Methotrexate', 'Digoxin']

// Orlistat
['Warfarin (monitor INR)', 'Levothyroxine (separate by 4 hours)', 'Antiepileptics', 'Ciclosporin']

// Finasteride
[] // Minimal drug interactions

// Most products
null
```

---

#### 22. `repeat_supply_interval_days`
**Data Type:** `integer` | `null`
**Valid Values:** Positive integer (days between repeat orders)
**Unit:** Days

**Default Value:**
- Chronic condition medicines (28-day supply) → `28`
- 3-month supply → `84`
- Acute/as-needed medicines → `null`

**Description:** Minimum interval (in days) before customer can reorder the same product. Used for:
- **Preventing stockpiling:** Limit over-ordering of controlled drugs or high-risk medicines
- **Ensuring clinical review:** Require periodic doctor assessment for chronic conditions
- **Refill reminders:** Proactively remind customers to reorder before running out

**Validation Rules:**
- If set, block repeat orders before interval has elapsed (since last order date)
- Display "Next available order date" if customer attempts early reorder
- Common intervals: 28 days (monthly), 84 days (quarterly), 180 days (6 months)

**Examples:**
- `28` - Finasteride (monthly supply for ongoing hair loss treatment)
- `84` - Orlistat (3-month supply for weight loss program)
- `28` - Tramadol, gabapentin (controlled drugs - monthly review)
- `null` - Viagra (as-needed, not chronic treatment)
- `null` - Antibiotics, acute medicines (one-time courses)
- `null` - Vitamins, supplements (customer can reorder anytime)

---

## Field Interdependencies

**Critical Rules to Enforce:**

1. **POM/CD medicines MUST require prescription:**
   - If `medicine_classification` is `'POM'`, `'CD2'`, `'CD3'`, `'CD4'`, or `'CD5'`
   - Then `requires_prescription` MUST be `true`

2. **Controlled drugs MUST have schedule populated:**
   - If `medicine_classification` is `'CD2'`-`'CD5'`
   - Then `controlled_drug_schedule` MUST match (e.g., `'CD3'` in both fields)

3. **BMI check products MUST have BMI restrictions:**
   - If `requires_bmi_check` is `true`
   - Then `bmi_restrictions` SHOULD be populated (not null)

4. **Gender-restricted products align with pregnancy category:**
   - If `gender_restriction` is `'male_only'`
   - Then `pregnancy_category` SHOULD be `null` (not applicable)

5. **Age restrictions align with medicine classification:**
   - If `medicine_classification` is `'POM'` or `'CD*'`
   - Then `minimum_age` SHOULD be `18` (unless specific pediatric indication)

6. **Tax class aligns with medicine classification:**
   - If `medicine_classification` is `'POM'` or `'P'`
   - Then `tax_class_id` SHOULD be `2` (zero-rated VAT)

---

## Validation Summary

**Required Fields (cannot be null):**
- `product_type`
- `medicine_classification` (can be null for non-medicines, but required for medicines)
- `requires_prescription`
- `minimum_age` (null allowed if no age restriction)
- `stock_status`
- `tax_class_id`

**Conditional Requirements:**
- If `medicine_classification` = POM/CD → `requires_prescription` = true
- If `controlled_drug_schedule` is set → `medicine_classification` must match CD schedule
- If `requires_bmi_check` = true → `bmi_restrictions` should be populated
- If `gender_restriction` = 'male_only' → `pregnancy_category` should be null

**Data Quality Targets:**
- 100% of products have Priority 1 fields populated
- >95% of products have Priority 2 fields populated (where applicable)
- >60% of products have Priority 3 fields populated (where applicable)
- Zero inconsistencies in field interdependencies (validated programmatically)

---

## Implementation Notes for Phase 2 (UI) and Phase 3 (Data Population)

**For UI Design (@agent-frontend-docs-writer):**
- Group fields logically: Product Type, Regulatory, Clinical, Restrictions, Stock
- Use badges for: `medicine_classification`, `stock_status`, `controlled_drug_schedule`, `gender_restriction`, `pregnancy_category`
- Prominent display: `medicine_classification`, `requires_prescription`, `stock_status` (most critical for QA testing)
- Conditional rendering: Only show fields if not null (use Alpine.js `x-if` or `x-show`)
- Responsive grid: 1 column mobile, 2 columns desktop
- Accessibility: WCAG 2.1 AA compliant (contrast, aria-labels, keyboard nav)

**For Data Population (@agent-magento-expert):**
- Use mapping rules to auto-populate from existing fields (`consultation_type`, `constraints`, product name)
- Pattern matching for extraction: `active_ingredient`, `strength`, `dosage_form` from product name
- Validation script to check field interdependencies and flag inconsistencies
- Manual review required for: `controlled_drug_schedule`, `pregnancy_category`, `atc_code`, `contraindications`, `drug_interactions`
- Edge cases: Out of stock products, discontinued products, high-value products, test products

---

## Revision History

| Version | Date       | Author                  | Changes                                      |
|---------|------------|-------------------------|----------------------------------------------|
| 1.0     | 2025-11-03 | @agent-magento-expert   | Initial schema definition with 22 fields    |

---

**Schema Status:** APPROVED for Phase 2 UI Implementation

**Next Steps:**
1. P2-T1: Design collapsible Magento section UI component
2. P2-T2: Create badge system for classifications and restrictions
3. P2-T3: Implement field grouping with responsive layout
4. P3-T1: Populate all 2,815 products using intelligent defaults
