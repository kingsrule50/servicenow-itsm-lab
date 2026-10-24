# ServiceNow ITSM Lab

I built and documented end-to-end IT Service Management workflows in ServiceNow, covering incident lifecycle management, service catalog configuration, change request submission through a CAB approval process, and operational reporting — demonstrating the hands-on ITSM skills required for IT support and service desk roles.

---

## ⚠️ The Problem This Lab Addresses

In many IT organizations, support teams lack a structured, standardized system for tracking, prioritizing, and resolving the issues that end users report every day. Without a proper ITSM platform, incidents get logged in emails or spreadsheets, accountability is unclear, resolution steps go undocumented, and there is no audit trail to show what was done or how long it took. This creates real operational risk:

- Users experience longer wait times because tickets are not properly triaged or assigned
- IT teams have no visibility into recurring issues, making it impossible to identify root causes or trends
- Change requests are approved informally with no rollback planning, testing documentation, or stakeholder sign-off — increasing the risk of outages
- Service requests have no standardized intake form, leading to incomplete information and back-and-forth between users and IT
- Leadership has no reporting data to measure team performance, ticket volumes, or resolution times

This lab addresses all of these gaps by implementing a structured ITSM workflow in ServiceNow:

- **Incident Management** — I created, investigated, documented, and resolved a real incident ticket through the full lifecycle, with work notes and resolution records at every stage
- **Service Catalog** — I built a self-service request form with custom variables so end users can submit properly structured hardware requests without emailing IT directly
- **Change Management** — I created a Normal change request with a full planning package — implementation plan, backout plan, and test plan — and routed it through CAB approval before any work began
- **Reporting & Analytics** — I built reports to give IT leadership visibility into incident volume by priority, workload distribution by agent, and open incidents by assignment group


---

## 🛠️ Environment

| Item | Detail |
|------|--------|
| Platform | ServiceNow Developer Instance |
| Version | Australia (Latest) |
| Instance URL | developer.servicenow.com |
| Lab Date | May 30–31, 2026 |

---

## 📁 Repository Structure

```
servicenow-itsm-lab/
├── README.md
├── docs/
│   └── lab-guide.md
└── screenshots/
    ├── part1-create-incident/
    ├── part2-resolve-incident/
    ├── part3-service-catalog-item/
    ├── part4-request-form/
    ├── part5-change-request/
    ├── part6-approval/
    ├── part7-reports/
    └── part8-additional-reports/
```


---

## ✅ Lab Completion Summary

| Part | Task | Status |
|------|------|--------|
| Part 1 | Create an Incident Ticket | ✅ Completed |
| Part 2 | Work and Resolve the Incident | ✅ Completed |
| Part 3 | Create a Service Catalog Item | ✅ Completed |
| Part 4 | Create the Request Form | ✅ Completed |
| Part 5 | Create a Change Request | ✅ Completed |
| Part 6 | Submit for Approval | ✅ Completed |
| Part 7 | Create Reports | ✅ Completed |
| Part 8 | Create Additional Reports | ✅ Completed |

---

## Part 1 — Create an Incident Ticket

**Goal:** Create a new incident ticket for a user who cannot access Outlook.

### Steps I Performed
1. I navigated to **Service Desk > Incidents > New** to open the new incident form.
2. I set the **Caller** to Melinda Carleton to identify the affected user.
3. I selected **Software** as the Category and **Email** as the Subcategory to classify the issue correctly.
4. I entered the Short Description: *"User cannot access Outlook — error: Cannot connect to server"*
5. I added a detailed Description documenting the error message, time of occurrence, and that other users in the building were not affected.
6. I set **Impact** to `2 - Medium` (one user affected, but unable to use email) and **Urgency** to `2 - Medium` (a webmail workaround was available). ServiceNow calculated **Priority** as `3 - Moderate` from the impact × urgency priority matrix — Priority is a read-only, calculated field.
7. I set **Assignment Group** to `Service Desk` to route the ticket to the correct team.
8. I clicked **Submit** — the system assigned incident number **INC0010007**.

