# System Architecture

## 1. Overview

The Jewelry Manufacturing & Business Management System is a modular business application designed to manage jewelry manufacturing operations, gold inventory, financial activities, sales, and business administration.

The system was developed from the ground up using a custom PHP MVC architecture, with MySQL as its database engine.

Its architecture is designed to organize different business operations into interconnected modules while maintaining a consistent data structure and user experience.

## 2. Technology Stack

| Component | Technology |
|---|---|
| Backend | PHP |
| Application Architecture | Custom MVC |
| Database | MySQL |
| Frontend | JavaScript, jQuery |
| Navigation & Page Transitions | Swup |
| Charts & Data Visualization | Chart.js |
| Mobile Application Experience | Progressive Web App (PWA) |
| Routing | Custom Routing System |

## 3. Application Architecture

### Custom MVC Architecture

The application follows a custom Model-View-Controller architecture.

The architecture separates application responsibilities into three primary layers:

- **Models:** Handle data operations and database interactions.
- **Views:** Manage the presentation layer and user interface.
- **Controllers:** Handle application requests, business logic, and communication between models and views.

The MVC structure provides an organized foundation for developing and maintaining the application's different modules.

### Modular Design

The system is organized into functional modules that cover different business operations.

Major modules include:

- Production and Manufacturing Management
- Gold Inventory Management
- Accounting and Financial Management
- Sales and Invoicing
- Customer and Supplier Management
- Employee Management
- Expenses and Cash Management
- Partnership and Share Management
- Reporting and Analytics
- Currency Management

These modules work together to support the complete business workflow.

## 4. Database Architecture

### Company-Level Database Isolation

Each company operates using its own independent installation and database.

This deployment model keeps the data of different companies separated.

### Multi-Branch Data Structure

When a company operates multiple branches, those branches use the same company database.

This allows the company's branches to work with shared business information and maintain a unified view of company operations.

### Relational Data Management

The application uses MySQL to manage relationships between business entities, including:

- Manufacturing orders and production stages
- Gold inventory and product categories
- Customers and sales invoices
- Financial accounts and transactions
- Employees and operational records
- Business partners and ownership shares

## 5. Manufacturing Workflow

The manufacturing module manages jewelry production from order registration through production stages and final delivery.

The system supports two approaches to production workflow management:

- Predefined production stages.
- Custom production stages that can be configured and managed by administrators.

Production records can include weight measurements, gold purity, manufacturing fees, weight differences, waste, and returned gold.

The manufacturing workflow is connected to the inventory and financial management capabilities of the application.

## 6. Gold Inventory and Financial Management

The system provides specialized inventory management for gold-related businesses.

Inventory records can be organized by:

- Gold weight
- Gold purity (Karat)
- Jewelry and product type
- Raw gold
- Manufactured jewelry
- Waste and production leftovers

Financial management covers accounts, cash balances, currencies, expenses, transactions, and business partner balances.

The application also supports managing monetary balances and gold balances as separate business resources.

## 7. User Interface and Navigation

The frontend is built using JavaScript and jQuery.

Swup is used to provide page transitions and an application-like navigation experience.

The interface supports Persian, English, and Pashto.

The system also includes a Progressive Web App (PWA) experience designed specifically for mobile usage.

## 8. Visual Workflow and Agent Designer

The application includes a visual environment for connecting and organizing agents or workflow components.

This interface provides a graphical way to represent relationships and connections between individual components.

The workflow designer is part of the application's broader approach to configurable business processes.

![Visual Workflow and Agent Designer](../screenshots/architecture.png)

## 9. Accounts Management Interface

The accounts module provides an interface for managing the financial accounts used throughout the business application.

![Accounts Management Interface](../screenshots/accounts.png)

The screenshots are captured from the Persian-language interface.
The application also supports English and Pashto.

## 10. Development and Ownership

The system was designed and developed independently from the ground up, including:

- Application architecture
- Database design
- Backend development
- Frontend development
- Business logic
- Module integration
- User interface design

The application is currently completed and used by businesses.

## 11. Source Code

The source code is proprietary and is not included in this public repository.

This repository is intended to document the system's capabilities, architecture, and technical implementation through descriptions and selected screenshots.