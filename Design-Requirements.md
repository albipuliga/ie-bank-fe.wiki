## Introduction
### General System Description

The management of **IE Bank Corporation** has requested the IT team to enhance the **Bank Account Management System** to add more functionality, improve the developer experience, and enhance system resilience.

#### Key Features
The upgrade will include the following key features:
- **Home Page**: A home page to greet the user and a button to navigate to the accounts page.
- **`Country` Field for Bank Accounts**: A new field for the bank accounts data, allowing users to submit the account's country when creating a new account.
- **Tests**: Adding functional tests for all HTTP methods in the backend and updating unit tests to align with the new requirements.
- **Branch Protection**: Enforcing branch protection across all repositories.
- **Multi-environment Deployment**: Deploying the application to multiple environments, including **Development**, **User Acceptance Testing (UAT)** to validate new features before prod releases.

### System Context

The infrastructure is managed using **Azure Resource Manager (ARM)** with **Bicep** as the Infrastructure as Code (IaC) language, ensuring consistent and scalable deployments across environments. The **CI/CD pipeline** is automated through **GitHub Actions**, which handles building, testing, and deploying the application.

The system has a decoupled architecture, with separate frontend and backend components:
- **Frontend**: Developed using **Vue.js**, it provides the user interface where customers interact with the application. The frontend communicates with the backend through API calls over **HTTP/HTTPS**.
- **Backend**: Built with **Flask**, the backend exposes a RESTful API that handles all business logic and operations. It processes requests from the frontend, interacts with the database, and ensures the correct data is returned to the user.
- **Database**: Account data is stored in a **PostgreSQL** database, hosted on the **Azure Database for PostgreSQL** service. The backend interacts with this database using **SQLAlchemy** for data retrieval, updates, and storage.

## Assumptions and Constraints

### Assumptions
- The existing infrastructure at IE Bank Corp will remain stable and accessible, allowing the project to progress without delays.
- All software packages and third-party libraries used in the development of the project will remain compatible and up-to-date.
- IE Bank Corp will continue to maintain its Azure subscription to support the project’s infrastructure needs.
- Sufficient resources (budget, personnel, time) are available to support the development and deployment.

### Constraints
- The software required a cloud service provider to function and not any private server.
- The system must comply with banking industry standards, including **GDPR** for data privacy and security.
- The changes must be completed and tested on a UAT by 13/10/2024.
- The application has no Auth implemented.

### Functional Requirements

- **FR-01: User Authentication**
  - Users must be able to log in and out of the system securely.

- **FR-02: Secure Data Transfer**
  - All account data must be end-to-end encrypted for maximum security.

- **FR-03: Search Accounts**
  - Users must be able to search for accounts using account name or country.

- **FR-04: Create Bank Account**
  - Users must be able to create a bank account by submitting account details such as name, currency, and country.

- **FR-05: Download Account Data**
  - The system must allow users to download a CSV report of their bank accounts.

- **FR-06: Retrieve Account by ID**
  - The system must provide a way to retrieve detailed information about a specific bank account using its ID.

- **FR-07: View Bank Accounts**
  - The system must allow users to navigate to an accounts page with a list of all accounts.

- **FR-08: Update Bank Account**
  - Users must be able to update the details of an existing bank account.

- **FR-09: Delete Bank Account**
  - Users must be able to delete a bank account by specifying the account ID.

- **FR-10: Filter Accounts by Status**
  - The system must provide an interface for users to filter accounts by status (active/inactive).

- **FR-11: Validate Country Field**
  - The system must validate the `Country` field based on the ISO 3166-1 standard when creating or updating an account.

- **FR-12: View Transaction History**
  - Users must be able to view the transaction history of a bank account.

- **FR-13: Validate Transactions**
  - The system must validate that withdrawal transactions do not exceed the account balance.

- **FR-14: Add New Transaction**
  - The system must allow users to add a new transaction to a bank account.

- **FR-15: Real-time Data Updates**
  - The system must provide real-time updates to the frontend when account data is modified in the backend.

- **FR-16: Handle Missing Fields**
  - The system must display an error message if mandatory fields (e.g., account name, currency) are missing during account creation.

- **FR-17: Admin Role Management**
  - The system must allow administrators to assign roles to users (e.g., admin, user).

- **FR-18: Confirmation on Successful Operations**
  - The system must send a confirmation message after a successful account creation or update.

- **FR-19: View Account Balance**
  - Users must be able to view the current balance of a bank account.

- **FR-20: Home Page Navigation**
  - The user should land on a home page when navigating to our website

---

### Non-Functional Requirements

- **NFR-01: System Uptime**
  - The system must have an uptime of **99.9%**, ensuring minimal downtime.

- **NFR-02: Data Encryption**
  - The system must encrypt all sensitive data (e.g., user credentials, bank account details) using **SSL/TLS**.

