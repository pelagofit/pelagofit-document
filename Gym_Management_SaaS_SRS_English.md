# Software Requirements Specification (SRS)
# Gym Management SaaS Platform

**Document version:** 1.11\
**Status:** Draft – For Review  
**Prepared by:** Business Analysis  
**Product type:** Multi-Tenant SaaS – B2B2C  

---

# PART II – ENGLISH SRS

## 1. Introduction

### 1.1. Purpose

This Software Requirements Specification (SRS) defines the business context, product scope, user roles, functional requirements, business rules, non-functional requirements, assumptions, and acceptance criteria for a Gym Management SaaS Platform.

This document serves as a baseline for stakeholder review and for subsequent UI/UX design, solution architecture, implementation, testing, and acceptance.

### 1.2. Product Overview

The product is a multi-tenant Software-as-a-Service (SaaS) platform for gym management. The SaaS provider operates the platform and provides each subscribing gym with a separate tenant/workspace.

Within each tenant, the gym manages its customers/members, personal trainers, employees, membership plans, training schedules, nutrition plans, body measurements, products, orders, attendance, payroll information, and operational reports.

The platform supports the following business roles:

- **Customer:** A person who registers for a gym membership.
- **PT/Employee:** A personal trainer or a regular gym employee.
- **Administrator:** The gym owner or an authorized tenant administrator.
- **Platform Administrator:** The software owner or a person authorized by the SaaS provider. The provider builds, operates, and licenses access to the platform to gyms on a subscription basis. This role administers the platform, provisions tenants, manages subscription plans, issues SaaS invoices, and collects service fees from gyms.

### 1.3. Product Objectives

1. Digitize gym membership and customer lifecycle management.
2. Enable personal trainers to manage training schedules, nutrition plans, and customer progress.
3. Allow customers to track their fitness, nutrition, and body measurements.
4. Support employee management, attendance, and payroll visibility.
5. Manage gym products, customer orders, and transaction history.
6. Provide revenue and operational dashboards for gym administrators.
7. Offer an AI assistant for general fitness and nutrition suggestions, particularly for customers without a PT.
8. Enforce strict data isolation between gym tenants.
9. Enable online member payments and automatic synchronization from compatible devices.
10. Enable the provider to manage subscriptions and collect platform service fees from gyms.

## 2. Product Scope

### 2.1. In Scope

- Platform administration and tenant lifecycle, including owner-assisted onboarding after direct bank transfer, self-service onboarding after VietQR payment, and annual SaaS billing.
- User account and role management for Customers, PTs, Employees, Administrators, and Platform Administrators.
- Multi-branch gym operations within one tenant.
- Tenant-configured membership plans with prices, durations, and expiration tracking, with separately managed PT services.
- PT-to-customer assignment and training calendar management.
- Nutrition plans, meal packs, and food groups.
- Customer body measurement and progress tracking.
- Daily calorie intake and expenditure logs, including manual entry and supported synchronization of calorie expenditure.
- Automatic connection and synchronization for compatible access control devices, POS devices, and body composition analyzers, with a manual fallback for outages or unsupported devices.
- Tenant product catalog with stock availability and product guidance, product consultations, and staff-assisted counter sales with QR or cash payments and paid sales receipts.
- Member payments through VNPay, MoMo, bank transfer, QR, or compatible gym POS devices, and gym-to-provider SaaS payments through direct bank transfer or VietQR, including payment confirmation and reconciliation.
- Customer–PT and employee–administrator messaging with private conversation history.
- Automated notifications for Customers and staff through their applicable channels.
- AI-assisted fitness and nutrition suggestions.
- Employee attendance, work calendar, and Administrator-entered payroll and penalty settings.
- Monthly, quarterly, and annual revenue reporting.

### 2.2. Out of Scope / Subject to Confirmation

- Wearable device synchronization.
- Advanced inventory, procurement, supplier, and stocktaking management.
- Refunds for member payments and SaaS fees through the platform.
- Automatic debiting of SaaS renewal fees. A new transfer is initiated by the gym each year.
- Accounting, tax e-invoicing integration, and tax reporting.
- Native mobile applications.
- Voice/video calling.
- AI-based medical diagnosis, prescription, or replacement of professional medical advice.

## 3. Stakeholders and User Roles

### 3.1. User Role Definitions

| Role | Description | Access Scope |
|---|---|---|
| Customer | A person holding a membership at a gym | Can access their own profile, membership, orders, training/nutrition information, and personal progress within their tenant |
| PT (Personal Trainer) | A trainer assigned to customers | Can manage training schedules, nutrition plans, and measurements for assigned customers |
| Employee | A regular gym employee without PT responsibilities | Can create Customer accounts and perform authorized operational tasks; cannot create training schedules or nutrition plans |
| Administrator | Gym owner or authorized tenant administrator | Manages tenant operations, devices, and transactions and pays the gym’s SaaS subscription fees |
| Platform Administrator | Software owner or person authorized by the SaaS provider | Administers the platform, tenants, SaaS plans and invoices, collects subscription fees, and monitors payment status |

**Role distinction:** PT and Employee must be treated as separate permission profiles. They may share common employee capabilities, but their access to customer training and nutrition workflows differs.

### 3.2. Tenant Model

- Each gym shall have an isolated tenant/workspace. A gym may operate multiple branches within that tenant.
- Each Customer, PT, Employee, and Administrator shall be associated with a tenant.
- Gym-level roles may access only their authorized tenant. The Platform Administrator has separate platform-level permissions for tenant management, subscriptions, and fee collection. Operational data such as member records, body measurements, training schedules, and member transactions remains subject to tenant-level authorization.
- All business records shall be associated with the relevant tenant.
- A Customer account shall belong to exactly one tenant. Each tenant shall have a platform-unique prefix for Customer account identifiers. If another tenant registers the same person, it shall create a separate Customer account using its own prefix.

## 4. Functional Requirements

Priority definitions:

- **Must:** Required for the core product scope.
- **Should:** Important and recommended, but may be delivered after the MVP.
- **Could:** Optional enhancement for a later release.
- **TBD:** Requires stakeholder clarification.

### 4.1. Customer Requirements

| ID | Feature | Requirement Description | Priority |
|---|---|---|---|
| FR-CUS-001 | <span id="fr-cus-001" class="code-line" data-line="110">View Personal Profile</span> | The Customer shall be able to view and update permitted personal profile information. | Must |
| FR-CUS-002 | <span id="fr-cus-002" class="code-line" data-line="111">View Membership Details</span> | The Customer shall be able to view their membership plan, start date, expiration date, and membership status. | Must |
| FR-CUS-003 | <span id="fr-cus-003" class="code-line" data-line="112">Membership Expiration Countdown</span> | The system shall display the remaining time before the Customer's membership expires. | Must |
| FR-CUS-004 | <span id="fr-cus-004" class="code-line" data-line="113">View PT Training Calendar</span> | A Customer with a valid PT package shall be able to view assigned training sessions, trainer details, session time, and session status. | Must |
| FR-CUS-005 | <span id="fr-cus-005" class="code-line" data-line="114">View Training Session Details</span> | The Customer shall be able to view exercises and nutrition/food groups approved by the assigned PT for the relevant session or day. | Must |
| FR-CUS-006 | <span id="fr-cus-006" class="code-line" data-line="115">View Nutrition Calendar</span> | The Customer shall be able to view their own meal plans by day, week, or month, including plans they created and plans assigned or updated by their PT. | Must |
| FR-CUS-007 | <span id="fr-cus-007" class="code-line" data-line="116">View Body Measurements</span> | The Customer shall be able to view weight, height, body fat, muscle mass, and other supported measurements. | Must |
| FR-CUS-008 | <span id="fr-cus-008" class="code-line" data-line="117">View Progress Charts</span> | The system shall present measurement trends and numerical summaries over time, including monthly summaries. | Must |
| FR-CUS-009 | <span id="fr-cus-009" class="code-line" data-line="118">View Calorie Information</span> | The Customer shall be able to view recorded daily and monthly calorie intake and expenditure. | Must |
| FR-CUS-010 | <span id="fr-cus-010" class="code-line" data-line="119">Create Personal Nutrition Log</span> | A Customer without a PT package shall be able to create and manage a personal food/nutrition log. | Must |
| FR-CUS-011 | <span id="fr-cus-011" class="code-line" data-line="120">Record Daily Calories</span> | A Customer without a PT package shall be able to manually record daily calorie intake and expenditure. | Must |
| FR-CUS-012 | <span id="fr-cus-012" class="code-line" data-line="121">Enter Body Measurements</span> | The Customer shall be able to enter measurements manually or receive results automatically from a compatible device when they are matched to the correct profile. | Must |
| FR-CUS-013 | <span id="fr-cus-013" class="code-line" data-line="122">Browse Gym Products</span> | Customers shall be able to browse products published by their gym from any location and view availability and product details under FR-ORD-001. | Must |
| FR-CUS-014 | <span id="fr-cus-014" class="code-line" data-line="123">Pay for Products at the Counter</span> | Customers at the gym counter shall be able to pay by scanning the order-specific QR on the payment slip under FR-ORD-004 or paying cash to authorized staff under FR-PAY-007. | Must |
| FR-CUS-015 | <span id="fr-cus-015" class="code-line" data-line="124">Track Order Status</span> | Customers shall be able to view current and historical statuses of counter sales linked to their account. | Must |
| FR-CUS-016 | <span id="fr-cus-016" class="code-line" data-line="125">View Transaction History</span> | Customers shall be able to view their own product purchases, membership registrations and renewals, and their corresponding payment statuses. | Must |
| FR-CUS-017 | <span id="fr-cus-017" class="code-line" data-line="126">Chat with Assigned PT</span> | The Customer shall be able to exchange messages with their assigned PT, subject to gym policy. | Should |
| FR-CUS-018 | <span id="fr-cus-018" class="code-line" data-line="127">Chat with AI Assistant</span> | The Customer shall be able to ask the AI assistant for general nutrition and workout suggestions, particularly when not subscribed to a PT service. | Should |
| FR-CUS-019 | <span id="fr-cus-019" class="code-line" data-line="128">View Account and Membership Status</span> | The Customer shall receive membership and account status notifications for upcoming expiration, expiration, or restricted access under FR-MEM-004 and FR-COM-004. | Must |
| FR-CUS-020 | <span id="fr-cus-020">Training Session Responses</span> | A Customer shall be able to confirm their own training session or request that it be rescheduled or cancelled. A requested change shall take effect only when the assigned PT approves it. | Must |
| FR-CUS-021 | <span id="fr-cus-021">PT Change Request</span> | A Customer shall be able to request a change of their assigned PT by submitting a report about that PT to the gym Administrator. The system shall hide the reporting Customer’s identity in the Administrator’s report view. | Must |
| FR-CUS-022 | <span id="fr-cus-022">Synchronized Calorie Expenditure</span> | The system shall support importing calorie expenditure from compatible devices or apps and shall retain the source of the recorded value. Manual entry shall also be supported. | Must |
| FR-CUS-023 | <span id="fr-cus-023">Create Personal Meal Packs</span> | The Customer shall be able to create a personal meal pack and schedule it on their own nutrition calendar. If the assigned PT updates that pack, the Customer shall be able to open the updated pack and the PT's note from the in-app notification. | Must |

