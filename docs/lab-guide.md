# ServiceNow ITSM Lab — Lab Guide

This document lists the tasks I followed in this lab. The two setup sections were completed before Part 1 and are not documented in the README.

---

## Setup A - Create Your Free ServiceNow Environment
1. Go to developer.servicenow.com.
2. Create a free account.
3. Sign in and click Request Instance.
4. Choose the latest version available.
5. Click Request and wait for the environment to be created.
6. Open the email from ServiceNow and save your login information.
7. Sign in to your new ServiceNow environment.

## Setup B - Explore ServiceNow
1. Locate the Incident area.
2. Locate the Problem area.
3. Locate the Change area.
4. Locate the Service Catalog area.
5. Locate the Reports area.
6. Spend a few minutes clicking through each section.

## Part 1 - Create an Incident Ticket
1. Open Service Desk > Incidents > New.
2. Create a ticket for a user who cannot access Outlook.
3. Select Software as the category.
4. Select Email as the subcategory.
5. Enter a short description explaining the issue.
6. Add details describing the problem.
7. Set Priority to Moderate.
8. Select Service Desk as the assignment group.
9. Click Submit.
10. Write down the incident number.

## Part 2 - Work and Resolve the Incident
1. Open the incident you created.
2. Change the status to In Progress.
3. Assign the ticket to yourself.
4. Add a work note describing what you investigated.
5. Add resolution notes describing how the issue was fixed.
6. Change the status to Resolved.
7. Change the status to Closed.

## Part 3 - Create a Service Catalog Item
1. Open Service Catalog.
2. Select Maintain Items and click New.
3. Create an item named New Laptop Request.
4. Select Hardware as the category.
5. Add a short description.
6. Add detailed instructions for requesting a laptop.
7. Assign the item to the IT Hardware Team.
8. Save the item.

## Part 4 - Create the Request Form
1. Open the Variables section.
2. Add a field called Requester Name.
3. Add a field called Business Justification.
4. Add a field called Required By Date.
5. Add a field called Laptop Model Preference.
6. Save the form.
7. Preview the form and confirm all fields appear correctly.

## Part 5 - Create a Change Request
1. Open Change > New.
2. Create a change request for a Windows security update.
3. Select Software as the category.
4. Set Risk to Low.
5. Set Impact to Medium.
6. Enter a planned start date.
7. Enter a planned end date.
8. Add a description explaining the update.

## Part 6 - Submit for Approval
1. Add a testing plan.
2. Add a rollback plan.
3. Click Request Approval.
4. On the approval pane click requested to open the approval section.
5. Approve the request.
6. Confirm the change moves to Scheduled status.

## Part 7 - Create Reports
1. Open Reports and select Create New.
2. Create a report named Incident Volume by Priority.
3. Choose Incident as the data source.
4. Choose Bar Chart.
5. Group the data by Priority.
6. Run the report and save it.

## Part 8 - Create Additional Reports
1. Create a report showing Mean Time to Resolution.
2. Create a report showing Open Incidents by Assigned Agent.
3. Save both reports.

## Final Verification
1. Confirm you created an incident ticket.
2. Confirm you resolved and closed the ticket.
3. Confirm you created a service catalog item.
4. Confirm you created and approved a change request.
5. Confirm you created reports.
6. Sign out of ServiceNow.