- **NFR-03: Concurrent Users Support**
  - The system must handle up to **500 concurrent users** without degradation in performance.

- **NFR-04: API Response Time**
  - The backend API must respond to requests within **500ms** under normal load.

- **NFR-05: Browser Compatibility**
  - The system must be compatible with all modern browsers, including **Chrome**, **Firefox**, **Safari**, and **Edge**.

- **NFR-06: Scalability**
  - The system must be scalable to handle future growth in the number of users and transactions.

- **NFR-07: Role-Based Access Control (RBAC)**
  - The system must provide **role-based access control (RBAC)** for different user roles.

- **NFR-08: Auto-scaling**
  - **Azure Auto-scaling** must be enabled to handle fluctuations in traffic.

- **NFR-09: Point-in-time Recovery (PITR)**
  - The system must allow **point-in-time recovery (PITR)** for the PostgreSQL database within a recovery window of 5 minutes.

- **NFR-10: GDPR Compliance**
  - The system must adhere to **GDPR** compliance for storing and processing personal data.

- **NFR-11: Multi-environment Deployment**
  - The system must be deployable in multiple environments: **Development**, **UAT**, and **Production**.

- **NFR-12: Multi-Factor Authentication (MFA)**
  - The system must support multi-factor authentication (MFA) for administrative users.

- **NFR-13: Activity Logging**
  - The system must log all user activities and provide these logs for auditing purposes.

- **NFR-14: Recovery Time Objective (RTO)**
  - The system must be able to recover from a failure within **1 hour**.

- **NFR-15: Database Capacity**
  - The system must allow up to **10,000 bank accounts** in the database with no impact on performance.

- **NFR-16: Log Retention**
  - The system must store logs for up to **90 days** to comply with regulatory requirements.

- **NFR-17: Daily Backups**
  - The system must perform **daily backups** of the database to a secure location.

- **NFR-18: Frontend Load Time**
  - The frontend must load and render within **2 seconds** on standard internet connections.

- **NFR-19: Automated Monitoring**
  - All critical components of the system must have **automated monitoring** in place via **Azure Application Insights**.

- **NFR-20: Zero-Downtime Deployment**
  - The system must implement **zero-downtime deployments** to ensure uninterrupted service during updates.


## Software Modelling
### Use Case and Sequential Model

| Use Case Name        | Create Bank Account                                               | Delete Bank Account                                               | Edit Bank Account                                                |
|----------------------|-------------------------------------------------------------------|-------------------------------------------------------------------|------------------------------------------------------------------|
| **Summary**          | Users create a bank account by providing necessary details, including the newly required "country" field. | Users can delete a selected bank account. | Users can edit the details of an existing bank account, such as account name, country, or status. |
| **Basic Flow**       | 1. The user selects "Create Account" from the dashboard. <br> 2. The system prompts the user for account details (account name, account number, currency, country, and initial deposit). <br> 3. The user submits the form. <br> 4. The system validates the input and ensures the account number is unique. <br> 5. If valid, the system stores the new account in the database and links it to the user. <br> 6. The system displays a success message and shows the account in the dashboard. | 1. The user selects a bank account to delete from the dashboard. <br> 2. The system prompts the user to confirm the deletion. <br> 3. The user confirms the deletion. <br> 4. The system checks if the account exists. <br> 5. If valid, the system deletes the account from the database. <br> 6. The system displays a confirmation message to the user. | 1. The user selects an account to edit from the dashboard. <br> 2. The system displays the current account details. <br> 3. The user modifies the desired fields (e.g., account name, country, status). <br> 4. The user submits the changes. <br> 5. The system validates the input and updates the account in the database. <br> 6. A success message is displayed with the updated account details. |
| **Alternative Flows**| - **Missing Fields**: The system prompts the user to fill in any missing fields. | - **Account Not Found**: If the specified account does not exist, the system displays an error message. | - **Invalid Account Fields**: If the input fields are invalid (e.g., incorrect country code), the system displays an error and prompts the user to correct the information. |
| **Extension Points**  | - **Account validation rules**: Can be extended for additional business logic, such as restrictions on certain countries or currencies. | - **Deletion validation logic**: Can be extended to support soft deletes (e.g., marking an account as "inactive" instead of deleting it). | - **Field validation logic**: Can be extended to support advanced editing rules, such as preventing certain fields (e.g., account number) from being edited. |
| **Preconditions**     | | - The user must have at least one account to delete. | - The user must have at least one account to edit. |
| **Postconditions**    | - A new bank account is created and visible in the user's dashboard. | - The account is deleted from the system, and the user is notified. | - The account details are updated and saved in the system. |
| **Business Rules**    | - **Account Numbers must be unique.** <br> - **Currencies must be valid** (based on ISO 4217). <br> - **Country must be a valid ISO 3166-1 code.** <br> - **Initial deposit must meet the bank's minimum threshold.** | - **Deleted accounts cannot be recovered**. | - **Editable Fields**: Only specific fields (e.g., name, country, status) can be edited. <br> - **Country must be a valid ISO 3166-1 code.** |