### Screenshots

**`01-incident-form-filled.png`**
> I filled out the new incident form completely before submitting. This screenshot shows INC0010007 with all required fields populated: Caller (Melinda Carleton), Category (Software), Subcategory (Email), Impact (2-Medium), Urgency (2-Medium), the calculated Priority (3-Moderate, greyed out because it is derived from impact and urgency), Assignment Group (Service Desk), and the full short description and description. I verified all fields were correct before clicking Submit.

![Incident form filled](screenshots/part1-create-incident/01-incident-form-filled.png)

---

**`02-incident-list-view.png`**
> After submitting the incident, I navigated to the Incidents list view to confirm the record appeared in the system. This screenshot shows the full incident queue, confirming that INC0010007 was successfully created alongside other existing incidents in the environment.

![Incident list view](screenshots/part1-create-incident/02-incident-list-view.png)

---

**`03-incident-search-result.png`**
> I used the Number filter to search for INC0010007 specifically. The filtered result shows only my incident — Category: Software, Short Description: "User cannot access Outlook — error: Cannot connect to server" — confirming the incident number was assigned and the record is retrievable.

![Incident search result](screenshots/part1-create-incident/03-incident-search-result.png)

---

## Part 2 — Work and Resolve the Incident

**Goal:** Take ownership of the incident, document my investigation, and move it through to Resolved status.

### Steps I Performed
1. I opened incident **INC0010007** from the list view.
2. I changed the **State** from New to `In Progress` to indicate I had begun working the ticket.
3. I assigned the ticket to **chinedu Asuzu** (myself) so ownership was clearly recorded.
4. I added a **Work Note** documenting my investigation: I contacted the user, confirmed the error message, identified the Outlook profile as corrupted, and instructed the user to use OWA as a temporary workaround while I performed profile repair.
5. I navigated to the **Resolution Information** tab and entered Resolution Notes explaining how I fixed the issue: I rebuilt the Outlook profile, removed and re-added the Exchange account, and confirmed the issue was a corrupted OST file. The user verified Outlook was working.
6. I clicked **Resolve** — the State changed to `Resolved`, Resolution Code was set to `Resolved by change`, and the resolved timestamp was recorded as 2026-05-30 18:57:35.

### Screenshots

**`01-in-progress-work-note.png`**
> I updated the incident state to In Progress and self-assigned it to chinedu Asuzu. This screenshot shows the Notes tab with my work note entered, documenting the investigation steps I took: confirming the error, diagnosing the corrupted Outlook profile, and advising the user to use OWA in the interim while I worked on the fix.

![In progress with work note](screenshots/part2-resolve-incident/01-in-progress-work-note.png)

---

**`02-resolution-notes-entered.png`**
> I switched to the Resolution Information tab and entered my resolution notes before resolving the ticket. This screenshot shows the resolution details I documented: I rebuilt the Outlook profile, removed and re-added the Exchange account, confirmed the issue was a corrupted OST file, and closed with user confirmation that Outlook was fully working.

![Resolution notes entered](screenshots/part2-resolve-incident/02-resolution-notes-entered.png)

---

**`03-incident-resolved.png`**
> I clicked Resolve to move the incident to Resolved. This screenshot confirms INC0010007 is in Resolved state, assigned to chinedu Asuzu, with the resolution details recorded: Resolution Code "Resolved by change", Resolved By admin Administrator, Resolved timestamp 2026-05-30 18:57:35, and the full resolution notes in the Resolution Information tab. Resolved is not the final state — the caller can still reopen the ticket, and ServiceNow moves resolved incidents to Closed automatically after a configured number of days.

![Incident resolved](screenshots/part2-resolve-incident/03-incident-resolved.png)

### What I Would Do Differently

Reviewing the resolved record, I identified two data-quality issues I would correct in a production service desk:

