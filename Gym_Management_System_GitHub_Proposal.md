# Gym Management System

A web-based Gym Management System designed for small and mid-sized gyms in Pakistan. The system brings member records, subscriptions, fee tracking, a product store, orders, trainers, and diet/training plans into one application.

## Project Proposal

### 1. Introduction

Many small and mid-sized gyms manage members, monthly fees, subscriptions, and diet plans through paper registers or spreadsheets. This approach can make it difficult to track membership expiry dates, payment history, store orders, and member-specific fitness plans.

The proposed **Gym Management System** is a centralized web application that helps gym staff manage daily operations through an Admin Dashboard. Members can use a separate portal to view their membership details, payments, orders, diet plans, and training plans.

### 2. Problem Statement

Manual gym management can lead to:
- Scattered or misplaced member records.
- Difficulty tracking active, paused, and cancelled memberships.
- Errors or delays in checking monthly fee payments.
- Limited visibility for members into their own subscription and payment history.
- Separate or inconsistent handling of gym products, orders, and fitness plans.

### 3. Project Objectives

The main objectives are to:

- Maintain member records in one centralized system.
- Allow administrators to add, search, edit, and delete members.
- Manage monthly subscriptions and automatically update their status according to dates.
- Record membership, trainer, and diet-plan fees.
- Provide members with a personal portal for their subscription, payments, and orders.
- Manage gym products and track store orders.
- Provide day-by-day 30-day diet and training plans to members.

### 4. Proposed Solution

The system will provide two user-facing areas:

**Admin Dashboard**
- Secure login and logout flow for the application demo.
- Member management and search.
- Subscription activation, extension, cancellation, and status tracking.
- Automatic fee-record creation for supported membership and plan actions.
- Product catalogue management.
- Order processing and delivery-status management.
- Trainer profile, training-plan, and diet-plan editing.

**Member Portal**
- Personal profile and gym access status.
- Subscription details and payment history.
- Store browsing, cart, and order placement.
- Order history and order status.
- Assigned 30-day diet plan and training plan, with the current day highlighted.

### 5. Main Modules

| Module | Description |
|---|---|
| Authentication | Login and logout for Admin and Member roles. |
| Member Management | Add, view, search, edit, and delete member records. |
| Subscription Management | Activate, extend, cancel, pause, and automatically update subscriptions. |
| Fees and Payments | Record applicable fees and display members' payment history. |
| Product Store | Manage products and allow members to browse and place orders. |
| Order Management | Track orders through Pending, Processed, and Delivered statuses. |
| Trainers and Diet Plans | Maintain trainer profiles and 30-day workout and meal plans. |
| Member Portal | Give members access to their own gym information and plans. |

### 6. Technology Stack

The Software Requirements Specification identifies the following proposed technologies:

| Layer | Technology |
|---|---|
| Programming Language | TypeScript 5.8 |
| Frontend | React 19.1 |
| Build Tool / Development Server | Vite 6.3 |
| Styling | CSS Modules |
| State Management | React Context and Hooks |
| REST API | JSON Server 0.17 |
| Runtime | Node.js (LTS) |
| Record IDs | UUID 11.1 |
| Code Quality | ESLint 9 with typescript-eslint |

### 7. Subscription and Fee Rules

The documented fee rules are:

| Fee Type | Amount |
|---|---:|
| Monthly Membership | PKR 5,000 per month |
| Reactivation | PKR 5,000 |
| Personal Trainer | PKR 3,000 |
| Diet Plan | PKR 2,000 |

The system is specified to pause an active subscription after its end date and cancel a subscription after it has remained paused for seven days. Applicable fees are recorded automatically when supported actions are performed.

### 8. Project Scope

**Included in this version**
- Admin and member login flows.
- Member, subscription, fee, product, and order management.
- Trainer profiles and 30-day diet/training plans.
- Member dashboard and online product ordering.
- Responsive layouts for desktop, tablet, and mobile screens.

**Not included in this version**
- Member self-registration; accounts are created by the admin.
- Online payment gateway or card/mobile-wallet collection.
- Email or SMS notifications.
- Automatic stock deduction when an order is placed.
- Adding or removing trainers and diet plans; the documented version edits the supplied records.
- Attendance, class booking, and reporting modules.

### 9. Quality Requirements

The SRS also identifies usability, performance, reliability, security, data integrity, maintainability, portability, localization, and accessibility requirements. Examples include field-level validation, loading and error messages, unique record IDs, responsive layouts, and displaying amounts in Pakistani Rupees.

### 10. Important Development Note

The SRS describes this implementation as a demonstration version. It specifies JSON Server with a JSON-file data store and notes that passwords are stored as plain text and checked in the browser. **This is not suitable for production use.** Before deploying for real gym members, implement server-side authentication, securely hashed passwords, proper authorization, and a production database. Review and test all access-control and data-protection requirements before handling real user information.

### 11. Expected Outcome

The expected outcome is a single web application that simplifies routine gym administration, makes membership and fee information easier to track, and gives members convenient access to their own gym records and fitness plans.

---

## Getting Started

The SRS specifies Node.js (LTS), React, TypeScript, Vite, and JSON Server. Once the project source code is added to this repository:

1. Install Node.js (LTS).
2. Clone the repository.
3. Open the project folder in a terminal.
4. Install the dependencies using the package manager and lockfile supplied with the source code.
5. Start the application using the scripts defined in `package.json`.

> Exact installation commands and environment configuration should be added after the implementation source code and its `package.json` are available.

## Project Documentation

The project requirements are documented in the Software Requirements Specification (SRS), which defines the functional requirements, non-functional requirements, use cases, and activity diagrams for the system.

## Author

**Muhammad Sumaid**  
Department of Information Technology  
The Islamia University of Bahawalpur

## Project Status

Proposal and requirements documentation. Update this section as implementation progresses.
