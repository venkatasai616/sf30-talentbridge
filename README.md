# sf30-talentbridge
30 Day SF chanllenges

Business Problem
TalentBridge receives client job openings by email, making it easy to lose track of active roles, which client each role belongs to, experience requirements, and whether a role is still open. We needed one centralized place in Salesforce to track every job opening and link it to its client account.

- **Day 1:** Created a free Salesforce Developer Edition org,
 configured Asia/Kolkata time zone, explored Company Information and the Account object in Object Manager, and added our first two client accounts (`Nimbus Software` and `Orbit Fintech`). *Learned:* Standard Salesforce objects like Account can be adapted directly to represent client companies before building custom objects.

- ##Day 2: ## What I Built and Why
- 1. Custom Object: Job Opening (Job_Opening__c)
Record Name: Job Title (Text) — clearly identifies each role in search results, list views, and related lists.

Custom Tab: Job Openings — gives recruiters direct access to all job records from the App Launcher.

Allow Reports: Enables custom reports and dashboards to track open versus closed roles.

Allow Activities: Unlocks Tasks, Events, Call Logs, and Email tracking directly on individual job opening records.

Allow Search: Makes job openings discoverable through Salesforce Global Search.

2. Custom Fields
Client (API Name: Client__c, Lookup to Account) — connects each job opening to a client company in a one-to-many relationship and displays all roles under the Account's Related tab.

Status (API Name: Status__c, Picklist: Open, On Hold, Closed) — standardizes hiring stages and defaults to Open when a new role is created.

Min Experience (API Name: Min_Experience__c, Number: 2 digits, 1 decimal) — stores required experience in years, including half-years like 1.5, for accurate filtering and sorting.

3. Sample Records and List View Verification
Sample Job Openings Created: Salesforce Developer (Nimbus Software, Open, 2.0 years), QA Engineer (Orbit Fintech, Open, 1.0 year), and Java Lead (Nimbus Software, Closed, 6.0 years).

Open Jobs List View: Filtered where Status equals Open with columns Job Title, Client, and Min Experience, displaying only Salesforce Developer and QA Engineer.

Related List Check: Verified on the Nimbus Software Account record that both Salesforce Developer and Java Lead appear automatically under its Job Openings related list.

# TalentBridge — Salesforce 30-Day Challenge (Day 3)

**Day 3/30: Candidates and Applications**  

## Overview

On Day 3, I extended the **TalentBridge** recruiting app to support a **many-to-many relationship** between **Job Openings** and **Candidates**.

In a real recruiting workflow, one candidate can apply to multiple jobs, and one job receives applications from multiple candidates. Because Salesforce does not allow direct many-to-many relationships between two objects, I modeled this using a **junction object** (`Application__c`) with **two Master-Detail relationships**, along with a **Roll-Up Summary** field on `Job Opening` to automatically count applicants with zero code or Flow.

---

## Data Model & Architecture

```mermaid
erDiagram
    ACCOUNT ||--o{ JOB_OPENING : "Lookup (Job Openings)"
    JOB_OPENING ||--o{ APPLICATION : "Master-Detail (1st)"
    CANDIDATE ||--o{ APPLICATION : "Master-Detail (2nd)"

    JOB_OPENING {
        number Applicant_Count "Roll-Up Summary (COUNT)"
    }
    CANDIDATE {
        string Name "Text (Candidate Name)"
        email Email__c "Email"
        phone Phone__c "Phone"
        number Total_Experience__c "Number (2, 1)"
    }
    APPLICATION {
        string Name "Auto Number (APP-{0000})"
        lookup Job_Opening__c "Master-Detail to Job Opening"
        lookup Candidate__c "Master-Detail to Candidate"
        picklist Stage__c "Applied (default) .. Rejected"
    }
```