**PT entitlement rules:**

- A Customer without a valid PT package shall not have access to PT-managed training schedules.
- A Customer without a PT package shall retain access to personal nutrition logs and calorie tracking.
- The AI assistant may provide general suggestions to Customers without a PT.
- The system shall distinguish PT-entered data from Customer-entered data.

### 4.2. Personal Trainer (PT) Requirements

| ID | Feature | Requirement Description | Priority |
|---|---|---|---|
| FR-PT-001 | <span id="fr-pt-001" class="code-line" data-line="141">View Assigned Customers</span> | The PT shall be able to view the list of customers assigned to them. | Must |
| FR-PT-002 | <span id="fr-pt-002" class="code-line" data-line="142">View Customer Profile</span> | The PT shall be able to view profiles and progress history of assigned customers. | Must |
| FR-PT-003 | <span id="fr-pt-003" class="code-line" data-line="143">Create Training Sessions</span> | The PT shall be able to create, update, and cancel training sessions for assigned customers. | Must |
| FR-PT-004 | <span id="fr-pt-004" class="code-line" data-line="144">Manage Training Calendar</span> | The PT shall be able to view training schedules in daily, weekly, and monthly calendar views. | Must |
| FR-PT-005 | <span id="fr-pt-005" class="code-line" data-line="145">Assign Exercises</span> | The PT should be able to specify exercises, sets, repetitions, duration, and session notes. | Should |
| FR-PT-006 | <span id="fr-pt-006" class="code-line" data-line="146">Create Nutrition Plans</span> | The PT shall be able to create nutrition plans for assigned customers based on their professional assessment. | Must |
| FR-PT-007 | <span id="fr-pt-007" class="code-line" data-line="147">Create Meal Packs</span> | The PT shall be able to search for and select foods when creating a reusable meal pack. For each selected food, the PT shall enter the required portion size, weight in grams, protein, carbohydrates, fat, and calories. The system shall use the form inputs to generate the food’s nutrition information for the meal pack. | Must |
| FR-PT-008 | <span id="fr-pt-008" class="code-line" data-line="148">Apply Meal Packs</span> | The PT shall be able to apply a meal pack to a specific day, week, or month. | Must |
| FR-PT-009 | <span id="fr-pt-009" class="code-line" data-line="149">Manage Nutrition Calendar</span> | The PT shall be able to open an assigned Customer's nutrition calendar directly from that Customer's profile and view or update their meal plans. | Must |
| FR-PT-010 | <span id="fr-pt-010" class="code-line" data-line="150">Record Body Measurements</span> | The PT shall be able to record weight, height, body fat, muscle mass, and other supported measurements. | Must |
| FR-PT-011 | <span id="fr-pt-011" class="code-line" data-line="151">Calculate Derived Metrics</span> | The system should calculate derived metrics when sufficient input data and approved formulas are available. | Should |
| FR-PT-012 | <span id="fr-pt-012" class="code-line" data-line="152">Monitor Customer Progress</span> | The PT shall be able to view customer measurement trends and progress charts. | Must |
| FR-PT-013 | <span id="fr-pt-013" class="code-line" data-line="153">Chat with Customers</span> | The PT shall be able to exchange messages with assigned customers. | Should |
| FR-PT-014 | <span id="fr-pt-014" class="code-line" data-line="154">Record Attendance</span> | PTs shall be able to check in and out through a compatible device. If device data is unavailable, authorized users shall be able to record attendance under FR-DEV-005. | Must |
| FR-PT-015 | <span id="fr-pt-015" class="code-line" data-line="155">View Work Calendar</span> | The PT shall be able to view workdays and check-in/check-out records in a calendar. | Must |
| FR-PT-016 | <span id="fr-pt-016" class="code-line" data-line="156">View Salary and Penalties</span> | The PT should be able to view monthly salary, deductions, penalties, and related payroll information. | Should |
| FR-PT-017 | <span id="fr-pt-017" class="code-line" data-line="157">Browse Gym Products</span> | The PT shall be able to view products offered by the gym. | Must |
| FR-PT-018 | <span id="fr-pt-018" class="code-line" data-line="158">Publish Products</span> | The PT may create or publish products if the Administrator grants the required permission. | Should |
| FR-PT-019 | <span id="fr-pt-019" class="code-line" data-line="159">Process Counter Sales</span> | PTs may process counter sales if the Administrator grants the required permission. | Should |
| FR-PT-020 | <span id="fr-pt-020">Review Session Change Requests</span> | The assigned PT shall be able to approve or decline Customer requests to reschedule or cancel their training sessions. The system shall retain the existing schedule if the request is pending or declined. | Must |
| FR-PT-021 | <span id="fr-pt-021">Update Customer-Created Meal Packs</span> | From an assigned Customer's profile, the PT shall be able to view and edit meal packs created by that Customer, including meals, foods, and portions. The PT shall include a note explaining the changes when saving. After a successful save, the system shall identify the PT as the editor and notify the Customer under FR-COM-004. | Must |

### 4.3. Regular Employee Requirements

| ID | Feature | Requirement Description | Priority |
|---|---|---|---|
| FR-EMP-001 | <span id="fr-emp-001" class="code-line" data-line="165">View Customer Profiles</span> | The Employee shall be able to view customer information within their authorized operational scope. | Must |
| FR-EMP-002 | <span id="fr-emp-002" class="code-line" data-line="166">Update Customer Measurements</span> | The Employee shall be able to enter customer body measurements when requested by the Customer or otherwise authorized. | Must |
| FR-EMP-003 | <span id="fr-emp-003" class="code-line" data-line="167">Browse Products</span> | The Employee shall be able to view products offered by the gym. | Must |
| FR-EMP-004 | <span id="fr-emp-004" class="code-line" data-line="168">Publish Products</span> | The Employee may publish products if the Administrator grants the required permission. | Should |
| FR-EMP-005 | <span id="fr-emp-005" class="code-line" data-line="169">View Membership Information</span> | The Employee shall be able to view customer membership plans, expiration dates, and statuses within their permission scope. | Must |
| FR-EMP-006 | <span id="fr-emp-006" class="code-line" data-line="170">Record Attendance</span> | Employees shall be able to check in and out through a compatible device. If device data is unavailable, authorized users shall be able to record attendance under FR-DEV-005. | Must |
| FR-EMP-007 | <span id="fr-emp-007" class="code-line" data-line="171">View Work Calendar</span> | The Employee should be able to view their workdays and check-in/check-out records. | Should |
| FR-EMP-008 | <span id="fr-emp-008" class="code-line" data-line="172">View Payroll Information</span> | The Employee should be able to view salary and penalty/deduction information if permitted by gym policy. | Should |
| FR-EMP-009 | <span id="fr-emp-009" class="code-line" data-line="173">Message Administrator</span> | The Employee shall be able to exchange messages with the Administrator. | Should |
| FR-EMP-010 | <span id="fr-emp-010" class="code-line" data-line="174">Restrict PT Workflows</span> | A regular Employee shall not be allowed to create customer training schedules or nutrition plans. | Must |
| FR-EMP-011 | <span id="fr-emp-011" class="code-line" data-line="175">Restrict PT Calendar Access</span> | A regular Employee shall not be allowed to view private PT/customer training schedules unless explicitly authorized. | Must |
| FR-EMP-012 | <span id="fr-emp-012" class="code-line" data-line="176">Process Counter Sales</span> | Employees may process counter sales if the Administrator grants the required permission. | Should |
| FR-EMP-013 | <span id="fr-emp-013">Create Customer Accounts</span> | An Employee shall be able to create Customer accounts in their own tenant under FR-MEM-001. Authorized Employees may register a new member, renew a membership from an existing Customer profile, and record cash under FR-PAY-007. | Must |

