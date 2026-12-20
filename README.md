# CS3SY26_ProjectProposal


## Project Proposal Template:

### Project Title or Name of the Application	: SchoolPOS Simulation
### Section			   	      : Sodium
### Group Members			    : Andreas Chance Co, Randy Remonte, Jien Audrei Tomaneng
### Date (Proposal Date)  : Nov 13, 2026

### Project Description:

SchoolPOS is a simple program that models how checkout transactions work in a school setting. Manual calculations and tracking of sales are slow and prone to error. This application aims to aid booth cashiers and managers in the flow of the steps of item pricing, receipt generation, and transaction logging.

The entire system is composed of persons (owner and cashiers), whose data shall be kept private and shall be deleted when necessary; and Products (goods or services). 

A single Transaction has the following:
- Date and time
- One customer representative for bookkeeping purposes
- At least one Product, each with quantity or amount to be sold
- Additional discounts or fees
- Optional note as string, and
- The cashier in charge.

In this class, total price can be calculated, and attributes may be changed through setters in case of inputting mistakes or sudden transactional changes. Transaction data can then be logged into a spreadsheet or spreadsheet-compatible file.

A Person requires a name and a list of transactions. The class has two subclasses: Cashier, with the ability to record transactions; Owner, which can calculate the establishment's overall revenue and profits.

A Product has a name and a unit price. (Goods and services count here.)

The target users are booth managers and organizers of temporary events (e.g. school fairs). In these cases, rental fees are charged from daily earnings. While the project application is currently intended to be a simulation, the source code may be modified for real, practical use afterwards.

### Class diagram:
![Project class diagram](new_class_diagram_2.png)

### Goals:

Describe the long term outcomes of your project followed by a couple of objectives to meet the goals stated in this paragraph

- Objective 1: Log / record transactions, each with their items, quantities, and total price
- Objective 2: Compute total revenue and compare to actual counted revenue, and calculate profits after deduction of fees and costs
- Objective 3: Provide a simple, intuitive interface for event organisers and booth managers


[Click here for Rubrics and Sample projects](https://docs.google.com/document/d/1xKd1CqK6DcNWS2_oJPBNtY5n3I3Hqiw8FY3W295Iqfk/edit?usp=sharing)
