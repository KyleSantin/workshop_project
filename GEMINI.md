# Oracle Multitenant Travel Agency Project

This project aims to create a practical implementation of the Oracle Multitenant architecture using a real-world travel agency database schema.

## Project Goal

The goal is to build and manage a multitenant environment in Oracle, simulating a travel agency with different database needs:

*   **CDB (Container Database):** The main database server for the entire "Travel Experts Inc." company.
*   **PDBs (Pluggable Databases):**
    *   `SALES_PDB`: The live production database for customer bookings.
    *   `DEV_PDB`: A development sandbox for testing schema changes and new features.
    *   `ANALYTICS_PDB`: A reporting database for running business intelligence queries without impacting the live system.

## What We Have Done

*   Created the project directory structure and initial project plan.
*   Overhauled the database schema based on a more detailed entity list.
*   Updated `entities_and_attributes.md` with the full data model.
*   Regenerated the `schema.sql` script to match the new, detailed schema.
*   **Created a detailed `guide.txt` file** with step-by-step instructions for environment setup and deployment.

## What We Need to Do Next

1.  **Follow the `guide.txt` file:** Open the `guide.txt` file in this directory and follow the instructions to set up your Oracle environment, create the PDBs, deploy the schema, and test the multitenant setup.
