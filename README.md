# Database-Design-Enterprise-Management-System
This repository contains a relational database schema designed for managing internal business operations, including employees, projects, clients, tasks, and financial invoicing.
<br>
<br>

**📋 System Overview**
<br>

The database is structured to centralize business processes. It tracks which employees are assigned to specific projects, manages project requirements and tasks, and handles the full invoicing lifecycle—from billing to payment tracking.
<br>
<br>

**🛠 Database Structure**
The database consists of the following core tables:
<br>
* darbuotojai (Employees): Stores personal data, job titles, employment status (etatas), and salaries.
* projektai (Projects): Central hub for work information, including deadlines, descriptions, and client associations.
* klientai (Clients): Information about customers (companies or individuals).
* uzduotys (Tasks): Specific tasks assigned to projects with descriptions and deadlines.
* reikalavimai (Requirements): Technical or business requirements linked to specific projects.
* saskaitos_fakturos (Invoices): Financial documents issued for project work.
* mokejimai (Payments): Tracking of actual payments made against issued invoices.
<br>

**Relationships**
<br>


Many-to-Many:
* Established between Employees and Projects via the junction table darbuotojai_vykdo_projektus. This allows one employee to work on multiple projects and one project to have a team of multiple employees.

One-to-Many:
* A Client can have multiple Projects.
* A Project can have multiple Requirements, Tasks, and Invoices.
* An Invoice can have multiple Payments and specific Service/Product lines (sf_paslaugos_prekes).
