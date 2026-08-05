# 🌿 Leafly.shop — E-commerce Analytics Implementation (GA4 + GTM)
#### End-to-end GA4 and Google Tag Manager implementation for a sandbox ecommerce website, including measurement planning, GTM configuration, Consent Mode v2, QA, and technical documentation.

> A complete Google Analytics 4 (GA4) and Google Tag Manager (GTM) implementation for a sandbox ecommerce website, covering measurement planning, data layer auditing, ecommerce tracking, GA4 configuration, Consent Mode v2, and quality assurance.

---

## 📖 Overview

Leafly.shop is a sandbox ecommerce website used to simulate a real-world analytics implementation.

The project covers the full implementation process, from reviewing the existing data layer and creating a Solution Design Reference (SDR) to configuring Google Tag Manager, setting up Google Analytics 4, and validating the implementation before publishing.

The goal was to build a measurement setup that provides reliable ecommerce reporting, marketing attribution, and cleaner analytics data.

### Key Areas Covered
- Current-state data layer audit
- Solution Design Reference (SDR)
- Google Tag Manager implementation
- Google Analytics 4 configuration
- Consent Mode v2 (Cookiebot)
- Quality assurance using GTM Preview and GA4 DebugView
- Technical implementation documentation
---

## 🎯 Business Objectives

The implementation was designed to help answer key business questions such as:

- Which products receive the most visibility and engagement?
- Which products are viewed frequently but rarely added to the cart?
- Where do customers leave the checkout journey?
- Is revenue being measured accurately without duplicate transactions?
- Can the business reliably report on ecommerce performance using GA4?

---

## 🛠️ Technology Stack

| Category | Tools | Purpose |
|----------|-------|---------|
| Tag Management | Google Tag Manager | Configured tags, triggers, variables, and data layer mapping for ecommerce tracking |
| Web Analytics | Google Analytics 4 (GA4) | Configured ecommerce reporting, attribution settings, and data governance |
| Consent Management | Cookiebot (Consent Mode v2) | Managed user consent and controlled analytics behaviour based on consent status |
| Project Documentation | Microsoft Excel | Created the Solution Design Reference (SDR) and implementation documentation |
| QA & Validation | GTM Preview, GA4 DebugView | Tested events, parameters, and trigger conditions before publishing |
| Platform | Lovable | Sandbox Single Page Application (SPA) |
| Data Layer | JavaScript Data Layer | Source of ecommerce event and product data |

---

## 🏗️ Implementation Workflow

The implementation followed a structured workflow from planning through validation.

```text
Business Requirements
        │
        ▼
Current State Audit
        │
        ▼
Solution Design Reference (SDR)
        │
        ▼
Google Tag Manager Implementation
        │
        ▼
Google Analytics 4 Configuration
        │
        ▼
Quality Assurance & Validation
        │
        ▼
Project Documentation
```

---

## 🔍 Current State Audit

Before implementing any tracking, the existing website and data layer were reviewed to understand what was already available and identify areas requiring additional configuration.

### Key Findings

- The website already exposed structured ecommerce data through the JavaScript data layer.
- `ecommerce: null` was pushed before ecommerce events, preventing stale ecommerce objects from persisting between events.
- Product information followed the GA4 ecommerce structure, allowing event mapping without extensive frontend changes.
- Promotional banner data used a custom structure that required additional Data Layer Variables.
- As a Single Page Application (SPA), the implementation required event-based tracking rather than relying solely on page loads.

---

## 📐 Solution Design Reference (SDR)

A Solution Design Reference (SDR) was created before implementation to define the measurement plan.

The SDR documents:

- Business objectives
- Events to be tracked
- Event parameters
- Trigger conditions
- Data Layer requirements
- QA criteria

Creating the SDR before implementation helped ensure that business requirements were translated into clear technical requirements before any tags were configured.

---

## 🪢 Google Tag Manager Implementation

