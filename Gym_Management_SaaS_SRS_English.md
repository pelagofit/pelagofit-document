# Software Requirements Specification (SRS)
# Gym Management SaaS Platform

**Document version:** 1.1  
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

- Platform administration and tenant lifecycle, including tenant provisioning, SaaS plans, subscriptions, invoices, and collection of gym service fees.
- User account and role management for Customers, PTs, Employees, Administrators, and Platform Administrators.
- Monthly and annual membership plans, pricing, and expiration tracking.
- PT-to-customer assignment and training calendar management.
- Nutrition plans, meal packs, and food groups.
- Customer body measurement and progress tracking.
- Daily calorie intake and expenditure logs.
- Automatic connection and synchronization for compatible POS/attendance devices and body composition analyzers, with a manual fallback for outages or unsupported devices.
- Product catalog and order approval workflow.
- Online payment gateway integration for memberships, separately sold PT packages, orders, and SaaS invoices, including payment confirmation, refunds, and reconciliation.
- Customer–PT and employee–administrator messaging.
- AI-assisted fitness and nutrition suggestions.
- Employee attendance, work calendar, and payroll visibility.
- Monthly, quarterly, and annual revenue reporting.

### 2.2. Out of Scope / Subject to Confirmation

- Multi-branch management within one gym tenant.
- Wearable device synchronization.
- Advanced inventory, procurement, supplier, and stocktaking management.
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
| Employee | A regular gym employee without PT responsibilities | Can perform authorized operational tasks; cannot create training schedules or nutrition plans |
| Administrator | Gym owner or authorized tenant administrator | Manages tenant operations, devices, and transactions and pays the gym’s SaaS subscription fees |
| Platform Administrator | Software owner or person authorized by the SaaS provider | Administers the platform, tenants, SaaS plans and invoices, collects subscription fees, and monitors payment status |

**Role distinction:** PT and Employee must be treated as separate permission profiles. They may share common employee capabilities, but their access to customer training and nutrition workflows differs.

### 3.2. Tenant Model