### Why This Structure Was Chosen
* **Avoids duplicate Candidate profiles:** Putting a `Job Opening` field directly on `Candidate` would restrict each person to one application or force duplicate candidate records.
* **Supports multiple applicants per job:** Putting a `Candidate` field directly on `Job Opening` would restrict each role to a single applicant.
* **Keeps hiring status per application:** Placing `Stage__c` on `Application__c` (rather than on `Candidate__c`) allows the same candidate to be at *Interview* for one role and *Applied* for another at the same time.
* **Enables declarative aggregation:** Using Master-Detail unlocks native Roll-Up Summary calculations on the parent record (`Job Opening`).

---

## Object & Field Specifications

### 3.1 Custom Object: `Candidate` (`Candidate__c`)

| Setting | Value |
| :--- | :--- |
| **Label / Plural Label** | Candidate / Candidates |
| **API Name** | `Candidate__c` |
| **Record Name** | `Candidate Name` (`Text` — allows searching by applicant name) |
| **Object Options** | Allow Reports ✅, Allow Search ✅ |
| **Custom Tab** | Created (`Candidates` tab in `Custom Object Tabs`) |

**Custom Fields on `Candidate__c`:**

| Field Label | API Name | Data Type | Configuration / Notes |
| :--- | :--- | :--- | :--- |
| **Email** | `Email__c` | Email | Built-in email format validation |
| **Phone** | `Phone__c` | Phone | Contact phone number |
| **Total Experience** | `Total_Experience__c` | Number | Length: `2`, Decimal Places: `1` (supports values from `0` to `99.9`, e.g., `1.5`) |

---

### 3.2 Junction Object: `Application` (`Application__c`)

| Setting | Value |
| :--- | :--- |
| **Label / Plural Label** | Application / Applications |
| **API Name** | `Application__c` |
| **Record Name** | `Auto Number` — Format: `APP-{0000}`, Starting Number: `1` |
| **Object Options** | Allow Reports ✅, Allow Activities ✅ *(enables logging interview calls, emails, and tasks per application)* |
| **Custom Tab** | Created (`Applications` tab in `Custom Object Tabs`) |

**Custom Fields on `Application__c`:**

| Field Label | API Name | Data Type | Configuration / Notes |
| :--- | :--- | :--- | :--- |
| **Job Opening** | `Job_Opening__c` | Master-Detail | Related to `Job Opening` (`Job_Opening__c`); primary parent relationship |
| **Candidate** | `Candidate__c` | Master-Detail | Related to `Candidate` (`Candidate__c`); secondary parent relationship |
| **Stage** | `Stage__c` | Picklist | Values: `Applied`, `Screening`, `Interview`, `Offered`, `Hired`, `Rejected` (**Default:** `Applied`) |

---

### 3.3 Roll-Up Summary Field (on `Job Opening`)

Created on the **parent (master) object** — `Job Opening` (`Job_Opening__c`), not on `Application__c`.

| Setting | Value |
| :--- | :--- |
| **Object** | `Job Opening` (`Job_Opening__c`) |
| **Field Label / API Name** | Applicant Count / `Applicant_Count__c` |
| **Data Type** | Roll-Up Summary |
| **Summarized Object** | `Applications` (`Application__c`) |
| **Roll-Up Type** | `COUNT` |
| **Filter Criteria** | All records included in the calculation |
| **Field-Level Security & Layout** | Visible to Admin profile; added to Job Opening Page Layout |

---

## Lookup vs. Master-Detail (Key Schema Comparison)

| Feature | Lookup (`Account` → `Job Opening`) | Master-Detail (`Job Opening` / `Candidate` → `Application`) |
| :--- | :--- | :--- |
| **Roll-Up Summary Fields** | Not supported | Supported on the master (parent) object |
| **Parent Field Required?** | Optional by default | Always required on child records |
| **Delete Behavior** | Independent (orphan allowed) | Cascade delete (deleting parent deletes child records) |
| **Ownership & Sharing** | Independent per record | Child
## Field Label vs. API Name ##: 
The Field Label (such as Min Experience) is the user-friendly display name shown in the Salesforce interface, while the API Name (such as Min_Experience__c) is the permanent backend identifier used in formulas, Flows, Apex, and integrations. This allows admins to rename UI labels later without breaking underlying automation.