- **Resolution code:** I selected *Resolved by change*, but this fix (rebuilding the Outlook profile and re-adding the Exchange account) was a direct workaround performed by the service desk, not a change request. *Solved (Permanently)* is the accurate code. Resolution codes feed reporting on how incidents are fixed, so the wrong code skews that data.
- **Resolved By:** The field recorded *admin Administrator* because I was logged in to the instance as the admin account while the ticket was assigned to me. In practice, agents should work tickets under their own named account so the audit trail shows who actually performed each action.

---

## Part 3 — Create a Service Catalog Item

**Goal:** Build a new Service Catalog item called "New Laptop Request" under the Hardware category.

### Steps I Performed
1. I navigated to **Service Catalog > Maintain Items** to access the catalog item management area.
2. I clicked **New** to open a blank catalog item form.
3. I set the **Name** to `New Laptop Request` and the **Category** to `Hardware`.
4. I set **Catalogs** to `Service Catalog` so the item would be visible to end users.
5. I added a Short Description: *"Request a new or replacement laptop"*
6. I added a detailed Description in the rich text editor explaining the purpose of the form, the 2-business-day review timeline, and the 5–7 business day delivery window after approval.
7. I set the **Owner** to `admin Administrator` and clicked **Update** to save the item.

### Screenshots

**`01-catalog-items-list.png`**
> I navigated to Service Catalog > Maintain Items to access the catalog management area. This screenshot shows the full Catalog Items list with 195 existing items, confirming I successfully reached the right section before creating my new item.

![Catalog items list](screenshots/part3-service-catalog-item/01-catalog-items-list.png)

---

**`02-new-laptop-request-item.png`**
> I completed the New Laptop Request catalog item form. This screenshot shows the saved record with all details filled in: Name (New Laptop Request), Category (Hardware), Catalogs (Service Catalog), Active checkbox checked, Owner (admin Administrator), Short Description, and the full detailed description with request instructions entered in the rich text editor.

![New Laptop Request item](screenshots/part3-service-catalog-item/02-new-laptop-request-item.png)

---

## Part 4 — Create the Request Form (Variables)

**Goal:** Add four custom form fields (variables) to the New Laptop Request item so end users can provide the information needed to fulfill their request.

### Steps I Performed
1. I opened the **New Laptop Request** item and scrolled to the **Variables** related tab at the bottom.
2. I clicked **New** and created Variable 1 — **Requester Name**: Type: Single Line Text, Order: 100, Mandatory: Yes.
3. I created Variable 2 — **Business Justification**: Type: Multi Line Text, Order: 200, Mandatory: Yes.
4. I created Variable 3 — **Required By Date**: Type: Date, Order: 300, Mandatory: Yes.
5. I created Variable 4 — **Laptop Model Preference**: Type: Single Line Text, Order: 400, Mandatory: No (optional field).
6. I confirmed all 4 variables appeared in the Variables (4) tab in the correct order.
7. I clicked **Try It** to preview the form in the Service Catalog portal and verified all fields rendered correctly.

### Screenshots

**`01-variable-requester-name.png`**
> I created the first variable for the request form. This screenshot shows the variable configuration for "Requester Name" — I set the Type to Single Line Text, assigned Order 100 so it appears first, checked Mandatory, and set the Question label to "Requester Name" with system name "requester_name".

![Variable: Requester Name](screenshots/part4-request-form/01-variable-requester-name.png)

---

**`02-variable-business-justification.png`**
> I created the second variable for the form. This screenshot shows the "Business Justification" variable configured as Multi Line Text (to give users enough space to explain their request), Order 200, Mandatory checked, with system name "business_justification".

![Variable: Business Justification](screenshots/part4-request-form/02-variable-business-justification.png)

---

**`03-variable-required-by-date.png`**
> I created the third variable using the Date type so users get a date picker in the form. This screenshot shows the "Required By Date" variable with Type: Date, Order: 300, Mandatory checked, and system name "required_by_date".

![Variable: Required By Date](screenshots/part4-request-form/03-variable-required-by-date.png)

---

**`04-variable-laptop-model-preference.png`**
> I created the fourth and final variable as an optional field. This screenshot shows "Laptop Model Preference" configured as Single Line Text, Order 400, Mandatory unchecked — allowing users to specify a preferred model without making it a requirement to submit the request.