- Each gym shall have an isolated tenant/workspace.
- Each Customer, PT, Employee, and Administrator shall be associated with a tenant.
- Gym-level roles may access only their authorized tenant. The Platform Administrator has separate platform-level permissions for tenant management, subscriptions, and fee collection. Operational data such as member records, body measurements, training schedules, and member transactions remains subject to tenant-level authorization.
- All business records shall be associated with the relevant tenant.
- Whether one user account may belong to multiple gyms is subject to confirmation. The initial assumption is one tenant association per user account at a time.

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
| FR-CUS-006 | <span id="fr-cus-006" class="code-line" data-line="115">View Nutrition Calendar</span> | The Customer shall be able to view PT-created meal plans assigned by day, week, or month. | Must |
| FR-CUS-007 | <span id="fr-cus-007" class="code-line" data-line="116">View Body Measurements</span> | The Customer shall be able to view weight, height, body fat, muscle mass, and other supported measurements. | Must |
| FR-CUS-008 | <span id="fr-cus-008" class="code-line" data-line="117">View Progress Charts</span> | The system shall present measurement trends and numerical summaries over time, including monthly summaries. | Must |
| FR-CUS-009 | <span id="fr-cus-009" class="code-line" data-line="118">View Calorie Information</span> | The Customer shall be able to view recorded daily and monthly calorie intake and expenditure. | Must |
| FR-CUS-010 | <span id="fr-cus-010" class="code-line" data-line="119">Create Personal Nutrition Log</span> | A Customer without a PT package shall be able to create and manage a personal food/nutrition log. | Must |
| FR-CUS-011 | <span id="fr-cus-011" class="code-line" data-line="120">Record Daily Calories</span> | A Customer without a PT package shall be able to manually record daily calorie intake and expenditure. | Must |
| FR-CUS-012 | <span id="fr-cus-012" class="code-line" data-line="121">Enter Body Measurements</span> | The Customer shall be able to enter measurements manually or receive results automatically from a compatible device when they are matched to the correct profile. | Must |
| FR-CUS-013 | <span id="fr-cus-013" class="code-line" data-line="122">Browse Gym Products</span> | The Customer shall be able to browse products offered by their gym. | Must |
| FR-CUS-014 | <span id="fr-cus-014" class="code-line" data-line="123">Place Product Orders</span> | The Customer shall be able to select products, specify quantities, and submit an order. | Must |
| FR-CUS-015 | <span id="fr-cus-015" class="code-line" data-line="124">Track Order Status</span> | The Customer shall be able to view current and historical order statuses. | Must |
| FR-CUS-016 | <span id="fr-cus-016" class="code-line" data-line="125">View Transaction History</span> | The Customer shall be able to view approved/confirmed orders and their payment status, including their own refunds. | Must |
| FR-CUS-017 | <span id="fr-cus-017" class="code-line" data-line="126">Chat with Assigned PT</span> | The Customer shall be able to exchange messages with their assigned PT, subject to gym policy. | Should |
| FR-CUS-018 | <span id="fr-cus-018" class="code-line" data-line="127">Chat with AI Assistant</span> | The Customer shall be able to ask the AI assistant for general nutrition and workout suggestions, particularly when not subscribed to a PT service. | Should |
| FR-CUS-019 | <span id="fr-cus-019" class="code-line" data-line="128">View Account and Membership Status</span> | The Customer shall be notified when their membership is approaching expiration, has expired, or their account access is restricted. | Must |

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
| FR-PT-007 | <span id="fr-pt-007" class="code-line" data-line="147">Create Meal Packs</span> | The PT shall be able to create reusable meal packs containing food items, portions, and nutritional information. | Must |
| FR-PT-008 | <span id="fr-pt-008" class="code-line" data-line="148">Apply Meal Packs</span> | The PT shall be able to apply a meal pack to a specific day, week, or month. | Must |
| FR-PT-009 | <span id="fr-pt-009" class="code-line" data-line="149">Manage Nutrition Calendar</span> | The PT shall be able to view and update customer meal plans through a calendar interface. | Must |
| FR-PT-010 | <span id="fr-pt-010" class="code-line" data-line="150">Record Body Measurements</span> | The PT shall be able to record weight, height, body fat, muscle mass, and other supported measurements. | Must |
| FR-PT-011 | <span id="fr-pt-011" class="code-line" data-line="151">Calculate Derived Metrics</span> | The system should calculate derived metrics when sufficient input data and approved formulas are available. | Should |
| FR-PT-012 | <span id="fr-pt-012" class="code-line" data-line="152">Monitor Customer Progress</span> | The PT shall be able to view customer measurement trends and progress charts. | Must |
| FR-PT-013 | <span id="fr-pt-013" class="code-line" data-line="153">Chat with Customers</span> | The PT shall be able to exchange messages with assigned customers. | Should |
| FR-PT-014 | <span id="fr-pt-014" class="code-line" data-line="154">Record Attendance</span> | PTs shall be able to check in and out through a compatible device. If device data is unavailable, authorized users shall be able to record attendance under FR-DEV-005. | Must |
| FR-PT-015 | <span id="fr-pt-015" class="code-line" data-line="155">View Work Calendar</span> | The PT shall be able to view workdays and check-in/check-out records in a calendar. | Must |
| FR-PT-016 | <span id="fr-pt-016" class="code-line" data-line="156">View Salary and Penalties</span> | The PT should be able to view monthly salary, deductions, penalties, and related payroll information. | Should |
| FR-PT-017 | <span id="fr-pt-017" class="code-line" data-line="157">Browse Gym Products</span> | The PT shall be able to view products offered by the gym. | Must |
| FR-PT-018 | <span id="fr-pt-018" class="code-line" data-line="158">Publish Products</span> | The PT may create or publish products if the Administrator grants the required permission. | Should |
| FR-PT-019 | <span id="fr-pt-019" class="code-line" data-line="159">Approve Orders</span> | The PT may approve orders if the Administrator grants the required permission. | Should |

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
| FR-EMP-012 | <span id="fr-emp-012" class="code-line" data-line="176">Approve Orders</span> | The Employee may approve orders if the Administrator grants the required permission. | Should |

### 4.4. Administrator Requirements

