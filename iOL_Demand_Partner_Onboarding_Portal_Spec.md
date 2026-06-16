# iOL Demand Partner Onboarding Portal — Production Specification

**Version:** 1.0  
**Date:** 2026-06-17  
**Source:** `iOL_Demand_Partner_-_New_Onboarding_Template.xlsx`  
**Submission Target:** demandonboarding@iol.world  
**Proposed URL:** https://onboarding.iol.world/demand-partner

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Workbook Analysis](#2-workbook-analysis)
3. [Website Sitemap](#3-website-sitemap)
4. [Website Architecture](#4-website-architecture)
5. [User Journey](#5-user-journey)
6. [Detailed Form Structure](#6-detailed-form-structure)
7. [Database Schema](#7-database-schema)
8. [API Endpoints](#8-api-endpoints)
9. [Submission Workflow](#9-submission-workflow)
10. [Email Template Structure](#10-email-template-structure)
11. [Validation Rules](#11-validation-rules)
12. [Security Requirements](#12-security-requirements)
13. [Technical Stack Recommendation](#13-technical-stack-recommendation)
14. [Deployment Architecture](#14-deployment-architecture)
15. [Future Enhancements](#15-future-enhancements)

---

## 1. Executive Summary

Replace the Excel-based iOL Demand Partner onboarding process with a responsive, multi-step web portal. The workbook contains **4 sheets**, **88 numbered fields** (across 3 data sections), **13 dropdown controls**, **1 file upload**, and **10 conditional sub-fields**. The portal must faithfully replicate every field, dropdown option, conditional logic, and mandatory indicator from the source workbook — adding no business logic not present in the workbook.

**Scope:**
- 3 form sections → 3 wizard steps
- 88 numbered fields + 10 conditional sub-fields
- 1 file upload (Brand Logo — dual mode: file or URL)
- 13 dropdown controls
- 10 conditional reveal logic blocks
- Notification email to demandonboarding@iol.world on final submission

---

## 2. Workbook Analysis

### 2.1 Worksheet Inventory

| Sheet | Name | Purpose |
|---|---|---|
| 1 | Welcome | Introduction, instructions, section overview |
| 2 | 1. Company Details | Company info, address, payment, revenue, business mix |
| 3 | 2. Key Contacts | 5 contact groups: Commercial, Tech, Mapping, Reservations, Finance |
| 4 | 3. Technical & Integration | Wallet, connectivity, timeline, mapping, API setup |

### 2.2 Welcome Sheet Content (Exact)

| Element | Value |
|---|---|
| Header | iOL \| Demand Partner Onboarding |
| Instruction | "Thank you for partnering with iOL. Please complete all three sections of this form. Fields marked with ★ are mandatory. Return the completed form to your iOL onboarding team." |
| Section 1 Label | Company Details & Business Mix — Company info, address, revenue, distribution |
| Section 2 Label | Key Contacts — Commercial, Tech, Mapping & Optimisation, Reservations, Finance |
| Section 3 Label | Technical & Integration Details — API, connectivity, mapping, integration timeline |

### 2.3 Complete Field Inventory

#### Section 1 — Company Details & Business Mix

**Company Information**

| # | Field Name (Exact) | Required | Type | Options / Hint |
|---|---|---|---|---|
| 1 | Legal Company Name | ★ | Text | "Official registered name for contracts & invoicing" |
| 2 | Trading / Brand Name (if different) | Optional | Text | — |
| 3 | Business Type | ★ | Dropdown | DMC, OTA, TMC, Membership, Tour Operator, Wholesaler, Consortium |
| 4 | Company Registration Number | ★ | Text | — |
| 5 | Website | ★ | URL | — |
| 6 | Telephone | ★ | Tel | — |
| 7 | IATA / TIDS Number | Optional | Text | "Enter NA if not applicable" |
| 8 | Brand Logo | ★ | File Upload OR URL | "Attach file or paste URL" |

**Registered Address**

| # | Field Name (Exact) | Required | Type |
|---|---|---|---|
| 9 | Street Address | ★ | Text |
| 10 | Town / City | ★ | Text |
| 11 | State / Province / County | ★ | Text |
| 12 | Postcode / Zip | ★ | Text |
| 13 | Country | ★ | Text |

**Payment Details**

| # | Field Name (Exact) | Required | Type | Options / Conditional |
|---|---|---|---|---|
| 14 | Do you use a Virtual Credit Card (VCC)? | ★ | Dropdown | Yes, No |
| 15 | VCC Provider Name (if Yes) | Conditional | Text | Show if field 14 = Yes |

**Revenue & Distribution**

| # | Field Name (Exact) | Required | Type | Hint |
|---|---|---|---|---|
| 16 | Approximate Current Year Revenue to Date (USD) | ★ | Text | "Format: Total / Hotel-Only e.g. $25M / $18M" |
| 17 | Approximate Previous Year Revenue (USD) | ★ | Text | "Format: Total / Hotel-Only e.g. $25M / $18M" |
| 18 | Tell us what credentials you need by checking the boxes | ★ | Checkboxes | ☐ API – B2B ☐ API – B2C ☐ CUG (Closed User Group) ☐ Retail Web |

**Business Mix**

| # | Field Name (Exact) | Required | Type | Hint / Conditional |
|---|---|---|---|---|
| 19 | How many Hotel Suppliers do you have? | Optional | Number | — |
| 20 | Top Hotel Suppliers | Optional | Textarea | "List your primary hotel suppliers" |
| 21 | Top Hotel Chains (by production) | Optional | Textarea | — |
| 22 | Top Selling Destinations | Optional | Textarea | — |
| 23 | Top Source Markets | Optional | Textarea | — |
| 24 | % B2B Business | Optional | Text | "Includes web-based & API - Provide Separate numbers." |
| 25 | % B2C Business (if any) | Optional | Number | "Enter as number e.g. 40" |
| 26 | % CUG Business | Optional | Number | — |
| 27 | % Dynamic Business | Optional | Number | — |
| 28 | % Static Business | Optional | Number | — |
| 29 | Do you have direct contracts with hotels? | Optional | Dropdown | Yes, No |
| 29a | If Yes – specify chains / hotels | Conditional | Textarea | Show if field 29 = Yes |

---

#### Section 2 — Key Contacts

All 39 fields are ★ Mandatory.

**Commercial / Key Account Manager Contact**

| # | Field Name (Exact) | Type |
|---|---|---|
| 30 | Commercial / Key Account Manager Contact – Name | Text |
| 31 | Commercial / Key Account Manager Contact – Designation | Text |
| 32 | Commercial / Key Account Manager Contact – City | Text |
| 33 | Commercial / Key Account Manager Contact – Country | Text |
| 34 | Commercial / Key Account Manager Contact – Email | Email |
| 35 | Commercial / Key Account Manager Contact – Telephone | Tel |
| 36 | Commercial / Key Account Manager Contact – WhatsApp | Tel |

**Tech & API Support Contact**

| # | Field Name (Exact) | Type |
|---|---|---|
| 37 | Tech & API Support Contact – Name | Text |
| 38 | Tech & API Support Contact – Designation | Text |
| 39 | Tech & API Support Contact – City | Text |
| 40 | Tech & API Support Contact – Country | Text |
| 41 | Tech & API Support Contact – Email | Email |
| 42 | Tech & API Support Contact – Telephone | Tel |
| 43 | Tech & API Support Contact – WhatsApp | Tel |

**Mapping & Optimisation Support**

| # | Field Name (Exact) | Type |
|---|---|---|
| 44 | Mapping Support – Contact Name | Text |
| 45 | Mapping Support – Designation | Text |
| 46 | Mapping Support – City | Text |
| 47 | Mapping Support – Country | Text |
| 48 | Mapping Support – Email | Email |
| 49 | Mapping Support – Telephone | Tel |
| 50 | Mapping Support – WhatsApp | Tel |

**Reservations Contact**

| # | Field Name (Exact) | Type |
|---|---|---|
| 51 | Reservations Contact – Name | Text |
| 52 | Reservations Contact – City | Text |
| 53 | Reservations Contact – Country | Text |
| 54 | Reservations Contact – Email | Email |
| 55 | Reservations Contact – Telephone | Tel |
| 56 | Reservations Contact – WhatsApp | Tel |
| 57 | Reservations Contact – Working Hours (Weekdays & Weekend) | Text |
| 58 | Reservations Contact – Escalation Contact Name | Text |
| 59 | Reservations Contact – Escalation Email | Email |
| 60 | Reservations Contact – Escalation Telephone | Tel |

**Finance Contact**

| # | Field Name (Exact) | Type |
|---|---|---|
| 61 | Finance Contact – Name | Text |
| 62 | Finance Contact – City | Text |
| 63 | Finance Contact – Country | Text |
| 64 | Finance Contact – Email | Email |
| 65 | Finance Contact – Telephone | Tel |
| 66 | Finance Contact – WhatsApp | Tel |
| 67 | Finance Contact – Email for Wallet Balance Notifications | Email |
| 68 | Finance Contact – Email for Statements & Invoices | Email |

> **Note:** Field numbering jumps from 68 to 70 in the workbook (no field 69). Preserved as-is.

---

#### Section 3 — Technical & Integration Details

**Wallet & Connectivity**

| # | Field Name (Exact) | Required | Type | Options / Hint |
|---|---|---|---|---|
| 70 | Wallet Currency | ★ | Dropdown | USD, EUR, AED, GBP — "Select currency you'd like to use for prices and payments" |
| 71 | API Connectivity Channel | ★ | Dropdown | Direct, Connector (Switch) — Full workbook hint text preserved below |
| 71a | If Direct – specify technology | Conditional | Dropdown | In-house Technology, Third-Party Vendor, Other — Show if 71 = Direct |
| 71b-comment | If *Third-Party Vendor or *Other, please specify – Comment | Conditional | Textarea | Placeholder: "Insert Comment" — Show if 71a = Third-Party Vendor OR Other |
| 71b-name | If *Third-Party Vendor or *Other, please specify – Name | Conditional | Text | Placeholder: "Insert Name" — Show if 71a = Third-Party Vendor OR Other |
| 71c | If Connector – specify provider | Conditional | Text | Hint: "e.g. TravelGateX, Travel Compositor, Zentrum Hub" — Show if 71 = Connector (Switch). Workbook references a "Dropdown List of Switches" but no enumerated list exists in file — **Not Specified in Workbook**; implement as free text with hint |

> Field 71 workbook hint: "Please select 'Direct' – If your platform connects to iOL X without any intermediaries (this may include your own in-house technology or an external third-party technology provider/vendor). Please select 'Connector' – If you're using a switch connector (e.g. TravelGateX, Travel Compositor, Zentrum Hub, Net Storming etc) to connect to iOL X."

**Integration Timeline**

| # | Field Name (Exact) | Required | Type | Hint / Conditional |
|---|---|---|---|---|
| 72 | Please specify the URL where iOL will be enabled | ★ | URL | "B2B website or portal where iOL rates will be displayed." |
| 73 | Planned Development Start Date | ★ | Date | — |
| 74 | Expected Go-Live Date | ★ | Date | — |
| 75 | Any external factors that may affect development? | ★ | Dropdown | Yes, No |
| 75a | If Yes – specify details | Conditional | Textarea | "Describe any external dependencies or constraints" — Show if 75 = Yes |

**Content & Mapping**

| # | Field Name (Exact) | Required | Type | Options / Conditional |
|---|---|---|---|---|
| 76 | Mapping Provider & Source | ★ | Dropdown | In-house, Third-Party |
| 76a | 3rd Party Mapping Tool Provider | Conditional | Dropdown | Giata, Vervotech, Gimmonix, Other — Show if 76 = Third-Party |
| 76b | If Other – specify mapping provider | Conditional | Text | Show if 76a = Other |
| 77 | Mapping Level | ★ | Dropdown | Hotel Level, Room Level, Both |
| 78 | Static Info Update Frequency | ★ | Dropdown | Daily, Weekly, Monthly, On Demand |
| 79 | Mapping Refresh Method | ★ | Dropdown | Hotel List API Call (recommended), Other |
| 79a | If Other – please specify | Conditional | Text | Show if 79 = Other |

**API Setup and Details**

| # | Field Name (Exact) | Required | Type | Hint |
|---|---|---|---|---|
| 80 | Current L2B Ratio | ★ | Text | — |
| 81 | Peak Hour | ★ | Text | "e.g. 10:00 – 12:00 UTC" |
| 82 | Peak Day | ★ | Text | "e.g. Monday, Friday" |
| 83 | Queries Per Second (QPS) per Search | ★ | Number | — |
| 84 | Do you or your partners Cache? | ★ | Dropdown | Yes, No |
| 84a | If Yes – Caching Frequency | Conditional | Text | Show if 84 = Yes |
| 85 | Timeout (Search) | ★ | Text | — |
| 86 | Timeout (Pre-book/Availability) | ★ | Text | — |
| 87 | Timeout (Book/Confirmation) | ★ | Text | — |
| 88 | Timeout (Cancellation) | ★ | Text | — |

### 2.4 Dropdown Master List

| Field # | Field Name | Options |
|---|---|---|
| 3 | Business Type | DMC, OTA, TMC, Membership, Tour Operator, Wholesaler, Consortium |
| 14 | Do you use a VCC? | Yes, No |
| 29 | Direct contracts with hotels? | Yes, No |
| 70 | Wallet Currency | USD, EUR, AED, GBP |
| 71 | API Connectivity Channel | Direct, Connector (Switch) |
| 71a | If Direct – specify technology | In-house Technology, Third-Party Vendor, Other |
| 75 | External factors? | Yes, No |
| 76 | Mapping Provider & Source | In-house, Third-Party |
| 76a | 3rd Party Mapping Tool Provider | Giata, Vervotech, Gimmonix, Other |
| 77 | Mapping Level | Hotel Level, Room Level, Both |
| 78 | Static Info Update Frequency | Daily, Weekly, Monthly, On Demand |
| 79 | Mapping Refresh Method | Hotel List API Call (recommended), Other |
| 84 | Do you or your partners Cache? | Yes, No |

### 2.5 Conditional Field Map

| Trigger Field | Trigger Value | Reveals |
|---|---|---|
| 14 | Yes | 15 – VCC Provider Name |
| 29 | Yes | 29a – If Yes – specify chains / hotels |
| 71 | Direct | 71a – If Direct – specify technology |
| 71a | Third-Party Vendor OR Other | 71b-comment + 71b-name |
| 71 | Connector (Switch) | 71c – If Connector – specify provider |
| 75 | Yes | 75a – If Yes – specify details |
| 76 | Third-Party | 76a – 3rd Party Mapping Tool Provider |
| 76a | Other | 76b – If Other – specify mapping provider |
| 79 | Other | 79a – If Other – please specify |
| 84 | Yes | 84a – Caching Frequency |

---

## 3. Website Sitemap

```
https://onboarding.iol.world/demand-partner
│
├── /                          → Landing / Welcome Page
├── /start                     → Step 1: Company Details & Business Mix
├── /contacts                  → Step 2: Key Contacts
├── /technical                 → Step 3: Technical & Integration Details
├── /review                    → Review Screen (all sections, read-only)
├── /submit                    → Submission processing (POST)
└── /success                   → Success / Confirmation Page

API (non-user-facing):
├── /api/v1/drafts             → Create / retrieve / update draft
├── /api/v1/uploads            → File upload endpoint
└── /api/v1/submissions        → Final submission
```

---

## 4. Website Architecture

### 4.1 Page Descriptions

| Page | Route | Description |
|---|---|---|
| Landing / Welcome | `/` | iOL branding, welcome text from sheet 1, "Start Onboarding" CTA |
| Step 1 | `/start` | Section 1: Company Details & Business Mix |
| Step 2 | `/contacts` | Section 2: All 5 Key Contact groups |
| Step 3 | `/technical` | Section 3: Technical & Integration Details |
| Review | `/review` | Full read-only summary, grouped by section, with per-section Edit links |
| Success | `/success` | Submission confirmed; displays Submission ID and timestamp |

### 4.2 Progress Tracker (Persistent Header)

```
[Welcome] → [1. Company Details] → [2. Key Contacts] → [3. Technical & Integration] → [Review] → [Done]
```

- Current step: highlighted / active state
- Completed steps: checkmark indicator
- Future steps: greyed, non-interactive

### 4.3 UI Component Inventory

| Component | Used For |
|---|---|
| Text Input | Single-line text fields |
| URL Input | Fields 5, 72 |
| Email Input | All email fields |
| Tel Input | All telephone and WhatsApp fields |
| Select / Dropdown | All 13 dropdown fields |
| Checkbox Group | Field 18 – Credentials needed (multi-select) |
| Textarea | Fields 20–23, 29a, 71b-comment, 75a, and other multi-line fields |
| Number Input | Fields 19, 25–28, 83 |
| Date Picker | Fields 73, 74 |
| File Upload + URL Toggle | Field 8 – Brand Logo (dual input mode) |
| Conditional Reveal Panel | All 10 conditional field groups |
| Progress Tracker | Persistent wizard header |
| Review Card | Per-section collapsible read-only cards |

---

## 5. User Journey

| Step | User Action | System Action | Validation Gate |
|---|---|---|---|
| 1 | Lands on `/` | Render welcome page | — |
| 2 | Clicks "Start Onboarding" | Initialise draft; generate draft_id; redirect to `/start` | — |
| 3 | Fills Section 1 fields | Auto-save draft on blur (debounced 1s) | — |
| 4 | Clicks "Next" | Validate all Section 1 ★ fields; save draft; navigate to `/contacts` | Block if any ★ field empty or invalid |
| 5 | Fills Section 2 (all 5 contact groups) | Auto-save on blur | — |
| 6 | Clicks "Next" | Validate all Section 2 ★ fields; save draft; navigate to `/technical` | Block if any ★ field empty or invalid |
| 7 | Fills Section 3 fields | Auto-save on blur; show/hide conditional fields per logic | — |
| 8 | Clicks "Review" | Validate all Section 3 ★ fields; save draft; navigate to `/review` | Block if any ★ field empty or invalid |
| 9 | Reviews all sections | Read-only display with "Edit" links per section | — |
| 10 | Clicks "Submit" | POST `/api/v1/submissions` with draft_id | Server-side re-validation of all fields |
| 11 | System processes | DB insert; file verify; email send; audit log | — |
| 12 | Redirect to `/success` | Display Submission ID and confirmation message | — |

**Draft persistence:** Form state auto-saves to server on blur and on Back navigation. On refresh, state restored from server draft. Draft expires: **Not Specified in Workbook**.

---

## 6. Detailed Form Structure

### Step 1 — Company Details & Business Mix

#### Company Information

| # | Label | Component | Required | Placeholder / Hint |
|---|---|---|---|---|
| 1 | Legal Company Name | Text Input | ★ | Official registered name for contracts & invoicing |
| 2 | Trading / Brand Name (if different) | Text Input | No | — |
| 3 | Business Type | Select | ★ | — Select — |
| 4 | Company Registration Number | Text Input | ★ | — |
| 5 | Website | URL Input | ★ | https:// |
| 6 | Telephone | Tel Input | ★ | +1 234 567 8900 |
| 7 | IATA / TIDS Number | Text Input | No | Enter NA if not applicable |
| 8 | Brand Logo | File Upload + URL Text Input (toggle) | ★ | Attach file or paste URL |

#### Registered Address

| # | Label | Component | Required |
|---|---|---|---|
| 9 | Street Address | Text Input | ★ |
| 10 | Town / City | Text Input | ★ |
| 11 | State / Province / County | Text Input | ★ |
| 12 | Postcode / Zip | Text Input | ★ |
| 13 | Country | Text Input | ★ |

#### Payment Details

| # | Label | Component | Required | Conditional |
|---|---|---|---|---|
| 14 | Do you use a Virtual Credit Card (VCC)? | Select | ★ | — |
| 15 | VCC Provider Name (if Yes) | Text Input | Conditional | Show if 14 = Yes |

#### Revenue & Distribution

| # | Label | Component | Required | Hint |
|---|---|---|---|---|
| 16 | Approximate Current Year Revenue to Date (USD) | Text Input | ★ | Format: Total / Hotel-Only e.g. $25M / $18M |
| 17 | Approximate Previous Year Revenue (USD) | Text Input | ★ | Format: Total / Hotel-Only e.g. $25M / $18M |
| 18 | Tell us what credentials you need by checking the boxes | Checkbox Group | ★ (min 1) | API – B2B, API – B2C, CUG (Closed User Group), Retail Web |

#### Business Mix

| # | Label | Component | Required | Hint | Conditional |
|---|---|---|---|---|---|
| 19 | How many Hotel Suppliers do you have? | Number | No | — | — |
| 20 | Top Hotel Suppliers | Textarea | No | List your primary hotel suppliers | — |
| 21 | Top Hotel Chains (by production) | Textarea | No | — | — |
| 22 | Top Selling Destinations | Textarea | No | — | — |
| 23 | Top Source Markets | Textarea | No | — | — |
| 24 | % B2B Business | Text Input | No | Includes web-based & API – Provide Separate numbers. | — |
| 25 | % B2C Business (if any) | Number | No | Enter as number e.g. 40 | — |
| 26 | % CUG Business | Number | No | — | — |
| 27 | % Dynamic Business | Number | No | — | — |
| 28 | % Static Business | Number | No | — | — |
| 29 | Do you have direct contracts with hotels? | Select | No | — Select — | — |
| 29a | If Yes – specify chains / hotels | Textarea | Conditional | — | Show if 29 = Yes |

---

### Step 2 — Key Contacts

Render as 5 labelled sub-sections (accordion or tabs). All fields ★ Mandatory.

#### Commercial / Key Account Manager Contact

| # | Label | Component |
|---|---|---|
| 30 | Name | Text Input |
| 31 | Designation | Text Input |
| 32 | City | Text Input |
| 33 | Country | Text Input |
| 34 | Email | Email Input |
| 35 | Telephone | Tel Input |
| 36 | WhatsApp | Tel Input |

#### Tech & API Support Contact

| # | Label | Component |
|---|---|---|
| 37 | Name | Text Input |
| 38 | Designation | Text Input |
| 39 | City | Text Input |
| 40 | Country | Text Input |
| 41 | Email | Email Input |
| 42 | Telephone | Tel Input |
| 43 | WhatsApp | Tel Input |

#### Mapping & Optimisation Support

| # | Label | Component |
|---|---|---|
| 44 | Contact Name | Text Input |
| 45 | Designation | Text Input |
| 46 | City | Text Input |
| 47 | Country | Text Input |
| 48 | Email | Email Input |
| 49 | Telephone | Tel Input |
| 50 | WhatsApp | Tel Input |

#### Reservations Contact

| # | Label | Component |
|---|---|---|
| 51 | Name | Text Input |
| 52 | City | Text Input |
| 53 | Country | Text Input |
| 54 | Email | Email Input |
| 55 | Telephone | Tel Input |
| 56 | WhatsApp | Tel Input |
| 57 | Working Hours (Weekdays & Weekend) | Text Input |
| 58 | Escalation Contact Name | Text Input |
| 59 | Escalation Email | Email Input |
| 60 | Escalation Telephone | Tel Input |

#### Finance Contact

| # | Label | Component |
|---|---|---|
| 61 | Name | Text Input |
| 62 | City | Text Input |
| 63 | Country | Text Input |
| 64 | Email | Email Input |
| 65 | Telephone | Tel Input |
| 66 | WhatsApp | Tel Input |
| 67 | Email for Wallet Balance Notifications | Email Input |
| 68 | Email for Statements & Invoices | Email Input |

---

### Step 3 — Technical & Integration Details

#### Wallet & Connectivity

| # | Label | Component | Required | Options | Conditional |
|---|---|---|---|---|---|
| 70 | Wallet Currency | Select | ★ | USD, EUR, AED, GBP | — |
| 71 | API Connectivity Channel | Select | ★ | Direct, Connector (Switch) | — |
| 71a | If Direct – specify technology | Select | Conditional | In-house Technology, Third-Party Vendor, Other | Show if 71 = Direct |
| 71b-comment | …please specify – Comment | Textarea | Conditional | Placeholder: Insert Comment | Show if 71a = Third-Party Vendor OR Other |
| 71b-name | …please specify – Name | Text Input | Conditional | Placeholder: Insert Name | Show if 71a = Third-Party Vendor OR Other |
| 71c | If Connector – specify provider | Text Input | Conditional | Hint: e.g. TravelGateX, Travel Compositor, Zentrum Hub | Show if 71 = Connector (Switch) |

#### Integration Timeline

| # | Label | Component | Required | Hint | Conditional |
|---|---|---|---|---|---|
| 72 | Please specify the URL where iOL will be enabled | URL Input | ★ | B2B website or portal where iOL rates will be displayed. | — |
| 73 | Planned Development Start Date | Date Picker | ★ | — | — |
| 74 | Expected Go-Live Date | Date Picker | ★ | — | — |
| 75 | Any external factors that may affect development? | Select | ★ | Yes, No | — |
| 75a | If Yes – specify details | Textarea | Conditional | Describe any external dependencies or constraints | Show if 75 = Yes |

#### Content & Mapping

| # | Label | Component | Required | Options | Conditional |
|---|---|---|---|---|---|
| 76 | Mapping Provider & Source | Select | ★ | In-house, Third-Party | — |
| 76a | 3rd Party Mapping Tool Provider | Select | Conditional | Giata, Vervotech, Gimmonix, Other | Show if 76 = Third-Party |
| 76b | If Other – specify mapping provider | Text Input | Conditional | — | Show if 76a = Other |
| 77 | Mapping Level | Select | ★ | Hotel Level, Room Level, Both | — |
| 78 | Static Info Update Frequency | Select | ★ | Daily, Weekly, Monthly, On Demand | — |
| 79 | Mapping Refresh Method | Select | ★ | Hotel List API Call (recommended), Other | — |
| 79a | If Other – please specify | Text Input | Conditional | — | Show if 79 = Other |

#### API Setup and Details

| # | Label | Component | Required | Hint | Conditional |
|---|---|---|---|---|---|
| 80 | Current L2B Ratio | Text Input | ★ | — | — |
| 81 | Peak Hour | Text Input | ★ | e.g. 10:00 – 12:00 UTC | — |
| 82 | Peak Day | Text Input | ★ | e.g. Monday, Friday | — |
| 83 | Queries Per Second (QPS) per Search | Number | ★ | — | — |
| 84 | Do you or your partners Cache? | Select | ★ | Yes, No | — |
| 84a | If Yes – Caching Frequency | Text Input | Conditional | — | Show if 84 = Yes |
| 85 | Timeout (Search) | Text Input | ★ | — | — |
| 86 | Timeout (Pre-book/Availability) | Text Input | ★ | — | — |
| 87 | Timeout (Book/Confirmation) | Text Input | ★ | — | — |
| 88 | Timeout (Cancellation) | Text Input | ★ | — | — |

---

## 7. Database Schema

### Tables

#### `submissions`

| Column | Type | Constraints | Notes |
|---|---|---|---|
| id | UUID | PK, NOT NULL | Submission ID (UUID v4) |
| draft_id | UUID | NOT NULL, INDEX | — |
| status | ENUM('draft','submitted') | NOT NULL, DEFAULT 'draft' | — |
| submitted_at | TIMESTAMPTZ | NULLABLE | Set on final submit |
| ip_address | VARCHAR(45) | NOT NULL | IPv4/IPv6 |
| user_agent | TEXT | NULLABLE | — |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT now() | — |
| updated_at | TIMESTAMPTZ | NOT NULL, DEFAULT now() | — |

#### `company_details`

| Column | Type | Constraints | Maps To |
|---|---|---|---|
| id | UUID | PK | — |
| submission_id | UUID | FK → submissions.id, NOT NULL, INDEX | — |
| legal_company_name | VARCHAR(255) | NOT NULL | Field 1 |
| trading_brand_name | VARCHAR(255) | NULLABLE | Field 2 |
| business_type | ENUM('DMC','OTA','TMC','Membership','Tour Operator','Wholesaler','Consortium') | NOT NULL | Field 3 |
| company_registration_number | VARCHAR(100) | NOT NULL | Field 4 |
| website | VARCHAR(500) | NOT NULL | Field 5 |
| telephone | VARCHAR(50) | NOT NULL | Field 6 |
| iata_tids_number | VARCHAR(100) | NULLABLE | Field 7 |
| brand_logo_file_key | VARCHAR(500) | NULLABLE | Field 8 – S3 object key |
| brand_logo_url | VARCHAR(500) | NULLABLE | Field 8 – URL mode |
| street_address | VARCHAR(500) | NOT NULL | Field 9 |
| town_city | VARCHAR(255) | NOT NULL | Field 10 |
| state_province_county | VARCHAR(255) | NOT NULL | Field 11 |
| postcode_zip | VARCHAR(50) | NOT NULL | Field 12 |
| country | VARCHAR(100) | NOT NULL | Field 13 |
| uses_vcc | BOOLEAN | NOT NULL | Field 14 |
| vcc_provider_name | VARCHAR(255) | NULLABLE | Field 15 |
| current_year_revenue_usd | VARCHAR(100) | NOT NULL | Field 16 |
| previous_year_revenue_usd | VARCHAR(100) | NOT NULL | Field 17 |
| credentials_api_b2b | BOOLEAN | NOT NULL, DEFAULT false | Field 18 |
| credentials_api_b2c | BOOLEAN | NOT NULL, DEFAULT false | Field 18 |
| credentials_cug | BOOLEAN | NOT NULL, DEFAULT false | Field 18 |
| credentials_retail_web | BOOLEAN | NOT NULL, DEFAULT false | Field 18 |
| hotel_suppliers_count | INTEGER | NULLABLE | Field 19 |
| top_hotel_suppliers | TEXT | NULLABLE | Field 20 |
| top_hotel_chains | TEXT | NULLABLE | Field 21 |
| top_selling_destinations | TEXT | NULLABLE | Field 22 |
| top_source_markets | TEXT | NULLABLE | Field 23 |
| pct_b2b_business | VARCHAR(100) | NULLABLE | Field 24 |
| pct_b2c_business | DECIMAL(5,2) | NULLABLE | Field 25 |
| pct_cug_business | DECIMAL(5,2) | NULLABLE | Field 26 |
| pct_dynamic_business | DECIMAL(5,2) | NULLABLE | Field 27 |
| pct_static_business | DECIMAL(5,2) | NULLABLE | Field 28 |
| direct_hotel_contracts | BOOLEAN | NULLABLE | Field 29 |
| direct_hotel_contracts_details | TEXT | NULLABLE | Field 29a |

#### `contacts`

| Column | Type | Constraints | Notes |
|---|---|---|---|
| id | UUID | PK | — |
| submission_id | UUID | FK → submissions.id, NOT NULL, INDEX | — |
| contact_group | ENUM('commercial','tech_api','mapping','reservations','finance') | NOT NULL | — |
| name | VARCHAR(255) | NOT NULL | — |
| designation | VARCHAR(255) | NULLABLE | Present for commercial/tech/mapping; NULL for reservations/finance |
| city | VARCHAR(255) | NOT NULL | — |
| country | VARCHAR(100) | NOT NULL | — |
| email | VARCHAR(255) | NOT NULL | — |
| telephone | VARCHAR(50) | NOT NULL | — |
| whatsapp | VARCHAR(50) | NOT NULL | — |
| working_hours | VARCHAR(255) | NULLABLE | Field 57 – Reservations only |
| escalation_contact_name | VARCHAR(255) | NULLABLE | Field 58 – Reservations only |
| escalation_email | VARCHAR(255) | NULLABLE | Field 59 – Reservations only |
| escalation_telephone | VARCHAR(50) | NULLABLE | Field 60 – Reservations only |
| email_wallet_balance | VARCHAR(255) | NULLABLE | Field 67 – Finance only |
| email_statements_invoices | VARCHAR(255) | NULLABLE | Field 68 – Finance only |

#### `technical_details`

| Column | Type | Constraints | Maps To |
|---|---|---|---|
| id | UUID | PK | — |
| submission_id | UUID | FK → submissions.id, NOT NULL, UNIQUE | — |
| wallet_currency | ENUM('USD','EUR','AED','GBP') | NOT NULL | Field 70 |
| api_connectivity_channel | ENUM('Direct','Connector (Switch)') | NOT NULL | Field 71 |
| direct_technology | ENUM('In-house Technology','Third-Party Vendor','Other') | NULLABLE | Field 71a |
| direct_tech_comment | TEXT | NULLABLE | Field 71b-comment |
| direct_tech_name | VARCHAR(255) | NULLABLE | Field 71b-name |
| connector_provider | VARCHAR(255) | NULLABLE | Field 71c |
| iox_enabled_url | VARCHAR(500) | NOT NULL | Field 72 |
| planned_dev_start_date | DATE | NOT NULL | Field 73 |
| expected_go_live_date | DATE | NOT NULL | Field 74 |
| external_factors | BOOLEAN | NOT NULL | Field 75 |
| external_factors_details | TEXT | NULLABLE | Field 75a |
| mapping_provider_source | ENUM('In-house','Third-Party') | NOT NULL | Field 76 |
| third_party_mapping_tool | ENUM('Giata','Vervotech','Gimmonix','Other') | NULLABLE | Field 76a |
| other_mapping_provider | VARCHAR(255) | NULLABLE | Field 76b |
| mapping_level | ENUM('Hotel Level','Room Level','Both') | NOT NULL | Field 77 |
| static_info_update_frequency | ENUM('Daily','Weekly','Monthly','On Demand') | NOT NULL | Field 78 |
| mapping_refresh_method | ENUM('Hotel List API Call (recommended)','Other') | NOT NULL | Field 79 |
| mapping_refresh_method_other | VARCHAR(255) | NULLABLE | Field 79a |
| current_l2b_ratio | VARCHAR(100) | NOT NULL | Field 80 |
| peak_hour | VARCHAR(100) | NOT NULL | Field 81 |
| peak_day | VARCHAR(100) | NOT NULL | Field 82 |
| qps_per_search | DECIMAL(10,2) | NOT NULL | Field 83 |
| partners_cache | BOOLEAN | NOT NULL | Field 84 |
| caching_frequency | VARCHAR(255) | NULLABLE | Field 84a |
| timeout_search | VARCHAR(50) | NOT NULL | Field 85 |
| timeout_prebook | VARCHAR(50) | NOT NULL | Field 86 |
| timeout_book | VARCHAR(50) | NOT NULL | Field 87 |
| timeout_cancellation | VARCHAR(50) | NOT NULL | Field 88 |

#### `audit_logs`

| Column | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| submission_id | UUID | FK → submissions.id, INDEX |
| event_type | VARCHAR(100) | NOT NULL |
| event_payload | JSONB | NULLABLE |
| ip_address | VARCHAR(45) | NOT NULL |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT now() |

### Indexing Recommendations

| Table | Index | Type |
|---|---|---|
| submissions | status | BTREE |
| submissions | submitted_at | BTREE |
| contacts | (submission_id, contact_group) | COMPOSITE |
| audit_logs | (submission_id, created_at) | COMPOSITE |

---

## 8. API Endpoints

**Base URL:** `https://onboarding.iol.world/api/v1`

### Endpoint Summary

| Method | Path | Description |
|---|---|---|
| POST | `/drafts` | Create new draft session |
| GET | `/drafts/:draft_id` | Retrieve draft by ID |
| PATCH | `/drafts/:draft_id` | Update draft (partial, any section) |
| POST | `/uploads` | Upload Brand Logo file |
| POST | `/submissions` | Finalise and submit |
| GET | `/submissions/:submission_id` | Retrieve submitted record |

---

### POST `/drafts`

**Request:** Empty body.

**Response 201:**
```json
{
  "draft_id": "uuid",
  "created_at": "2026-06-17T10:00:00Z",
  "expires_at": "2026-06-24T10:00:00Z"
}
```

---

### GET `/drafts/:draft_id`

**Response 200:**
```json
{
  "draft_id": "uuid",
  "updated_at": "ISO8601",
  "company_details": { ...partial or full section 1 fields... },
  "contacts": { ...partial or full section 2 fields... },
  "technical": { ...partial or full section 3 fields... }
}
```

---

### PATCH `/drafts/:draft_id`

**Request:**
```json
{
  "section": "company_details | contacts | technical",
  "data": { "field_key": "value", ... }
}
```

**Response 200:**
```json
{
  "draft_id": "uuid",
  "updated_at": "ISO8601"
}
```

---

### POST `/uploads`

**Request:** `multipart/form-data`

| Field | Value |
|---|---|
| `draft_id` | UUID |
| `field_id` | `brand_logo` |
| `file` | Binary |

**Accepted MIME types:** image/png, image/jpeg, image/gif, image/webp, image/svg+xml  
**Max size:** Not Specified in Workbook — recommend 5 MB

**Response 200:**
```json
{
  "file_key": "uploads/{draft_id}/brand_logo_{uuid}.png",
  "cdn_url": "https://cdn.iol.world/uploads/...",
  "size_bytes": 204800
}
```

---

### POST `/submissions`

**Request:**
```json
{ "draft_id": "uuid" }
```

**Response 201:**
```json
{
  "submission_id": "uuid",
  "submitted_at": "ISO8601",
  "company_name": "Acme Travel Ltd",
  "status": "submitted"
}
```

**Response 422:**
```json
{
  "error": "validation_failed",
  "fields": [
    { "field_id": "legal_company_name", "message": "Required" },
    { "field_id": "wallet_currency", "message": "Required" }
  ]
}
```

---

### GET `/submissions/:submission_id`

**Response 200:**
```json
{
  "submission_id": "uuid",
  "submitted_at": "ISO8601",
  "status": "submitted",
  "company_details": { ...all section 1 fields... },
  "contacts": [ ...5 contact group objects... ],
  "technical": { ...all section 3 fields... }
}
```

---

## 9. Submission Workflow

```
User clicks "Submit"
       │
       ▼
[1] Client-side validation (all ★ fields + conditional required)
       │ FAIL → highlight errors, block submit
       ▼ PASS
[2] POST /api/v1/submissions { draft_id }
       │
       ▼
[3] Server-side re-validation (all fields, all conditional rules)
       │ FAIL → 422 + field errors → displayed in UI
       ▼ PASS
[4] Database writes (atomic transaction):
    ├── INSERT submissions (status = 'submitted', submitted_at = now())
    ├── INSERT company_details
    ├── INSERT contacts × 5 rows
    └── INSERT technical_details
       │
       ▼
[5] File verification:
    └── If brand_logo_file_key set → verify S3 object exists
       │
       ▼
[6] Email trigger:
    └── Send HTML email to demandonboarding@iol.world
       │
       ▼
[7] Audit log:
    └── INSERT audit_logs { event_type: 'submission_created', submission_id, ip_address }
       │
       ▼
[8] Return 201 { submission_id } to client
       │
       ▼
[9] Client redirects to /success?id={submission_id}
```

---

## 10. Email Template Structure

**To:** demandonboarding@iol.world  
**Subject:** New Demand Partner Submission — {Legal Company Name} [{Submission ID}]  
**From:** noreply@onboarding.iol.world  
**Format:** HTML with plain-text fallback

### Layout Specification

```
┌─────────────────────────────────────────────────────────┐
│  [iOL Logo]                                             │
│  Demand Partner Onboarding — New Submission             │
├─────────────────────────────────────────────────────────┤
│  Submission ID:   {uuid}                                │
│  Submitted At:    {human-readable datetime UTC}         │
│  Company Name:    {legal_company_name}                  │
├─────────────────────────────────────────────────────────┤
│  SECTION 1 — COMPANY DETAILS & BUSINESS MIX             │
│  ┌──────────────────────────────────┬───────────────┐   │
│  │ Field Label                      │ Value         │   │
│  │ (all fields 1–29a, two columns)  │               │   │
│  └──────────────────────────────────┴───────────────┘   │
├─────────────────────────────────────────────────────────┤
│  SECTION 2 — KEY CONTACTS                               │
│  (5 sub-tables, one per contact group)                  │
│  ┌──────────────────────────────────┬───────────────┐   │
│  │ Commercial / Key Account Manager │               │   │
│  │ Name                             │ {value}       │   │
│  │ Designation                      │ {value}       │   │
│  │ City / Country                   │ {value}       │   │
│  │ Email                            │ {mailto link} │   │
│  │ Telephone / WhatsApp             │ {value}       │   │
│  └──────────────────────────────────┴───────────────┘   │
│  (Repeat for Tech, Mapping, Reservations, Finance)      │
├─────────────────────────────────────────────────────────┤
│  SECTION 3 — TECHNICAL & INTEGRATION DETAILS            │
│  ┌──────────────────────────────────┬───────────────┐   │
│  │ Field Label                      │ Value         │   │
│  │ (all fields 70–88 + conditionals)│               │   │
│  └──────────────────────────────────┴───────────────┘   │
├─────────────────────────────────────────────────────────┤
│  UPLOADED FILES                                         │
│  Brand Logo: [View File] → {signed CDN URL}             │
├─────────────────────────────────────────────────────────┤
│  Automated notification — iOL Demand Partner Onboarding │
└─────────────────────────────────────────────────────────┘
```

### Email Rendering Rules

| Rule | Detail |
|---|---|
| Conditional fields | Omit row entirely if value is null/empty |
| Boolean fields | Render "Yes" or "No" |
| Field 18 checkboxes | Comma-separated list of selected values |
| Email address fields | Render as `mailto:` hyperlinks |
| Brand Logo | Hyperlink labelled "View File" pointing to signed CDN URL |
| Optional empty fields | Render "—" |
| Section headers | Bold, full-width background row |
| Dates | ISO format: YYYY-MM-DD |

---

## 11. Validation Rules

### Field-Level Rules

| Field(s) | Rule |
|---|---|
| All ★ fields | Non-empty on section-level "Next" click and on server submit |
| Field 5 – Website | Valid URL, must begin with `http://` or `https://` |
| Field 72 – iOL Enabled URL | Valid URL, must begin with `http://` or `https://` |
| All Email fields (34,41,48,54,59,64,67,68) | RFC 5322-compliant email format |
| All Tel / WhatsApp fields | Digits, spaces, `+`, `-`, `(`, `)` only; min 7 characters |
| Field 18 – Credentials | At least one checkbox must be selected |
| Fields 25–28 – % fields | If provided: numeric, 0–100 |
| Field 73 – Planned Dev Start Date | Valid calendar date |
| Field 74 – Expected Go-Live Date | Valid calendar date |
| Field 8 – Brand Logo | Either file OR URL required; not both mandatory simultaneously |
| File upload (field 8) | Accepted MIME: image/*; max size: Not Specified in Workbook |

### Conditional Validation (Required When Triggered)

| If Field | Equals | Then Required |
|---|---|---|
| 14 | Yes | 15 |
| 29 | Yes | 29a |
| 71 | Direct | 71a |
| 71a | Third-Party Vendor OR Other | 71b-comment, 71b-name |
| 71 | Connector (Switch) | 71c |
| 75 | Yes | 75a |
| 76 | Third-Party | 76a |
| 76a | Other | 76b |
| 79 | Other | 79a |
| 84 | Yes | 84a |

### Cross-Field Rules

| Rule |
|---|
| Field 74 (Expected Go-Live Date) must be ≥ Field 73 (Planned Dev Start Date) |

---

## 12. Security Requirements

### Input Validation

| Requirement | Detail |
|---|---|
| Server-side validation | All fields re-validated on server regardless of client state |
| HTML sanitisation | Strip all HTML tags from text/textarea inputs |
| SQL injection prevention | Parameterised queries / ORM exclusively |
| Max length enforcement | DB column lengths enforced server-side |

### File Upload Security

| Requirement | Detail |
|---|---|
| MIME validation | Validate by file magic bytes, not extension |
| Filename sanitisation | Rename to UUID-based key; discard original filename |
| Virus scanning | Scan file before storing (ClamAV or equivalent) |
| Storage isolation | Private S3 bucket; serve via time-limited signed URLs only |
| Size enforcement | Server rejects with HTTP 413 if exceeded |

### Rate Limiting

| Endpoint | Limit |
|---|---|
| POST /submissions | 5 per IP per hour |
| POST /uploads | 10 per draft per session |
| PATCH /drafts | 60 per IP per minute |

### Spam / Abuse Prevention

| Measure | Detail |
|---|---|
| CAPTCHA | Invisible reCAPTCHA v3 or Cloudflare Turnstile on final submit |
| Honeypot field | Hidden field; reject if populated |
| Duplicate detection | Block re-submission of identical legal_company_name + company_registration_number within 24 hours |

### Data Protection

| Requirement | Detail |
|---|---|
| Transport | TLS 1.2+ on all endpoints |
| Data at rest | AES-256 encryption on sensitive columns |
| PII scope | Store only fields present in the workbook |
| Retention | Not Specified in Workbook |

### Audit Events

| Event | Trigger |
|---|---|
| draft_created | POST /drafts |
| draft_updated | PATCH /drafts |
| file_uploaded | POST /uploads |
| submission_created | POST /submissions (success) |
| submission_validation_failed | POST /submissions (422) |
| email_sent | Notification dispatched |
| email_failed | Notification delivery failure |

### OWASP Top 10 Mitigations

| Risk | Mitigation |
|---|---|
| A01 – Broken Access Control | Submission IDs are UUID v4 (non-guessable); no authenticated area in scope |
| A02 – Cryptographic Failures | TLS enforced; no sensitive data in URL params |
| A03 – Injection | Parameterised queries; HTML sanitisation on all inputs |
| A04 – Insecure Design | Conditional required-field logic enforced server-side |
| A05 – Security Misconfiguration | CSP, X-Frame-Options, X-Content-Type-Options headers set |
| A06 – Vulnerable Components | Dependency scanning in CI pipeline |
| A08 – Software & Data Integrity | Verify S3 file ETag after upload |
| A09 – Logging & Monitoring | All submission events logged; anomaly alerting configured |
| A10 – SSRF | Brand logo URL not fetched server-side; https-only scheme enforced on URL inputs |

---

## 13. Technical Stack Recommendation

| Layer | Recommendation | Rationale |
|---|---|---|
| Frontend | Next.js (React) | SSR, routing, ecosystem maturity |
| Form State | React Hook Form + Zod | Client validation, conditional logic, schema sharing with backend |
| Styling | Tailwind CSS | Rapid consistent UI |
| Backend | Node.js + Fastify OR Python + FastAPI | Fast, lightweight REST |
| Database | PostgreSQL | JSONB, ENUMs, FK enforcement, ACID |
| ORM | Prisma (Node) or SQLAlchemy (Python) | Type-safe queries |
| File Storage | AWS S3 or Cloudflare R2 | Private bucket + signed URLs |
| Email | AWS SES or SendGrid | HTML transactional email with delivery logging |
| Virus Scanning | ClamAV (self-hosted) or Cloudmersive | File upload security |
| Hosting | Vercel (frontend) + AWS ECS or Railway (API) | Low-ops, scalable |
| CDN | Cloudflare | Edge caching, DDoS protection, TLS termination |
| Monitoring | Sentry (errors) + Datadog or Grafana (metrics) | Error tracking, uptime |
| CI/CD | GitHub Actions | Automated test and deploy |

---

## 14. Deployment Architecture

```
                      ┌───────────────┐
                      │  Cloudflare   │  CDN + DDoS + TLS
                      └───────┬───────┘
                              │
              ┌───────────────┴─────────────────┐
              ▼                                 ▼
   ┌─────────────────────┐          ┌──────────────────────┐
   │  Next.js Frontend   │          │  REST API             │
   │  (Vercel / Edge)    │          │  (Fastify / FastAPI)  │
   └─────────────────────┘          └──────────┬───────────┘
                                               │
               ┌───────────────────────────────┼──────────────────┐
               ▼                               ▼                  ▼
    ┌──────────────────┐          ┌──────────────────┐   ┌──────────────┐
    │  PostgreSQL       │          │  AWS S3 (Private)│   │  AWS SES     │
    │  (RDS / Supabase) │          │  File Storage    │   │  Email Send  │
    └──────────────────┘          └──────────────────┘   └──────────────┘
```

---

## 15. Future Enhancements

> Items below are not derived from the workbook. Architectural opportunities only.

| Enhancement | Description |
|---|---|
| Admin Dashboard | Internal portal to view, filter, export, and update submission status |
| Submission Status Webhook | Notify demand partner when onboarding status changes |
| Email Acknowledgement | Auto-reply to demand partner confirming receipt |
| PDF Export | Generate formatted PDF of completed submission |
| Magic Resume Link | Email link to resume incomplete draft |
| Drop-off Analytics | Track step-level abandonment rates |
| CRM Integration | Trigger HubSpot/Salesforce record creation on submission |
| Multi-Tenant Support | Add `tenant_id` to all tables; subdomain routing per iOL region |
| i18n | Multi-language form support |
| Connector Provider Dropdown | If iOL provides an enumerated switch list, replace 71c free text with bounded dropdown |

---

## Assumptions

| # | Assumption | Basis |
|---|---|---|
| A1 | Field 71c (Connector provider) is free text | Workbook says "Dropdown List of Switches" but no enumerated list found in file — **Not Specified in Workbook** |
| A2 | Draft expiry period | Not Specified in Workbook |
| A3 | File upload max size: 5 MB | Not Specified in Workbook |
| A4 | Field numbering gap (68 → 70, no field 69) preserved as-is | Direct from workbook |
| A5 | Reservations and Finance contact groups have no Designation field | Direct from workbook — field absent in those groups |

---

## Field Mapping Verification Checklist

| Status | Check |
|---|---|
| ✅ | All 88 numbered workbook fields mapped |
| ✅ | All 10 conditional sub-fields mapped |
| ✅ | All 13 dropdown option lists included with exact values |
| ✅ | File upload (Brand Logo) included with dual input mode |
| ✅ | All ★ mandatory indicators preserved |
| ✅ | All field hint/instruction texts preserved exactly |
| ✅ | No fields removed |
| ✅ | No fields invented outside the workbook |
| ✅ | All 5 Key Contact groups mapped |
| ✅ | Reservations escalation fields (58–60) included |
| ✅ | Finance notification email fields (67–68) included |
| ✅ | Field numbering gap (68→70) noted and preserved |
| ✅ | All 4 worksheet contents analysed |