![Variable: Laptop Model Preference](screenshots/part4-request-form/04-variable-laptop-model-preference.png)

---

**`05-all-variables-saved.png`**
> After saving all four variables, I confirmed they all appeared correctly in the Variables (4) tab on the catalog item. This screenshot shows all four fields listed in order: Requester Name (Single Line Text, 100), Business Justification (Multi Line Text, 200), Required By Date (Date, 300), and Laptop Model Preference (Single Line Text, 400).

![All variables saved](screenshots/part4-request-form/05-all-variables-saved.png)

---

**`06-form-preview.png`**
> I clicked Try It to preview the form as an end user would see it. This screenshot shows the live New Laptop Request form in the Service Catalog portal (under Hardware category) with all four fields rendering correctly: Requester Name (required), Business Justification (required multi-line), Required By Date (required date picker), and Laptop Model Preference (optional). The item description and Order Now button are also visible.

![Form preview](screenshots/part4-request-form/06-form-preview.png)

---

## Part 5 — Create a Change Request

**Goal:** Create a Normal change request to document a planned Windows security update deployment.

### Steps I Performed
1. I navigated to **Change > Create New** and selected **Normal** as the change model (ITIL Mode 1 Normal Change).
2. I set **Category** to `Software` and **Risk** to `Low`.
3. I set **Impact** to `2 - Medium` to reflect the scope of the update across company workstations.
4. I entered Short Description: *"Windows Security Update Deployment"*
5. I entered a Description explaining the purpose: deploying monthly Windows security updates to company workstations to address vulnerabilities and improve system security.
6. I filled in the **Planning** tab with a Justification, a 5-step Implementation Plan, and a Risk and Impact Analysis.
7. I added a **Backout Plan** (uninstall updates and restore from backup if issues occur) and a **Test Plan** (pilot on a small device group before full rollout).
8. I clicked **Submit** — the system assigned change number **CHG0030001**.

### Screenshots

**`01-change-template-selection.png`**
> I opened Change Management and was presented with the template selection screen. I selected the "Normal" template (highlighted in teal) as this was a planned, low-risk update deployment that required the full CAB review and approval process.

![Change template selection](screenshots/part5-change-request/01-change-template-selection.png)

---

**`02-change-request-planning.png`**
> I completed the main change request form and the Planning tab. This screenshot shows CHG0030001 in New state with all header fields filled (Category: Software, Risk: Low, Impact: 2-Medium, Short Description, Description) and the Planning tab open showing my Justification, 5-step Implementation Plan, and Risk and Impact Analysis.

![Change request planning tab](screenshots/part5-change-request/02-change-request-planning.png)

---

**`03-backout-and-test-plan.png`**
> I scrolled down to complete the Backout Plan and Test Plan fields in the Planning tab. This screenshot shows both plans filled in — the Backout Plan describes reverting to the previous state using backup or system restore procedures, and the Test Plan outlines piloting the update on a small group of devices before deploying to all systems.

![Backout and test plan](screenshots/part5-change-request/03-backout-and-test-plan.png)

---

**`04-change-request-list.png`**
> After submitting, I verified CHG0030001 appeared in the Change Requests list. This screenshot shows the change queue with my "Windows Security Update Deployment" record highlighted, confirming it was successfully created with Type: Normal and State: New.

![Change request list](screenshots/part5-change-request/04-change-request-list.png)

---

## Part 6 — Submit for Approval

**Goal:** Move the change through the CAB approval workflow and confirm it reaches Scheduled status.

### Steps I Performed
1. I opened CHG0030001 and navigated to the **Schedule** tab.
2. I set the **Planned Start Date** to `2026-05-31 09:00` and **Planned End Date** to `2026-05-31 11:00`.
3. I clicked **Request Approval** — the change moved to Assess state and then to Authorize, with a "Change is waiting for approval" banner displayed.
4. I opened the **Approvers (6)** tab and saw six CAB approvers in Requested state.
5. I clicked on the approval record for **Bernard Laboy** to open the approval detail view.
6. I reviewed the full change summary displayed on the approval record and clicked **Approve**.
7. I confirmed the change state moved to **Scheduled** with the "Approved Change Request: CHG0030001" banner displayed and Bernard Laboy showing as Approved in the approvers list.