| ID | Feature | Requirement Description | Priority |
|---|---|---|---|
| FR-ADM-001 | <span id="fr-adm-001" class="code-line" data-line="182">Manage PT Accounts</span> | The Administrator shall be able to create, view, update, deactivate, and manage PT accounts. | Must |
| FR-ADM-002 | <span id="fr-adm-002" class="code-line" data-line="183">Manage Employee Accounts</span> | The Administrator shall be able to create, view, update, deactivate, and manage Employee accounts. | Must |
| FR-ADM-003 | <span id="fr-adm-003" class="code-line" data-line="184">Manage Customers</span> | The Administrator shall be able to view and manage all Customers within the tenant. | Must |
| FR-ADM-004 | <span id="fr-adm-004" class="code-line" data-line="185">Manage Membership Plans</span> | The Administrator shall be able to create and configure monthly, annual, or other membership plans. | Must |
| FR-ADM-005 | <span id="fr-adm-005" class="code-line" data-line="186">Configure Membership Pricing</span> | The Administrator shall be able to define plan prices, durations, and conditions. | Must |
| FR-ADM-006 | <span id="fr-adm-006" class="code-line" data-line="187">Activate Memberships</span> | The Administrator or authorized staff shall perform registration approval according to gym policy. Online payment shall be confirmed under FR-PAY-003. | Must |
| FR-ADM-007 | <span id="fr-adm-007" class="code-line" data-line="188">Process Membership Renewals</span> | The Administrator shall be able to record or process membership renewals. | Must |
| FR-ADM-008 | <span id="fr-adm-008" class="code-line" data-line="189">Manage Expired Memberships</span> | The system shall update membership status upon expiration and apply the configured account restriction policy. | Must |
| FR-ADM-009 | <span id="fr-adm-009" class="code-line" data-line="190">View All PT Schedules</span> | The Administrator shall be able to view training schedules for all PTs and Customers within the tenant. | Must |
| FR-ADM-010 | <span id="fr-adm-010" class="code-line" data-line="191">View Attendance Records</span> | The Administrator shall be able to view employee work schedules and check-in/check-out records. | Must |
| FR-ADM-011 | <span id="fr-adm-011" class="code-line" data-line="192">View Membership History</span> | The Administrator shall be able to view Customer registration, renewal, and expiration history. | Must |
| FR-ADM-012 | <span id="fr-adm-012" class="code-line" data-line="193">Manage Products</span> | The Administrator shall be able to create, update, publish, unpublish, and discontinue products. | Must |
| FR-ADM-013 | <span id="fr-adm-013" class="code-line" data-line="194">Manage Orders</span> | The Administrator shall be able to review, approve, or reject customer orders. | Must |
| FR-ADM-014 | <span id="fr-adm-014" class="code-line" data-line="195">View Transaction History</span> | The Administrator shall be able to view transaction records and order processing statuses. | Must |
| FR-ADM-015 | <span id="fr-adm-015" class="code-line" data-line="196">View Revenue Reports</span> | The Administrator shall be able to view revenue reports by month, quarter, and year. | Must |
| FR-ADM-016 | <span id="fr-adm-016" class="code-line" data-line="197">View Income and Expense Reports</span> | The system should aggregate income and expense records for operational financial reporting. | Should |
| FR-ADM-017 | <span id="fr-adm-017" class="code-line" data-line="198">View Dashboard Charts</span> | The system shall provide charts for revenue, expenses, and selected operational metrics. | Must |
| FR-ADM-018 | <span id="fr-adm-018" class="code-line" data-line="199">Message Staff</span> | The Administrator shall be able to exchange messages with PTs and Employees. | Should |
| FR-ADM-019 | <span id="fr-adm-019" class="code-line" data-line="200">Review Staff Performance</span> | The Administrator shall be able to record staff reviews, feedback, and performance-related comments. | Should |
| FR-ADM-020 | <span id="fr-adm-020" class="code-line" data-line="201">Manage Staff Permissions</span> | The Administrator should be able to grant or revoke additional staff permissions within system policy. | Should |

### 4.5. Membership and Account Lifecycle

| ID | Feature | Requirement Description | Priority |
|---|---|---|---|
| FR-MEM-001 | <span id="fr-mem-001" class="code-line" data-line="207">Create Membership Profile</span> | A Customer profile shall be created when the gym registers the Customer as a member. | Must |
| FR-MEM-002 | <span id="fr-mem-002" class="code-line" data-line="208">Assign Membership Plan</span> | The Customer shall be assigned a membership plan configured by the Administrator, including price and duration. | Must |
| FR-MEM-003 | <span id="fr-mem-003" class="code-line" data-line="209">Track Membership Period</span> | The system shall store membership start date, expiration date, and status. | Must |
| FR-MEM-004 | <span id="fr-mem-004" class="code-line" data-line="210">Expiration Notifications</span> | The system should notify Customers a configurable number of days before expiration. | Should |
| FR-MEM-005 | <span id="fr-mem-005" class="code-line" data-line="211">Restrict Expired Accounts</span> | Upon membership expiration, the system shall change the account/membership status and apply the configured access restrictions. | Must |
| FR-MEM-006 | <span id="fr-mem-006" class="code-line" data-line="212">Renew Membership</span> | When a membership is renewed, the system shall update its validity period and preserve renewal history. | Must |
| FR-MEM-007 | <span id="fr-mem-007" class="code-line" data-line="213">Archive Customer Records</span> | Expired Customer records shall be retained according to the approved data-retention policy; permanent deletion shall not occur automatically by default. | Must |