### 4.4. Administrator Requirements

| ID | Feature | Requirement Description | Priority |
|---|---|---|---|
| FR-ADM-001 | <span id="fr-adm-001" class="code-line" data-line="182">Manage PT Accounts</span> | The Administrator shall be able to create, view, update, deactivate, and manage PT accounts. | Must |
| FR-ADM-002 | <span id="fr-adm-002" class="code-line" data-line="183">Manage Employee Accounts</span> | The Administrator shall be able to create, view, update, deactivate, and manage Employee accounts. | Must |
| FR-ADM-003 | <span id="fr-adm-003" class="code-line" data-line="184">Manage Customers</span> | The Administrator shall be able to create, view, and manage Customer accounts within the tenant. | Must |
| FR-ADM-004 | <span id="fr-adm-004" class="code-line" data-line="185">Manage Membership Plans</span> | The gym Administrator shall be able to create and manage membership plans for their own tenant. Each plan shall have a name, price, positive whole-number duration, and a unit of months or years, for example 1 month, 3 months, or 1, 2, or 3 years. | Must |
| FR-ADM-005 | <span id="fr-adm-005" class="code-line" data-line="186">Configure Membership Pricing</span> | The gym Administrator shall be able to define each plan’s price, duration, and conditions. The plan selection screen shall show the offered plans and their configured details from the Customer’s tenant. Each registration or renewal shall retain the selected plan terms and amount due so later catalog edits preserve transaction history. | Must |
| FR-ADM-006 | <span id="fr-adm-006" class="code-line" data-line="187">Activate Memberships</span> | The Administrator or authorized staff shall perform registration approval according to gym policy. For paid registrations, payment shall be confirmed under FR-PAY-003 for electronic payments or FR-PAY-007 for cash before activation. | Must |
| FR-ADM-007 | <span id="fr-adm-007" class="code-line" data-line="188">Process Membership Renewals</span> | The Administrator or authorized Employee shall be able to process a renewal from an existing Customer’s profile using a plan configured for their tenant. | Must |
| FR-ADM-008 | <span id="fr-adm-008" class="code-line" data-line="189">Manage Expired Memberships</span> | The system shall update membership status upon expiration and apply the configured account restriction policy. | Must |
| FR-ADM-009 | <span id="fr-adm-009" class="code-line" data-line="190">View All PT Schedules</span> | The Administrator shall be able to view training schedules for all PTs and Customers within the tenant. | Must |
| FR-ADM-010 | <span id="fr-adm-010" class="code-line" data-line="191">View Attendance Records</span> | The Administrator shall be able to view employee work schedules and check-in/check-out records. | Must |
| FR-ADM-011 | <span id="fr-adm-011" class="code-line" data-line="192">View Membership History</span> | The Administrator shall be able to view Customer registration, renewal, and expiration history. | Must |
| FR-ADM-012 | <span id="fr-adm-012" class="code-line" data-line="193">Manage Products</span> | The Administrator shall be able to create, update, publish, unpublish, and discontinue products. | Must |
| FR-ADM-013 | <span id="fr-adm-013" class="code-line" data-line="194">Manage Counter Sales</span> | The Administrator shall be able to review and process counter sales, grant staff access, and cancel eligible unpaid orders. | Must |
| FR-ADM-014 | <span id="fr-adm-014" class="code-line" data-line="195">View Transaction History</span> | The Administrator shall be able to view transaction records and order processing statuses. | Must |
| FR-ADM-015 | <span id="fr-adm-015" class="code-line" data-line="196">View Revenue Reports</span> | The gym Administrator shall be able to view confirmed gym payments in their tenant’s revenue dashboard and in monthly, quarterly, and annual reports. The reports shall distinguish membership registration and renewal receipts from product sales and show cash and electronic payments by method. | Must |
| FR-ADM-016 | <span id="fr-adm-016" class="code-line" data-line="197">View Income and Expense Reports</span> | The system should aggregate income and expense records for operational financial reporting. | Should |
| FR-ADM-017 | <span id="fr-adm-017" class="code-line" data-line="198">View Dashboard Charts</span> | The system shall provide charts for revenue, expenses, and selected operational metrics. | Must |
| FR-ADM-018 | <span id="fr-adm-018" class="code-line" data-line="199">Message Staff</span> | The Administrator shall be able to exchange messages with PTs and Employees. | Should |
| FR-ADM-019 | <span id="fr-adm-019" class="code-line" data-line="200">Review Staff Performance</span> | The Administrator shall be able to record staff reviews, feedback, and performance-related comments. | Should |
| FR-ADM-020 | <span id="fr-adm-020" class="code-line" data-line="201">Manage Staff Permissions</span> | The Administrator should be able to grant or revoke additional staff permissions within system policy. | Should |
| FR-ADM-021 | <span id="fr-adm-021">Manage Gym Branches</span> | The Administrator shall be able to create and manage multiple branches within the gym’s tenant. | Must |
| FR-ADM-022 | <span id="fr-adm-022">Review PT Change Reports</span> | The Administrator shall be able to review PT change reports for their tenant with the reporting Customer’s identity hidden in the report view. | Must |
| FR-ADM-023 | <span id="fr-adm-023">Enter Payroll Figures</span> | The Administrator shall enter and update payroll figures by period for PTs and Employees in their tenant. Attendance and hours shall remain available for review. Payroll figures shall be entered manually. | Must |
| FR-ADM-024 | <span id="fr-adm-024">Configure Staff Penalties</span> | The Administrator shall configure staff penalty categories and amounts for use in payroll. Approval and dispute workflows remain open under OQ-015. | Must |

### 4.5. Membership and Account Lifecycle

| ID | Feature | Requirement Description | Priority |
|---|---|---|---|
| FR-MEM-001 | <span id="fr-mem-001" class="code-line" data-line="207">Create Membership Profile</span> | An Administrator or Employee shall enter the Customer’s details to create an account and profile within their tenant. The account identifier shall use that tenant’s unique prefix. | Must |
| FR-MEM-002 | <span id="fr-mem-002" class="code-line" data-line="208">Assign Membership Plan</span> | During registration the Administrator or authorized Employee shall select a plan from those offered by the Customer’s tenant. The system shall display the plan’s configured price and duration and link the applicable payment to that registration. | Must |
| FR-MEM-003 | <span id="fr-mem-003" class="code-line" data-line="209">Track Membership Period</span> | The system shall store membership start date, expiration date, and status. | Must |
| FR-MEM-004 | <span id="fr-mem-004" class="code-line" data-line="210">Expiration Notifications</span> | The system shall automatically notify the Customer seven days before membership expiration through the applicable Customer channels in FR-COM-004. | Must |
| FR-MEM-005 | <span id="fr-mem-005" class="code-line" data-line="211">Restrict Expired Accounts</span> | Upon membership expiration, the system shall change the account/membership status and apply the configured access restrictions. | Must |
| FR-MEM-006 | <span id="fr-mem-006" class="code-line" data-line="212">Renew Membership</span> | For an existing Customer, staff shall open the Customer’s profile, choose Renew Membership, select a configured plan, and proceed to payment. After confirmation and any required approval, the system shall update the membership validity once and preserve the renewal, plan terms, and associated payment history. | Must |
| FR-MEM-007 | <span id="fr-mem-007" class="code-line" data-line="213">Retain and Delete Expired Customer Data</span> | At expiration, the system shall retain the expired Customer account and associated Customer data in the database for one month. A valid renewal before the deletion deadline shall preserve the account and its data. If the membership remains expired at the deadline, the system shall permanently delete the account and associated Customer data, subject to ASM-008. | Must |
| FR-MEM-008 | <span id="fr-mem-008">Separate Membership and PT Services</span> | Gym memberships and PT services shall be managed separately. A gym membership shall grant gym membership entitlements. PT entitlements shall come from a separate PT service. | Must |