> **Extended lifecycle:** After approval, I continued the change through Implement → Review → Closed to demonstrate the complete end-to-end Normal change lifecycle, not just the approval stage.

### Screenshots

**`01-assess-state-schedule.png`**
> I opened the Schedule tab on CHG0030001 and entered the planned change window. This screenshot shows the Planned Start Date set to 2026-05-31 09:00:00 and Planned End Date set to 2026-05-31 11:00:00 with the "Request Approval" button visible in the action bar, ready to trigger the approval workflow.

![Assess state with schedule](screenshots/part6-approval/01-assess-state-schedule.png)

---

**`02-authorize-waiting-approval.png`**
> After I clicked Request Approval, the change moved to Authorize state. This screenshot shows the "Change is waiting for approval" banner and the Approvers (6) tab listing all six CAB approvers — all in Requested state — confirming the approval workflow was successfully triggered and the change was pending CAB review.

![Authorize waiting for approval](screenshots/part6-approval/02-authorize-waiting-approval.png)

---

**`03-approval-record-detail.png`**
> I opened the approval record for Bernard Laboy to review the change before approving. This screenshot shows the full change summary presented to the approver: CHG0030001 details, Risk (Low), Impact (2-Medium), Planned start and end dates, and all planning content (Justification, Implementation Plan, Risk Analysis, Backout Plan, Test Plan). The Approve and Reject buttons are visible at the top.

![Approval record detail](screenshots/part6-approval/03-approval-record-detail.png)

---

**`04-change-scheduled-approved.png`**
> After I approved the change, the system automatically moved CHG0030001 to Scheduled state. This screenshot confirms the state change with the "Approved Change Request: CHG0030001" success banner, the Scheduled stage highlighted in the progress bar (with New, Assess, and Authorize all checked), and the Approvers tab showing Bernard Laboy as Approved with remaining approvers marked as No Longer Required.

![Change scheduled after approval](screenshots/part6-approval/04-change-scheduled-approved.png)

---

**`05-implement-state-audit-trail.png`** *(Extended lifecycle)*
> I advanced the change to Implement state and added a work note documenting the start of implementation. This screenshot shows the Notes tab with my work note entered and the activity log displaying the full state transition audit trail: New → Assess → Authorize → Scheduled → Implement.

![Implement state audit trail](screenshots/part6-approval/05-implement-state-audit-trail.png)

---

**`06-change-implement-list.png`** *(Extended lifecycle)*
> I confirmed CHG0030001 appeared in the Change Requests list with its updated state. This screenshot shows the list view with my change highlighted, now showing State: Implement with the planned dates (2026-05-31 09:00 to 11:00) and assigned to chinedu Asuzu.

![Change implement list view](screenshots/part6-approval/06-change-implement-list.png)

---

**`07-implement-deployment-complete.png`** *(Extended lifecycle)*
> I added a completion work note after finishing the deployment. This screenshot shows the Notes tab with my work note reading "Deployment completed successfully — security updates installed on target systems, no issues encountered during deployment, systems restarted and verified operational." The growing activity log shows the state history building up.

![Implement deployment complete](screenshots/part6-approval/07-implement-deployment-complete.png)

---

**`08-review-state-notes.png`** *(Extended lifecycle)*
> I moved the change to Review state and documented the post-implementation review. This screenshot shows my review work note confirming: updates installed successfully, applications tested, users confirmed normal operation, no incidents reported, and change objectives achieved. The activity log now shows the Implement → Review transition.

![Review state notes](screenshots/part6-approval/08-review-state-notes.png)

---

**`09-closure-information.png`** *(Extended lifecycle)*
> I filled in the Closure Information tab before closing the change. This screenshot shows the Close code set to "Successful" and my close notes documenting that Windows security updates were deployed to all target systems, validation testing passed, no rollback was required, and the change was closed successfully.