### 4.6. Product and Order Management

| ID | Feature | Requirement Description | Priority |
|---|---|---|---|
| FR-ORD-001 | <span id="fr-ord-001" class="code-line" data-line="219">Product Catalog</span> | The system shall display products currently offered by the gym. | Must |
| FR-ORD-002 | <span id="fr-ord-002" class="code-line" data-line="220">Track Product Publisher</span> | The system should record the user who created or published each product. | Should |
| FR-ORD-003 | <span id="fr-ord-003" class="code-line" data-line="221">Create Order</span> | The Customer shall be able to create an order containing one or more products. | Must |
| FR-ORD-004 | <span id="fr-ord-004" class="code-line" data-line="222">Pending Approval Status</span> | A newly submitted order shall have the status Pending Approval. | Must |
| FR-ORD-005 | <span id="fr-ord-005" class="code-line" data-line="223">Approve Order</span> | The Administrator or an authorized PT/Employee shall be able to approve an order. | Must |
| FR-ORD-006 | <span id="fr-ord-006" class="code-line" data-line="224">Reject Order</span> | An authorized user should be able to reject an order and record the rejection reason. | Should |
| FR-ORD-007 | <span id="fr-ord-007" class="code-line" data-line="225">Order Status History</span> | The system shall maintain order status history, including the user and timestamp of each approval/rejection action. | Must |
| FR-ORD-008 | <span id="fr-ord-008" class="code-line" data-line="226">Transaction History</span> | The history shall display approved/confirmed orders along with their payment status. | Must |

### 4.7. Communication and AI Assistant

| ID | Feature | Requirement Description | Priority |
|---|---|---|---|
| FR-COM-001 | <span id="fr-com-001" class="code-line" data-line="232">Customer–PT Messaging</span> | The system should support direct messaging between a Customer and their assigned PT. | Should |
| FR-COM-002 | <span id="fr-com-002" class="code-line" data-line="233">Employee–Administrator Messaging</span> | The system should support messaging between Employees/PTs and the Administrator. | Should |
| FR-COM-003 | <span id="fr-com-003" class="code-line" data-line="234">Conversation History</span> | Users should be able to access conversation history they are authorized to view. | Should |
| FR-AI-001 | <span id="fr-ai-001" class="code-line" data-line="235">AI Chat</span> | The Customer should be able to submit questions and receive responses from an AI assistant. | Should |
| FR-AI-002 | <span id="fr-ai-002" class="code-line" data-line="236">Nutrition Suggestions</span> | The AI assistant should provide general meal and nutrition suggestions based on information supplied by the user. | Should |
| FR-AI-003 | <span id="fr-ai-003" class="code-line" data-line="237">Workout Suggestions</span> | The AI assistant should provide general workout suggestions for Customers who do not use a PT service. | Should |
| FR-AI-004 | <span id="fr-ai-004" class="code-line" data-line="238">AI Safety Boundaries</span> | The AI assistant shall not diagnose medical conditions or replace professional medical advice. Appropriate disclaimers shall be displayed. | Must |
| FR-AI-005 | <span id="fr-ai-005" class="code-line" data-line="239">Distinguish AI and PT Plans</span> | AI-generated suggestions shall not be treated as PT-approved plans unless explicitly reviewed and approved by a PT. | Must |

### 4.8. Online Payments and Gateway Integration

