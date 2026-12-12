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
├── 01_Test Documentation/
│   └── Test Plan & QA Report.docx      # Detailed quality assurance strategy, scope, test methodologies with execution summary
├── 02_Bug Reports/
    └── Test Case & Bug Track.xlsx      # 4 Tab Workbook: Dashboard, Test Cases, Bug Tracking, Requirement Matrix
├── 03_Postman API Suite/
│   └── ERP_API                         # Automated Postman assertions (HTTP 201, 400, 403)
├── 04_Execution Screenshots/           # Visual evidence of test passes, defects & DevTools audits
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
| **BUG-002** | TC-15 | **High** | Stored Cross-Site Scripting (XSS) in POD Notes (img src=x onerror=alert(...)). | User notes rendered via unescaped .innerHTML. Patched to .innerText and verified via Sanity test (TC-17). | **Verified Fixed** |
| **BUG-003** | TC-16 | **High** | Client-side JavaScript variable tampering (bill.pod = 'Good') bypasses Bad POD dispatch block. | Workflow state stored in mutable client-side JS variables. Move state validation to backend APIs. | **Open** |

## 5. Execution & Evidence Gallery

### Master QA Dashboard & Test Matrix
![Master Test Case Summary](04_Execution_Screenshots/10_Master_Test_Case_Summary_Excel.png)

### Functional & Business Logic Validation
* **POD "Bad" Dispatch Block (`TC-05`):** Verifies the ERP prevents dispatching bills when delivery remarks are marked `Bad`.
  ![POD Bad Block](04_Execution_Screenshots/02_TC05_POD_Bad_Dispatch_Blocked.png)
* **End-to-End Billing Lifecycle (`TC-07`):** Confirms sequential transition from `Created` → `Dispatched` → `Forwarded` → `Received`.
  ![End to End Received](04_Execution_Screenshots/03_TC07_EndToEnd_Bill_Received.png)

### API Assertions & Web Security Findings
* **Postman API & RBAC Assertions (`TC-13` & `TC-14`):** Automated status code verification for `400 Bad Request` (Bad POD) and `403 Forbidden` (Unauthorized Role).
  ![Postman Assertions](04_Execution_Screenshots/09_TC13_TC14_Postman_API_Assertions.png)
* **Stored XSS Proof of Concept (`BUG-002` / `TC-15`):** Unsanitized payload execution in the POD Inspector Notes field prior to `.innerText` remediation.
  ![XSS Vulnerability](04_Execution_Screenshots/06_TC15_BUG002_XSS_Alert_Popup.png)
* **Chrome DevTools State Tampering (`BUG-003` / `TC-16`):** Demonstrating client-side state bypass via DevTools Console.
  ![DevTools Tampering](04_Execution_Screenshots/07_TC16_BUG003_DevTools_Console_Tampering.png)

## 6. Tools & Skills Demonstrated
* **QA Methodologies:** Test Planning, Test Case Design, Requirement Traceability Matrix (RTM), Smoke, Sanity, Functional, Boundary Value Analysis, and Regression Testing.
* **API Testing:** Postman Desktop (payload validation, automated JavaScript response assertions).
* **Application Security (AppSec):** OWASP Top 10 (XSS), Role-Based Access Control (RBAC), and Chrome DevTools DOM/Console inspection.