![Closure information](screenshots/part6-approval/09-closure-information.png)

---

**`10-change-closed.png`** *(Extended lifecycle)*
> I clicked Close to finalize the change. This screenshot confirms CHG0030001 is now in Closed state — every stage in the progress bar is checked (New ✓, Assess ✓, Authorize ✓, Scheduled ✓, Implement ✓, Review ✓, Closed). This demonstrates the complete Normal change lifecycle from creation through closure.

![Change closed](screenshots/part6-approval/10-change-closed.png)

---

## Part 7 — Create Reports

**Goal:** Build an "Incident Volume by Priority" bar chart report using the ServiceNow report builder.

### Steps I Performed
1. I used the global search bar to search for "reports" and navigated to **Core UI artifacts > Reports**.
2. I reviewed the Reports list which showed 692 existing system reports.
3. I clicked **Create New** to open the report creation wizard.
4. I set the **Report Name** to `Incident Volume by Priority`.
5. I set the **Data Source** to `Incidents.Open (Incident)` (Table: Incident, Conditions: Active = true).
6. I advanced to the **Type** step and selected **Bar Chart** from the Bars section.
7. I advanced to the **Configure** step and set **Group by** to `Priority`.
8. I clicked **Run** — the chart rendered with all five priority levels broken out on the x-axis.
9. I clicked **Save** to store the completed report.

### Screenshots

**`01-navigate-to-reports.png`**
> I typed "reports" into the global search bar to find the Reports module. This screenshot shows the search results dropdown with "Core UI artifacts — Reports" highlighted, which I clicked to navigate to the report creation area.

![Navigate to reports](screenshots/part7-reports/01-navigate-to-reports.png)

---

**`02-reports-list.png`**
> I arrived at the Reports module and confirmed I was in the right place. This screenshot shows the full reports list with 692 system reports available (1 to 20 of 692), listed alphabetically with their table, type, and field details. I then clicked Create New to begin building my report.

![Reports list](screenshots/part7-reports/02-reports-list.png)

---

**`03-create-report-data-step.png`**
> I opened the Create a report wizard. This screenshot shows Step 1 (Data tab) with the blank Report name field, Source type set to Data source, and the Data source dropdown awaiting my selection. The Analytics Q&A panel is visible in the main area.

![Create report data step](screenshots/part7-reports/03-create-report-data-step.png)

---

**`04-report-data-configured.png`**
> I filled in the Data step for my report. This screenshot shows the Report Name set to "Incident Volume by Priority" and the Data source set to "Incidents.Open (Incident)". The left panel confirms Table: Incident and Applied conditions: Active = true, meaning the report will pull all currently active incidents.

![Report data configured](screenshots/part7-reports/04-report-data-configured.png)

---

**`05-report-type-bar-chart.png`**
> I advanced to the Type step to choose my visualization. This screenshot shows the chart type panel on the left with Bar chart options available (grouped, stacked, horizontal variants). The main panel displays a data table preview showing 41 incidents with Number, Priority, State, Category, and Assignment Group columns, giving me a preview of the underlying data.

![Report type bar chart selection](screenshots/part7-reports/05-report-type-bar-chart.png)

---

**`06-report-configure-groupby.png`**
> I advanced to the Configure step and set Group by to Priority. This screenshot shows the left panel with Group by: Priority selected and Aggregation set to Count. The chart preview shows a single bar at this stage — the grouping resolves fully once the report is run with the final configuration applied.

![Report configure group by priority](screenshots/part7-reports/06-report-configure-groupby.png)

---

**`07-report-final-bar-chart.png`**
> I ran the report and it rendered correctly as a bar chart grouped by priority. This screenshot shows the final "Incident Volume by Priority" chart with all five priority groups displayed on the x-axis (1-Critical, 5-Planning, 3-Moderate, 2-High, 4-Low) and the Incident Count on the y-axis. 1-Critical has the highest volume at approximately 16 incidents. I saved the report after confirming the output was correct.