| ID | Feature | Requirement Description | Priority |
|---|---|---|---|
| FR-PAY-001 | <span id="fr-pay-001" class="code-line" data-line="245">Member Payments</span> | Customers shall be able to pay online for new or renewed memberships, separately sold PT packages, and approved orders. Payments shall be credited to the relevant gym. | Must |
| FR-PAY-002 | <span id="fr-pay-002" class="code-line" data-line="246">SaaS Fee Payments</span> | The Administrator shall be able to pay their tenant’s SaaS invoices online. Payments shall be credited to the platform provider. | Must |
| FR-PAY-003 | <span id="fr-pay-003" class="code-line" data-line="247">Gateway Confirmation</span> | The system shall create a payment against the correct receivable, amount, and currency. It shall confirm success only from an authenticated server notification or a direct gateway status query after matching the merchant account, transaction reference, amount, and currency. | Must |
| FR-PAY-004 | <span id="fr-pay-004" class="code-line" data-line="248">Retries and Duplicate Prevention</span> | The system shall show pending, failed, or cancelled payment states. If the outcome is unknown, it shall reconcile the previous attempt before allowing a new attempt. Duplicate or out-of-order events shall not repeat collection records, renewals, entitlement activation, or refunds. | Must |
| FR-PAY-005 | <span id="fr-pay-005" class="code-line" data-line="249">Refunds</span> | The Administrator and Platform Administrator shall be able to request full or partial refunds within their respective collection scopes. The system shall record the reason, actor, amount, and gateway-confirmed outcome. Total refunds shall not exceed the amount collected. | Must |
| FR-PAY-006 | <span id="fr-pay-006" class="code-line" data-line="250">Reconciliation</span> | The system shall reconcile payments and refunds with gateway records. The Administrator shall view tenant transactions, and the Platform Administrator shall view SaaS invoice transactions. Authorized users shall be able to review and resolve discrepancies within their assigned scope. | Must |

### 4.9. Automatic Device Connectivity

| ID | Feature | Requirement Description | Priority |
|---|---|---|---|
| FR-DEV-001 | <span id="fr-dev-001" class="code-line" data-line="256">Compatibility Catalog</span> | The system shall support automatic integration for POS units, attendance terminals, and body composition analyzers in a tested catalog. The catalog shall identify brands, models, firmware, protocols, and supported data. The catalog shall be extensible through connectors for device protocols or APIs/SDKs. | Must |
| FR-DEV-002 | <span id="fr-dev-002" class="code-line" data-line="257">Device Enrollment and Connection</span> | The Administrator shall be able to enroll, test, monitor, and disconnect tenant devices. Once configured, devices shall send or synchronize data automatically through the supported integration method. | Must |
| FR-DEV-003 | <span id="fr-dev-003" class="code-line" data-line="258">Attendance Synchronization</span> | The system shall map device/user identifiers to PTs or Employees and record check-in/check-out, timestamp, and event source. Unmapped or malformed records shall be held for review. | Must |
| FR-DEV-004 | <span id="fr-dev-004" class="code-line" data-line="259">Body Measurement Synchronization</span> | The system shall match results to the correct Customer in the tenant, validate fields and units, and record measurement time and source. Unmatched results shall be held for review by an authorized user. | Must |
| FR-DEV-005 | <span id="fr-dev-005" class="code-line" data-line="260">Recovery and Manual Fallback</span> | The system shall show errors and last synchronization time, resume synchronization when connectivity returns, and skip events already recorded. During outages or for devices outside the compatibility catalog, authorized users shall be able to enter data manually, retain its source, and avoid duplicate records when device data arrives later. | Must |
| FR-DEV-006 | <span id="fr-dev-006" class="code-line" data-line="261">POS Transaction Synchronization</span> | For POS devices that expose sales transactions, the system shall automatically receive the transaction reference, amount, currency, and timestamp, link the transaction to an order when its reference is found within the tenant, and queue discrepancies for reconciliation. A transaction reported by both the POS and gateway shall count toward revenue only once. | Must |

### 4.10. Platform Administrator and SaaS Subscription Management

| ID | Feature | Requirement Description | Priority |
|---|---|---|---|
| FR-SAA-001 | <span id="fr-saa-001" class="code-line" data-line="267">Tenant Administration</span> | The Platform Administrator shall be able to provision tenants, invite or designate the initial Administrator, update tenant details, and manage tenant access status. | Must |
| FR-SAA-002 | <span id="fr-saa-002" class="code-line" data-line="268">Plans and Subscriptions</span> | The Platform Administrator shall be able to create, update, or retire SaaS plans, configure price, currency, billing cycle, entitlements, and limits, and assign or change each tenant’s plan. Changes shall have an effective date and be recorded in history. | Must |
| FR-SAA-003 | <span id="fr-saa-003" class="code-line" data-line="269">Invoice Generation and Issuance</span> | The system shall generate first-period and renewal invoices according to the subscription configuration, with at most one invoice per subscription billing period. Each invoice shall include its reference, tenant, billing period, plan, amount, currency, and due date. The Platform Administrator shall be able to view, issue, and track invoices. | Must |
| FR-SAA-004 | <span id="fr-saa-004" class="code-line" data-line="270">View and Pay Invoices</span> | The Administrator shall be able to view and download their tenant’s invoices, check billing periods and due dates, review history, and pay under FR-PAY-002. The system shall apply the confirmed outcome to the invoice and subscription entitlements exactly once. | Must |
| FR-SAA-005 | <span id="fr-saa-005" class="code-line" data-line="271">Overdue Billing and Restoration</span> | The system shall send payment reminders, flag overdue invoices, and apply grace periods or restrictions according to policy. Administrators of tenants restricted for overdue payments shall retain access to the billing page. Once outstanding amounts are confirmed paid, access shall be restored according to policy. Tenant data shall be kept according to the retention policy. | Must |
| FR-SAA-006 | <span id="fr-saa-006" class="code-line" data-line="272">Collection Tracking</span> | The Platform Administrator shall be able to view and filter subscriptions, invoices, collections, refunds, and outstanding balances by tenant, billing period, and status. | Must |