### 4.6. Product and Order Management

| ID | Feature | Requirement Description | Priority |
|---|---|---|---|
| FR-ORD-001 | <span id="fr-ord-001" class="code-line" data-line="219">Product Catalog</span> | The catalog shall show published products from the Customer’s tenant, including in-stock or out-of-stock status, intended purpose, benefits, intended users, and relevant usage considerations. Customers can use these details to assess suitability for their fitness goals or physical condition and request product advice from the catalog. Product purchases are initiated at the counter. | Must |
| FR-ORD-002 | <span id="fr-ord-002" class="code-line" data-line="220">Track Product Publisher</span> | The system should record the user who created or published each product. | Should |
| FR-ORD-003 | <span id="fr-ord-003" class="code-line" data-line="221">Create Counter Order</span> | At the counter, an Employee or other authorized staff member shall select Create Order, choose products, and enter the quantity of each item. Staff may link a Customer account in the same tenant to include the purchase in the Customer’s history. The system shall validate availability, hold the selected quantity while the order awaits payment, and record the order with its price, amount, and branch. | Must |
| FR-ORD-004 | <span id="fr-ord-004" class="code-line" data-line="222">Issue Counter QR Payment Slip</span> | When staff select QR after validating stock and calculating the total, the system shall generate a printable payment slip with the order number, items, quantities, total, and an order-specific QR for the receiving gym. Staff shall be able to show or print the slip at the counter. The slip shall show Awaiting Payment until payment is verified. | Must |
| FR-ORD-005 | <span id="fr-ord-005" class="code-line" data-line="223">Authorize Counter Sales</span> | The Administrator and PTs or Employees with an explicit grant may process counter sales within their own tenant and permitted branch scope. | Must |
| FR-ORD-006 | <span id="fr-ord-006" class="code-line" data-line="224">Cancel or Expire Unpaid Orders</span> | Authorized staff may cancel an unpaid order after verifying that no payment succeeded. When an unpaid QR expires or the order is cancelled, the system shall release held stock once the payment outcome is resolved. Late or unmatched payments shall go to reconciliation under FR-PAY-006. | Must |
| FR-ORD-007 | <span id="fr-ord-007" class="code-line" data-line="225">Order Status History</span> | The system shall record order status history, including the actor or verified payment source and timestamp for payment, handover, cancellation, or expiry. | Must |
| FR-ORD-008 | <span id="fr-ord-008" class="code-line" data-line="226">Transaction History</span> | Once an order-specific QR payment is verified or authorized staff confirm cash collection, the system shall update the tenant’s sales history and include the payment in the gym Administrator’s revenue dashboard and reports. The system shall update the Customer’s purchase history when the order is linked to their account. Payment and handover status shall be tracked separately. | Must |
| FR-ORD-009 | <span id="fr-ord-009">Record Product Handover</span> | Authorized staff shall record handover when they give the Customer the purchased products after verified payment. The system shall complete the sale only when both payment and handover are recorded. | Must |
| FR-ORD-010 | <span id="fr-ord-010">Track Product Stock</span> | The Administrator shall be able to view and update basic stock quantities. The catalog shall reflect available stock for the selected branch when the gym has multiple branches. Verified sales shall convert held quantities into sold stock exactly once. | Must |
| FR-ORD-011 | <span id="fr-ord-011">Request Product Consultation</span> | From a product detail page, the Customer shall be able to choose in-app consultation or request a phone callback during consultation hours. The request shall include the product and tenant context. Live chat shall be offered when an authorized advisor is available. During consultation hours, the system shall offer a callback if live chat is unavailable. Outside consultation hours, it shall show the next configured consultation hours and ask the Customer to return during those hours. | Must |
| FR-ORD-012 | <span id="fr-ord-012">Manage Product Consultations</span> | The gym Administrator shall be able to configure the consultation schedule by day and time in their own tenant’s time zone and grant consultation permissions. The configured schedule determines when consultation is open or outside working hours, independently of whether an advisor is available to chat. Authorized staff in the same tenant shall be able to indicate chat availability and handle product consultation requests through in-app chat or a callback to the number confirmed by the Customer. Consultation participants and conversation history are subject to FR-COM-003. | Must |
| FR-ORD-013 | <span id="fr-ord-013">Issue Paid Sales Receipt</span> | After payment is confirmed under FR-PAY-003 or FR-PAY-007, the system shall mark the order as paid, issue one paid sales receipt, and update purchase history and gym revenue under FR-ORD-008. The receipt shall show the receipt number, order number, purchased items and quantities, amount paid, payment method, and payment time and reference. Staff shall be able to view or reprint the original receipt. Repeated payment confirmations shall preserve the same receipt and sales records. | Must |

### 4.7. Communication and AI Assistant

| ID | Feature | Requirement Description | Priority |
|---|---|---|---|
| FR-COM-001 | <span id="fr-com-001" class="code-line" data-line="232">Customer–PT Messaging</span> | The system should support direct messaging between a Customer and their assigned PT. | Should |
| FR-COM-002 | <span id="fr-com-002" class="code-line" data-line="233">Employee–Administrator Messaging</span> | The system should support messaging between Employees/PTs and the Administrator. | Should |
| FR-COM-003 | <span id="fr-com-003" class="code-line" data-line="234">Conversation History</span> | Users shall be able to view history for conversations they participate in and are authorized to access. The gym Administrator shall have access to their own conversations with staff. The Administrator shall be denied access to chat history for conversations they do not participate in. | Must |
| FR-COM-004 | <span id="fr-com-004">Notification Channels</span> | The system shall automatically send Customer notifications in-app and through SMS or a linked Zalo account when available. Staff notifications shall be sent by SMS or by email when the optional email channel is configured. | Must |
| FR-AI-001 | <span id="fr-ai-001" class="code-line" data-line="235">AI Chat</span> | The Customer should be able to submit questions and receive responses from an AI assistant. | Should |
| FR-AI-002 | <span id="fr-ai-002" class="code-line" data-line="236">Nutrition Suggestions</span> | The AI assistant should provide general meal and nutrition suggestions based on information supplied by the Customer. It may use the Customer’s own profile and body measurements within authorized access to personalize suggestions. | Should |
| FR-AI-003 | <span id="fr-ai-003" class="code-line" data-line="237">Workout Suggestions</span> | The AI assistant should provide general workout suggestions for Customers who do not use a PT service. It may use the Customer’s own profile and body measurements within authorized access to personalize suggestions. | Should |
| FR-AI-004 | <span id="fr-ai-004" class="code-line" data-line="238">AI Safety Boundaries</span> | The AI assistant shall not diagnose medical conditions or replace professional medical advice. Appropriate disclaimers shall be displayed. | Must |
| FR-AI-005 | <span id="fr-ai-005" class="code-line" data-line="239">Distinguish AI and PT Plans</span> | AI-generated suggestions shall not be treated as PT-approved plans unless explicitly reviewed and approved by a PT. | Must |

### 4.8. Payments and Reconciliation

