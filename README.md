**This README provides an overview, screenshots, and design documentation. Please contact me if you are interested in full technical solution and source code. Thank you.**

# Smart Lead Scoring

A Dynamics 365 Sales extension that automates lead scoring, enrichment, and manager approvals to streamline the qualification process. The solution demonstrates Power Platform integration, Dataverse automation, external API enrichment, and governance features such as environment variables, Solution Checker, and DLP policies.

---

## Overview

Smart Lead Scoring helps sales teams qualify leads more effectively by combining **automated scoring**, **manager approvals**, and **external data enrichment**.  
- Sales reps focus on the most promising opportunities.  
- Managers maintain oversight with approval gates and scheduled reminders.  
- The system enriches lead records with contextual data (weather/location) and ensures governance through environment variables, DLP, and ALM practices.  

---

## Impact

The Smart Lead Scoring app reduces manual qualification effort by ~30–40%, improves pipeline quality by filtering out up to 25% of low-value leads, and ensures timely manager oversight through automated approvals and reminders.

---

## Key Features

- **Automated Scoring**: Lead score is calculated via Dataverse Formula column using Industry, Annual Revenue, and Number of Employees.  
- **Approval Workflow**: Manager approval required for Leads that pass the score threshold.  
- **Lead Enrichment**: On-demand retrieval of weather data for the Lead’s location via Azure Function + external API.  
- **Qualification & Disqualification**: Guided qualification process for Leads above the score threshold (manual Disqualify action remains available).  
- **Governance & ALM**: Environment variables for score threshold, Azure Function Base URL and Host; Solution Checker validation; Power Platform Pipelines deployment from DEV to TEST.  
- **Security**: Hierarchy Security (Manager model) applied for managers to view and manage their sales reps’ Leads.  

---

## Key Components

- **Model-Driven App (Sales)** with customised Lead form, views, and approval indicators.  
- **Dataverse Formula Column** for real-time Lead score calculation.  
- **Approval Status field** on Lead record to capture manager sign-off outcome.  
- **Power Automate Flows** for qualification, enrichment, approvals, notifications, and reminders.  
- **Azure Function (HTTP)** that calls the **Weather API** to return temperature and weather description based on Lead’s postal code and country.  
- **Opportunity, Quote, and Product tables** extended for downstream sales processes.  
- **Error Logging Table** for capturing integration or flow failures (Record ID, Source Flow, Error Message, Timestamp).
- **Environment Variables** for configurable thresholds and API endpoints.  

---

## Automation

The following Power Automate flows support the Smart Lead Scoring process:

| **Flow Name**                         | **Summary**                                                                                  | **Trigger**                                                    | **Connectors Used**                                         |
|---------------------------------------|----------------------------------------------------------------------------------------------|----------------------------------------------------------------|-------------------------------------------------------------|
| **Qualify Lead with Manager Sign-Off** | Initiates manager approval, qualifies the Lead upon sign-off, and notifies Sales Representatives of the outcome. | Dataverse – When a row is added or modified                   | Dataverse, Office 365 Outlook, Approvals                   |
| **Refresh Lead Weather**              | Retrieves the Lead’s temperature and weather description from external Weather API and updates the record. | Dataverse – When a row is selected from the Flow menu in the command bar | Custom Connector (calls `GetWeatherByPostalCode` Azure Function), Dataverse |
| **Weekly Pending Leads Reminder**     | Sends each Sales Manager a reminder email with pending Leads every Monday.                    | Scheduled                                                      | Dataverse, Office 365 Outlook, Schedule                    |

---

## Technical Highlights

- Customisation of D365 Sales Lead entity (score fields, enrichment fields, approval status).  
- Conditional, multi-entity Business Process Flow (Qualify and Disqualify paths).  
- Business rules to manage Manager Comment visibility and update Lead status via the Business Process Flow.  
- Azure Function (HTTP) integration from Power Automate for weather data enrichment.  
- Environment variables for score threshold, Azure Function base URL, and host.  
- Error logging to a custom Dataverse table (integrated within flows).  
- Solution Checker run with no critical issues, used Power Platform Pipelines for solution deployment across environments.  
- Data Loss Prevention (DLP) policies to restrict unauthorised connectors in flows.  
- Role-based and hierarchy security (Manager model) to control row-level Lead, Opportunity, Quote's visibility.  

---

## Tech Stack

- **Microsoft Power Platform** – Model-Driven App (D365 Sales), Power Automate  
- **Microsoft Dataverse** – Core data platform  
- **Dynamics 365 Sales** – Lead management foundation  
- **Azure Functions (HTTP)** – Enrichment service (fetches weather data by postal code and country)  
- **Weather API** – External provider of temperature and weather description  

---

## Screenshots

### Lead Form – Score & Data Enrichment  
![Model-Driven App Lead Forms](./assets/screenshots/1-lead-form-score-and-enrichment-and-approval-status.png)  
Auto-calculated Lead Score, BPF stage, Approval Status, and Weather Data enrichment. Weather details are fetched via a custom connector + Azure Function and written back to the Lead record, demonstrating external API integration.  

### Approval Outcome on Lead  
![Model-Driven App Lead Form (Approval Outcome and next step)](./assets/screenshots/2-lead-approval-outcome.png)  
Manager sign-off is recorded on the Lead. The system updates the record with the approval outcome and clearly displays the next action for sales staff.  

---

## Architecture & Diagrams

The solution follows a layered architecture:

- **Presentation Layer**: Model-Driven App (Lead forms, views, scoring interface)  
- **Business Logic Layer**: Power Automate flows (qualification, enrichment, approvals, notifications, scheduling) + Azure Function (enrichment)  
- **Data Layer**: Dataverse (Lead, Opportunity, Quote, Product, Account, Contact, Error Log)  

Refer to `/docs` for diagrams:  

- `c4-architecture-sls-public.png` – C4 Container Diagram (Architecture)  
- `dfd-sls-refresh-weather.png` – Data Flow Diagram: Refresh Lead Weather  
- `dfd-sls-lead-approval.png` – Data Flow Diagram: Manager Approval, Lead Qualification & Outcome Notification  

---

## My Role & Contribution

- Designed the scoring model, thresholds, and approval criteria.  
- Implemented Lead customisation, Business Process Flow, Power Automate flows, and Azure Function + API integration.  
- Added environment-based configuration, enforced Data Loss Prevention Policies (DLP), and validated solution via Solution Checker.  
- Built error logging with handling and diagnostics for critical flows. 
- Deployed solutions across DEV and TEST environments using Power Platform Pipelines. 
- Produced supporting diagrams and documentation for maintainability and handover.  
