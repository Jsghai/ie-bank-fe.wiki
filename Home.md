
# Introduction

## General System Description
The Bank Account Management System consists of a frontend application built using Vue.js and a backend developed with Flask. The system allows users to manage bank accounts, and it is designed for scalability and ease of use. The system interacts with a database via SQLAlchemy and uses GitHub workflows for continuous integration and deployment.

## System Context
The system comprises three main components:

Frontend (Vue.js): Manages user interactions through a web-based interface.
Backend (Flask): Exposes a REST API to perform CRUD operations on bank accounts.
Database (SQLite): Stores bank account data.
The user interacts with the frontend, which communicates with the backend API. The backend processes requests and interacts with the database for data storage and retrieval.

## Assumptions

The system will run in the cloud, using Azure for deployment.
GitHub Flow will be followed for development, testing, and deployment.
A UAT environment will mimic the production environment for testing purposes.
The application will use Node.js and npm for managing dependencies and running scripts.
## Constraints

The system must be able to handle a growing number of users.
Deployment must integrate seamlessly with GitHub workflows.
User data, including the new "country" field, must be validated before submission to the backend.
Azure resources and subscription costs are taken into account.

# Software Requirements
## Functional Requirements
Homepage Display: Users must be able to access a homepage upon entering the root URL. This page will contain a button that directs users to the "Accounts" page.
Create Bank Accounts: Users should be able to create new bank accounts, including a new required field: "Country."
Update Bank Accounts: Users must be able to update existing account details, including the new "Country" field.
Delete Bank Accounts: Users must be able to delete bank accounts.
View Bank Accounts: Users should be able to view details of individual bank accounts.
## Non-functional Requirements
Security: Only authorized users can create, update, or delete bank accounts. User authentication should be managed using JWT tokens.
Availability and Reliability: The application should be available 99.9% of the time, excluding planned maintenance.
Recoverability: In case of a failure, the system must recover without loss of user data. Backups should be scheduled regularly.
Business Continuity: The application should be able to handle high traffic and maintain performance during peak hours.
Cost Management: Optimize Azure services to control resource usage and cost.
System Maintenance and Support: The system must be easy to maintain, with clear documentation for each component.

### Software Modelling
## Use Case and Sequential Model
Use Case 1: User creates a new bank account.
Use Case 2: User updates the country information for an account.
Use Case 3: User deletes an account.
Use Case 4: User views account details.
Each use case follows the basic CRUD operations through REST API interaction.

## Data Flow 
Step 1: User interacts with the frontend and sends a request (GET/POST/PUT/DELETE) via the browser.
Step 2: The frontend forwards the request to the backend API.
Step 3: The backend processes the request and interacts with the database.
Step 4: The database sends the response back to the backend.
Step 5: The backend forwards the response to the frontend for display.

## Design
Infrastructure Architecture Design
The infrastructure consists of:

Azure App Service: Hosts the frontend and backend.
Azure Database: Manages the persistent storage of bank accounts.
GitHub Workflows: Used for continuous integration and deployment to Azure.
GUI Mockups
Home Page: Contains a button that navigates to the "Accounts" page.
Accounts Page: Allows the user to view, create, update, and delete bank accounts. The "Country" field is added to the form for creating or editing accounts.
Environments Design
Development: Local environment using npm run serve for frontend and Flask for backend.
Testing: Separate environment for unit tests using vue-cli-service test:unit.
User Acceptance Testing (UAT): Mirrors the production environment, deployed using GitHub Actions.
Production: Deployed on Azure, serving end-users.
Release Strategy
The GitHub Flow strategy will be followed for all releases:

Feature Branches: Development is done on feature branches.
Pull Requests: Code is merged into the main branch only after review and successful testing.
UAT Deployment: Before production, code is deployed to the UAT environment for final testing.
Production Release: Once approved, the code is released to production using GitHub Actions.

## Software Quality Assurance (SQA)
Test Plan
Unit Tests: Use Jest and Vue Test Utils for frontend components, and PyTest for backend APIs.
Functional Tests: Test the full functionality of creating, updating, and deleting bank accounts.
End-to-End Tests: Perform user journey tests for creating accounts and updating account details.