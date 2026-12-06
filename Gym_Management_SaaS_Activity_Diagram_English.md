# PelagoFit Activity Diagrams

**English version · Draft for review**

This document describes the main workflows across the platform based on [SRS v1.11](Gym_Management_SaaS_SRS_English.md) and the [use case diagrams](Gym_Management_SaaS_Use_Case_English.md). Each diagram starts at a filled circle and ends at a ringed circle. Diamonds mark decision points, and arrow labels show the branch conditions. The name at the start of each step identifies who performs it. PT stands for personal trainer. Each gym has its own data space, called a tenant. Branches of the same gym share a tenant.

| Diagrams | Business workflows |
| --- | --- |
| 1–2 | Access, membership registration, renewal, and expiration |
| 3–4 | Training, nutrition, body measurements, and personal logs |
| 5–6 | Gym operations, product catalog, consultations, and counter sales |
| 7–8 | Payments and reconciliation |
| 9–10 | Device synchronization, gym onboarding, and SaaS renewal |

## 1. Sign-in and access checks

```mermaid
flowchart TD
    S((●)) --> A["User: Sign in"]
    A --> B{"System: Did authentication succeed?"}
    B -->|No| C["System: Report the sign-in failure"]
    B -->|Yes| D["User: Open a feature or request data"]
    D --> E{"System: Do the role, tenant scope, and record permissions allow access?"}
    E -->|No| F["System: Deny the request"]
    E -->|Yes| G{"System: Does the account, membership, or subscription status allow the action?"}
    G -->|Yes| H["System: Fulfill the request within the granted permissions"]
    G -->|No| I["System: Apply the relevant restrictions. The gym administrator can still open the gym's billing page when its subscription is overdue"]
    C --> Z((◎))
    F --> Z
    H --> Z
    I --> Z
```