## 5. Business Rules

| ID | Business Rule |
|---|---|
| BR-001 | Each gym shall operate within a separate tenant, and tenant data shall be isolated. |
| BR-002 | A Customer shall only access their own records within their tenant. |
| BR-003 | A PT shall manage training schedules, nutrition plans, and customer measurements only for assigned Customers unless additional permissions are granted. |
| BR-004 | A regular Employee shall not be permitted to create training schedules or nutrition plans. |
| BR-005 | A Customer shall only access PT-managed training schedules when they have a valid PT entitlement and an applicable PT assignment. |
| BR-006 | A Customer without a PT shall retain access to personal nutrition logs and calorie tracking. |
| BR-007 | Membership prices and validity periods shall be configured by the Administrator. |
| BR-008 | Customer account activation shall follow the gym's membership registration process. |
| BR-009 | When a membership expires, the system shall apply an expired/restricted status. Permanent deletion shall not be the default automated action. |
| BR-010 | Important changes to memberships, orders, body measurements, attendance, and permissions shall record the actor and timestamp. |
| BR-011 | Newly submitted orders shall have the Pending Approval status until reviewed. |
| BR-012 | Only authorized users shall be able to approve or reject orders. |
| BR-013 | Body measurement records shall store the data source (PT, Employee, Customer, or device), measurement time, and unit. |
| BR-014 | Monthly progress metrics shall be calculated using explicitly defined measurement reference points. The system shall not infer missing values. |
| BR-015 | Gym revenue reports shall use confirmed successful payments and show refunds and pending or cancelled order statuses separately. |
| BR-016 | PT/Employee product publishing and order approval permissions shall depend on permissions granted by the Administrator. |
| BR-017 | AI-generated suggestions shall not replace plans created or approved by a PT. |
| BR-018 | Cross-tenant data access shall be denied even if a user knows the identifier of a record belonging to another tenant. |
| BR-019 | Member payments to gyms and gym payments to the SaaS provider shall have separate payees, receivables, permissions, and reports. |
| BR-020 | An online purchase or renewal of a membership or PT package shall grant or extend entitlements after payment confirmation and registration approval where required by gym policy. Orders must be approved before collection. Order approval and payment statuses shall be tracked separately. |
| BR-021 | Membership and PT packages determine Customer entitlements. The SaaS subscription determines tenant access to the platform. SaaS delinquency is handled at tenant level while preserving recorded member profiles and membership terms. |
| BR-022 | Integrated device data shall be authenticated and assigned to the tenant where the device is registered. Records held for review shall only be applied after verification by an authorized user. |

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
| Archived | The record is retained but is no longer operationally active |

### 6.2. Order Status

| Status | Description |
|---|---|
| Pending Approval | Waiting for review by an authorized user |
| Approved | Order has been approved |
| Rejected | Order has been rejected |
| Processing | Order is being processed |
| Completed | Order has been completed |
| Cancelled | Order has been cancelled |
| Refunded | The full order payment has been refunded |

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
| Payment Transaction | Pending, Succeeded, Failed, Cancelled, Partially Refunded, Refunded | Success and refunds are confirmed by the payment gateway. Refund status reflects the confirmed amount refunded. |
| SaaS Subscription | Pending Activation, Active, Past Due, Suspended, Cancelled | Overdue subscriptions follow the applicable grace period and access restrictions. Access is restored under FR-SAA-005. |
| SaaS Invoice | Draft, Issued, Overdue, Paid | Issued invoices become overdue when a balance remains after the payment deadline. The system records refunds and updates the invoice balance and status according to billing policy. |

## 7. Data Requirements and Reporting

### 7.1. Main Data Domains

