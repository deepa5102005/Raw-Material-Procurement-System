Raw Material Procurement System
📌 Project Overview

The Raw Material Procurement System is a database design project developed to manage procurement operations efficiently. It focuses on organizing supplier details, raw material information, and purchase orders in a structured database system.

Without a centralized system, tracking procurement history and material availability becomes difficult and error-prone. This project demonstrates how relational database design can improve data consistency, integrity, and procurement analytics.

🎯 Problem Statement

Organizations often struggle to:

Manage supplier information efficiently

Track raw material availability

Maintain purchase order history

Ensure data consistency

This system provides a structured solution using relational database design principles.

👥 Stakeholders

Suppliers – Provide raw materials

Procurement Team – Place and manage orders

Inventory / Operations Team – Monitor stock availability

Management – Analyze procurement activity

Database Administrators – Maintain system performance

⚙️ Functional Requirements

Register and manage suppliers

Add and maintain raw material details

Create and manage purchase orders

Track raw material availability

Retrieve procurement data for analysis

Generate procurement reports

📊 Database Design
Conceptual Model (ERD)

Includes entities:

Suppliers

Raw Materials

Purchase Orders

Purchase Order Items (junction table)

Logical Model

Resolves many-to-many relationships between orders and materials.

Uses normalized relational schema.

Physical Model

Implemented using:

MySQL

InnoDB engine

Foreign key constraints

Data integrity rules

🔒 Constraints & Business Rules

Each raw material must belong to a supplier.

Purchase orders must reference valid suppliers.

Quantity must be greater than zero.

Referential integrity enforced using foreign keys.

🧪 Testing & Data Validation

Sample data inserted successfully.

Referential integrity validated.

Negative test cases included:

Invalid supplier rejection

Missing mandatory fields rejected

Invalid order relationships blocked

📈 Query & Analytics Layer

Example SQL Queries:

Most frequently ordered raw materials

Average unit price per raw material

🛠️ Tech Stack

MySQL

SQL

Database Design (ERD, Logical, Physical Modeling)
