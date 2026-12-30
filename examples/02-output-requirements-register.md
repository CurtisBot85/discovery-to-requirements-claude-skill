# Requirements Register: Northstar Supply Co. - ERP, WMS, and Customer Order Portal Implementation

> **Worked example.** This is the output produced by running `02-discovery-to-requirements` on `01-sample-discovery-transcript.md`. Northstar Supply Co. and all people and figures are fictional. This is a draft for client review; priorities marked "(inferred)" must be confirmed.

| Field | Value |
|---|---|
| Source | DS-02 discovery call transcript (verbatim) |
| Session date | Tuesday, March 3 (sample project timeline) |
| Participants | Maya Chen (Implementation Lead), Daniel Ortiz (Solutions Consultant), Rick Halvorsen (VP Operations, Sponsor), Priya Shah (Customer Service Manager), Tom Becker (Warehouse Supervisor), Angela Ruiz (Controller, joined 00:31) |
| Prepared by | Draft generated for review |
| Status | Draft - pending client review |

## 1. Summary

The session covered order capture, the customer portal, pricing, credit holds, warehouse picking and receiving, backorders and transfers, invoicing and EDI, returns, reporting, portal access, and data quality. 30 requirements were captured: 11 Must, 14 Should, 4 Could, and 1 Won't (this phase). The dominant themes are reducing manual order entry and status inquiries through a self-service portal, preventing credit-held orders from being picked, improving inventory accuracy with barcode scanning, and eliminating spreadsheet-based pricing and reporting. Key risks are the fixed July go-live ahead of the September busy season, pricing data split between the legacy system and sales spreadsheets, and unresolved IT security decisions (single sign-on) because the IT manager was absent.

## 2. Requirements Register