| Data Domain | Expected Data |
|---|---|
| Tenant | Gym ID, gym name, contact details, status |
| User | User ID, authentication details, account status, role, and tenant ID for gym-level accounts |
| Role and Permission | Role, access permissions, action permissions |
| Membership Plan | Plan name, price, billing cycle, duration, conditions |
| Membership | Customer, plan, start date, expiration date, status |
| PT Assignment | PT, Customer, effective date, assignment status |
| Training Session | PT, Customer, session time, exercises, status |
| Meal Plan | PT, Customer, applicable dates, meal pack, food items |
| Body Measurement | Weight, height, body fat, muscle mass, unit, timestamp, data source |
| Calorie Log | Calorie intake, calorie expenditure, recorded date |
| Product | Name, description, price, status, creator |
| Order | Customer, products, quantities, total amount, status |
| Attendance | Employee, check-in, check-out, device/source |
| Payroll | Employee, payroll period, base salary, allowances, deductions, penalties |
| Chat | Sender, recipient, message content, timestamp |
| AI Conversation | User, conversation content, timestamp, retention policy |
| Payment and Refund | Tenant, collection type, payable record, merchant account, gateway, transaction reference, amount, currency, status, and reconciliation history |
| Device and Device Event | Tenant, device ID, model, firmware, connection status, user mapping, event ID, timestamp, and processing status |
| SaaS Plan and Subscription | Plan and version, tenant, price, currency, billing cycle, entitlements, effective period, and status |
| SaaS Invoice | Invoice number, tenant, subscription, billing period, issue date, due date, amount, balance, currency, status, and related transactions |

### 7.2. Administrator Reports

| Report | Filters / Dimensions |
|---|---|
| Revenue Report | Month, quarter, year, revenue type, transaction status |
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
| SaaS Collections and Reconciliation | Tenant, payment gateway, reporting period, collections, refunds, reconciliation discrepancies |

## 8. Non-Functional Requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-001 | Security | The system shall authenticate users before granting access to protected functionality. |
| NFR-002 | Authorization | The system shall enforce role-based access control (RBAC) and validate permissions on the server/API, not only by hiding UI elements. |
| NFR-003 | Tenant Isolation | Tenant data shall be isolated across all APIs and data queries. |
| NFR-004 | Data Privacy | Personal information and body measurement data shall be protected and accessible only to authorized users. |
| NFR-005 | Audit Logging | Record actor, scope, timestamp, and outcome for sensitive actions, including tenant administration, SaaS plans, invoices, reconciliation, refunds, integration configuration, membership changes, order approvals, measurements, attendance, and permissions. |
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
| NFR-016 | Payment Security | Sensitive payment details shall be entered using a gateway-provided interface. The platform shall store only references and information required for operations, and shall not store full card numbers or card security codes. |
| NFR-017 | Integration Security | Gateway and device credentials shall be protected and scoped to the relevant integration. The system shall authenticate event sources and verify the relevant tenant before processing. |

> Quantitative targets such as response time, uptime, concurrent users, RPO/RTO, and retention periods must be finalized during non-functional design.

## 9. Assumptions and Dependencies

| ID | Assumption / Dependency |
|---|---|
| ASM-001 | Each gym is an independent tenant. |
| ASM-002 | The Administrator is the highest-privilege business role within a tenant. |
| ASM-003 | PT and Employee have different permission profiles. |
| ASM-004 | Merchant accounts, integration credentials, and a test environment for the selected payment gateway are required for both payment flows. |
| ASM-005 | Protocol documentation, APIs or SDKs, connection permissions, and sample devices or test environments are required to validate each model/firmware in the compatibility catalog. |
| ASM-006 | Body measurement and calorie calculation formulas must be agreed with relevant business/domain experts. |
| ASM-007 | The AI assistant provides informational suggestions and does not replace medical or professional training advice. |
| ASM-008 | Data deletion and retention shall comply with the approved retention policy, privacy requirements, and applicable laws. |

## 10. Open Questions

The following questions require Product Owner or gym stakeholder clarification before the SRS and detailed design can be finalized.