| ID | Feature | Requirement Description | Priority |
|---|---|---|---|
| FR-PAY-001 | <span id="fr-pay-001" class="code-line" data-line="245">Member Payments</span> | Customers shall be able to pay for memberships and separately sold PT packages through VNPay, MoMo, bank transfer, QR payment, or a supported gym POS device. Customers may also pay cash at the gym counter for membership registrations and renewals under FR-PAY-007. Product sales use an order-specific QR under FR-ORD-004 or cash under FR-PAY-007. | Must |
| FR-PAY-002 | <span id="fr-pay-002" class="code-line" data-line="246">SaaS Fee Payments</span> | Gyms shall pay the SaaS provider by direct transfer to the provider’s bank account or via VietQR. Initial payment shall be linked to the onboarding request. Renewal shall be linked to the existing tenant’s invoice. | Must |
| FR-PAY-003 | <span id="fr-pay-003" class="code-line" data-line="247">Payment Confirmation</span> | The system shall confirm electronic payments only after matching the transaction reference, recipient, amount, and currency to the expected payment. Gateway results shall come from an authenticated webhook or verified status query. For payments confirmed through a webhook, the system shall mark the linked amount due as paid, add the transaction to successful payment history, and record the applicable revenue only after it validates a successful result and matches it to the expected payment. Bank transfer and POS results shall be matched to verified bank or POS transaction records. For direct SaaS transfers, the Platform Administrator shall verify the deposit in the receiving bank account before recording payment. For VietQR, the system shall authenticate the webhook from the connected payment provider or bank and match it to the pending request or invoice. For counter QR payments, the system shall accept the authenticated result from the configured payment channel (for example, VNPay IPN or a VietQR provider or bank webhook), or a verified status query. Unmatched, underpaid, late, or otherwise discrepant payments shall be reviewed under FR-PAY-006. | Must |
| FR-PAY-004 | <span id="fr-pay-004" class="code-line" data-line="248">Retries and Duplicate Prevention</span> | The system shall show pending, failed, or cancelled payment states. If the outcome is unknown, it shall reconcile the previous attempt before allowing a new attempt. For all payment webhooks, the system shall durably record authenticated notifications before acknowledging receipt. After a transient processing failure, it shall retry automatically with a limit of at least three retries after the initial attempt, stopping as soon as processing succeeds. Every retry or duplicate delivery of the same valid payment confirmation shall use the same idempotency key, scoped to the provider, receiving account, and provider transaction reference. The system shall apply a confirmed payment to its amount due at most once, including when a status query and webhook overlap. Retries, duplicate confirmations, or out-of-order events shall not create new payment requests or repeat collection records, receipts, stock deductions, renewals, or entitlement activation. Invalid notifications shall be rejected. Verified mismatches and transient failures that persist after the retry limit shall be made available for authorized reconciliation under FR-PAY-006. Before switching an unpaid order, registration, or renewal from QR to cash, staff must be able to confirm that the QR payment did not succeed and the QR can no longer be paid. | Must |
| FR-PAY-005 | <span id="fr-pay-005" class="code-line" data-line="249">No Refunds</span> | The platform shall provide no full or partial refund operation for member payments or SaaS fees. | Must |
| FR-PAY-006 | <span id="fr-pay-006" class="code-line" data-line="250">Reconciliation</span> | The system shall reconcile payments against verified gateway, bank, or POS records as applicable. Gym Administrators may view transactions for their tenant, and Platform Administrators may view SaaS invoice transactions. Authorized users may review and resolve discrepancies in their assigned scope. | Must |
| FR-PAY-007 | <span id="fr-pay-007">Record Counter Cash Payment</span> | Authorized staff shall select Cash on an unpaid product order, membership registration, or membership renewal, enter the amount received, and confirm collection after taking the cash. The system shall show change due and require cash received to cover the full amount due before confirming payment. It shall store one payment record linked to the relevant order, registration, or renewal, with the staff member, tenant, branch, confirmation time, cash received, change due, and amount applied. For membership payments it shall also link the Customer. Transaction history and revenue shall count the amount due once, excluding change. Product receipts and stock shall update under FR-ORD-013 and FR-ORD-010. Membership validity shall be updated under FR-ADM-006 or FR-MEM-006. Staff with the appropriate access shall be able to review cash totals by branch and time period for end-of-shift reconciliation. | Must |

### 4.9. Automatic Device Connectivity

| ID | Feature | Requirement Description | Priority |
|---|---|---|---|
| FR-DEV-001 | <span id="fr-dev-001" class="code-line" data-line="256">Compatibility Catalog</span> | The system shall support automatic integration for access control devices, POS devices, and body composition analyzers in a tested catalog. A compatible access control device may provide attendance events under FR-DEV-003. The catalog shall identify brands, models, firmware, protocols, and supported data. The catalog shall be extensible through connectors for device protocols or APIs/SDKs. | Must |
| FR-DEV-002 | <span id="fr-dev-002" class="code-line" data-line="257">Device Enrollment and Connection</span> | The Administrator shall be able to enroll, test, monitor, and disconnect tenant devices. Once configured, devices shall send or synchronize data automatically through the supported integration method. | Must |
| FR-DEV-003 | <span id="fr-dev-003" class="code-line" data-line="258">Attendance Synchronization</span> | The system shall map device/user identifiers to PTs or Employees and record check-in/check-out, timestamp, and event source. Unmapped or malformed records shall be held for review. | Must |
| FR-DEV-004 | <span id="fr-dev-004" class="code-line" data-line="259">Body Measurement Synchronization</span> | The system shall match results to the correct Customer in the tenant, validate fields and units, and record measurement time and source. Unmatched results shall be held for review by an authorized user. | Must |
| FR-DEV-005 | <span id="fr-dev-005" class="code-line" data-line="260">Recovery and Manual Fallback</span> | The system shall show errors and last synchronization time, resume synchronization when connectivity returns, and skip events already recorded. During outages or for devices outside the compatibility catalog, authorized users shall be able to enter data manually, retain its source, and avoid duplicate records when device data arrives later. | Must |
| FR-DEV-006 | <span id="fr-dev-006" class="code-line" data-line="261">POS Transaction Synchronization</span> | For POS devices that expose sales transactions, the system shall automatically receive the transaction reference, amount, currency, and timestamp, link the transaction to an order when its reference is found within the tenant, and queue discrepancies for reconciliation. A transaction reported by both the POS and gateway shall count toward revenue only once. | Must |

### 4.10. Platform Administrator and SaaS Subscription Management

| ID | Feature | Requirement Description | Priority |
|---|---|---|---|
| FR-SAA-001 | <span id="fr-saa-001" class="code-line" data-line="267">Owner-Assisted Gym Onboarding</span> | The Platform Administrator shall be able to record a verified direct transfer against a gym’s onboarding request, manually create its tenant and initial gym Administrator account, and deliver the account invitation to the gym using the agreed communication channel. The invitation shall include the sign-in identifier and a single-use link for the Administrator to set their own password. The Platform Administrator shall be able to update tenant details and manage access status. | Must |
| FR-SAA-002 | <span id="fr-saa-002" class="code-line" data-line="268">Plans and Subscriptions</span> | The Platform Administrator shall be able to configure annual pricing, currency, entitlements, limits, and plan assignment. Subscription changes shall have an effective date and be recorded in history. The initial term and renewal cycle shall follow FR-SAA-007. | Must |
| FR-SAA-003 | <span id="fr-saa-003" class="code-line" data-line="269">Invoice Generation and Issuance</span> | The system shall record the initial annual charge on the pending onboarding request before a tenant exists and link the confirmed payment and invoice to the resulting tenant. Existing gyms shall receive at most one renewal invoice per annual billing period. Each invoice shall include its reference, onboarding request or tenant, applicable period, plan, amount, currency, and due date. The Platform Administrator shall be able to view, issue, and track invoices. | Must |
| FR-SAA-004 | <span id="fr-saa-004" class="code-line" data-line="270">View and Pay Invoices</span> | The Administrator shall be able to view and download their tenant’s invoices, check billing periods and due dates, review history, and pay under FR-PAY-002. The system shall apply the confirmed outcome to the invoice and subscription entitlements exactly once. | Must |
| FR-SAA-005 | <span id="fr-saa-005" class="code-line" data-line="271">Overdue Billing and Restoration</span> | The system shall send payment reminders, flag overdue invoices, and apply grace periods or restrictions according to billing policy. A restricted gym Administrator shall retain billing access. Confirmed payment of the applicable outstanding fee shall restore access to the existing tenant under FR-SAA-009. SaaS delinquency alone shall not trigger Customer account deletion under FR-MEM-007. | Must |
| FR-SAA-006 | <span id="fr-saa-006" class="code-line" data-line="272">Collection Tracking</span> | The Platform Administrator shall be able to view and filter subscriptions, invoices, collections, and outstanding balances by tenant, billing period, and status. | Must |
| FR-SAA-007 | <span id="fr-saa-007">Initial Subscription Term and Annual Billing</span> | A new gym shall prepay the first annual fee before production access is provisioned. The first subscription term shall include one complimentary month from tenant activation followed by 12 prepaid months. Subsequent renewals shall cover 12 months at the applicable annual price. | Must |
| FR-SAA-008 | <span id="fr-saa-008">Self-Service Gym Registration and Activation</span> | An applicant shall be able to register with a contact email address, phone number, proposed tenant name, and business details. The system shall check the tenant name for uniqueness across existing tenants and pending reservations, ignoring letter case and surrounding spaces. It shall reserve the name before issuing a VietQR payment request linked to the application and release the reservation when the unpaid request expires or is cancelled. After authenticated and matched payment confirmation under FR-PAY-003, the system shall create exactly one tenant and initial gym Administrator account, and email the Administrator’s sign-in identifier and a single-use activation link to the registered email address. The Administrator shall set their own password before signing in. The Administrator can then create PT and Employee accounts within the tenant. | Must |
| FR-SAA-009 | <span id="fr-saa-009">Annual SaaS Renewal</span> | A gym Administrator shall be able to renew the existing tenant by initiating a direct bank transfer or VietQR payment against its annual invoice. Direct transfers are confirmed by the Platform Administrator. VietQR transfers are confirmed after authenticated and matched payment notifications. The verified payment shall extend or restore access exactly once on the existing tenant and Administrator account. | Must |

## 5. Business Rules