### Entity relationship diagram
<div align="center">
<img width="453" alt="Screenshot 1" src="https://github.com/user-attachments/assets/38fee168-d727-4c90-8134-8bf5e7582b40">
</div>

### Data flow diagram
<div align="center">
<img width="682" alt="Screenshot 2" src="https://github.com/user-attachments/assets/8f30b548-d043-46a5-a24f-8d112792c374">
</div>

## Design
### Infrastructure Architecture design
<div align="center">
<img width="724" alt="Screenshot" src="https://github.com/user-attachments/assets/757d4b81-1226-4586-beee-9aef51394b2f">
</div>

This architecture is replicated across the 3 different environments: Development, User Acceptance Testing (UAT) and Production.

### GUI mockups
<div align="center">
<img width="1104" alt="Screenshot 3" src="https://github.com/user-attachments/assets/1de5e731-e95f-4acc-9f16-abf056f6a04f">
</div>

## Environment Design

The system will be developed, tested, and deployed across three environments: **Local Development**, **Cloud Development (Azure)**, and **UAT (User Acceptance Testing, Azure)**. Each environment ensures thorough testing and readiness for production.

### 1. Local Development Environment
The Local Development Environment allows developers to build and test the application on their local machines before deploying to the cloud.

#### Components:
- **Frontend**: Vue.js running locally via Node.js.
- **Backend**: Flask (Python).
- **Database**: SQLite (local), for quick testing without remote resources.
- **Configuration**: Local `.env` for environment-specific settings. CORS enabled to allow frontend-backend communication on different local ports.

#### Summary:
- **Frontend URL**: `http://localhost:8080`
- **Backend URL**: `http://localhost:5000`
- **Database**: SQLite (local)
- **Tools**: Vue.js, Flask, SQLite, Node.js, Python

---

### 2. Cloud Development Environment (Azure)
The Cloud Development Environment mirrors production, allowing early integration testing in the cloud using Azure.

#### Components:
- **Frontend**: Vue.js hosted on Azure App Service. Automated deployment via GitHub Actions.
- **Backend**: Flask hosted on Azure App Service with REST API exposed.
- **Database**: PostgreSQL instance on Azure.
- **Configuration**: Github secrets & environments variables.
- **CI/CD Pipeline**: GitHub Actions automate builds and deployments upon commits or PRs based on the branch.
- **Database Migration**: Handled with Flask-Migrate for schema changes.

#### Summary:
- **Frontend URL**: `https://dev-myapp.azurewebsites.net`
- **Backend URL**: `https://dev-api-myapp.azurewebsites.net`
- **Database**: Azure PostgreSQL
- **Tools**: Vue.js, Flask, PostgreSQL, GitHub Actions, Azure App Service

---

### 3. UAT (User Acceptance Testing) Environment
The UAT Environment mirrors production for final testing before production deployment.

#### Components:
- **Frontend**: Vue.js hosted on Azure App Service (UAT), deployed via GitHub Actions.
- **Backend**: Flask hosted on Azure App Service (UAT), exposing the API.
- **Database**: PostgreSQL instance on Azure.
- **Monitoring** (Future Phase): Azure Application Insights for performance monitoring.
- **Testing**: End-to-end tests, including navigation, account creation, editing, and deletion.

#### Summary:
- **Frontend URL**: `https://uat-myapp.azurewebsites.net`
- **Backend URL**: `https://uat-api-myapp.azurewebsites.net`
- **Database**: Azure PostgreSQL (UAT)
- **Tools**: Vue.js, Flask, PostgreSQL, GitHub Actions, Azure App Service, Azure Application Insights (future)

---

### Key Differences Between Environments

| Component            | Local Development                    | Cloud Development (Azure)        | UAT Environment                      |
|----------------------|--------------------------------------|----------------------------------|--------------------------------------|
| **Frontend**          | Vue.js (local)                      | Vue.js on Azure App Service      | Vue.js on Azure App Service (UAT)    |
| **Backend**           | Flask (local)                       | Flask on Azure App Service       | Flask on Azure App Service (UAT)     |
| **Database**          | SQLite (local)                      | Azure PostgreSQL                 | Azure PostgreSQL (UAT)               |
| **Deployment**        | Manual                              | Automated (GitHub Actions)       | Automated (GitHub Actions)           |
| **Testing**           | Local with sample data              | Cloud testing with PostgreSQL    | Pre-production testing with data     |

## Release Strategy

