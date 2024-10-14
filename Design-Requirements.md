# IE Bank Corp - Bank Account Management System

## Introduction
### General System Description

The management of **IE Bank Corporation** has requested the IT team to enhance the **Bank Account Management System** to add more functionality, improve the developer experience, and enhance system resilience.

### Key Features
The upgrade will include the following key features:
- **Home Page**: A home page to greet the user and a button to navigate to the accounts page.
- **`Country` Field for Bank Accounts**: A new field for the bank accounts data, allowing users to submit the account's country when creating a new account.
- **Tests**: Adding functional tests for all HTTP methods in the backend and updating unit tests to align with the new requirements.
- **Branch Protection**: Enforcing branch protection across all repositories.
- **Multi-environment Deployment**: Deploying the application to multiple environments, including **Development**, **User Acceptance Testing (UAT)** to validate new features before prod releases.

## System Context

The infrastructure is managed using **Azure Resource Manager (ARM)** with **Bicep** as the Infrastructure as Code (IaC) language, ensuring consistent and scalable deployments across environments. The **CI/CD pipeline** is automated through **GitHub Actions**, which handles building, testing, and deploying the application.

The system has a decoupled architecture, with separate frontend and backend components:
- **Frontend**: Developed using **Vue.js**, it provides the user interface where customers interact with the application. The frontend communicates with the backend through API calls over **HTTP/HTTPS**.
- **Backend**: Built with **Flask**, the backend exposes a RESTful API that handles all business logic and operations. It processes requests from the frontend, interacts with the database, and ensures the correct data is returned to the user.
- **Database**: Customer and account data is stored in a **PostgreSQL** database, hosted on the **Azure Database for PostgreSQL** service. The backend interacts with this database using **SQLAlchemy** for data retrieval, updates, and storage.

## Assumptions and Constraints

### Assumptions
- The existing infrastructure at IE Bank Corp will remain stable and accessible, allowing the project to progress without delays.
- All software packages and third-party libraries used in the development of the project will remain compatible and up-to-date.
- IE Bank Corp will continue to maintain its Azure subscription to support the project’s infrastructure needs.
- Sufficient resources (budget, personnel, time) are available to support the development and deployment.

### Constraints
- The frontend is developed in **Vue.js**, and the backend uses **Flask**. The test environment uses **SQLite**, but the production environment uses **PostgreSQL**.
- **Git** must be used for version control, and **GitHub** must store the code. **GitHub Actions** will be used for the CI/CD pipeline.
- The infrastructure for **UAT** and **Development** environments is deployed to Azure, with cost-effective resource plans:
  - **Azure PostgreSQL Flexible Server** (Standard_B1ms)
  - **Azure App Service Plan for Linux** (B1 Basic Plan)
- The system must comply with banking industry standards, including **GDPR** for data privacy and security.
- The project must be completed and tested by **October 14, 2024**.

---

## General System Description

### System Context
The **IE Bank Account Management System** allows users to manage their bank accounts through a web-based interface using the **MVC (Model-View-Controller)** architecture. The system is composed of three main components:
- **Frontend**: The user-facing interface that allows users to interact with the system.
- **Backend**: The API that processes requests from the frontend and interacts with the database.
- **Database**: A **PostgreSQL** database that stores user account data.

The system will be deployed across **Development**, **UAT**, and **Production** environments, with deployments managed through **GitHub Actions** and **Azure Infrastructure as Code (IaC)** using **Bicep**.

---

## Infrastructure Architecture Design

### Environments Design

The system will be deployed to the following environments:
1. **Development**: Automatically triggered on code pushes to any branch. Used for developer testing.
2. **UAT (User Acceptance Testing)**: Deployed when a pull request to `main` is created. Used for business analyst and stakeholder testing.
3. **Production**: Deployed after successful UAT testing, where the final release will occur.

Each environment will have its own instance of the frontend (Vue.js), backend (Flask), and database (PostgreSQL). All deployments will occur in **Azure**, using **Azure Web App** for hosting the frontend and backend and **Azure Database for PostgreSQL** for data storage.

### Automated Deployment
The deployment process for both **Development** and **UAT** is automated through **GitHub Actions**, ensuring a consistent deployment pipeline. Each deployment includes:
- **Build**: Building the frontend and backend components.
- **Tests**: Running unit and functional tests to ensure quality.
- **Deployment**: Deploying the application to the appropriate environment.

---

## Functional Requirements

### Home Page
- **FR-001**: The system must display a home page when the user accesses the root URL (`/`). The page will include links to navigate to the Accounts page and other relevant sections.

### Account Management
- **FR-002**: Users can create a bank account by entering details such as name, currency, and country. The system must validate that all required fields are filled, and the country must be a valid ISO code.
- **FR-003**: Users can retrieve a list of all accounts, with details such as account number, country, and balance.
- **FR-004**: Users can edit existing account details.
- **FR-005**: Users can delete an account by providing the account's unique ID.

### Testing
- **FR-006**: All backend API methods (GET, POST, PUT, DELETE) must be fully tested using functional tests.
- **FR-007**: Unit tests must be created for all new features, and existing tests must be updated to accommodate changes.
- **FR-008**: Automated testing must run as part of the CI/CD pipeline before deployment to any environment.

### Security and Compliance
- **FR-009**: All repositories must have branch protection rules to prevent direct pushes to the `main` branch, ensuring code quality and peer review.
- **FR-010**: The system must ensure data privacy compliance, including encryption for sensitive data both in transit and at rest.

---

## Non-functional Requirements

### Security
- **NFR-001**: All communications between the frontend, backend, and database must be encrypted using **SSL/TLS**.
- **NFR-002**: Authentication and authorization must be enforced using **Azure Active Directory (Azure AD)** for role-based access control.

### Availability and Reliability
- **NFR-003**: The system must have an uptime of **99.9%** to ensure continuous availability.
- **NFR-004**: Azure **Auto-scaling** must be enabled to handle spikes in traffic.

### Recoverability
- **NFR-005**: The system must support point-in-time recovery for the database to ensure data recovery in case of failure.

---

## Software Modelling

### Use Case: Create Bank Account
- **Summary**: Users can create a bank account by providing account details such as name, currency, and country.
- **Preconditions**: The user must be logged in.
- **Basic Flow**:
  1. The user selects "Create Account."
  2. The system prompts for account details.
  3. The user submits the form.
  4. The system validates the input and creates the account.
  5. The user is redirected to the Accounts page to view the new account.
- **Postconditions**: The account is created, and the user can manage it.

### Entity Relationship Diagram (ERD)
The **Bank Account** entity will have the following fields:
- Account Number
- Name
- Currency
- Country
- Balance

---

## Release Strategy

The release strategy for the project includes:
1. **Development Deployment**: Automatically triggered on any branch push.
2. **UAT Deployment**: Triggered by a pull request to merge code into `main`, with additional testing in the UAT environment.
3. **Production Deployment**: After UAT testing is complete, code will be merged to `main`, and the final production deployment will occur.

---

## Software Quality Assurance (SQA)

### Test Plan
The testing strategy includes the following:
- **Unit Tests**: Test individual components, such as the bank account creation logic.
- **Functional Tests**: Verify the operation of the API and its responses.
- **Integration Tests**: Test interactions between the frontend, backend, and database.

### Automated Testing
All tests will be executed automatically as part of the **GitHub Actions** pipeline. If any tests fail, deployment will be halted.

---