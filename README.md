# Branch Service Request Tracking System

A Salesforce CRM application that manages customer service requests across bank branches, automates request assignment and escalation, and monitors service-level agreement (SLA) deadlines to improve request handling and operational efficiency.

## Project Overview

The Branch Service Request Tracking System is designed to help bank branch employees create, manage, assign, and track customer service requests through a centralized Salesforce CRM platform.

The application provides automated request registration, priority management, employee assignment, status tracking, SLA monitoring, escalation handling, and dashboard-based reporting.

## Data Model

| **Object** | **Purpose** |
|---|---|
| `Customer__c` | Stores customer details and contact information. |
| `Branch__c` | Maintains bank branch information. |
| `Request_Category__c` | Stores service request categories and SLA hours. |
| `Service_Request__c` | Main object containing customer requests, branch, category, priority, and status. |
| `Request_Update__c` | Maintains request update history. |
| `Request_Participant__c` | Stores employees associated with service requests. |

## Workflow

The application follows a structured service request management process:

1. Employee registers a new customer service request.
2. Customer, branch, and request category details are captured.
3. A unique service request number is generated automatically.
4. The request is assigned a priority and initial status.
5. Employees are assigned to handle the request.
6. Request status is updated as work progresses.
7. SLA deadlines are monitored.
8. Critical or overdue requests are escalated.
9. Resolved requests are closed with appropriate resolution details.
10. Reports and dashboards provide request performance insights.

## Salesforce Flows

| **Flow** | **Type** | **Purpose** | **Status** |
|---|---|---|---|
| Register Service Request | Screen Flow | Captures customer request details and creates a new service request. | Active |
| Update Service Request | Screen Flow | Allows employees to update existing request information and status. | Draft |
| Automatic Critical Request Escalation | Record-Triggered Flow | Escalates critical requests and records escalation reasons. | Active |
| Automatic Service Request Assignment | Record-Triggered Flow | Assigns high and critical requests to the Branch Service Team queue. | Active |
| Automatic Service Request Closure | Record-Triggered Flow | Handles request closure when the status becomes Resolved. | Active |
| SLA Breach Notification | Record-Triggered Flow | Checks SLA deadlines and handles overdue request notifications. | Active |

## Apex Triggers

### 1. ServiceRequestSLACalculationTrigger

**Purpose:** Calculates the SLA deadline automatically using the SLA hours defined in the selected request category.

- Executes before insert and before update.
- Retrieves SLA hours from the Request Category object.
- Calculates the SLA deadline.
- Updates the deadline when the request category changes.

### 2. ServiceRequestAutoEscalation

**Purpose:** Automatically identifies unresolved requests that have exceeded their SLA deadlines.

- Executes before insert and before update.
- Checks whether the request is unresolved.
- Compares the SLA deadline with the current date and time.
- Marks overdue requests as escalated.
- Records an escalation reason when one is not already provided.

### 3. ServiceRequestClosureValidation

**Purpose:** Prevents employees from closing requests without providing resolution notes.

- Executes before update.
- Checks whether the request status changes to Closed.
- Validates the resolution notes.
- Displays an error if resolution notes are missing.

## Validation Rules

The following validation rules help maintain accurate and consistent service request records:

- **Require_Request_Details:** Ensures Customer, Branch, and Category information is provided.
- **Require_Escalation_Reason:** Requires an escalation reason when a request is escalated.
- **Require_Actual_Resolution_Date:** Ensures a resolution date is entered before marking a request as Resolved.
- **Require_Resolution_Notes:** Requires resolution notes before closing a request.
- **Validate_SLA_Deadline:** Prevents an SLA deadline from being earlier than the creation date.

## Security

The application uses Salesforce security features to control access to customer and service request information.

- Custom permission sets: `Branch_Manager` and `Branch_Service_Executive`.
- Private organization-wide defaults for the main objects.
- Role-based access through permission sets.
- Field History Tracking for important service request fields.

## Reports and Dashboard

### Service Request Summary Dashboard

The dashboard provides a centralized view of service request performance and operational activities.

**Key Reports and Dashboard Components:**

- Requests by Branch – Displays service requests across different branches.
- Requests by Priority – Shows the distribution of requests based on priority.
- Escalated Requests – Tracks requests requiring escalation.
- SLA Performance – Provides visibility into SLA compliance.
- Branch Workload – Displays request workload across branches.

## Technologies Used

- Salesforce CRM
- Salesforce Object Manager
- Salesforce Flow Builder
- Salesforce Apex
- Salesforce Reports and Dashboards
- Salesforce Lightning Experience
- Salesforce CLI
- Visual Studio Code
- Git and GitHub

## Project Structure

```text
BranchServiceRequestTracking/
│
├── force-app/
│   └── main/
│       └── default/
│           ├── applications/
│           ├── classes/
│           ├── flows/
│           ├── objects/
│           ├── permissionsets/
│           ├── reports/
│           └── dashboards/
│
├── config/
│   └── project-scratch-def.json
│
├── scripts/
│   ├── apex/
│   └── soql/
│
├── .forceignore
├── .gitignore
├── package.json
├── sfdx-project.json
└── README.md
```

## Testing

- Three Apex test classes.
- Overall Apex code coverage: **87%**.

Apex tests are used to verify business logic, SLA calculations, escalation handling, and request closure validations.

## Deployment

The project can be deployed using Salesforce CLI.

**Step 1: Authenticate with Salesforce**

```bash
sf org login web --alias meridian
```

**Step 2: Deploy the project**

```bash
sf project deploy start --target-org meridian
```

**Step 3: Run Apex tests**

```bash
sf apex run test --target-org meridian --code-coverage --result-format human
```

**Note:** Queue members, queue IDs used in assignment flows, record IDs used in registration flows, and tests that depend on existing org data must be configured for the target Salesforce organization before deployment.

## Known Issues and Improvements

The following items require further attention:

- **Assignment Flow:** The assignment flow changes the owner but does not save the updated owner.
- **SLA Breach Flow:** The update step currently does not set any field values.
- **Registration Flow:** The flow passes category names instead of record IDs, and its choice lists need correction.
- **Closure Flow:** The closure flow overwrites entered resolution notes.
- **Critical Escalation Flow:** The flow replaces the existing escalation reason on every update.

These issues are documented for future improvements and testing.

## Conclusion

The Branch Service Request Tracking System demonstrates how Salesforce CRM can be used to automate banking service request management. By combining custom objects, Salesforce Flows, Apex triggers, validation rules, security controls, reports, and dashboards, the application provides a structured approach to managing customer requests, monitoring SLA deadlines, and improving branch-level service operations.

## Author

**Nikitha Boyi**

GitHub Repository: [Branch Service Request Tracking System](https://github.com/NikithaBoyi/Branch-Service-Request-Tracking-System-Copy)