| REQ ID | Requirement Statement | Type | Process Area | Priority (MoSCoW) | Source (Speaker, Ref) | Source Quote | Notes |
|---|---|---|---|---|---|---|---|
| REQ-001 | The solution shall be live no later than July, ahead of the September busy season. | Non-functional | Program | Must | Rick Halvorsen, 00:01 | "we need to be live well before then. July at the latest." | Constraint on all scope decisions. See CON-01. |
| REQ-002 | The solution shall meet requirements with standard functionality wherever standard functionality is sufficient. | Non-functional | Program | Should (inferred) | Rick Halvorsen, 00:01 | "If the standard system does it, we use the standard system." | Design principle rather than a feature. Confirm weight with sponsor. |
| REQ-003 | The customer portal shall allow customers to view the status of their own orders. | Functional | Order-to-Cash | Must | Priya Shah, 00:07 | "It would be huge if customers could see their own order status, tracking numbers, and invoices online. That's the main thing we want from a portal." | Priority based on "main thing we want". |
| REQ-004 | The customer portal shall allow customers to view shipment tracking numbers for their own orders. | Functional | Order-to-Cash | Must | Priya Shah, 00:07 | "see their own order status, tracking numbers, and invoices online" | Split from REQ-003. |
| REQ-005 | The customer portal shall allow customers to view and download their own invoices. | Functional | Order-to-Cash | Must | Priya Shah, 00:07 | "see their own order status, tracking numbers, and invoices online" | Split from REQ-003. |
| REQ-006 | The customer portal shall allow customers to place orders themselves. | Functional | Order-to-Cash | Should | Rick Halvorsen, 00:09 | "if they can place the order themselves in the portal, even better." | "Even better" indicates important but secondary to visibility. Confirm. |
| REQ-007 | The customer portal shall display each customer's contract or customer-specific pricing. | Functional | Order-to-Cash | Must | Priya Shah, 00:09 | "they need to see their own pricing... If the portal shows list price, they'll just call us anyway." | Depends on consolidated pricing (REQ-011). |
| REQ-008 | The system shall support cross-referencing customer part numbers to Northstar item numbers during order entry. | Functional | Order-to-Cash | Should (inferred) | Priya Shah, 00:03; 00:05 | "customers use their own part numbers"; "their part number was mapped to the wrong item." | Inferred from pain point and error example. Confirm priority. |
| REQ-009 | The system shall place a sales order on credit hold when the customer is over its credit limit or has invoices more than 60 days past due. | Functional | Order-to-Cash | Should (inferred) | Priya Shah, 00:12 | "If the customer is over their credit limit or has invoices past sixty days, the order goes on hold." | Describes current rule; assumed to continue. Confirm rule and thresholds. |
| REQ-010 | Authorized finance users shall be able to see orders placed on credit hold as soon as the hold occurs. | Functional | Order-to-Cash | Must | Angela Ruiz, 00:33 | "We need to see holds as they happen" | Replaces next-morning report. |
| REQ-011 | The system shall maintain all customer-specific and contract pricing in one place, replacing pricing maintained in sales spreadsheets. | Data | Order-to-Cash | Should (inferred) | Priya Shah, 00:11; Angela Ruiz, 00:31 | "sales keeps some special pricing in spreadsheets"; "customer-specific deals in spreadsheets that sales maintains." | Confirm ownership of pricing maintenance. |
| REQ-012 | The system shall record an audit trail of who released a credit hold, when, and the reason. | Security/Access | Order-to-Cash | Must | Angela Ruiz, 00:33 | "I want an audit trail of who released a hold and why." | |
| REQ-013 | The system shall prevent pick tickets from being printed or released for orders on credit hold. | Functional | Inventory/WMS | Must | Tom Becker, 00:13 | "Sometimes the pick ticket prints anyway." | Control requirement derived from reported failure. |
| REQ-014 | The WMS shall support barcode scanning of the item and bin location during picking to validate picks. | Functional | Inventory/WMS | Should | Tom Becker, 00:16 | "If we could scan the item and the bin when we pick, we'd catch wrong-item picks before they ship." | Hardware (scanners, label printers) not yet discussed. See OQ-05. |
| REQ-015 | The WMS shall support barcode scanning during receiving against purchase orders. | Functional | Inventory/WMS | Should (inferred) | Tom Becker, 00:16 | "Receiving too, we receive against paper PO copies." | Confirm priority. |
| REQ-016 | The system shall store a ship-complete-only preference on the customer record and apply it to order fulfillment. | Functional | Order-to-Cash | Should (inferred) | Priya Shah, 00:18 | "they tell us "ship complete only." We track that in the customer notes, which people forget to read." | Confirm whether preference applies at customer, ship-to, or order level. |
| REQ-017 | The system shall support inventory transfers between the Columbus and Dayton warehouses within the system. | Functional | Inventory/WMS | Should (inferred) | Tom Becker, 00:19 | "someone emails and someone creates a transfer in a spreadsheet." | Confirm transfer workflow and in-transit tracking. |
| REQ-018 | The system shall support invoicing customers via EDI through the existing third-party EDI service. | Integration | Order-to-Cash | Must | Priya Shah, 00:21; Rick Halvorsen, 00:23 | "EDI is a must for those accounts." | Prefer standard connector (CON-02). |
| REQ-019 | The system shall support a return merchandise authorization (RMA) process that links the customer return, warehouse receipt, and credit memo. | Functional | Order-to-Cash | Should (inferred) | Priya Shah, 00:24 | "we issue an RMA number from an Excel log... It can take two weeks. Sometimes the credit never gets created." | Confirm priority and approval steps. |
| REQ-020 | The system shall produce sales and margin reporting by customer and by product line. | Reporting | Reporting | Should | Angela Ruiz, 00:35 | "I'd like margin by customer and product line" | Depends on consistent cost allocation (REQ-021). |
| REQ-021 | The system shall allocate freight and landed cost consistently so that margin reporting is accurate. | Functional | Record-to-Report | Should (inferred) | Angela Ruiz, 00:35 | "Margin is sometimes wrong because freight and landed cost aren't allocated consistently." | Allocation method not defined. See OQ-08. |
| REQ-022 | The system shall provide a weekly executive dashboard showing orders, backlog, on-time shipping, and inventory. | Reporting | Reporting | Should (inferred) | Rick Halvorsen, 00:38 | "I want a dashboard I can look at every Monday: orders, backlog, on-time shipping, and inventory." | Sponsor request; confirm priority and KPI definitions. |
| REQ-023 | The system shall support lot tracking for applicable items, including association of mill certificates to lots. | Functional | Inventory/WMS | Could (inferred) | Tom Becker, 00:40; Priya Shah, 00:42 | "Some items are lot tracked, like alloys with mill certs." | Lot tracking itself may be required for traceability; online certificate access is deferred (REQ-024). Confirm. |
| REQ-024 | Mill certificates shall be available to customers online. | Functional | Order-to-Cash | Won't (this phase) | Priya Shah, 00:42 | "It would be nice if they were available online, but it's not a go-live thing." | Future phase. |
| REQ-025 | The customer portal shall support multiple users per customer account with different access levels, including invoice-only access for accounts payable contacts. | Security/Access | Order-to-Cash | Should (inferred) | Priya Shah, 00:44 | "a few want their AP person to see invoices only. So we'd need different access levels." | |
| REQ-026 | The customer portal shall restrict each customer user to data belonging to its own account. | Security/Access | Platform/IT | Must | Angela Ruiz, 00:46 | "Customers can't see anything outside their own account, obviously." | |
| REQ-027 | The customer portal may support single sign-on. | Technical | Platform/IT | Could (inferred) | Angela Ruiz, 00:46 | "Greg in IT should weigh in on single sign-on." | Requirement not confirmed; IT manager absent. See OQ-10. |
| REQ-028 | The system may convert a sales quote into a sales order without re-keying. | Functional | Order-to-Cash | Could | Priya Shah, 00:50 | "If a quote could turn into an order without re-keying, that would save time. Not critical, but nice." | |
| REQ-029 | The system may print shipping labels for the three carriers used. | Integration | Inventory/WMS | Could (inferred) | Tom Becker, 00:52 | "If the new system could print labels, great." | Carrier names and volumes not captured. See OQ-11. |
| REQ-030 | Customer master data shall be de-duplicated before migration to the new system. | Data | Data Migration | Must (inferred) | Angela Ruiz, 00:56 | "Customer master is messy. Duplicates everywhere." | Data readiness item; confirm acceptance criteria. |

