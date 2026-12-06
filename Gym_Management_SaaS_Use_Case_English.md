# UML Use Case Diagrams — Gym Management SaaS Platform

This document maps **127 functional requirements** from Section 4 of SRS v1.4. The diagrams group requirements by actor goal. The tables list the corresponding SRS IDs, access conditions, and automated system behavior. Select an SRS ID to jump to the requirement in the English SRS.

[English SRS](Gym_Management_SaaS_SRS_English.md)

Stick figures represent people. Boxes labeled «Device» or «External system» represent integration actors. Ellipses show use cases inside the rectangular system boundary.

## 1. System Overview

The overview shows the actors and their primary goals. The following sections describe each role’s use cases and access conditions.

![System Overview — use case diagram](assets/use-cases/en/system-overview.svg)

## 2. Customer — Gym Member

Members work with their own profile, orders, and data within their gym’s tenant.

![Customer — Gym Member — use case diagram](assets/use-cases/en/customer.svg)

| Group | Use case or rule | SRS ID | Conditions |
| --- | --- | --- | --- |
| Profile and Membership | View and update personal profile | [`FR-CUS-001`](Gym_Management_SaaS_SRS_English.md#fr-cus-001) | — |
| Profile and Membership | View membership, validity period, and status | [`FR-CUS-002`](Gym_Management_SaaS_SRS_English.md#fr-cus-002), [`FR-CUS-003`](Gym_Management_SaaS_SRS_English.md#fr-cus-003), [`FR-MEM-003`](Gym_Management_SaaS_SRS_English.md#fr-mem-003) | — |
| Profile and Membership | Receive expiration or restriction notices | [`FR-CUS-019`](Gym_Management_SaaS_SRS_English.md#fr-cus-019), [`FR-MEM-004`](Gym_Management_SaaS_SRS_English.md#fr-mem-004), [`FR-COM-004`](Gym_Management_SaaS_SRS_English.md#fr-com-004) | The reminder is sent seven days before expiry. Customer notices are in-app and use SMS or linked Zalo when available. |
| Training, Nutrition, and Body Measurements | View PT sessions, exercises, and the nutrition calendar | [`FR-CUS-004`](Gym_Management_SaaS_SRS_English.md#fr-cus-004), [`FR-CUS-005`](Gym_Management_SaaS_SRS_English.md#fr-cus-005), [`FR-CUS-006`](Gym_Management_SaaS_SRS_English.md#fr-cus-006) | The calendar includes the Customer's own meal plans. PT content requires a valid PT package and an assigned trainer. |
| Training, Nutrition, and Body Measurements | Create a personal meal pack and receive PT feedback | [`FR-CUS-023`](Gym_Management_SaaS_SRS_English.md#fr-cus-023) | Schedule the pack on the nutrition calendar. Open the updated pack and the assigned PT's note from the notification. |
| Training, Nutrition, and Body Measurements | Confirm a session or request a reschedule or cancellation | [`FR-CUS-020`](Gym_Management_SaaS_SRS_English.md#fr-cus-020) | Rescheduling and cancellation require approval from the assigned PT. |
| Training, Nutrition, and Body Measurements | Submit a PT change report | [`FR-CUS-021`](Gym_Management_SaaS_SRS_English.md#fr-cus-021) | The gym Administrator sees the report with the Customer’s identity hidden. |
| Training, Nutrition, and Body Measurements | Track measurements and view progress charts | [`FR-CUS-007`](Gym_Management_SaaS_SRS_English.md#fr-cus-007), [`FR-CUS-008`](Gym_Management_SaaS_SRS_English.md#fr-cus-008) | — |
| Training, Nutrition, and Body Measurements | Enter or receive body measurements | [`FR-CUS-012`](Gym_Management_SaaS_SRS_English.md#fr-cus-012) | — |
| Training, Nutrition, and Body Measurements | View calorie intake and expenditure | [`FR-CUS-009`](Gym_Management_SaaS_SRS_English.md#fr-cus-009) | — |
| Training, Nutrition, and Body Measurements | Log meals and calories | [`FR-CUS-010`](Gym_Management_SaaS_SRS_English.md#fr-cus-010), [`FR-CUS-011`](Gym_Management_SaaS_SRS_English.md#fr-cus-011) | — |
| Training, Nutrition, and Body Measurements | Sync calorie expenditure | [`FR-CUS-022`](Gym_Management_SaaS_SRS_English.md#fr-cus-022) | Manual entry is also supported. |
| Shopping and Payments | Browse products and check availability | [`FR-CUS-013`](Gym_Management_SaaS_SRS_English.md#fr-cus-013), [`FR-ORD-001`](Gym_Management_SaaS_SRS_English.md#fr-ord-001) | View your gym’s published products, availability by branch, purpose, benefits, intended users, and usage considerations. |
| Shopping and Payments | Pay for products at the gym counter | [`FR-CUS-014`](Gym_Management_SaaS_SRS_English.md#fr-cus-014), [`FR-ORD-003`](Gym_Management_SaaS_SRS_English.md#fr-ord-003), [`FR-ORD-004`](Gym_Management_SaaS_SRS_English.md#fr-ord-004) | Scan the QR on the payment slip or pay cash to authorized staff. |
| Shopping and Payments | Track a counter purchase | [`FR-CUS-015`](Gym_Management_SaaS_SRS_English.md#fr-cus-015), [`FR-ORD-009`](Gym_Management_SaaS_SRS_English.md#fr-ord-009) | Staff record handover after payment is verified. |
| Shopping and Payments | Pay for memberships or PT packages | [`FR-PAY-001`](Gym_Management_SaaS_SRS_English.md#fr-pay-001) | PT packages are sold separately. |
| Shopping and Payments | Request product consultation | [`FR-ORD-011`](Gym_Management_SaaS_SRS_English.md#fr-ord-011) | Choose live in-app chat when an advisor is available or request a callback during consultation hours. Outside those hours, see when to return. |
| Shopping and Payments | View transaction history | [`FR-CUS-016`](Gym_Management_SaaS_SRS_English.md#fr-cus-016), [`FR-ORD-008`](Gym_Management_SaaS_SRS_English.md#fr-ord-008) | Confirmed registrations and renewals appear in the member’s payment history. A confirmed product sale appears there when linked to the member. |
| Messaging and AI Assistant | Message your trainer and view chat history | [`FR-CUS-017`](Gym_Management_SaaS_SRS_English.md#fr-cus-017), [`FR-COM-001`](Gym_Management_SaaS_SRS_English.md#fr-com-001), [`FR-COM-003`](Gym_Management_SaaS_SRS_English.md#fr-com-003) | — |
| Messaging and AI Assistant | Ask AI about nutrition and exercise | [`FR-CUS-018`](Gym_Management_SaaS_SRS_English.md#fr-cus-018), [`FR-AI-001`](Gym_Management_SaaS_SRS_English.md#fr-ai-001), [`FR-AI-002`](Gym_Management_SaaS_SRS_English.md#fr-ai-002), [`FR-AI-003`](Gym_Management_SaaS_SRS_English.md#fr-ai-003), [`FR-AI-004`](Gym_Management_SaaS_SRS_English.md#fr-ai-004), [`FR-AI-005`](Gym_Management_SaaS_SRS_English.md#fr-ai-005) | AI may personalize general suggestions with the Customer’s own profile and body measurements within authorized access. Trainer-approved plans are identified separately. |

## 3. PT — Personal Trainer

Personal trainers manage training schedules, nutrition plans, and body measurements for assigned members.

![PT — Personal Trainer — use case diagram](assets/use-cases/en/personal-trainer.svg)

| Group | Use case or rule | SRS ID | Conditions |
| --- | --- | --- | --- |
| Assigned Members and Training Schedules | View assigned members and their profiles | [`FR-PT-001`](Gym_Management_SaaS_SRS_English.md#fr-pt-001), [`FR-PT-002`](Gym_Management_SaaS_SRS_English.md#fr-pt-002) | — |
| Assigned Members and Training Schedules | Create, reschedule, cancel, and view sessions | [`FR-PT-003`](Gym_Management_SaaS_SRS_English.md#fr-pt-003), [`FR-PT-004`](Gym_Management_SaaS_SRS_English.md#fr-pt-004) | — |
| Assigned Members and Training Schedules | Review session change requests | [`FR-PT-020`](Gym_Management_SaaS_SRS_English.md#fr-pt-020) | The assigned PT can approve or decline Customer requests. |
| Assigned Members and Training Schedules | Prescribe exercises, sets, and repetitions | [`FR-PT-005`](Gym_Management_SaaS_SRS_English.md#fr-pt-005) | — |
| Assigned Members and Training Schedules | Message members and view chat history | [`FR-PT-013`](Gym_Management_SaaS_SRS_English.md#fr-pt-013), [`FR-COM-001`](Gym_Management_SaaS_SRS_English.md#fr-com-001), [`FR-COM-003`](Gym_Management_SaaS_SRS_English.md#fr-com-003) | — |
| Nutrition and Body Measurements | Create and update meal schedules | [`FR-PT-006`](Gym_Management_SaaS_SRS_English.md#fr-pt-006), [`FR-PT-009`](Gym_Management_SaaS_SRS_English.md#fr-pt-009) | Open the nutrition calendar directly from the assigned Customer's profile. |
| Nutrition and Body Measurements | Create and apply meal packs | [`FR-PT-007`](Gym_Management_SaaS_SRS_English.md#fr-pt-007), [`FR-PT-008`](Gym_Management_SaaS_SRS_English.md#fr-pt-008) | Search for foods and enter portions, grams, macronutrients, and calories to generate nutrition information. |
| Nutrition and Body Measurements | Review and edit a Customer-created meal pack | [`FR-PT-021`](Gym_Management_SaaS_SRS_English.md#fr-pt-021), [`FR-COM-004`](Gym_Management_SaaS_SRS_English.md#fr-com-004) | Open the pack from the assigned Customer's profile, edit the meals or portions, and save with a note. The system notifies the Customer. |
| Nutrition and Body Measurements | Record measurements and track progress | [`FR-PT-010`](Gym_Management_SaaS_SRS_English.md#fr-pt-010), [`FR-PT-011`](Gym_Management_SaaS_SRS_English.md#fr-pt-011), [`FR-PT-012`](Gym_Management_SaaS_SRS_English.md#fr-pt-012) | The system calculates derived metrics when enough data and an approved formula are available. |
| Work Schedules and Staff Messaging | Clock in or out and view work schedule | [`FR-PT-014`](Gym_Management_SaaS_SRS_English.md#fr-pt-014), [`FR-PT-015`](Gym_Management_SaaS_SRS_English.md#fr-pt-015) | — |
| Work Schedules and Staff Messaging | View pay, deductions, and penalties | [`FR-PT-016`](Gym_Management_SaaS_SRS_English.md#fr-pt-016) | — |
| Work Schedules and Staff Messaging | Receive staff notifications | [`FR-COM-004`](Gym_Management_SaaS_SRS_English.md#fr-com-004) | SMS or optional email when configured. |
| Work Schedules and Staff Messaging | Message the Administrator and view chat history | [`FR-COM-002`](Gym_Management_SaaS_SRS_English.md#fr-com-002), [`FR-COM-003`](Gym_Management_SaaS_SRS_English.md#fr-com-003) | — |
| Store and Orders | Browse products | [`FR-PT-017`](Gym_Management_SaaS_SRS_English.md#fr-pt-017), [`FR-ORD-001`](Gym_Management_SaaS_SRS_English.md#fr-ord-001) | — |
| Store and Orders | Create or list products when authorized | [`FR-PT-018`](Gym_Management_SaaS_SRS_English.md#fr-pt-018), [`FR-ORD-002`](Gym_Management_SaaS_SRS_English.md#fr-ord-002) | — |
| Store and Orders | Process counter sales when authorized | [`FR-PT-019`](Gym_Management_SaaS_SRS_English.md#fr-pt-019), [`FR-ORD-003`](Gym_Management_SaaS_SRS_English.md#fr-ord-003), [`FR-ORD-004`](Gym_Management_SaaS_SRS_English.md#fr-ord-004), [`FR-ORD-005`](Gym_Management_SaaS_SRS_English.md#fr-ord-005), [`FR-ORD-009`](Gym_Management_SaaS_SRS_English.md#fr-ord-009) | Select the items, present the order QR or confirm cash received if authorized, and record handover after payment. |
| Store and Orders | Handle product consultations when authorized | [`FR-ORD-012`](Gym_Management_SaaS_SRS_English.md#fr-ord-012) | Set chat availability, reply in-app, or call the Customer. |

## 4. Employee — Gym Staff

Employees support gym operations within the permissions granted by their gym.

![Employee — Gym Staff — use case diagram](assets/use-cases/en/employee.svg)

| Group | Use case or rule | SRS ID | Conditions |
| --- | --- | --- | --- |
| Member Support | View member profiles, plans, and validity periods | [`FR-EMP-001`](Gym_Management_SaaS_SRS_English.md#fr-emp-001), [`FR-EMP-005`](Gym_Management_SaaS_SRS_English.md#fr-emp-005) | Access is limited to authorized duties. |
| Member Support | Renew an existing membership and record cash | [`FR-ADM-007`](Gym_Management_SaaS_SRS_English.md#fr-adm-007), [`FR-MEM-006`](Gym_Management_SaaS_SRS_English.md#fr-mem-006), [`FR-PAY-007`](Gym_Management_SaaS_SRS_English.md#fr-pay-007) | Open the Customer profile, select an offered plan, and confirm the amount received. |
| Member Support | Create a Customer account and register a new member | [`FR-EMP-013`](Gym_Management_SaaS_SRS_English.md#fr-emp-013), [`FR-MEM-001`](Gym_Management_SaaS_SRS_English.md#fr-mem-001) | Uses the gym’s tenant prefix. Authorized staff select an offered plan and can record cash received. |
| Member Support | Update body measurements | [`FR-EMP-002`](Gym_Management_SaaS_SRS_English.md#fr-emp-002) | Requires a member request or the appropriate permission. |
| Member Support | Restrict access to training and nutrition plans | [`FR-EMP-010`](Gym_Management_SaaS_SRS_English.md#fr-emp-010), [`FR-EMP-011`](Gym_Management_SaaS_SRS_English.md#fr-emp-011) | Creating training schedules or meal plans is reserved for the PT role. Employees can view private schedules only with explicit permission. |
| Work Schedules and Staff Messaging | Clock in or out and view work schedule | [`FR-EMP-006`](Gym_Management_SaaS_SRS_English.md#fr-emp-006), [`FR-EMP-007`](Gym_Management_SaaS_SRS_English.md#fr-emp-007) | — |
| Work Schedules and Staff Messaging | View pay, deductions, and penalties | [`FR-EMP-008`](Gym_Management_SaaS_SRS_English.md#fr-emp-008) | Subject to gym policy. |
| Work Schedules and Staff Messaging | Receive staff notifications | [`FR-COM-004`](Gym_Management_SaaS_SRS_English.md#fr-com-004) | SMS or optional email when configured. |
| Work Schedules and Staff Messaging | Message the Administrator and view chat history | [`FR-EMP-009`](Gym_Management_SaaS_SRS_English.md#fr-emp-009), [`FR-COM-002`](Gym_Management_SaaS_SRS_English.md#fr-com-002), [`FR-COM-003`](Gym_Management_SaaS_SRS_English.md#fr-com-003) | — |
| Store and Orders | Browse products | [`FR-EMP-003`](Gym_Management_SaaS_SRS_English.md#fr-emp-003), [`FR-ORD-001`](Gym_Management_SaaS_SRS_English.md#fr-ord-001) | — |
| Store and Orders | List products when authorized | [`FR-EMP-004`](Gym_Management_SaaS_SRS_English.md#fr-emp-004), [`FR-ORD-002`](Gym_Management_SaaS_SRS_English.md#fr-ord-002) | — |
| Store and Orders | Process counter sales when authorized | [`FR-EMP-012`](Gym_Management_SaaS_SRS_English.md#fr-emp-012), [`FR-ORD-003`](Gym_Management_SaaS_SRS_English.md#fr-ord-003), [`FR-ORD-004`](Gym_Management_SaaS_SRS_English.md#fr-ord-004), [`FR-ORD-005`](Gym_Management_SaaS_SRS_English.md#fr-ord-005), [`FR-ORD-009`](Gym_Management_SaaS_SRS_English.md#fr-ord-009) | Select Create Order, enter each quantity, show or print the payment slip with its QR or confirm cash received, then record handover. |
| Store and Orders | Handle product consultations when authorized | [`FR-ORD-012`](Gym_Management_SaaS_SRS_English.md#fr-ord-012) | Set chat availability, reply in-app, or call the Customer. |

## 5. Administrator — Gym Administrator

The gym owner or an authorized administrator manages gym operations and pays their tenant’s software subscription fees.

![Administrator — Gym Administrator — use case diagram](assets/use-cases/en/gym-administrator.svg)

| Group | Use case or rule | SRS ID | Conditions |
| --- | --- | --- | --- |
| Gym Staff and Accounts | Create and manage trainer and employee accounts | [`FR-ADM-001`](Gym_Management_SaaS_SRS_English.md#fr-adm-001), [`FR-ADM-002`](Gym_Management_SaaS_SRS_English.md#fr-adm-002) | — |
| Gym Staff and Accounts | Grant or revoke employee permissions | [`FR-ADM-020`](Gym_Management_SaaS_SRS_English.md#fr-adm-020) | — |
| Gym Staff and Accounts | Manage gym branches | [`FR-ADM-021`](Gym_Management_SaaS_SRS_English.md#fr-adm-021) | Branches share the gym’s tenant. |
| Gym Staff and Accounts | Review PT change reports | [`FR-ADM-022`](Gym_Management_SaaS_SRS_English.md#fr-adm-022) | The report view hides the reporting Customer’s identity. |
| Gym Staff and Accounts | View training schedules and attendance records | [`FR-ADM-009`](Gym_Management_SaaS_SRS_English.md#fr-adm-009), [`FR-ADM-010`](Gym_Management_SaaS_SRS_English.md#fr-adm-010) | — |
| Gym Staff and Accounts | Review trainer and employee performance | [`FR-ADM-019`](Gym_Management_SaaS_SRS_English.md#fr-adm-019) | — |
| Gym Staff and Accounts | Message staff and view own conversations | [`FR-ADM-018`](Gym_Management_SaaS_SRS_English.md#fr-adm-018), [`FR-COM-002`](Gym_Management_SaaS_SRS_English.md#fr-com-002), [`FR-COM-003`](Gym_Management_SaaS_SRS_English.md#fr-com-003) | History is limited to conversations the Administrator participates in. |
| Gym Staff and Accounts | Enter payroll figures and configure penalties | [`FR-ADM-023`](Gym_Management_SaaS_SRS_English.md#fr-adm-023), [`FR-ADM-024`](Gym_Management_SaaS_SRS_English.md#fr-adm-024) | The Administrator enters payroll manually and configures penalty categories and amounts. |
| Members and Membership Plans | Create and manage member profiles | [`FR-ADM-003`](Gym_Management_SaaS_SRS_English.md#fr-adm-003), [`FR-MEM-001`](Gym_Management_SaaS_SRS_English.md#fr-mem-001) | — |
| Members and Membership Plans | Set plan prices and conditions, and assign plans | [`FR-ADM-004`](Gym_Management_SaaS_SRS_English.md#fr-adm-004), [`FR-ADM-005`](Gym_Management_SaaS_SRS_English.md#fr-adm-005), [`FR-MEM-002`](Gym_Management_SaaS_SRS_English.md#fr-mem-002) | The gym Administrator sets the price and duration in months or years. The selection screen shows the offered plans and configured terms for that tenant. |
| Members and Membership Plans | Manage membership entitlements separately from PT services | [`FR-MEM-008`](Gym_Management_SaaS_SRS_English.md#fr-mem-008) | PT entitlements come from the separate service. |
| Members and Membership Plans | Confirm registrations and process renewals | [`FR-ADM-006`](Gym_Management_SaaS_SRS_English.md#fr-adm-006), [`FR-ADM-007`](Gym_Management_SaaS_SRS_English.md#fr-adm-007), [`FR-MEM-006`](Gym_Management_SaaS_SRS_English.md#fr-mem-006) | — |
| Members and Membership Plans | View registration, renewal, and expiration history | [`FR-ADM-011`](Gym_Management_SaaS_SRS_English.md#fr-adm-011) | — |
| Members and Membership Plans | Track expired memberships and scheduled data deletion | [`FR-ADM-008`](Gym_Management_SaaS_SRS_English.md#fr-adm-008), [`FR-MEM-005`](Gym_Management_SaaS_SRS_English.md#fr-mem-005), [`FR-MEM-007`](Gym_Management_SaaS_SRS_English.md#fr-mem-007) | Access is restricted at expiration. The account and associated data are retained for one month and deleted if still expired, subject to the SRS retention rules. |
| Store, Transactions, and Reporting | Create, update, publish, or discontinue products | [`FR-ADM-012`](Gym_Management_SaaS_SRS_English.md#fr-adm-012), [`FR-ORD-002`](Gym_Management_SaaS_SRS_English.md#fr-ord-002) | — |
| Store, Transactions, and Reporting | View and update product stock quantities | [`FR-ORD-010`](Gym_Management_SaaS_SRS_English.md#fr-ord-010) | Show available stock by branch. A verified sale deducts stock once. |
| Store, Transactions, and Reporting | Manage counter sales and cancel unpaid orders | [`FR-ADM-013`](Gym_Management_SaaS_SRS_English.md#fr-adm-013), [`FR-ORD-005`](Gym_Management_SaaS_SRS_English.md#fr-ord-005), [`FR-ORD-006`](Gym_Management_SaaS_SRS_English.md#fr-ord-006), [`FR-ORD-007`](Gym_Management_SaaS_SRS_English.md#fr-ord-007) | Grant sales access, review and cancel eligible unpaid orders, and view their status history. |
| Store, Transactions, and Reporting | Configure product consultations | [`FR-ORD-012`](Gym_Management_SaaS_SRS_English.md#fr-ord-012) | Configure days and time windows in the gym’s own tenant and grant access to staff advisors. The schedule determines the out-of-hours response. |
| Store, Transactions, and Reporting | View transaction and order processing history | [`FR-ADM-014`](Gym_Management_SaaS_SRS_English.md#fr-adm-014), [`FR-ORD-008`](Gym_Management_SaaS_SRS_English.md#fr-ord-008) | Confirmed counter payments update sales history and revenue independently of handover. Admin can view cash and QR totals separately. |
| Store, Transactions, and Reporting | Reconcile gym payments | [`FR-PAY-006`](Gym_Management_SaaS_SRS_English.md#fr-pay-006) | — |
| Store, Transactions, and Reporting | View revenue, income and expense reports, and charts | [`FR-ADM-015`](Gym_Management_SaaS_SRS_English.md#fr-adm-015), [`FR-ADM-016`](Gym_Management_SaaS_SRS_English.md#fr-adm-016), [`FR-ADM-017`](Gym_Management_SaaS_SRS_English.md#fr-adm-017) | The gym revenue dashboard and reports show confirmed receipts by collection type and payment method, including membership registrations and renewals. |
| Gym Devices and Subscription | Enroll, monitor, and disconnect devices | [`FR-DEV-001`](Gym_Management_SaaS_SRS_English.md#fr-dev-001), [`FR-DEV-002`](Gym_Management_SaaS_SRS_English.md#fr-dev-002) | — |
| Gym Devices and Subscription | Pay annual SaaS renewal invoices | [`FR-PAY-002`](Gym_Management_SaaS_SRS_English.md#fr-pay-002), [`FR-SAA-004`](Gym_Management_SaaS_SRS_English.md#fr-saa-004), [`FR-SAA-009`](Gym_Management_SaaS_SRS_English.md#fr-saa-009) | Initiate a direct bank transfer or VietQR payment for the existing tenant. |

## 6. Platform Administrator

The Platform Administrator is the software owner or an authorized representative of the provider that builds and licenses the platform to gyms. This role manages tenants, subscriptions, and collections across the platform.

![Platform Administrator — use case diagram](assets/use-cases/en/platform-administrator.svg)

| Group | Use case or rule | SRS ID | Conditions |
| --- | --- | --- | --- |
| Tenants and SaaS Plans | Verify direct transfer and create tenant and initial Administrator | [`FR-SAA-001`](Gym_Management_SaaS_SRS_English.md#fr-saa-001), [`FR-SAA-008`](Gym_Management_SaaS_SRS_English.md#fr-saa-008) | The Platform Administrator verifies the bank deposit and shares a single-use activation link with the gym through the agreed channel. |
| Tenants and SaaS Plans | Update tenant details and status | [`FR-SAA-001`](Gym_Management_SaaS_SRS_English.md#fr-saa-001) | — |
| Tenants and SaaS Plans | Create, update, or retire SaaS plans | [`FR-SAA-002`](Gym_Management_SaaS_SRS_English.md#fr-saa-002) | Manage annual pricing, currencies, entitlements, and limits. The initial term includes a complimentary month followed by 12 prepaid months. |
| Tenants and SaaS Plans | Assign or change a tenant's plan | [`FR-SAA-002`](Gym_Management_SaaS_SRS_English.md#fr-saa-002) | Record the effective date and change history. |
| Invoices, Collections, and Receivables | View and issue annual invoices | [`FR-SAA-003`](Gym_Management_SaaS_SRS_English.md#fr-saa-003) | — |
| Invoices, Collections, and Receivables | Track subscriptions, collections, and balances due | [`FR-SAA-006`](Gym_Management_SaaS_SRS_English.md#fr-saa-006) | — |
| Invoices, Collections, and Receivables | Resolve SaaS payment discrepancies | [`FR-PAY-006`](Gym_Management_SaaS_SRS_English.md#fr-pay-006) | — |
| Invoices, Collections, and Receivables | Handle overdue invoices and restore access | [`FR-SAA-005`](Gym_Management_SaaS_SRS_English.md#fr-saa-005) | The system sends reminders and applies the applicable grace period or restrictions. The Administrator retains access to the billing page. |

## 7. Payments

Members pay their gym through VNPay, MoMo, bank transfer, QR, or a compatible gym POS. Gyms pay the SaaS provider by direct bank transfer or VietQR. Each flow has its own recipient, permissions, and reporting.

![Online Payments — use case diagram](assets/use-cases/en/online-payments.svg)

| Use case or rule | SRS ID | Conditions |
| --- | --- | --- |
| Pay for a gym membership, PT package, or counter product order | [`FR-PAY-001`](Gym_Management_SaaS_SRS_English.md#fr-pay-001), [`FR-ORD-004`](Gym_Management_SaaS_SRS_English.md#fr-ord-004) | For products, scan the order-specific QR. For products or membership registrations and renewals, pay cash to authorized staff at the counter. |
| Confirm cash received at the counter | [`FR-PAY-007`](Gym_Management_SaaS_SRS_English.md#fr-pay-007) | Enter the cash received, review change due, and confirm after taking payment. For a product sale, membership registration, or renewal, the system records the amount due as cash revenue and links the payment to the corresponding record. Authorized staff can review cash totals for end-of-shift reconciliation. |
| Issue a paid sales receipt for a counter order | [`FR-ORD-013`](Gym_Management_SaaS_SRS_English.md#fr-ord-013), [`FR-ORD-008`](Gym_Management_SaaS_SRS_English.md#fr-ord-008) | Issue one receipt after verified payment. Staff can view or reprint it. The same payment updates sales history and gym revenue once. |
| Pay a SaaS invoice | [`FR-PAY-002`](Gym_Management_SaaS_SRS_English.md#fr-pay-002), [`FR-SAA-004`](Gym_Management_SaaS_SRS_English.md#fr-saa-004), [`FR-SAA-009`](Gym_Management_SaaS_SRS_English.md#fr-saa-009) | New gyms pay against their onboarding request. Existing gyms pay against the tenant renewal invoice. |
| Confirm results and handle payment attempts | [`FR-PAY-003`](Gym_Management_SaaS_SRS_English.md#fr-pay-003), [`FR-PAY-004`](Gym_Management_SaaS_SRS_English.md#fr-pay-004) | Verify gateway, bank, or POS results as applicable. For webhook-based payments, an authenticated success result that matches the amount due updates successful payment history and applicable revenue once. After a transient processing failure, allow at least three automatic retries after the initial attempt, always using the same idempotency key for that payment. Stop upon success and route persistent failures to reconciliation under FR-PAY-006. For SaaS, the Platform Administrator checks direct transfers. The system validates authenticated VietQR notifications and matches each one to its expected payment. |
| Reconcile payments within the authorized scope | [`FR-PAY-005`](Gym_Management_SaaS_SRS_English.md#fr-pay-005), [`FR-PAY-006`](Gym_Management_SaaS_SRS_English.md#fr-pay-006) | Full and partial refunds are unavailable for both payment flows. |

## 8. Device Connectivity and Sync

Compatible access control devices, POS devices, and body composition analyzers sync automatically after configuration. Authorized users can review unmatched records and enter data manually when needed.

![Device Connectivity and Sync — use case diagram](assets/use-cases/en/device-connectivity.svg)

| Use case or rule | SRS ID | Conditions |
| --- | --- | --- |
| Manage devices and the compatibility catalog | [`FR-DEV-001`](Gym_Management_SaaS_SRS_English.md#fr-dev-001), [`FR-DEV-002`](Gym_Management_SaaS_SRS_English.md#fr-dev-002) | — |
| Sync attendance records | [`FR-DEV-003`](Gym_Management_SaaS_SRS_English.md#fr-dev-003) | — |
| Sync body measurements | [`FR-DEV-004`](Gym_Management_SaaS_SRS_English.md#fr-dev-004) | — |
| Resync or use manual data entry | [`FR-DEV-005`](Gym_Management_SaaS_SRS_English.md#fr-dev-005) | Authorized users can verify unmatched records. After reconnection, the system skips previously recorded events. |
| Sync POS transactions | [`FR-DEV-006`](Gym_Management_SaaS_SRS_English.md#fr-dev-006) | — |

## 9. Gym Onboarding and SaaS Subscription Management

A gym can onboard with help from the SaaS owner after a direct bank transfer, or register and pay via VietQR. Both paths require verified payment before tenant provisioning. In this draft, the first payment covers the first 12 paid months, preceded by one complimentary month of access.

![SaaS Subscription Management — use case diagram](assets/use-cases/en/saas-subscriptions.svg)

| Use case or rule | SRS ID | Conditions |
| --- | --- | --- |
| Confirm direct payment and set up a tenant | [`FR-SAA-001`](Gym_Management_SaaS_SRS_English.md#fr-saa-001), [`FR-PAY-003`](Gym_Management_SaaS_SRS_English.md#fr-pay-003) | The owner verifies the deposit, creates one tenant and its initial Administrator, and sends the activation link through the agreed channel. |
| Register and pay via VietQR | [`FR-SAA-008`](Gym_Management_SaaS_SRS_English.md#fr-saa-008), [`FR-PAY-002`](Gym_Management_SaaS_SRS_English.md#fr-pay-002) | The applicant enters email, phone number, business details, and a unique tenant name. The system reserves the name before issuing the payment request. |
| Provision the tenant and email the Administrator invitation | [`FR-SAA-008`](Gym_Management_SaaS_SRS_English.md#fr-saa-008), [`FR-PAY-004`](Gym_Management_SaaS_SRS_English.md#fr-pay-004) | A valid, matched provider webhook triggers one tenant, one initial Administrator account, and an email with a single-use activation link. |
| Activate the account and create staff accounts | [`FR-SAA-008`](Gym_Management_SaaS_SRS_English.md#fr-saa-008), [`FR-ADM-001`](Gym_Management_SaaS_SRS_English.md#fr-adm-001), [`FR-ADM-002`](Gym_Management_SaaS_SRS_English.md#fr-adm-002) | The gym Administrator sets a password and can then create PT and Employee accounts. |
| Configure and assign SaaS plans | [`FR-SAA-002`](Gym_Management_SaaS_SRS_English.md#fr-saa-002) | — |
| Record the prepaid first year and issue annual renewal invoices | [`FR-SAA-003`](Gym_Management_SaaS_SRS_English.md#fr-saa-003), [`FR-SAA-007`](Gym_Management_SaaS_SRS_English.md#fr-saa-007) | One complimentary month precedes the 12 prepaid months in the initial term. |
| View and pay annual renewal invoices | [`FR-SAA-004`](Gym_Management_SaaS_SRS_English.md#fr-saa-004), [`FR-SAA-009`](Gym_Management_SaaS_SRS_English.md#fr-saa-009) | Pay by direct transfer or VietQR. Verified payment renews the existing tenant and account. |
| Send reminders, handle overdue balances, and restore access | [`FR-SAA-005`](Gym_Management_SaaS_SRS_English.md#fr-saa-005) | — |
| Track subscriptions, collections, and balances due | [`FR-SAA-006`](Gym_Management_SaaS_SRS_English.md#fr-saa-006) | — |