Members can access only their own records. Platform administrators can access subscription operations data within their granted permissions. The system checks these conditions on the server when processing the request. [Roles and tenants](Gym_Management_SaaS_SRS_English.md#3-stakeholders-and-user-roles) · [NFR-001–005](Gym_Management_SaaS_SRS_English.md#8-non-functional-requirements)

## 2. Membership registration, renewal, and expiration

```mermaid
flowchart TD
    S((●)) --> A{"System: Which workflow was triggered?"}
    A -->|Configure plans| PLAN["Gym administrator: Set the plan name, price, duration in months or years, and terms within their tenant"]
    PLAN --> Z
    A -->|New registration| B["Gym administrator or employee: Enter the member's details and create an account with the tenant prefix"]
    A -->|Renewal| C["Gym administrator or authorized employee: Open the member's profile and select Renew Membership"]
    B --> CHOOSE["Authorized user: Choose a membership plan from the list configured by the gym administrator. The system displays its price and duration"]
    C --> CHOOSE
    CHOOSE --> PAY{"Staff member: Choose a payment method"}
    PAY -->|Cash| CASH["Authorized employee: Receive the cash, enter the amount received, give change if needed, and confirm receipt"]
    PAY -->|Electronic| ONLINE["System: Verify the transaction as shown in diagram 7"]
    CASH --> D{"System: Has payment been confirmed and have the gym's approval requirements been met?"}
    ONLINE --> D
    D -->|Pending| E["System: Keep the request pending and check again when a result is available"]
    D -->|Requirements met| F["System: Activate the plan or update its expiration date and record the change"]
    F --> G["Member: View the status, expiration date, and time remaining"]
    A -->|Check expiration| H{"System: Has the plan expired?"}
    H -->|Yes| I["System: Mark the plan as expired, restrict access, and notify the member"]
    I --> L{"System: Has one month passed with the plan still expired?"}
    L -->|Yes| M["System: Permanently delete the account and related data under the retention policy"]
    L -->|Deletion date pending| N["System: Keep the data in the database"]
    H -->|No| J{"System: Are exactly 7 days remaining?"}
    J -->|Yes| K["System: Notify the member in the app and via SMS or linked Zalo when available"]
    J -->|No| Z((◎))
    E --> Z
    G --> Z
    M --> Z
    N --> Z
    K --> Z
```

When a membership payment is confirmed, the system records the transaction and revenue as shown in diagram 7. The system activates or renews the plan once the gym grants approval, if required. Employees select the plan at the price and duration published by the gym administrator, such as 1 or 3 months or 1, 2, or 3 years. The system manages memberships and PT services separately. If a person registers at another gym, that gym creates a separate account using its own tenant prefix. A valid renewal within one month of expiration preserves the account and its data. The system deletes data in accordance with the retention requirements in ASM-008. [FR-ADM-003–008](Gym_Management_SaaS_SRS_English.md#fr-adm-003) · [FR-MEM-001–008](Gym_Management_SaaS_SRS_English.md#45-membership-and-account-lifecycle)

## 3. Training sessions, meal plans, and PT change requests

```mermaid
flowchart TD
    S((●)) --> P{"User: Choose a workflow"}
    P -->|Manage schedules or meal plans| A["PT: Select a member profile"]
    P -->|Create a personal meal plan| C1["Member: Create a meal plan and choose the dates it applies to on their calendar"]
    C1 --> C2["System: Save the meal plan and show it on the member's calendar"]
    C2 --> Z
    P -->|Respond to a scheduled session| Q{"Member: Confirm, request a reschedule, or request cancellation?"}
    Q -->|Confirm| R["System: Record the member's confirmation"]
    Q -->|Request reschedule or cancellation| T{"Assigned PT: Approve the request?"}
    T -->|Yes| U["System: Update the session time or mark it as cancelled"]
    T -->|Declined or pending| V["System: Keep the current schedule"]
    P -->|Request a different PT| W["Member: Submit a report about their assigned PT"]
    W --> X["Gym administrator: Review the anonymous report"]
    A --> B{"System: Is the PT assigned to the member or granted additional permission?"}
    B -->|No| C["System: Deny the action"]
    B -->|Yes| D{"PT: What would you like to manage?"}
    D -->|Training sessions| E["PT: View the schedule, create, reschedule, or cancel sessions, and enter exercises and notes as needed"]
    D -->|Nutrition| L["PT: Open the Nutrition Calendar tab in the member's profile"]
    L --> M{"PT: Create a meal plan or edit one the member created?"}
    M -->|Create a meal plan| F["PT: Find and select foods. Enter serving sizes, grams, protein, carbohydrates, fat, and calories"]
    M -->|Edit a member-created plan| O{"System: Is the PT currently assigned to the member in the same tenant?"}
    O -->|No| C
    O -->|Yes| Y["PT: Review the meal plan, edit foods or serving sizes, and save it with a note"]
    Y --> Y1["System: Save the updated plan and notify the member"]
    Y1 --> Y2["Member: Open the updated plan and read the PT's note from the notification"]
    Y2 --> Z
    F --> N["System: Generate nutrition information from the data the PT entered"]
    E --> G["System: Save the content and display it on the PT's calendar"]
    N --> N1["PT: Choose the day, week, or month the meal plan applies to"]
    N1 --> G
    G --> H["Member: Open their training or nutrition calendar"]
    H --> I{"System: Is the PT package active and is the appropriate PT assigned?"}
    I -->|Yes| J["System: Show the member the content prepared by the PT"]
    I -->|No| K["System: Show the member's own meal plans and allow personal logging according to their permissions"]
    C --> Z((◎))
    J --> Z
    K --> Z
    R --> Z
    U --> Z
    V --> Z
    X --> Z
```

When the PT saves changes, the system keeps the member as the plan creator and records the PT as the editor. Changes apply to the planned meals. The system separately tracks foods eaten and actual calorie intake in the food log. **For review** (OQ-005), decide whether a member can have multiple PTs at the same time and how to assign a new PT after the gym administrator reviews the anonymous report. [FR-PT-001–009](Gym_Management_SaaS_SRS_English.md#42-personal-trainer-pt-requirements) · [FR-CUS-020–023](Gym_Management_SaaS_SRS_English.md#fr-cus-020) · [FR-PT-020–021](Gym_Management_SaaS_SRS_English.md#fr-pt-020)

## 4. Body measurements, personal logs, messaging, and AI assistance

```mermaid
flowchart TD
    S((●)) --> A{"User: Choose an action"}
    A -->|Record measurements| B{"System: Can the user update the member's profile?"}
    B -->|Yes| C["User entering measurements: Record values, units, and the time of measurement"]
    C --> D["System: Save the measurements and their source, update charts, and calculate derived metrics when sufficient data and an approved formula are available"]
    B -->|No| X["System: Deny the action"]
    A -->|View measurements or energy data| E["System: Display measurements, trends, or energy data within the user's permissions"]
    A -->|Record a personal log entry| F["Member with access to personal logging: Record meals, energy intake, and energy expenditure"]
    F --> G["System: Save the data entered by the member"]
    A -->|Sync energy expenditure| L["Compatible device or app: Sync data"]
    L --> M["System: Save the energy expenditure and its data source"]
    M --> Z
    A -->|Send a message| H{"System: Is the user a participant and authorized to access the conversation?"}
    H -->|Yes| I["System: Send the message and display conversation history within the user's permissions"]
    H -->|No| X
    A -->|Ask AI| J["Member: Submit a question"]
    J --> N["AI assistant: May use the member's own profile and measurements within the permitted scope"]
    N --> K["System: Display general suggestions, identify them as AI-generated, and state the scope of the guidance"]
    D --> Z((◎))
    E --> Z
    G --> Z
    I --> Z
    K --> Z
    X --> Z
```

Members can message their assigned PT. PTs and employees can message the gym administrator. Employees can enter body measurements only at a member's request or with the appropriate permission. Device measurements follow diagram 9. A suggestion from the AI becomes a PT-approved plan only after a PT reviews and explicitly approves it. Gym administrators can view conversation history only for conversations they participate in. **For review** (OQ-010), decide which members' measurements employees may enter. The selection of devices or apps for syncing energy expenditure will take place during integration design. [FR-CUS-007–012](Gym_Management_SaaS_SRS_English.md#fr-cus-007) · [FR-PT-010–013](Gym_Management_SaaS_SRS_English.md#fr-pt-010) · [FR-COM and FR-AI](Gym_Management_SaaS_SRS_English.md#47-communication-and-ai-assistant)

## 5. Gym operations

```mermaid
flowchart TD
    S((●)) --> A["Gym administrator, PT, or employee: Open an operations feature"]
    A --> B{"System: Do the user's role and permissions allow access?"}
    B -->|No| X["System: Deny the action"]
    B -->|Yes| C{"User: Choose a workflow"}
    C -->|Accounts and permissions| D["Gym administrator: Manage branches and PT and employee accounts, and grant or revoke permissions"]
    C -->|Attendance| E["PT or employee: Clock in or out using a device. An authorized user can enter the time manually when needed"]
    C -->|Schedules and payroll| F["PT or employee: View work schedules, attendance records, and payroll information within their permissions"]
    C -->|Monitoring and reporting| G["Gym administrator: View training schedules, attendance, revenue, or income and expenses, and record staff evaluations as needed"]
    C -->|Manage payroll and penalties| J["Gym administrator: Enter payroll figures by pay period and configure penalty types and amounts"]
    J --> H
    C -->|Staff notifications| K["System: Send notifications by SMS or by email when email is configured"]
    K --> Z
    D --> H["System: Save updates and log sensitive actions"]
    E --> I["System: Process attendance data as shown in diagram 9"]
    F --> Z((◎))
    G --> Z
    H --> Z
    I --> Z
    X --> Z
```

Gym revenue reflects confirmed payments. Reports show pending and cancelled orders separately. Regular employees can view private PT schedules only with explicit permission. The PT role can create training schedules and meal plans. Gym administrators enter payroll figures by pay period. **For review** (OQ-015), define how penalties are approved and appealed. [FR-EMP](Gym_Management_SaaS_SRS_English.md#43-regular-employee-requirements) · [FR-ADM](Gym_Management_SaaS_SRS_English.md#44-administrator-requirements) · [BR-004, 010, 015](Gym_Management_SaaS_SRS_English.md#5-business-rules)

## 6. Product browsing, consultations, and counter sales

```mermaid
flowchart TD
    S((●)) --> A{"User: Choose an action"}
    A -->|Browse products remotely| B["Member: Open the gym's catalog and select a branch if the gym has more than one"]
    B --> C["System: Display whether the product is in stock, its uses and benefits, who it is suitable for, and any usage precautions"]
    C --> D{"Member: Need a consultation?"}
    D -->|No| Z((◎))
    D -->|Yes| E["Member: Select Get Advice on the product page"]
    E --> F{"System: Is it within the gym's configured consultation hours?"}
    F -->|No| G["System: Display the next consultation hours and invite the member to contact the gym again"]
    F -->|Yes| H{"System: Is an advisor available to chat?"}
    H -->|Yes| I{"Member: Choose chat or request a callback"}
    H -->|No| K["Member: Request a callback and confirm their phone number"]
    I -->|Chat| J["Advisor: Chat with the member in the app"]
    I -->|Callback| K
    K --> L["Advisor: Receive the request and call the confirmed number"]
    A -->|Sell at the counter| M{"System: Is the employee authorized to make counter sales?"}
    M -->|No| X["System: Deny the action"]
    M -->|Yes| N["Employee: Select Create Order, choose products, and enter quantities"]
    N --> O{"System: Does the branch have sufficient stock?"}
    O -->|No| P["System: Report that the requested quantity is unavailable"]
    O -->|Yes| Q["System: Reserve the stock and create an order pending payment"]
    Q --> PM{"Employee: Choose a payment method"}
    PM -->|QR| R["Employee: Display or print a slip with a QR code for the customer to scan at the counter"]
    PM -->|Cash| CASH["Authorized employee: Enter the amount received, view the change due, and confirm receipt"]
    R --> T{"System: Has payment been confirmed as shown in diagram 7?"}
    CASH --> T
    T -->|Paid| U["System: Mark the order as paid, issue the sales receipt, and deduct stock once. Update sales history, revenue reports, and the member's purchase history if the order is linked to their account"]
    U --> V["Employee: Hand over the products and record the handoff"]
    V --> W["System: Complete the order"]
    T -->|Unconfirmed| AA["System: Keep the order pending or handle expiration and reconciliation as needed"]
    A -->|Manage catalog and inventory| AB{"System: Is the user authorized to perform the action?"}
    AB -->|No| X
    AB -->|Yes| AC["Authorized user: Update products or stock within their permissions"]
    A -->|Configure consultation hours| AD{"System: Is the user an administrator for the tenant?"}
    AD -->|Yes| AE["Gym administrator: Set consultation days and hours in the gym's local time"]
    AD -->|No| X
    AE --> Z
    G --> Z
    J --> Z
    L --> Z
    P --> Z
    W --> Z
    AA --> Z
    AC --> Z
    X --> Z
```

Customers can browse products and ask whether a product suits their goals or physical condition. A consultation request shares only the necessary product and contact details with authorized gym staff. When a QR code expires or an employee cancels an order, the system releases the reserved stock after confirming the order is unpaid. The system sends late or mismatched transactions for reconciliation. [FR-ORD-001–013](Gym_Management_SaaS_SRS_English.md#46-product-and-order-management) · [BR-011, 012, 016, 020](Gym_Management_SaaS_SRS_English.md#5-business-rules)

## 7. Payments

```mermaid
flowchart TD
    S((●)) --> A{"Payer: Select what to pay for"}
    A -->|Membership payment from diagram 2| MEM["New registration: Use the newly created member account. Renewal: Use the existing account"]
    MEM --> METHOD{"Staff member: Which payment method was selected in diagram 2?"}
    METHOD -->|Cash at the counter| CASH
    METHOD -->|Electronic| B["System: Identify the gym receiving payment for the membership or separately sold PT package"]
    A -->|Electronic payment for a PT package| B
    A -->|Product purchase at the counter| R{"Employee: Choose QR or cash?"}
    R -->|QR| QR["Customer: Scan the order's QR code provided by the employee"]
    R -->|Cash| CASH["Authorized employee: Check that the amount due can be paid, enter the cash received, and view the change due"]
    CASH --> CP{"Employee: Has the full amount been received and confirmed?"}
    CP -->|Yes| CJ["System: Record the payment and who collected it, and record revenue for the amount due exactly once. Update the relevant purchase, registration, or renewal history"]
    CP -->|No| CZ["System: Keep the payment pending"]
    CJ --> Z
    CZ --> Z
    A -->|Gym pays the PelagoFit software fee| C["System: Identify the onboarding request or renewal invoice and the SaaS provider's receiving account"]
    B --> M["Member: Choose VNPay, MoMo, bank transfer, QR, or compatible POS"]
    C --> N["Gym: Pay by direct bank transfer or VietQR"]
    M --> P{"System: Is the amount due still eligible for payment?"}
    QR --> P
    N --> P
    P -->|No| Q["System: Report that the amount due is unavailable for payment"]
    P -->|Yes| D{"System: Is the outcome of a previous payment attempt still unknown?"}
    D -->|Yes| E["System: Query and reconcile the previous attempt"]
    D -->|No| F["Payer: Pay using the selected method"]
    E --> G{"System: What is the result after verification and matching against the amount due?"}
    F --> G
    G -->|Successful and matched| J["System: Mark as paid, save the payment history, and record revenue exactly once. Apply entitlements under the relevant policy"]
    G -->|Failed or cancelled| K["System: Show the outcome. Allow another attempt if the amount due remains eligible for payment"]
    G -->|Pending, unknown, or mismatched| L["System: Keep the payment pending or send it for reconciliation. Block another payment attempt while the outcome is unknown"]
    J --> Z((◎))
    K --> Z
    L --> Z
    Q --> Z
```

For webhook-based payments, the system records the payment in the successful payment history and recognizes revenue only after authenticating the success notification and matching it to the amount due. Scanning a QR code starts the payment. The system tracks pending, failed, and mismatched transactions by status so they can be resolved. Where applicable, the system can also verify a payment by querying the payment gateway or matching it to a bank or POS transaction. For counter QR payments, the system uses IPN for VNPay or a webhook from the bank or integration provider for VietQR. For a product order in diagram 6, the system records the payment against the correct order and issues a sales receipt before handing over the products. Employees can view or reprint the same receipt. For a membership payment in diagram 2, the system records the payment against the corresponding registration or renewal, updates the member's payment history, and records revenue for the gym. For SaaS fees, the platform owner reconciles direct transfers. The system authenticates bank or VietQR integration provider webhooks and matches them to the payment request. The system checks the recipient, transaction reference, amount, and currency. Membership or PT entitlements are granted or renewed once payment has been confirmed and registration approved, if required. SaaS fees are accounted for separately from the gym's membership revenue. [FR-PAY-001–007](Gym_Management_SaaS_SRS_English.md#48-payments-and-reconciliation) · [BR-019–021](Gym_Management_SaaS_SRS_English.md#5-business-rules)

If PelagoFit encounters a transient error while processing an authenticated payment webhook, the system allows at least 3 automatic retries after the initial attempt and stops once processing succeeds. Every retry for the same transaction uses the same idempotency key, including when the payment gateway resends the notification. The system reprocesses the existing notification, retains the original payment request, and records the payment only once. If the error persists after the retry limit, the system sends the payment for reconciliation. This rule applies to webhook-based payments for product orders, memberships, PT services, and SaaS fees. [FR-PAY-004](Gym_Management_SaaS_SRS_English.md#fr-pay-004)

## 8. Payment reconciliation

```mermaid
flowchart TD
    S((●)) --> A["System: Match payments against verified results from the payment gateway, bank, or POS"]
    A --> B{"System: Is there a discrepancy?"}
    B -->|Yes| C["Authorized administrator: Investigate and resolve the discrepancy within their scope of responsibility"]
    B -->|No| D["System: Save the reconciliation result"]
    C --> D
    D --> Z((◎))
```

Gym administrators handle payments for their own gyms. Reports break out revenue from new memberships, renewals, and product sales, and show amounts collected by payment method, such as cash or QR. At the end of a shift, an authorized user can compare the shift's recorded cash total with the cash on hand at the counter. Platform administrators handle SaaS fee payments. Both payment workflows follow the no-refund policy. [FR-PAY-005–007](Gym_Management_SaaS_SRS_English.md#fr-pay-005)

## 9. Device registration and synchronization

```mermaid
flowchart TD
    S((●)) --> A["Gym administrator: Check the device model, firmware, and protocol"]
    A --> B{"System: Is the device compatible and able to connect?"}
    B -->|No| C["Authorized user: Enter data manually when needed. The system retains the data source"]
    B -->|Yes| D["Gym administrator: Register the device for the tenant, test connectivity, and monitor its status"]
    D --> E["Device: Send attendance events, measurements, or POS transactions"]
    E --> F{"System: Is the source valid and does it match the registered tenant?"}
    F -->|No| G["System: Reject the data"]
    F -->|Yes| H{"System: Has this event already been recorded from this or another source?"}
    H -->|Yes| I["System: Keep the existing record and count transactions reported by both POS and the payment gateway only once"]
    H -->|No| J{"System: Is the data valid and can it be matched according to the event type?"}
    J -->|Yes| K["System: Record the data with its source and timestamp. Link a POS transaction to its order when a matching reference is found"]
    J -->|No| L["System: Queue the data for review"]
    L --> M{"Authorized user: Has the record been verified?"}
    M -->|Yes| O["Authorized user: Confirm the data and link the record after review"]
    O --> H
    M -->|No| N["System: Keep the record pending review"]
    C --> Z((◎))
    G --> Z
    I --> Z
    K --> Z
    N --> Z
```

When a device loses connectivity, the system displays the error and the most recent sync. An authorized user can enter data manually when needed. When the connection is restored, the system resumes syncing and checks for duplicates, including against manually entered data. The three priority device categories are access control devices, POS devices, and body composition analyzers. **For review** (OQ-009), confirm the specific device models, firmware, and protocols. [FR-DEV-001–006](Gym_Management_SaaS_SRS_English.md#49-automatic-device-connectivity) · [BR-022](Gym_Management_SaaS_SRS_English.md#5-business-rules)

## 10. Gym onboarding and SaaS renewal

```mermaid
flowchart TD
    S((●)) --> A{"Gym: Register for the first time or renew?"}
    A -->|New registration| B{"Gym: Choose an onboarding method"}
    B -->|Direct bank transfer| C["Gym: Transfer funds to the SaaS provider's bank account"]
    C --> D{"Platform owner: Has the payment been reconciled and the tenant name confirmed as available?"}
    D -->|Yes| E["Platform owner: Create a tenant and one administrator account. Send an invitation through the agreed channel"]
    D -->|No| X["Platform owner: Keep the request pending or resolve the discrepancy"]
    B -->|Self-service registration| F["Gym: Enter an email address, phone number, tenant name, and business details"]
    F --> G{"System: Is the tenant name available?"}
    G -->|No| H["Gym: Choose a different name"]
    H --> F
    G -->|Yes| I["System: Reserve the name and create a VietQR payment request with a unique reference"]
    I --> J["Gym: Scan the VietQR code and transfer funds"]
    J --> K{"System: What is the payment verification result?"}
    K -->|Reliable result unavailable| L["System: Wait for confirmation and check the current payment attempt as shown in diagram 7"]
    K -->|Confirmed failure or cancellation| FAILED["System: Report the outcome. Allow another attempt when the previous one has ended and the registration request is still valid"]
    K -->|Mismatched or late transaction| REVIEW["System: Send the transaction for reconciliation"]
    K -->|Successful and matches a valid request| M["System: Create one tenant and one administrator account. Send an email with a single-use activation link"]
    E --> N["Gym administrator: Set a password, sign in, and create PT and employee accounts"]
    M --> N
    A -->|Renewal| O["Gym administrator: Open the annual invoice and choose direct bank transfer or VietQR"]
    O --> P{"System: Has the renewal payment been verified?"}
    P -->|Yes| Q["System: Extend or restore access to the existing tenant once"]
    P -->|No| R["System: Track the outstanding balance, send reminders, and apply the overdue policy when applicable"]
    N --> Z((◎))
    X --> Z
    L --> Z
    FAILED --> Z
    REVIEW --> Z
    Q --> Z
    R --> Z
```

Both onboarding workflows check the tenant name and grant access only after payment has been verified. VietQR payment webhooks follow the retry rule in diagram 7. When a webhook or invitation is resent, the system reuses the tenant and account already created. This draft keeps one free month at the start of the first term, followed by 12 prepaid months. Outstanding SaaS fees affect the gym's access. Member records continue to follow the retention and deletion timelines in diagram 2. **Decisions pending** include the VietQR integration provider, annual pricing, usage limits, and the grace period. [FR-SAA-001–009](Gym_Management_SaaS_SRS_English.md#410-platform-administrator-and-saas-subscription-management) · [BR-021, 025–026](Gym_Management_SaaS_SRS_English.md#5-business-rules)

Outstanding business decisions and questions are listed in [SRS section 10](Gym_Management_SaaS_SRS_English.md#10-open-questions).