## 3. Priority Summary

| Priority | Count | REQ IDs |
|---|---|---|
| Must | 11 | REQ-001, REQ-003, REQ-004, REQ-005, REQ-007, REQ-010, REQ-012, REQ-013, REQ-018, REQ-026, REQ-030 |
| Should | 14 | REQ-002, REQ-006, REQ-008, REQ-009, REQ-011, REQ-014, REQ-015, REQ-016, REQ-017, REQ-019, REQ-020, REQ-021, REQ-022, REQ-025 |
| Could | 4 | REQ-023, REQ-027, REQ-028, REQ-029 |
| Won't (this phase) | 1 | REQ-024 |
| **Total** | **30** | |

## 4. Assumptions Log

| ASM ID | Assumption | Related REQ IDs | Validate With |
|---|---|---|---|
| ASM-01 | Current credit hold rules (over credit limit or invoices past 60 days) will continue in the new system. | REQ-009 | Angela Ruiz |
| ASM-02 | Order status visibility, tracking, and invoices are the minimum portal scope for go-live; portal ordering may follow. | REQ-003 to REQ-006 | Rick Halvorsen |
| ASM-03 | Both warehouses (Columbus and Dayton) are in scope for go-live. | REQ-014, REQ-017 | Rick Halvorsen, Tom Becker |
| ASM-04 | The existing third-party EDI service will be retained. | REQ-018 | Rick Halvorsen, IT |
| ASM-05 | Training needs raised by the sponsor will be addressed in the training plan rather than as a system requirement. | - | Rick Halvorsen |

## 5. Open Questions Log