| ID | Business Rule |
|---|---|
| BR-001 | Each gym shall operate within a separate tenant, and tenant data shall be isolated. |
| BR-002 | A Customer shall only access their own records within their tenant. |
| BR-003 | A PT shall manage training schedules, nutrition plans, and customer measurements only for assigned Customers unless additional permissions are granted. |
| BR-004 | A regular Employee shall not be permitted to create training schedules or nutrition plans. |
| BR-005 | A Customer shall only access PT-managed training schedules when they have a valid PT entitlement and an applicable PT assignment. |
| BR-006 | A Customer without a PT shall retain access to personal nutrition logs and calorie tracking. |
| BR-007 | Membership prices and durations shall be configured by the Administrator of the same tenant. Registration and renewal shall use the terms captured when the plan was selected for that transaction. |
| BR-008 | Customer account activation shall follow the gym's membership registration process. |
| BR-009 | The system shall notify the Customer seven days before expiration, apply expired access restrictions at expiration, and retain the associated Customer data for one month. If the membership is still expired at the end of that month, the system shall delete the account and associated data under FR-MEM-007. |
| BR-010 | Important changes to memberships, orders, body measurements, attendance, and permissions shall record the actor and timestamp. |
| BR-011 | Counter sales shall be initiated by authorized staff. The product catalog and consultation requests shall not create an order or reserve stock. |
| BR-012 | Only the gym Administrator or staff with an explicit grant may process or cancel counter sales. |
| BR-013 | Body measurement records shall store the data source (PT, Employee, Customer, or device), measurement time, and unit. |
| BR-014 | Monthly progress metrics shall be calculated using explicitly defined measurement reference points. The system shall not infer missing values. |
| BR-015 | Gym revenue reports shall count each confirmed payment once, by confirmation date, tenant, collection type, and payment method. Unconfirmed or cancelled payments are excluded. Product handover and membership approval are tracked independently from confirmed collections. |
| BR-016 | PT/Employee permissions to publish products, process counter sales, or handle consultations shall be granted by the Administrator. |
| BR-017 | AI-generated suggestions shall not replace plans created or approved by a PT. |
| BR-018 | Cross-tenant data access shall be denied even if a user knows the identifier of a record belonging to another tenant. |
| BR-019 | Member payments to gyms and gym payments to the SaaS provider shall have separate payees, receivables, permissions, and reports. |
| BR-020 | A paid membership registration or renewal, or online purchase or renewal of a PT package, shall grant or extend entitlements after payment confirmation and approval where required by gym policy. A counter order becomes payable after stock validation. Staff may issue its QR or record cash received. Payment and staff-recorded handover shall be tracked separately. |
| BR-021 | Membership and PT packages determine Customer entitlements. The SaaS subscription determines tenant access to the platform. SaaS delinquency changes tenant access. Customer membership expiration and data deletion follow their own deadlines under BR-009. |
| BR-022 | Integrated device data shall be authenticated and assigned to the tenant where the device is registered. Records held for review shall only be applied after verification by an authorized user. |
| BR-023 | Branches of the same gym shall share one tenant. Each Customer account shall belong to one tenant and use that tenant’s platform-unique prefix. |
| BR-024 | A Customer may confirm their own training session. Customer-requested changes to its time or cancellation require approval by the assigned PT. |
| BR-025 | Tenant names shall be unique platform-wide. Owner-assisted and self-service onboarding shall use the same name check. If a payment arrives after its reservation expires or conflicts with an existing tenant, the system shall flag it for reconciliation before creating or activating any account. |
| BR-026 | Both initial onboarding paths require verified payment before provisioning. An onboarding request or payment shall produce at most one tenant and one initial gym Administrator account. Repeated confirmations and invitation retries shall preserve the same tenant and account. |
| BR-027 | Access to a Customer-created meal pack by a PT requires an active assignment to that Customer in the same tenant. PT edits take effect upon saving with a note and preserve the Customer as the original author. Recorded food intake and calorie entries are outside the scope of meal pack editing. |

## 6. Proposed Status Models

The following status models are initial proposals and require Product Owner approval.

### 6.1. Membership Status

| Status | Description |
|---|---|
| Pending | Registration/payment confirmation is pending |
| Active | Membership is currently valid |
| Expiring Soon | Membership is approaching its expiration date based on a configured threshold |
| Expired | Membership validity has ended |
| Suspended | Membership/account access has been suspended by an authorized administrator |

### 6.2. Order Status

| Status | Description |
|---|---|
| Awaiting Payment | Staff have created the order and payment has yet to be confirmed |
| Awaiting Handover | Payment is verified and staff have yet to record handover |
| Completed | Payment and handover have been recorded |
| Cancelled | The unpaid order was cancelled after its payment outcome was resolved |
| Expired | The payment window closed and the order was confirmed unpaid |

### 6.3. Training Session Status

| Status | Description |
|---|---|
| Scheduled | Session has been scheduled |
| Confirmed | Session has been confirmed |
| Completed | Session has been completed |
| Cancelled | Session has been cancelled |
| No-show | One of the participants did not attend |

### 6.4. Payment, SaaS Subscription, and Invoice Statuses

| Entity | Statuses | Main Conditions |
|---|---|---|
| Payment Transaction | Pending, Succeeded, Failed, Cancelled | Success requires a verified electronic result under FR-PAY-003 or an authorized cash confirmation under FR-PAY-007. |
| SaaS Subscription | Pending Activation, Active, Past Due, Suspended, Cancelled | Verified payment and tenant provisioning start the initial term. Verified renewal extends or restores the existing subscription under FR-SAA-005 and FR-SAA-009. |
| SaaS Invoice | Draft, Issued, Overdue, Paid | An issued invoice becomes overdue when a balance remains past the due date. Verified transfers update the invoice balance and status. |

## 7. Data Requirements and Reporting

### 7.1. Main Data Domains

| Data Domain | Expected Data |
|---|---|
| Tenant | Gym ID, gym name, contact details, status |
| SaaS Onboarding Request | Proposed tenant name and reservation status, gym business details, initial Administrator email and phone, payment path and reference, onboarding status, resulting tenant and account, and invitation delivery status |
| Branch | Branch ID, owning tenant, branch name and status |
| User | User ID, authentication details, account status, role, tenant ID for gym-level accounts, and tenant-prefixed Customer account identifier |
| Role and Permission | Role, access permissions, action permissions |
| Membership Plan | Tenant, plan name, price, duration amount, duration unit (month or year), conditions, and availability for selection |
| Membership | Tenant, Customer, plan, start date, expiration date, status, and scheduled deletion date while expired |
| Membership Registration or Renewal | Tenant, Customer, transaction type, selected plan and captured terms, amount due, confirmation and approval statuses, related payment, and resulting validity period |
| PT Assignment | PT, Customer, effective date, assignment status |
| Training Session | PT, Customer, session time, exercises, status, and Customer reschedule or cancellation requests and PT decisions |
| PT Change Report | Tenant, reported PT, report content, and the reporting Customer’s identity hidden in the Administrator’s report view |
| Meal Plan | Customer, applicable dates, and meal pack |
| Meal Pack | Original author (Customer or PT), owning Customer for self-created packs, meals, selected food items, portion sizes, grams, protein, carbohydrates, fat, calories, and the PT editor and change note when a PT updates a Customer-created pack |
| Body Measurement | Weight, height, body fat, muscle mass, unit, timestamp, data source |
| Calorie Log | Calorie intake, calorie expenditure, recorded date, and data source |
| Product | Tenant, name, description, price, publication status, creator, branch-level stock, intended purpose, benefits, intended users, and usage considerations |
| Order | Tenant, branch, Customer when linked, staff creator, products, quantities, purchase prices, total, QR payment reference and expiry, stock hold, order status, and handover actor and timestamp |
| Paid Sales Receipt | Tenant, receipt number, order reference, item and price details, amount paid, payment method, verified payment reference, and payment time |
| Product Consultation | Tenant, product, Customer, requested channel, confirmed callback number when needed, and handling staff |
| Consultation Hours | Tenant, operating time zone, configured days and time windows, and authorized advisor availability |
| Attendance | Employee, check-in, check-out, device/source |
| Payroll | PT or Employee, period, manually entered salary, allowances and deductions, and Administrator-configured penalty categories and amounts |
| Chat | Sender, recipient, message content, timestamp |
| Notification | Recipient, event, channel, delivery status, and timestamp |
| AI Conversation | User, conversation content, timestamp, retention policy |
| Payment | Tenant, collection type, payable record, recipient, payment method and source, transaction reference, amount, currency, status, and reconciliation history. Cash payments also record the amount received, change due, collecting staff member, branch, and confirmation time |
| Device and Device Event | Tenant, device ID, model, firmware, connection status, user mapping, event ID, timestamp, and processing status |
| SaaS Plan and Subscription | Plan and version, tenant, annual price and currency, complimentary month, entitlements, subscription period, and status |
| SaaS Invoice | Invoice number, tenant, subscription or onboarding request, billing period, issue date, due date, amount, balance, currency, status, and related transactions |

### 7.2. Administrator Reports