The project follows a structured release strategy using **Continuous Integration (CI)** and **Continuous Delivery (CD)** through GitHub Actions. The software is deployed across three environments: **Local Development**, **Cloud Development (Azure)**, and **UAT (User Acceptance Testing)**. The strategy ensures quality through automated testing and deployment.

### 1. Local Development
In the **Local Development** environment, developers work on individual features and run tests locally before pushing changes to the cloud.

#### Workflow:
- Developers run the application locally (Vue.js for frontend, Flask for backend).
- Local testing is performed using the SQLite database.
- Once changes are validated, developers push commits to GitHub.

### 2. Cloud Development (Azure)
The **Cloud Development** environment on Azure allows for early-stage integration testing.

#### Workflow:
- GitHub Actions are triggered on commits to the **development** branch.
- Automated tests (unit, functional) are executed.
- Successful builds deploy the frontend (Vue.js) and backend (Flask) to Azure App Services.
- The managed PostgreSQL instance is used for persistent storage.
- Developers and testers validate changes in the cloud.

### 3. UAT (User Acceptance Testing)
The **UAT** environment closely mirrors production and is used for final validation.

#### Workflow:
- A pull request from **development** to **uat** triggers the deployment to the UAT environment.
- GitHub Actions automate the build and deployment process.
- The UAT environment includes end-to-end tests.
- Business analysts perform user acceptance testing to validate all functionalities.

### Final Production Release
Once the UAT testing is complete and all features are approved:
- A final pull request from **uat** to **main** is created.
- Upon approval, GitHub Actions deploy the application to the production environment (not part of this document but for future reference).

### Rollback Strategy
- Manual rollback can be triggered by redeploying the last successful build in any environment.

### Summary of Key Steps:
1. **Local Development**: Developers work locally, validate changes, and push to GitHub.
2. **Cloud Development**: Automated tests and deployment on commits to the **development** branch.
3. **UAT**: Final validation through user acceptance testing in the UAT environment before production.
4. **Production Release**: Approved code is merged into **main** and deployed to production (future step).

# Software Quality Assurance (SQA)
## Test Plan

The test plan includes both unit and functional tests, focusing on verifying core functionality in the bank account management system. The tests ensure that the application correctly handles account creation, editing, deletion, and invalid requests.

### 1. Functional Tests (API Tests)
These tests validate the API endpoints by simulating real HTTP requests and responses. They ensure that the backend properly handles requests for account creation, editing, and invalid paths.

#### Test: `test_get_accounts`
- **Description**: Ensures that the `/accounts` endpoint correctly returns a 200 status code when a GET request is made.
- **Test Steps**:
  1. Send a GET request to `/accounts`.
  2. Assert that the response status code is 200.

#### Test: `test_dummy_wrong_path`
- **Description**: Validates that a 404 error is returned when accessing an invalid URL.
- **Test Steps**:
  1. Send a GET request to `/wrong_path`.
  2. Assert that the response status code is 404.

#### Test: `test_create_account`
- **Description**: Verifies the functionality of the account creation process via a POST request.
- **Test Steps**:
  1. Send a POST request to `/accounts` with account details.
  2. Assert that the response status code is 200.

#### Test: `test_edit_account`
- **Description**: Ensures that existing accounts can be edited using the PUT method.
- **Test Steps**:
  1. Send a POST request to create an account.
  2. Extract the account ID from the response.
  3. Send a PUT request with updated account details.
  4. Assert that the account details were successfully updated.

### 2. Unit Tests (Model Tests)
Unit tests are used to verify the correct behavior of individual components, focusing on the `Account` model.

#### Test: `test_create_account`
- **Description**: Ensures that a new `Account` object is created with the correct default values.
- **Test Steps**:
  1. Create an `Account` instance with `name`, `currency`, and `country`.
  2. Assert that the `account_number` is automatically generated, and other fields (`balance`, `status`, `created_at`) are initialized correctly.

#### Test: `test_edit_account`
- **Description**: Validates that the `Account` model can be edited successfully.
- **Test Steps**:
  1. Create an `Account` instance with `name`, `currency`, and `country`.
  2. Update the `name`, `currency`, and `country` fields.
  3. Assert that the new values are correctly saved to the `Account` instance.

### Testing Tools and Frameworks
- **Framework**: `pytest` is used for writing and running the tests.
- **Flask Test Client**: Simulates HTTP requests to the API for functional testing.
- **SQLite**: Used in the local development environment for testing database interactions.

### Test Execution Strategy
- **Automated Testing**: All tests are run automatically using GitHub Actions during each commit and pull request to the development and UAT branches.

### Summary of Tests
1. **Functional API Tests**: Verify that the backend endpoints handle GET, POST, and PUT requests correctly.
2. **Unit Model Tests**: Ensure that the `Account` model behaves as expected during creation and updates.
3. **Automated CI/CD Testing**: Ensures that tests are continuously run during development to catch issues early.