| OQ ID | Question | Why It Matters | Owner (suggested) | Related REQ IDs |
|---|---|---|---|---|
| OQ-01 | What share of orders should the portal be expected to capture in the first year, and which accounts will pilot it? | Sizes portal scope and adoption plan | Priya Shah | REQ-006 |
| OQ-02 | Should customer part number cross-references be maintained by customer service, and can customers supply a cross-reference list? | Determines data setup effort and error reduction | Priya Shah | REQ-008 |
| OQ-03 | Are credit hold thresholds the same for all customers, and who is authorized to release holds? | Defines rules and permissions | Angela Ruiz | REQ-009, REQ-012 |
| OQ-04 | Who owns customer-specific pricing, and how many pricing agreements exist in spreadsheets? | Determines data cleansing and migration effort | Angela Ruiz, Sales | REQ-007, REQ-011 |
| OQ-05 | Will barcode scanners and label printers be purchased, and is warehouse Wi-Fi coverage adequate? | Hardware and infrastructure dependency for scanning | Tom Becker, IT | REQ-014, REQ-015 |
| OQ-06 | What is the target inventory accuracy after go-live? | Provides a measurable success criterion | Tom Becker | REQ-014 |
| OQ-07 | How should ship-complete be applied: by customer, ship-to, or individual order? | Determines configuration | Priya Shah | REQ-016 |
| OQ-08 | How should freight and landed cost be allocated (by weight, value, or units)? | Required for accurate margin reporting | Angela Ruiz | REQ-020, REQ-021 |
| OQ-09 | How is "on-time shipping" defined (against requested date, promised date, or ship date)? | KPI definition for dashboard | Rick Halvorsen | REQ-022 |
| OQ-10 | Is single sign-on required for portal users, and what identity provider is used? | Security design | Greg (IT Manager) | REQ-027 |
| OQ-11 | Which three carriers are used, and what share of shipments goes by each? | Determines shipping integration approach | Tom Becker | REQ-029 |
| OQ-12 | Is lot traceability required for compliance by aerospace or medical customers? | May raise lot tracking from Could to Must | Priya Shah, Tom Becker | REQ-023 |
| OQ-13 | What are the acceptance criteria for customer master de-duplication? | Defines migration readiness | Angela Ruiz | REQ-030 |
| OQ-14 | What replenishment approach is expected (min/max, reorder point)? Purchasing was not present. | Replenishment discussed only briefly | Purchasing Manager | - |

## 6. Decisions and Constraints

| ID | Type (Decision / Constraint) | Statement | Source |
|---|---|---|---|
| CON-01 | Constraint | Go-live must be no later than July, before the September busy season. | Rick Halvorsen, 00:01 |
| CON-02 | Constraint | Custom integrations should be avoided unless necessary; use a standard connector for the EDI provider if available. | Rick Halvorsen, 00:49 |
| DEC-01 | Decision | Standard functionality is preferred over custom development. | Rick Halvorsen, 00:01 |
| DEC-02 | Decision | Online access to mill certificates is not required for go-live. | Priya Shah, 00:42 |
| DEC-03 | Decision | Follow-up sessions will be scheduled with purchasing and IT. | Maya Chen, 00:57 |

## 7. Conflicts and Ambiguities

| # | Issue | Statements Involved | Suggested Resolution Path |
|---|---|---|---|
| 1 | Portal priority: visibility described as "the main thing", ordering as "even better". | Priya Shah, 00:07; Rick Halvorsen, 00:09 | Confirm with sponsor whether portal ordering is required for go-live. |
| 2 | Pricing sources: contract pricing in legacy system vs special deals in sales spreadsheets. | Priya Shah, 00:11; Angela Ruiz, 00:31 | Inventory pricing sources and agree on a single system of record. |
| 3 | Lot tracking: operational need vs deferred online certificate access. | Tom Becker, 00:40; Priya Shah, 00:42 | Confirm whether lot tracking is required for traceability at go-live (OQ-12). |
| 4 | Order channel percentages are estimates ("I'd guess"). | Priya Shah, 00:03 | Request order volume report by channel. |

## 8. Out of Scope or Future Phase

- Online availability of mill certificates for customers (Priya Shah, 00:42) - see REQ-024.

## 9. Pain Points Noted (Not Yet Requirements)

| # | Pain Point | Source | Suggested Follow-up |
|---|---|---|---|
| 1 | Warehouse locations are labeled, but some bins have two labels. | Tom Becker, 00:14 | Add bin labeling and relabeling to warehouse readiness plan. |
| 2 | Inventory count in January was off on about 12 percent of items. | Tom Becker, 00:14 | Use as baseline for inventory accuracy KPI. |
| 3 | Replenishment relies on gut feel and an outdated min/max list. | Tom Becker, 00:40 | Cover in purchasing discovery session (OQ-14). |
| 4 | Staff have used the legacy system for fifteen years; training must be practical. | Rick Halvorsen, 00:55 | Address in role-based training plan. |
| 5 | Customer service receives 40 to 50 status inquiries per day. | Priya Shah, 00:07 | Use as baseline for portal value measurement. |