Google Tag Manager was used to implement the ecommerce measurement plan defined in the Solution Design Reference (SDR).

The GTM container includes:

- Google Tag configuration
- GA4 ecommerce event tags
- Custom Event triggers
- Data Layer Variables
- Consent Mode v2 integration with Cookiebot
- Consistent naming conventions for tags and triggers

### GTM Workspace
<img width="843" height="344" alt="image" src="https://github.com/user-attachments/assets/52f94b70-9c06-4c7a-bf2e-4371006dac6f" />


---

## ⚙️ Google Analytics 4 Configuration

The GA4 property was configured to support accurate ecommerce measurement and data governance.

Configuration included:

- Data retention set to **14 months**
- Session timeout configured to **1 hour 55 minutes**
- Referral exclusions for third-party payment gateways
- Cross-domain measurement
- User ID implementation
- Data redaction to prevent accidental collection of personally identifiable information (PII)
- Consent Mode v2 integration with Cookiebot
  
### GA4 DebugView

The implementation was validated in GA4 DebugView to confirm ecommerce events, event parameters, and User ID were being received correctly before publishing.

  <img width="725" height="362" alt="image" src="https://github.com/user-attachments/assets/eeaad7db-2984-4b7f-8b2f-f581e010b843" />


## 🧪 Quality Assurance & Validation

Before publishing the GTM container, I tested the implementation to make sure the tags fired correctly and the data reaching GA4 matched what was pushed to the data layer.

During testing I checked that:

- Tested the implementation in **GTM Preview (Tag Assistant)** to confirm the correct tags fired.
- Checked that events fired only once during each interaction to avoid duplicate data.
- Used the browser **Network** tab to inspect the GA4 requests and confirm the event names and parameters matched the data layer.
- Verified that the `purchase` event included `transaction_id`, `value`, `currency`, and the `items` array.
- Confirmed that **User ID** was sent for logged-in users.
- Tested **Consent Mode v2** to make sure analytics behaviour changed after the user accepted or declined cookies.
- Used **GA4 DebugView** to confirm the events were received correctly before publishing.

### GTM Preview

This shows the tags firing during testing.

<img width="914" height="314" alt="image" src="https://github.com/user-attachments/assets/aa3f2c1a-6f59-4cc6-badb-9943e6234f3c" />


---

## 🔧 Implementation Highlights

During the implementation, I ran into a few issues that affected tracking. I worked through these by investigating the cause, documenting the problem, and testing the fixes after they were applied.

### Duplicate Analytics Events

While testing, I noticed some ecommerce events were firing twice.

After investigating, I confirmed the issue was caused by React rendering behaviour and repeated event handlers. I documented the issue, worked with Lovable to apply the necessary frontend changes, and then re-tested the implementation in GTM Preview and GA4 DebugView.

After the fix, each interaction generated a single analytics event.

---

### GTM Preview Connection

GTM Preview initially failed to connect to the website.

I checked the container configuration and confirmed the correct GTM container was installed before continuing with testing.

---

### Consent Mode v2

Cookiebot was configured so consent is collected before analytics tags run.

A default Consent Mode v2 state was also added so analytics remains denied until the visitor makes a choice.

I verified the consent behaviour in GTM Preview before continuing with the implementation.

---

### Cross-domain Measurement

To simulate a real-world implementation, cross-domain measurement was added to preserve attribution when users move between connected domains.

The implementation was tested to confirm sessions continued across domains.

---

### User ID

A demo login flow was used to test User ID tracking.

I verified that User ID was included with GA4 events after login and that it was cleared after logout.


---

## 💡 Skills Demonstrated

- Google Tag Manager (GTM)
- Google Analytics 4 (GA4)
- Ecommerce Measurement
- Data Layer Auditing
- Solution Design Reference (SDR)
- Consent Mode v2
- User ID Implementation
- Cross-domain Measurement
- Data Governance
- Quality Assurance & Validation
- Technical Documentation
