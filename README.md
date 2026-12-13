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

## Field Label vs. API Name ##: 
The Field Label (such as Min Experience) is the user-friendly display name shown in the Salesforce interface, while the API Name (such as Min_Experience__c) is the permanent backend identifier used in formulas, Flows, Apex, and integrations. This allows admins to rename UI labels later without breaking underlying automation.