| ID | Question | Reason for Clarification |
|---|---|---|
| OQ-001 | Can one Customer account hold memberships at multiple gyms simultaneously? | Affects account identity and tenant membership design. |
| OQ-002 | Can one gym operate multiple branches? | Affects tenant structure, permissions, and reporting. |
| OQ-003 | Who creates Customer accounts: the Administrator/Employee or the Customer through self-registration? | Defines onboarding and account verification workflows. |
| OQ-004 | Are gym membership and PT packages separate plans or one combined package? | Affects entitlements, renewal, and billing. |
| OQ-005 | Can a Customer change PTs or have multiple assigned PTs? | Affects assignment and data access rules. |
| OQ-006 | Can Customers confirm, reschedule, or cancel training sessions? | Defines training calendar workflows and statuses. |
| OQ-007 | Must meal packs include portion sizes, grams, macronutrients (protein/carbohydrates/fat), and calories? | Defines nutrition data structure. |
| OQ-008 | Is calorie expenditure entered manually or synchronized from devices/apps? | Determines integration and calculation requirements. |
| OQ-009 | Which models, firmware versions, and protocols should be prioritized in the launch compatibility catalog? | Defines the device catalog for acceptance testing. |
| OQ-010 | Can Employees enter measurements for all Customers or only assigned/requesting Customers? | Defines access to sensitive customer data. |
| OQ-011 | Can PTs/Employees approve orders, or is approval restricted to Administrators? | Finalizes the permission matrix. |
| OQ-012 | When should payment become available for approved orders, immediately after approval or upon collection/delivery? | Defines payment availability and order fulfillment timing. |
| OQ-013 | Does the system need inventory and stock quantity management, or only a product catalog? | Defines commerce scope. |
| OQ-014 | Is payroll calculated automatically from shifts/hours, or are payroll figures entered by the Administrator? | Defines payroll scope. |
| OQ-015 | Do penalties require categories, amounts, approval, and dispute workflows? | Defines payroll and employee management workflows. |
| OQ-016 | Can Administrators access employee chat history? | Affects privacy and monitoring policies. |
| OQ-017 | May the AI assistant use Customer profile/body measurement data to personalize suggestions? | Affects consent, privacy, and data protection. |
| OQ-018 | When a membership expires, should the account be restricted, archived, or deleted after a defined period? | Prevents unintended data loss and defines retention policy. |
| OQ-019 | Are notifications required through email, SMS, push notifications, or Zalo? | Determines notification channels and integrations. |
| OQ-020 | What prices, billing cycles, usage limits, renewal terms, and grace periods apply to SaaS plans? | Finalizes commercial settings and overdue policy. |
| OQ-021 | Which gateways and payment methods will be used for each flow? Will SaaS billing use automatic charging when authorized? | Finalizes merchant accounts, integration configuration, and collection workflows. |
| OQ-022 | What approval process applies to refunds and how should refunds affect membership or PT entitlements? | Defines permissions and post-refund changes. |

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
| AC-008 | A newly submitted order has the Pending Approval status, and only authorized users can approve it. |
| AC-009 | Attendance records display the relevant employee and check-in/check-out timestamps. |
| AC-010 | An Administrator can view monthly, quarterly, and annual reports based on transactions with defined statuses. |
| AC-011 | The AI assistant clearly communicates that its suggestions are informational and do not replace professional advice. |
| AC-012 | Sensitive actions are recorded in the audit log. |
| AC-013 | Members can pay online through the gateway for memberships, separately sold PT packages, or approved orders. Payments are credited to the correct gym, and entitlements change only when BR-020 is satisfied. |
| AC-014 | Failed payments or payments with unknown outcomes do not activate entitlements. Duplicate notifications or mismatched amounts do not create incorrect collections or renewals. Confirmed refunds and reconciliation discrepancies are visible to authorized users. |
| AC-015 | Models selected for acceptance automatically synchronize POS transactions, attendance records, and body measurements to the correct tenant and record. Reconnection does not duplicate recorded data. Unmatched results are queued for review and authorized users can use the manual fallback. |
| AC-016 | The software provider’s Platform Administrator can provision a tenant, assign an Administrator, configure and assign a SaaS plan, issue first-period and renewal invoices, and track tenant collections and outstanding balances. |
| AC-017 | The Administrator can view, download, and pay invoices for their own tenant. The system credits the SaaS provider, updates the invoice and subscription entitlements once, and excludes the payment from the gym’s member revenue. |
| AC-018 | Unpaid overdue invoices trigger reminders and the applicable tenant grace period or restrictions. The Administrator retains access to the billing page. Confirmed payment of the outstanding amount restores applicable access and preserves member records. |
| AC-019 | An Administrator cannot access another tenant’s invoices or devices. Platform Administrator permissions for subscriptions and collections do not automatically grant access to member records or body measurements. |

## 12. Document Control

| Version | Date | Author | Description |
|---|---|---|---|
| 1.0 | 2026-12-01 | Business Analysis | Initial SRS draft based on the supplied business requirements. |
| 1.1 | 2026-12-01 | Business Analysis | Added online payments, device integration, and SaaS subscription administration. |
