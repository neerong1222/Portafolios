# Test Plan for OrangeHRM

## 1. Objective
Verify the functionality, usability, and reliability of the OrangeHRM Open Source web application.

## 2. Scope
- **In scope:** Login, Admin, PIM, Leave modules
- **Out of scope:** Mobile testing, performance testing, security/penetration testing

## 3. Approach
- Black-box testing
- Functional: smoke, sanity, regression
- Exploratory sessions (timeboxed)

## 4. Test Items
- Web UI (latest stable at https://opensource-demo.orangehrmlive.com)

## 5. Test Environment
- Browser(s): Firefox ESR, Chromium
- OS: Linux/Windows
- Test data: Demo credentials

## 6. Entry & Exit Criteria
- **Entry:** App accessible, basic data seeded
- **Exit:** All planned cases executed; critical defects closed or accepted by stakeholders

## 7. Risks & Mitigations
- **Env downtime** → keep local notes and re-run when restored
- **Unstable demo data** → snapshot expected values and attach evidence

## 8. Deliverables
Test cases, bug reports, execution evidence, and a summary report.