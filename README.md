# ERP-QA-Security-Validation
**Domain:** Enterprise Resource Planning (Logistics & Billing Module)  
**Testing Scope:** Smoke, Sanity, Functional, UI/Boundary, Regression, API Validation (Postman), and Web Application Security (OWASP XSS & RBAC)  

## 1. Project Overview & Business Workflow

This project validates the functional accuracy, state-machine integrity, and web security of **Logistics & Billing ERP module**. The testing suite covers the complete end-to-end lifecycle of a commercial bill from initial invoice creation to final accounts clearance:

```
[Delivery & Invoice Entry] 
          │
          ▼
[Proof of Delivery (POD) Remark] ──► If "Bad"  ──► [Block Bill Dispatch / Hold]
          │
     If "Good"
          │
          ▼
   [Bill Dispatch] ──► [Bill Forwarding] ──► [Bill Receiving]
```
### User Roles Tested
* **Logistics Executive:** Logs delivery details and updates Proof of Delivery (Good / Bad) remarks.
* **Billing Clerk:** Creates invoices and initiates Bill Dispatch for verified deliveries.
* **Department Approver:** Reviews and executes Bill Forwarding.
* **Accounts Receiver:** Verifies final documentation and confirms Bill Receiving.

## 2. Repository Structure

```
ERP-QA-Portfolio/
├── 1_Test Documentation/
│   └── Test Plan.docx                  # Detailed quality assurance strategy, scope, test methodologies with execution summary
├── 2_Test Reports/
    └── Test Case & Bug Track.xlsx      # 4 Tab Workbook: Dashboard, Test Cases, Bug Tracking, Requirement Matrix
├── 3_Postman API Suite/
│   └── ERP_API                         # Automated Postman assertions (HTTP 201, 400, 403)
├── 4_Execution Screenshots/            # Visual evidence of test passes, defects & DevTools audits
├── erp.html                            # Interactive single-page ERP testbed
```

## 3. Test Execution Metrics & Coverage

A total of **18 structured test cases** were designed and executed across six testing categories, achieving **100% requirement traceability** (REQ-01 through REQ-06):

| Test Category | Total Cases | Passed | Failed | Pass Rate |
| :--- | :---: | :---: | :---: | :---: |
| **Smoke Testing** | 2 | 2 | 0 | 100.0% |
| **Functional Testing** | 6 | 6 | 0 | 100.0% |
| **UI & Boundary Testing** | 4 | 3 | 1 | 75.0% |
| **API Validation & RBAC (Postman)** | 2 | 2 | 0 | 100.0% |
| **AppSec & Client Integrity (DevTools)** | 2 | 0 | 2 | 0.0% |
| **Sanity & Regression Testing** | 2 | 2 | 0 | 100.0% |
| **Overall Total** | **18** | **15** | **3** | **83.3%** |

## 4. Key Defects & Security Findings

During execution, **3 high-impact defects** were uncovered, logged in the Defect Log, and validated:

| Defect ID | Linked TC | Severity | Summary | Root Cause & Remediation | Status |
| :--- | :---: | :---: | :--- | :--- | :---: |
| **BUG-001** | TC-12 | **Critical** | UI fails to restrict Bill Receiving action for unauthorized Logistics Executive role. | Role switcher lacks UI access control and session token checks. Enforce RBAC on UI buttons and API endpoints. | **Open** |
| **BUG-002** | TC-15 | **High** | Stored Cross-Site Scripting (XSS) in POD Notes (img src=x onerror=alert('XSS')). | User notes rendered via unescaped .innerHTML. Patched to .innerText and verified via Sanity test (TC-17). | **Verified Fixed** |
| **BUG-003** | TC-16 | **High** | Client-side JavaScript variable tampering (bill.pod = 'Good') bypasses Bad POD dispatch block. | Workflow state stored in mutable client-side JS variables. Move state validation to backend APIs. | **Open** |

## 5. Execution Evidence

### QA Dashboard and Test Matrix
[Test Case Summary]
<img width="1920" height="747" alt="14_Test Case Summary" src="https://github.com/user-attachments/assets/1630679a-f80d-404a-8cc3-484abd9a75a5" />

### Functional and Business Logic Validation
* **POD "Bad" Dispatch Block (TC-05):** Verifies the ERP prevents dispatching bills when delivery remarks are marked Bad. Invoice-102 with POD Remark set to Bad, showing the red error message: "Blocked: POD Remark must be 'Good' before Bill Dispatch". Proves negative business logic and state restrictions.

[Bad POD Block]
<img width="1920" height="1080" alt="3_BadPOD DispatchBlocked" src="https://github.com/user-attachments/assets/0cd35543-3ca5-4fdf-8644-5acf0fab8d44" />

* **End-to-End Billing Lifecycle (TC-07):** Confirms sequential transition from Created -> Dispatched -> Forwarded -> Received. Invoice-101 showing the final completed status Stage: Received (POD: Good) after completing Dispatch, Forwarding, and Receiving.

[End to End Flow bypassing Bill Dispatch & Bill Forwarding]
<img width="1920" height="1080" alt="4_EndToEnd Flow(1)" src="https://github.com/user-attachments/assets/af621016-8de3-4922-9486-e3057dc26430" />

[End to End Flow without bypassing]
<img width="1920" height="1080" alt="5_EndToEnd Flow(2)" src="https://github.com/user-attachments/assets/c66d6588-b733-4fc4-9c83-e0df90062c01" />

### API Assertions and Web Security Findings
* **Postman API & RBAC Assertions (TC-13 and TC-14):** Automated status code verification for "400 Bad Request" (Bad POD) and "403 Forbidden" (Unauthorized Role). Proves low-code API validation and RBAC status code testing.

[Postman Assertions]
<img width="1920" height="1080" alt="13_Postman (400,403 Request)" src="https://github.com/user-attachments/assets/f644a439-27df-4669-a502-c2d0761385c4" />
  
* **Stored XSS Proof of Concept (BUG-002 / TC-15):** Unsanitized payload execution in the POD Remark Notes field prior to ".innerText" remediation. The browser alert box ("XSS") triggered after entering "img src=x onerror=alert('XSS')". Visual evidence for BUG-002 (OWASP Top 10 Cross-Site Scripting).

[XSS Vulnerability]
<img width="1920" height="1080" alt="9_XSS Alert" src="https://github.com/user-attachments/assets/4cea9242-cec2-42af-b736-24ddd433f817" />

* **Chrome DevTools State Tampering (BUG-003 / TC-16):** Demonstrating client-side state bypass via DevTools Console by running "bill.pod = 'Good'; render();" to bypass a Bad POD block.

[DevTools Tampering]
<img width="1920" height="1080" alt="10_DevTools Console Tampering" src="https://github.com/user-attachments/assets/73650bc9-cf1c-4eb9-9723-2ac2e847fb82" />

## 6. Tools and Skills Demonstrated
* **QA Methodologies:** Test Planning, Test Case Design, Requirement Traceability Matrix (RTM), Smoke, Sanity, Functional, Boundary Value Analysis, and Regression Testing.
* **API Testing:** Postman Desktop (payload validation, automated JavaScript response assertions).
* **Application Security (AppSec):** OWASP Top 10 (XSS), Role-Based Access Control (RBAC), and Chrome DevTools DOM/Console inspection.
