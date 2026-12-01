# UML Use Case Diagrams — Gym Management SaaS Platform

This document maps **111 functional requirements** from Section 4 of SRS v1.1. The diagrams group requirements by actor goal. The tables list the corresponding SRS IDs, access conditions, and automated system behavior. Select an SRS ID to jump to the requirement in the English SRS.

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
| Profile and Membership | Receive expiration or restriction notices | [`FR-CUS-019`](Gym_Management_SaaS_SRS_English.md#fr-cus-019), [`FR-MEM-004`](Gym_Management_SaaS_SRS_English.md#fr-mem-004) | — |
| Training, Nutrition, and Body Measurements | View PT sessions, exercises, and meal plans | [`FR-CUS-004`](Gym_Management_SaaS_SRS_English.md#fr-cus-004), [`FR-CUS-005`](Gym_Management_SaaS_SRS_English.md#fr-cus-005), [`FR-CUS-006`](Gym_Management_SaaS_SRS_English.md#fr-cus-006) | Requires a valid PT package and an assigned trainer. |
| Training, Nutrition, and Body Measurements | Track measurements and view progress charts | [`FR-CUS-007`](Gym_Management_SaaS_SRS_English.md#fr-cus-007), [`FR-CUS-008`](Gym_Management_SaaS_SRS_English.md#fr-cus-008) | — |
| Training, Nutrition, and Body Measurements | Enter or receive body measurements | [`FR-CUS-012`](Gym_Management_SaaS_SRS_English.md#fr-cus-012) | — |
| Training, Nutrition, and Body Measurements | View calorie intake and expenditure | [`FR-CUS-009`](Gym_Management_SaaS_SRS_English.md#fr-cus-009) | — |
| Training, Nutrition, and Body Measurements | Log meals and calories | [`FR-CUS-010`](Gym_Management_SaaS_SRS_English.md#fr-cus-010), [`FR-CUS-011`](Gym_Management_SaaS_SRS_English.md#fr-cus-011) | — |
| Shopping and Payments | Browse the gym's products | [`FR-CUS-013`](Gym_Management_SaaS_SRS_English.md#fr-cus-013), [`FR-ORD-001`](Gym_Management_SaaS_SRS_English.md#fr-ord-001) | — |
| Shopping and Payments | Place and track orders | [`FR-CUS-014`](Gym_Management_SaaS_SRS_English.md#fr-cus-014), [`FR-CUS-015`](Gym_Management_SaaS_SRS_English.md#fr-cus-015), [`FR-ORD-003`](Gym_Management_SaaS_SRS_English.md#fr-ord-003), [`FR-ORD-004`](Gym_Management_SaaS_SRS_English.md#fr-ord-004) | New orders start in Pending Approval. |
| Shopping and Payments | Pay for memberships, PT packages, or orders | [`FR-PAY-001`](Gym_Management_SaaS_SRS_English.md#fr-pay-001) | This applies to PT packages sold separately. Orders must be approved before payment. |
| Shopping and Payments | View transaction and refund history | [`FR-CUS-016`](Gym_Management_SaaS_SRS_English.md#fr-cus-016), [`FR-ORD-008`](Gym_Management_SaaS_SRS_English.md#fr-ord-008) | — |
| Messaging and AI Assistant | Message your trainer and view chat history | [`FR-CUS-017`](Gym_Management_SaaS_SRS_English.md#fr-cus-017), [`FR-COM-001`](Gym_Management_SaaS_SRS_English.md#fr-com-001), [`FR-COM-003`](Gym_Management_SaaS_SRS_English.md#fr-com-003) | — |
| Messaging and AI Assistant | Ask AI about nutrition and exercise | [`FR-CUS-018`](Gym_Management_SaaS_SRS_English.md#fr-cus-018), [`FR-AI-001`](Gym_Management_SaaS_SRS_English.md#fr-ai-001), [`FR-AI-002`](Gym_Management_SaaS_SRS_English.md#fr-ai-002), [`FR-AI-003`](Gym_Management_SaaS_SRS_English.md#fr-ai-003), [`FR-AI-004`](Gym_Management_SaaS_SRS_English.md#fr-ai-004), [`FR-AI-005`](Gym_Management_SaaS_SRS_English.md#fr-ai-005) | AI offers general suggestions. Trainer-approved plans are identified separately. |

## 3. PT — Personal Trainer

Personal trainers manage training schedules, nutrition plans, and body measurements for assigned members.

![PT — Personal Trainer — use case diagram](assets/use-cases/en/personal-trainer.svg)

| Group | Use case or rule | SRS ID | Conditions |
| --- | --- | --- | --- |
| Assigned Members and Training Schedules | View assigned members and their profiles | [`FR-PT-001`](Gym_Management_SaaS_SRS_English.md#fr-pt-001), [`FR-PT-002`](Gym_Management_SaaS_SRS_English.md#fr-pt-002) | — |
| Assigned Members and Training Schedules | Create, reschedule, cancel, and view sessions | [`FR-PT-003`](Gym_Management_SaaS_SRS_English.md#fr-pt-003), [`FR-PT-004`](Gym_Management_SaaS_SRS_English.md#fr-pt-004) | — |
| Assigned Members and Training Schedules | Prescribe exercises, sets, and repetitions | [`FR-PT-005`](Gym_Management_SaaS_SRS_English.md#fr-pt-005) | — |
| Assigned Members and Training Schedules | Message members and view chat history | [`FR-PT-013`](Gym_Management_SaaS_SRS_English.md#fr-pt-013), [`FR-COM-001`](Gym_Management_SaaS_SRS_English.md#fr-com-001), [`FR-COM-003`](Gym_Management_SaaS_SRS_English.md#fr-com-003) | — |
| Nutrition and Body Measurements | Create and update meal schedules | [`FR-PT-006`](Gym_Management_SaaS_SRS_English.md#fr-pt-006), [`FR-PT-009`](Gym_Management_SaaS_SRS_English.md#fr-pt-009) | — |
| Nutrition and Body Measurements | Create and apply meal packs | [`FR-PT-007`](Gym_Management_SaaS_SRS_English.md#fr-pt-007), [`FR-PT-008`](Gym_Management_SaaS_SRS_English.md#fr-pt-008) | — |
| Nutrition and Body Measurements | Record measurements and track progress | [`FR-PT-010`](Gym_Management_SaaS_SRS_English.md#fr-pt-010), [`FR-PT-011`](Gym_Management_SaaS_SRS_English.md#fr-pt-011), [`FR-PT-012`](Gym_Management_SaaS_SRS_English.md#fr-pt-012) | The system calculates derived metrics when enough data and an approved formula are available. |
| Work Schedules and Staff Messaging | Clock in or out and view work schedule | [`FR-PT-014`](Gym_Management_SaaS_SRS_English.md#fr-pt-014), [`FR-PT-015`](Gym_Management_SaaS_SRS_English.md#fr-pt-015) | — |
| Work Schedules and Staff Messaging | View pay, deductions, and penalties | [`FR-PT-016`](Gym_Management_SaaS_SRS_English.md#fr-pt-016) | — |
| Work Schedules and Staff Messaging | Message the Administrator and view chat history | [`FR-COM-002`](Gym_Management_SaaS_SRS_English.md#fr-com-002), [`FR-COM-003`](Gym_Management_SaaS_SRS_English.md#fr-com-003) | — |
| Store and Orders | Browse products | [`FR-PT-017`](Gym_Management_SaaS_SRS_English.md#fr-pt-017), [`FR-ORD-001`](Gym_Management_SaaS_SRS_English.md#fr-ord-001) | — |
| Store and Orders | Create or list products when authorized | [`FR-PT-018`](Gym_Management_SaaS_SRS_English.md#fr-pt-018), [`FR-ORD-002`](Gym_Management_SaaS_SRS_English.md#fr-ord-002) | — |
| Store and Orders | Approve orders when authorized | [`FR-PT-019`](Gym_Management_SaaS_SRS_English.md#fr-pt-019), [`FR-ORD-005`](Gym_Management_SaaS_SRS_English.md#fr-ord-005) | — |

## 4. Employee — Gym Staff

Employees support gym operations within the permissions granted by their gym.

![Employee — Gym Staff — use case diagram](assets/use-cases/en/employee.svg)

| Group | Use case or rule | SRS ID | Conditions |
| --- | --- | --- | --- |
| Member Support | View member profiles, plans, and validity periods | [`FR-EMP-001`](Gym_Management_SaaS_SRS_English.md#fr-emp-001), [`FR-EMP-005`](Gym_Management_SaaS_SRS_English.md#fr-emp-005) | Access is limited to authorized duties. |
| Member Support | Update body measurements | [`FR-EMP-002`](Gym_Management_SaaS_SRS_English.md#fr-emp-002) | Requires a member request or the appropriate permission. |
| Member Support | Restrict access to training and nutrition plans | [`FR-EMP-010`](Gym_Management_SaaS_SRS_English.md#fr-emp-010), [`FR-EMP-011`](Gym_Management_SaaS_SRS_English.md#fr-emp-011) | Creating training schedules or meal plans is reserved for the PT role. Employees can view private schedules only with explicit permission. |
| Work Schedules and Staff Messaging | Clock in or out and view work schedule | [`FR-EMP-006`](Gym_Management_SaaS_SRS_English.md#fr-emp-006), [`FR-EMP-007`](Gym_Management_SaaS_SRS_English.md#fr-emp-007) | — |
| Work Schedules and Staff Messaging | View pay, deductions, and penalties | [`FR-EMP-008`](Gym_Management_SaaS_SRS_English.md#fr-emp-008) | Subject to gym policy. |
| Work Schedules and Staff Messaging | Message the Administrator and view chat history | [`FR-EMP-009`](Gym_Management_SaaS_SRS_English.md#fr-emp-009), [`FR-COM-002`](Gym_Management_SaaS_SRS_English.md#fr-com-002), [`FR-COM-003`](Gym_Management_SaaS_SRS_English.md#fr-com-003) | — |
| Store and Orders | Browse products | [`FR-EMP-003`](Gym_Management_SaaS_SRS_English.md#fr-emp-003), [`FR-ORD-001`](Gym_Management_SaaS_SRS_English.md#fr-ord-001) | — |
| Store and Orders | List products when authorized | [`FR-EMP-004`](Gym_Management_SaaS_SRS_English.md#fr-emp-004), [`FR-ORD-002`](Gym_Management_SaaS_SRS_English.md#fr-ord-002) | — |
| Store and Orders | Approve orders when authorized | [`FR-EMP-012`](Gym_Management_SaaS_SRS_English.md#fr-emp-012), [`FR-ORD-005`](Gym_Management_SaaS_SRS_English.md#fr-ord-005) | — |

## 5. Administrator — Gym Administrator

The gym owner or an authorized administrator manages gym operations and pays their tenant’s software subscription fees.

![Administrator — Gym Administrator — use case diagram](assets/use-cases/en/gym-administrator.svg)

| Group | Use case or rule | SRS ID | Conditions |
| --- | --- | --- | --- |
| Gym Staff and Accounts | Create and manage trainer and employee accounts | [`FR-ADM-001`](Gym_Management_SaaS_SRS_English.md#fr-adm-001), [`FR-ADM-002`](Gym_Management_SaaS_SRS_English.md#fr-adm-002) | — |
| Gym Staff and Accounts | Grant or revoke employee permissions | [`FR-ADM-020`](Gym_Management_SaaS_SRS_English.md#fr-adm-020) | — |
| Gym Staff and Accounts | View training schedules and attendance records | [`FR-ADM-009`](Gym_Management_SaaS_SRS_English.md#fr-adm-009), [`FR-ADM-010`](Gym_Management_SaaS_SRS_English.md#fr-adm-010) | — |
| Gym Staff and Accounts | Review trainer and employee performance | [`FR-ADM-019`](Gym_Management_SaaS_SRS_English.md#fr-adm-019) | — |
| Gym Staff and Accounts | Message staff and view chat history | [`FR-ADM-018`](Gym_Management_SaaS_SRS_English.md#fr-adm-018), [`FR-COM-002`](Gym_Management_SaaS_SRS_English.md#fr-com-002), [`FR-COM-003`](Gym_Management_SaaS_SRS_English.md#fr-com-003) | — |
| Members and Membership Plans | Create and manage member profiles | [`FR-ADM-003`](Gym_Management_SaaS_SRS_English.md#fr-adm-003), [`FR-MEM-001`](Gym_Management_SaaS_SRS_English.md#fr-mem-001) | — |
| Members and Membership Plans | Set plan prices and conditions, and assign plans | [`FR-ADM-004`](Gym_Management_SaaS_SRS_English.md#fr-adm-004), [`FR-ADM-005`](Gym_Management_SaaS_SRS_English.md#fr-adm-005), [`FR-MEM-002`](Gym_Management_SaaS_SRS_English.md#fr-mem-002) | — |
| Members and Membership Plans | Confirm registrations and process renewals | [`FR-ADM-006`](Gym_Management_SaaS_SRS_English.md#fr-adm-006), [`FR-ADM-007`](Gym_Management_SaaS_SRS_English.md#fr-adm-007), [`FR-MEM-006`](Gym_Management_SaaS_SRS_English.md#fr-mem-006) | — |
| Members and Membership Plans | View registration, renewal, and expiration history | [`FR-ADM-011`](Gym_Management_SaaS_SRS_English.md#fr-adm-011) | — |
| Members and Membership Plans | Update and archive expired memberships | [`FR-ADM-008`](Gym_Management_SaaS_SRS_English.md#fr-adm-008), [`FR-MEM-005`](Gym_Management_SaaS_SRS_English.md#fr-mem-005), [`FR-MEM-007`](Gym_Management_SaaS_SRS_English.md#fr-mem-007) | The system automatically applies the relevant status and access rules when a membership expires. Records follow the retention policy. |
| Store, Transactions, and Reporting | Create, update, publish, or discontinue products | [`FR-ADM-012`](Gym_Management_SaaS_SRS_English.md#fr-adm-012), [`FR-ORD-002`](Gym_Management_SaaS_SRS_English.md#fr-ord-002) | — |
| Store, Transactions, and Reporting | Approve or reject orders | [`FR-ADM-013`](Gym_Management_SaaS_SRS_English.md#fr-adm-013), [`FR-ORD-005`](Gym_Management_SaaS_SRS_English.md#fr-ord-005), [`FR-ORD-006`](Gym_Management_SaaS_SRS_English.md#fr-ord-006), [`FR-ORD-007`](Gym_Management_SaaS_SRS_English.md#fr-ord-007) | Record the reason for rejection, action history, and who took the action. |
| Store, Transactions, and Reporting | View transaction and order processing history | [`FR-ADM-014`](Gym_Management_SaaS_SRS_English.md#fr-adm-014), [`FR-ORD-008`](Gym_Management_SaaS_SRS_English.md#fr-ord-008) | — |
| Store, Transactions, and Reporting | Refund and reconcile gym payments | [`FR-PAY-005`](Gym_Management_SaaS_SRS_English.md#fr-pay-005), [`FR-PAY-006`](Gym_Management_SaaS_SRS_English.md#fr-pay-006) | — |
| Store, Transactions, and Reporting | View revenue, income and expense reports, and charts | [`FR-ADM-015`](Gym_Management_SaaS_SRS_English.md#fr-adm-015), [`FR-ADM-016`](Gym_Management_SaaS_SRS_English.md#fr-adm-016), [`FR-ADM-017`](Gym_Management_SaaS_SRS_English.md#fr-adm-017) | — |
| Gym Devices and Subscription | Enroll, monitor, and disconnect devices | [`FR-DEV-001`](Gym_Management_SaaS_SRS_English.md#fr-dev-001), [`FR-DEV-002`](Gym_Management_SaaS_SRS_English.md#fr-dev-002) | — |
| Gym Devices and Subscription | View, download, and pay SaaS invoices | [`FR-PAY-002`](Gym_Management_SaaS_SRS_English.md#fr-pay-002), [`FR-SAA-004`](Gym_Management_SaaS_SRS_English.md#fr-saa-004) | — |

## 6. Platform Administrator

The Platform Administrator is the software owner or an authorized representative of the provider that builds and licenses the platform to gyms. This role manages tenants, subscriptions, and collections across the platform.

![Platform Administrator — use case diagram](assets/use-cases/en/platform-administrator.svg)

| Group | Use case or rule | SRS ID | Conditions |
| --- | --- | --- | --- |
| Tenants and SaaS Plans | Provision tenants and assign their Administrator | [`FR-SAA-001`](Gym_Management_SaaS_SRS_English.md#fr-saa-001) | — |
| Tenants and SaaS Plans | Update tenant details and status | [`FR-SAA-001`](Gym_Management_SaaS_SRS_English.md#fr-saa-001) | — |
| Tenants and SaaS Plans | Create, update, or retire SaaS plans | [`FR-SAA-002`](Gym_Management_SaaS_SRS_English.md#fr-saa-002) | Manage pricing, currencies, billing cycles, entitlements, and limits. |
| Tenants and SaaS Plans | Assign or change a tenant's plan | [`FR-SAA-002`](Gym_Management_SaaS_SRS_English.md#fr-saa-002) | Record the effective date and change history. |
| Invoices, Collections, and Receivables | View and issue invoices per billing period | [`FR-SAA-003`](Gym_Management_SaaS_SRS_English.md#fr-saa-003) | — |
| Invoices, Collections, and Receivables | Track subscriptions, collections, and balances due | [`FR-SAA-006`](Gym_Management_SaaS_SRS_English.md#fr-saa-006) | — |
| Invoices, Collections, and Receivables | Refund SaaS fees and resolve reconciliation discrepancies | [`FR-PAY-005`](Gym_Management_SaaS_SRS_English.md#fr-pay-005), [`FR-PAY-006`](Gym_Management_SaaS_SRS_English.md#fr-pay-006) | — |
| Invoices, Collections, and Receivables | Handle overdue invoices and restore access | [`FR-SAA-005`](Gym_Management_SaaS_SRS_English.md#fr-saa-005) | The system sends reminders and applies the applicable grace period or restrictions. The Administrator retains access to the billing page. |

## 7. Online Payments

Members pay their gym. Gyms pay subscription fees to the SaaS provider. Each payment flow has its own recipient, permissions, and reporting.

![Online Payments — use case diagram](assets/use-cases/en/online-payments.svg)

| Use case or rule | SRS ID | Conditions |
| --- | --- | --- |
| Pay for a gym membership or approved order | [`FR-PAY-001`](Gym_Management_SaaS_SRS_English.md#fr-pay-001) | — |
| Pay a SaaS invoice | [`FR-PAY-002`](Gym_Management_SaaS_SRS_English.md#fr-pay-002), [`FR-SAA-004`](Gym_Management_SaaS_SRS_English.md#fr-saa-004) | — |
| Confirm results and handle payment attempts | [`FR-PAY-003`](Gym_Management_SaaS_SRS_English.md#fr-pay-003), [`FR-PAY-004`](Gym_Management_SaaS_SRS_English.md#fr-pay-004) | Authenticate the gateway result, reconcile uncertain transactions before retrying, and prevent duplicate entries. |
| Refund and reconcile within the authorized scope | [`FR-PAY-005`](Gym_Management_SaaS_SRS_English.md#fr-pay-005), [`FR-PAY-006`](Gym_Management_SaaS_SRS_English.md#fr-pay-006) | — |

## 8. Device Connectivity and Sync

Compatible devices sync automatically after configuration. Authorized users can review unmatched records and enter data manually when needed.

![Device Connectivity and Sync — use case diagram](assets/use-cases/en/device-connectivity.svg)

| Use case or rule | SRS ID | Conditions |
| --- | --- | --- |
| Manage devices and the compatibility catalog | [`FR-DEV-001`](Gym_Management_SaaS_SRS_English.md#fr-dev-001), [`FR-DEV-002`](Gym_Management_SaaS_SRS_English.md#fr-dev-002) | — |
| Sync attendance records | [`FR-DEV-003`](Gym_Management_SaaS_SRS_English.md#fr-dev-003) | — |
| Sync body measurements | [`FR-DEV-004`](Gym_Management_SaaS_SRS_English.md#fr-dev-004) | — |
| Resync or use manual data entry | [`FR-DEV-005`](Gym_Management_SaaS_SRS_English.md#fr-dev-005) | Authorized users can verify unmatched records. After reconnection, the system skips previously recorded events. |
| Sync POS transactions | [`FR-DEV-006`](Gym_Management_SaaS_SRS_English.md#fr-dev-006) | — |

## 9. SaaS Subscription Management

The provider issues invoices and tracks outstanding balances. Each gym’s Administrator can view and pay invoices for their own tenant.

![SaaS Subscription Management — use case diagram](assets/use-cases/en/saas-subscriptions.svg)

| Use case or rule | SRS ID | Conditions |
| --- | --- | --- |
| Provision tenants, manage status, and assign their Administrator | [`FR-SAA-001`](Gym_Management_SaaS_SRS_English.md#fr-saa-001) | — |
| Configure and assign SaaS plans | [`FR-SAA-002`](Gym_Management_SaaS_SRS_English.md#fr-saa-002) | — |
| Generate and issue invoices per billing period | [`FR-SAA-003`](Gym_Management_SaaS_SRS_English.md#fr-saa-003) | — |
| View, download, and pay invoices | [`FR-SAA-004`](Gym_Management_SaaS_SRS_English.md#fr-saa-004) | — |
| Send reminders, handle overdue balances, and restore access | [`FR-SAA-005`](Gym_Management_SaaS_SRS_English.md#fr-saa-005) | — |
| Track subscriptions, collections, and balances due | [`FR-SAA-006`](Gym_Management_SaaS_SRS_English.md#fr-saa-006) | — |