![Report final bar chart](screenshots/part7-reports/07-report-final-bar-chart.png)

---

## Part 8 — Create Additional Reports

**Goal:** Create two additional incident reports to provide operational visibility across agents and assignment groups.

> **Note:** The lab guide specifies "Mean Time to Resolution" as one of the Part 8 reports. I created "Open Incidents by Assignment Group" instead, which provides equally valuable insight into workload distribution across IT teams.

### Steps I Performed
1. I created Report 2 — **Open Incidents by Assigned To**:
   - I set Data source to Incidents.Open (Incident)
   - I selected Bar Chart and set Group by to Assigned to
   - I ran and saved the report.
2. I created Report 3 — **Open Incidents by Assignment Group**:
   - I set Data source to Incidents.Open (Incident)
   - I selected Bar Chart and set Group by to Assignment group
   - I ran and saved the report.

### Screenshots

**`01-assignment-group-report-data.png`**
> I started creating the "Open Incidents by Assignment Group" report. This screenshot shows Step 1 (Data) with the Report name set to "Open Incidents by Assignment Group" and the Data source set to Incidents.Open (Incident). The left panel confirms Table: Incident and Applied conditions: Active = true.

![Assignment group report data step](screenshots/part8-additional-reports/01-assignment-group-report-data.png)

---

**`02-open-incidents-by-agent.png`**
> I ran the "Open incidents by Assigned To" report and it rendered as a bar chart grouped by individual agents. This screenshot shows the chart with agents on the x-axis — (empty/unassigned), ITIL User, Beth Anglin, Don Goodliffe, Fred Luddy, David Loo, Howard Johnson, and Bud Richman — with unassigned incidents showing the highest count at approximately 14. This tells me a large portion of open incidents are not yet assigned to an agent.

![Open incidents by assigned agent](screenshots/part8-additional-reports/02-open-incidents-by-agent.png)

---

**`03-open-incidents-by-agent-saved.png`**
> I saved the report and re-opened it in Edit report mode to confirm it persisted correctly. This screenshot shows the same "Open incidents by Assigned To" bar chart in the saved Edit report view, with the toolbar showing Save and Run buttons confirming the report was successfully stored.

![Open incidents by agent saved](screenshots/part8-additional-reports/03-open-incidents-by-agent-saved.png)

---

**`04-open-incidents-by-assignment-group.png`**
> I ran the "Open Incidents by Assignment Group" report to see workload distribution across teams. This screenshot shows the final bar chart with six assignment groups on the x-axis: (empty), Service Desk, Software, Hardware, Network, and Operations. The unassigned group is highest at approximately 21 incidents, followed by Service Desk at approximately 6 — indicating the Service Desk queue needs attention and many incidents still need to be routed to an assignment group.

![Open incidents by assignment group](screenshots/part8-additional-reports/04-open-incidents-by-assignment-group.png)

---

## Key Concepts Demonstrated

| Concept | Where Applied |
|---------|--------------|
| Incident lifecycle (New → In Progress → Resolved) | Parts 1–2 |
| Categorization and impact × urgency prioritization | Part 1 |
| Work notes and resolution documentation | Part 2 |
| Resolution data quality (resolution codes, named-account audit trail) | Part 2 |
| Service Catalog item creation | Part 3 |
| Form variable types (text, date, multi-line) | Part 4 |
| Change Management lifecycle (Normal change) | Parts 5–6 |
| CAB approval workflow | Part 6 |
| Change state transitions and audit trail | Part 6 |
| Report creation wizard (data source, type, grouping) | Parts 7–8 |
| Incident analytics by priority, agent, and group | Parts 7–8 |

---

## Skills Demonstrated

- ServiceNow platform navigation and administration
- ITIL-aligned incident management workflow
- Service Catalog design and variable configuration
- Change Management and CAB approval process
- Report building and incident analytics
- ITSM documentation (work notes, resolution notes, closure information)

---

*Built on a free ServiceNow Personal Developer Instance from [developer.servicenow.com](https://developer.servicenow.com).*