| Report | Filters / Dimensions |
|---|---|
| Revenue Report | Month, quarter, year, branch, revenue type, payment method, and transaction status |
| Income and Expense Report | Reporting period, income category, expense category |
| Membership Report | Total members, active, expiring soon, expired |
| Staff Report | PT/Employee, employment status |
| Attendance Report | Employee, date, month, check-in/check-out time |
| Order Report | Order status, product, processing employee |
| Training Schedule Report | PT, Customer, date range |

### 7.3. Platform Administrator Reports

| Report | Filters / Dimensions |
|---|---|
| SaaS Subscriptions | Tenant, plan, billing period, status, renewal date |
| SaaS Invoices and Receivables | Tenant, invoice number, billing period, due date, status, balance |
| SaaS Collections and Reconciliation | Tenant, payment gateway, reporting period, collections, reconciliation discrepancies |

## 8. Non-Functional Requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-001 | Security | The system shall authenticate users before granting access to protected functionality. |
| NFR-002 | Authorization | The system shall enforce role-based access control (RBAC) and validate permissions on the server/API, not only by hiding UI elements. |
| NFR-003 | Tenant Isolation | Tenant data shall be isolated across all APIs and data queries. |
| NFR-004 | Data Privacy | Personal information and body measurement data shall be protected and accessible only to authorized users. |
| NFR-005 | Audit Logging | Record actor, scope, timestamp, and outcome for sensitive actions, including tenant administration, SaaS plans, invoices, reconciliation, integration configuration, membership changes, counter sales, measurements, attendance, and permissions. |
| NFR-006 | Performance | Common business pages should respond within 3 seconds under an agreed target workload. |
| NFR-007 | Availability | The uptime target shall be defined by the Product Owner/SaaS provider as part of the service-level agreement. |
| NFR-008 | Scalability | The architecture shall support growth in tenants, users, and data without compromising tenant isolation. |
| NFR-009 | Usability | The user interface shall be responsive and support desktop, tablet, and mobile browsers. |
| NFR-010 | Accessibility | Key interface elements should provide appropriate labels, contrast, and keyboard navigation. |
| NFR-011 | Backup and Recovery | Backup, retention, and recovery policies shall be defined and implemented. |
| NFR-012 | Integration | Payment gateways and devices shall support error monitoring, retries, duplicate prevention, and resynchronization or reconciliation after interruptions. |
| NFR-013 | Data Integrity | Orders, membership renewals, and financial transactions shall maintain data consistency. |
| NFR-014 | Localization | The system should support tenant-level time zone, date/time format, and currency configuration. |
| NFR-015 | AI Safety | The AI assistant shall restrict its advice to general fitness/wellness guidance and provide appropriate safety disclaimers. |
| NFR-016 | Payment Security | Sensitive payment details shall be entered in the payment provider’s interface or supported POS terminal. The platform shall store only references and information required for operations, and shall not store full card numbers or card security codes. |
| NFR-017 | Integration Security | Gateway and device credentials shall be protected and scoped to the relevant integration. The system shall authenticate event sources and verify the relevant tenant before processing. |

> Quantitative targets such as response time, uptime, concurrent users, RPO/RTO, and remaining retention details must be finalized during non-functional design.

## 9. Assumptions and Dependencies

| ID | Assumption / Dependency |
|---|---|
| ASM-001 | Each gym is an independent tenant. |
| ASM-002 | The Administrator is the highest-privilege business role within a tenant. |
| ASM-003 | PT and Employee have different permission profiles. |
| ASM-004 | Configured accounts and test environments are needed for member payment methods. The SaaS provider shall designate a receiving bank account and an integration that supplies authenticated VietQR payment webhooks. |
| ASM-005 | Protocol documentation, APIs or SDKs, connection permissions, and sample devices or test environments are required to validate each model/firmware in the compatibility catalog. |
| ASM-006 | Body measurement and calorie calculation formulas must be agreed with relevant business/domain experts. |
| ASM-007 | The AI assistant provides informational suggestions and does not replace medical or professional training advice. |
| ASM-008 | Data deletion and retention shall comply with the approved retention policy, privacy requirements, and applicable laws. |

## 10. Open Questions

This section records Product Owner and gym stakeholder decisions and tracks questions that still need clarification.

| ID | Question | Status | Decision or follow-up |
|---|---|---|---|
| OQ-001 | Can one Customer account hold memberships at multiple gyms simultaneously? | Answered | Each Customer account belongs to one tenant. Another tenant registering the same person creates a separate account using its own platform-unique prefix. |
| OQ-002 | Can one gym operate multiple branches? | Answered | A gym may operate multiple branches under one tenant. |
| OQ-003 | Who creates Customer accounts: the Administrator/Employee or the Customer through self-registration? | Answered | Both Administrators and Employees can create Customer accounts by entering the Customer’s information. |
| OQ-004 | Are gym membership and PT packages separate plans or one combined package? | Answered | A gym membership and PT service are separate. PT is a service offered to members and has separate entitlements. |
| OQ-005 | Can a Customer change PTs or have multiple assigned PTs? | Partially answered | A Customer requests a PT change by reporting their current PT to the gym Administrator. The Administrator sees the report anonymously. Whether a Customer may have multiple PTs and how reassignment is completed are open. |
| OQ-006 | Can Customers confirm, reschedule, or cancel training sessions? | Answered | Customers can confirm their sessions directly. Reschedule and cancellation requests require approval from the assigned PT. |
| OQ-007 | Must meal packs include portion sizes, grams, macronutrients (protein/carbohydrates/fat), and calories? | Answered | PTs search for and select foods, then enter portion size, weight in grams, protein, carbohydrates, fat, and calories in the form. The system uses the form inputs to generate the food’s nutrition information. |
| OQ-008 | Is calorie expenditure entered manually or synchronized from devices/apps? | Answered | Calorie expenditure supports both manual entry and synchronization. The supported devices or apps will be selected during integration design. |
| OQ-009 | Which models, firmware versions, and protocols should be prioritized in the launch compatibility catalog? | Partially answered | Prioritize access control devices, POS devices, and body composition analyzers. Specific models, firmware versions, and protocols are open. |
| OQ-010 | Can Employees enter measurements for all Customers or only assigned/requesting Customers? | Partially answered | Employees can enter Customer measurements. Confirm whether that permission covers all Customers or is limited to authorized or requesting Customers. FR-EMP-002 applies until that scope is confirmed. |
| OQ-011 | Can PTs or Employees process counter sales? | Answered | PTs and Employees may process counter sales when granted permission by the gym Administrator. |
| OQ-012 | When can a Customer pay for products? | Answered | At the gym counter, authorized staff issue a QR or confirm cash received for the order. Staff record handover after payment confirmation. The remote catalog supports browsing and consultation. This supersedes the earlier receipt-before-payment decision. |
| OQ-013 | Does the product catalog require inventory tracking? | Answered | Track stock and show current availability for the selected branch. Counter orders hold stock while payment is open. |
| OQ-014 | Is payroll calculated automatically from shifts/hours, or are payroll figures entered by the Administrator? | Answered | The Administrator enters payroll figures. Attendance and hours are available for review. |
| OQ-015 | Do penalties require categories, amounts, approval, and dispute workflows? | Partially answered | The Administrator configures penalty categories and amounts. Whether penalties require a separate approval or dispute process remains open. |
| OQ-016 | Can Administrators access employee chat history? | Answered | Gym Administrators may view their own conversations with staff. They have no access to other employee chat history. |
| OQ-017 | May the AI assistant use Customer profile/body measurement data to personalize suggestions? | Answered | The AI assistant may use a Customer’s own profile and body measurements to personalize general suggestions within authorized access. |
| OQ-018 | When a membership expires, should the account be restricted, archived, or deleted after a defined period? | Answered | Notify the Customer seven days before expiration. Apply access restrictions when the membership expires. Keep the expired account and associated Customer data in the database for one month, then permanently delete it if the membership remains expired, subject to ASM-008. |
| OQ-019 | Are notifications required through email, SMS, push notifications, or Zalo? | Answered | Send staff notifications by SMS or optional email. Automatically notify Customers in-app and through SMS or a linked Zalo account when available. |
| OQ-020 | What prices, billing cycles, usage limits, renewal terms, and grace periods apply to SaaS plans? | Partially answered | The first annual fee is prepaid at signup. This draft preserves the complimentary first month as one additional month before the 12 prepaid months. Annual price, usage limits, and grace periods remain open. |
| OQ-021 | Which gateways and payment methods will be used for each flow? Will SaaS billing use automatic charging when authorized? | Answered | Member-to-gym methods remain VNPay, MoMo, bank transfer, QR, and compatible POS. Initial SaaS payment uses direct bank transfer with owner verification and manual onboarding, or self-service registration and VietQR with webhook-driven onboarding. Renewals use either bank transfer path against an existing tenant invoice. The VietQR integration provider is to be selected. The order-specific QR channel for counter sales is also to be selected. |
| OQ-022 | What approval process applies to refunds and how should refunds affect membership or PT entitlements? | Answered | The platform offers no refunds for either member payments or SaaS fees. |

## 11. High-Level Acceptance Criteria

| ID | Acceptance Criteria |
|---|---|
| AC-001 | A user belonging to Tenant A cannot access data belonging to Tenant B. |
| AC-002 | An Administrator can create and manage PT, Employee, and Customer accounts within their tenant. |
| AC-003 | A Customer can view their membership plan and accurate expiration date. |
| AC-004 | A Customer with a valid PT entitlement can view training schedules and nutrition plans created by their assigned PT. |
| AC-005 | A Customer without a PT can still manage personal nutrition logs and calorie records. |
| AC-006 | A PT can create training schedules, meal plans, and body measurement records for assigned Customers. |
| AC-007 | A regular Employee cannot create training schedules or nutrition plans. |
| AC-008 | An Employee with counter sales permission can create an order, enter products and quantities, and display or print a payment slip with an order-specific QR in the same flow when stock is available. The order starts in Awaiting Payment, and staff can record handover only after verified payment. |
| AC-009 | Attendance records display the relevant employee and check-in/check-out timestamps. |
| AC-010 | An Administrator can view monthly, quarterly, and annual reports based on transactions with defined statuses. |
| AC-011 | The AI assistant clearly communicates that its suggestions are informational and do not replace professional advice. |
| AC-012 | Sensitive actions are recorded in the audit log. |
| AC-013 | Members can pay the correct gym for memberships and PT packages through supported channels. At the counter, a matching verified QR payment updates the relevant order, the tenant’s sales history and Administrator revenue, and the linked Customer’s purchase history before handover. Duplicate events do not duplicate stock deductions or revenue. |
| AC-014 | Pending, failed, cancelled, unverified, or mismatched results do not enter successful payment history, contribute to revenue, or activate entitlements. A matching authenticated success notification records the payment once, even if delivered repeatedly. Reconciliation discrepancies are visible to authorized users. |
| AC-015 | Models selected for acceptance automatically synchronize POS transactions, attendance records, and body measurements to the correct tenant and record. Reconnection does not duplicate recorded data. Unmatched results are queued for review and authorized users can use the manual fallback. |
| AC-016 | After confirming a direct bank transfer, the Platform Administrator can manually create one tenant and one initial gym Administrator account and send the activation link. No tenant is created for an unconfirmed transfer. |
| AC-017 | A gym Administrator can view, download, and pay the tenant’s annual invoices by direct transfer or VietQR. A verified payment changes the existing subscription once and is recorded as SaaS revenue. |
| AC-018 | Overdue invoices trigger reminders and the configured grace period or restrictions. The Administrator retains billing access. A verified renewal payment restores applicable access to the same tenant. Customer records continue to follow FR-MEM-007. |
| AC-019 | An Administrator cannot access another tenant’s invoices or devices. Platform Administrator permissions for subscriptions and collections do not automatically grant access to member records or body measurements. |
| AC-020 | Administrators and Employees can register Customers in their own tenant. If two tenants register the same person, each creates a separate Customer account with its own tenant prefix. A gym Administrator can manage more than one branch within the same tenant. |
| AC-021 | A Customer can confirm their session. A requested reschedule or cancellation takes effect only after the assigned PT approves it. A PT change report is visible to the gym Administrator with the reporting Customer’s identity hidden. |
| AC-022 | A PT can select foods through search, supply portion sizes, grams, protein, carbohydrates, fat, and calories, and see the resulting nutrition information. A Customer can record calorie expenditure manually or synchronize it from a supported source. |
| AC-023 | Administrators can manage product stock and grant counter sales permission to staff. Expired or cancelled unpaid orders release their stock holds after payment resolution. A late or unmatched payment is sent to reconciliation. |
| AC-024 | The Administrator can enter payroll figures and configure staff penalty categories and amounts. Attendance and hours do not generate the payroll figures. |
| AC-025 | A gym Administrator may read conversations they participate in. Other staff chat history is inaccessible through both the UI and the API. The AI assistant may use only the requesting Customer’s authorized profile and measurements for personalization. |
| AC-026 | Seven days before expiry, the Customer receives an in-app notice with SMS or linked Zalo delivery when available. Staff can receive SMS or optional email. At expiry the account is restricted. If it remains expired one month later, the account and associated Customer data are deleted under FR-MEM-007. Renewal before the deadline preserves the data. |
| AC-027 | The system provides no refund operation for member payments or SaaS fees. |
| AC-028 | A gym applicant can submit email, phone, business details, and a unique tenant name. After valid VietQR confirmation, the system creates one tenant and one Administrator and emails a single-use activation link. Duplicate confirmations create no additional records. The activated Administrator can create PT and Employee accounts. |
| AC-029 | Both onboarding paths reject a duplicate tenant name. An invalid, unmatched, or underpaid transaction does not provision access. An email delivery retry uses the existing tenant and Administrator. The first term includes one complimentary month followed by 12 prepaid months. |
| AC-030 | A Customer can create and schedule a personal meal pack. Their assigned PT can open it from the Customer's profile, change a meal or portion, and save with a note. The Customer receives an in-app notification and can open the updated pack and note. A PT without an active assignment to that Customer cannot view or edit the pack. |
| AC-031 | From outside the gym, Customers can view only their tenant’s published products, including branch availability, product purpose, benefits, intended users, and usage considerations. Browsing and consultation create no order. |
| AC-032 | The gym Administrator can configure consultation hours for their own tenant, and another tenant’s schedule remains independent. During configured consultation hours, Customers can start in-app chat when an authorized advisor is available or request a callback. During hours with no advisor available for chat, the callback option remains visible. Outside consultation hours, Customers see the next hours and a prompt to return. |
| AC-033 | A QR scan leaves the order awaiting payment until an authenticated successful result matches the order. The verified result issues one paid sales receipt, available to view or reprint, and updates history and revenue. Callback retries reuse the same receipt. |
| AC-034 | For a counter order of VND 180,000, authorized staff can confirm receipt of VND 200,000 and see VND 20,000 change due. The system issues one Cash receipt, deducts stock once, and records VND 180,000 in sales history and the Administrator’s cash revenue total. A repeat confirmation or a cash amount below the total does not create a second payment or mark an unpaid order as paid. |
| AC-035 | A gym Administrator can configure 1-month, 3-month, and multi-year plans with different prices. Staff see only the offered plans and configured terms in their own tenant. Later plan edits preserve the terms of completed registrations and renewals. |
| AC-036 | Authorized staff can create a new Customer or renew from an existing Customer profile, choose a configured plan, confirm sufficient cash received, and see the linked payment in the Customer’s history and the gym Administrator’s revenue report once. The report distinguishes registration and renewal cash receipts from product sales. A repeat confirmation neither duplicates revenue nor extends the membership twice. |
| AC-037 | If processing an authenticated payment notification fails transiently, the system can retry at least three times after the initial attempt with the same idempotency key. A successful attempt stops retries. A repeated delivery or a concurrent status confirmation results in one payment record and one set of applicable updates. Processing that still fails after the configured retry limit is visible in reconciliation. |

## 12. Document Control

| Version | Date | Author | Description |
|---|---|---|---|
| 1.0 | 2026-12-01 | Business Analysis | Initial SRS draft based on the supplied business requirements. |
| 1.1 | 2026-12-01 | Business Analysis | Added online payments, device integration, and SaaS subscription administration. |
| 1.2 | 2026-12-02 | Business Analysis | Recorded decisions on OQ-001–013 and updated the related requirements and acceptance criteria. |
| 1.3 | 2026-12-02 | Business Analysis | Recorded OQ-014–022 and reconciled payroll, chat, AI, notifications, retention, payment methods, and annual SaaS billing. |
| 1.4 | 2026-12-02 | Business Analysis | Documented owner-assisted bank-transfer onboarding and VietQR self-service onboarding and renewal. |
| 1.5 | 2026-12-02 | Business Analysis | Added Customer-created meal packs, assigned PT edits from the Customer profile, and change notifications. |
| 1.6 | 2026-12-04 | Business Analysis | Updated the product catalog, counter QR sales, and product consultations. |
| 1.7 | 2026-12-05 | Business Analysis | Clarified tenant-level consultation hours and verified counter payments in sales history and revenue. |
| 1.8 | 2026-12-05 | Business Analysis | Added printable counter QR payment slips and paid sales receipts after verified payment. |
| 1.9 | 2026-12-05 | Business Analysis | Added counter cash payments, change calculation, and cash reporting for reconciliation. |
| 1.10 | 2026-12-05 | Business Analysis | Specified tenant-configured membership terms, staff-assisted cash registration and renewal, and membership payment history and revenue. |
| 1.11 | 2026-12-06 | Business Analysis | Defined automatic payment webhook retries, stable idempotency keys, and reconciliation after retry exhaustion. |
