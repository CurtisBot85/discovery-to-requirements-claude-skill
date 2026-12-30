# Northstar Supply Co. - Discovery Call Transcript (Sample)

> **Fictional sample.** Northstar Supply Co. and every person, system, and figure in this transcript are invented for training purposes. Any resemblance to real companies or people is coincidental.

**Project:** ERP, WMS, and Customer Order Portal Implementation
**Session:** DS-02 - Order-to-Cash and Inventory Discovery
**Date:** Tuesday, March 3 (sample project timeline)
**Attendees:**
- **Maya Chen** - Implementation Lead, delivery team (facilitator)
- **Daniel Ortiz** - Solutions Consultant, delivery team
- **Rick Halvorsen** - VP Operations, Northstar Supply Co. (executive sponsor)
- **Priya Shah** - Customer Service Manager, Northstar Supply Co.
- **Tom Becker** - Warehouse Supervisor, Northstar Supply Co. (Columbus DC)
- **Angela Ruiz** - Controller, Northstar Supply Co. (joined at 00:31)

---

**[00:00] Maya Chen:** Thanks, everyone. Today we want to walk through how an order moves from the customer to cash, and how inventory supports that. We'll record for notes only. Rick, anything to add?

**[00:01] Rick Halvorsen:** We're heading into busy season in September, so we need to be live well before then. July at the latest. And I don't want a science project. If the standard system does it, we use the standard system.

**[00:02] Maya Chen:** Understood. Priya, walk us through what happens when a customer places an order today?

**[00:03] Priya Shah:** Most orders still come in by phone or email. I'd guess maybe sixty percent email, twenty-five percent phone, the rest fax or outside reps sending spreadsheets. Someone reads the email, figures out the customer, looks up the part numbers, because customers use their own part numbers, and keys it into the old system. Eight people do that.

**[00:05] Priya Shah:** A clean order takes maybe five minutes. An email with a PDF where the part numbers don't match, fifteen or twenty, plus a call back. And we make mistakes. Last month we shipped the wrong gauge of stainless tubing to Dayton because their part number was mapped to the wrong item.

**[00:07] Priya Shah:** Customers ask about status constantly. "Where's my order, did it ship, can you send the invoice." Forty or fifty a day. It would be huge if customers could see their own order status, tracking numbers, and invoices online. That's the main thing we want from a portal.

**[00:09] Rick Halvorsen:** And if they can place the order themselves in the portal, even better. The big accounts have been asking.

**[00:09] Priya Shah:** But they need to see their own pricing. A lot of customers have contract pricing. If the portal shows list price, they'll just call us anyway.

**[00:11] Priya Shah:** Contract pricing is in the old system, mostly. But sales keeps some special pricing in spreadsheets.

**[00:12] Priya Shah:** After entry, the order goes to credit check. If the customer is over their credit limit or has invoices past sixty days, the order goes on hold. Angela's team releases holds, but sometimes they don't see them until the next day.

**[00:13] Tom Becker:** And we don't always know it's on hold. Sometimes the pick ticket prints anyway.

**[00:14] Tom Becker:** We print pick tickets in batches, twice a day. Pickers walk the aisles with paper. Two warehouses, Columbus and Dayton. Locations are labeled, but some bins have two labels. We did a count in January and were off on about twelve percent of items.

**[00:16] Tom Becker:** No scanners, all paper. If we could scan the item and the bin when we pick, we'd catch wrong-item picks before they ship. Receiving too, we receive against paper PO copies.

**[00:18] Priya Shah:** Backorders: we ship the rest when it comes in. Some customers hate partial shipments because they pay freight twice, so they tell us "ship complete only." We track that in the customer notes, which people forget to read.

**[00:19] Tom Becker:** Transfers are manual. If Dayton is out and Columbus has it, someone emails and someone creates a transfer in a spreadsheet.

**[00:21] Priya Shah:** Invoices print after shipment and get mailed, or emailed as PDFs. Some big customers want invoices through EDI. Three customers are on EDI today through a third-party service, and two more say they'll require it next year.

**[00:23] Rick Halvorsen:** EDI is a must for those accounts.

**[00:24] Priya Shah:** Returns: we issue an RMA number from an Excel log, the warehouse receives it, and accounting creates the credit. It can take two weeks. Sometimes the credit never gets created.

**[00:26] Tom Becker:** Side note, the break room coffee machine is broken again. Sorry, go ahead.

**[00:31] Angela Ruiz:** Sorry I'm late, month-end close. There are customer-specific deals in spreadsheets that sales maintains. We find out when the invoice doesn't match the customer's PO price, then issue a credit. A few times a week.

**[00:33] Angela Ruiz:** Credit holds: we run a report every morning. Orders entered after that sit until the next day. We need to see holds as they happen, and I want an audit trail of who released a hold and why.

**[00:35] Angela Ruiz:** I spend the first three days of every month building the sales and margin report in Excel. Margin is sometimes wrong because freight and landed cost aren't allocated consistently. I'd like margin by customer and product line, and to close and report within five business days. Right now it's eight or nine.

**[00:38] Rick Halvorsen:** And I want a dashboard I can look at every Monday: orders, backlog, on-time shipping, and inventory.

**[00:40] Tom Becker:** Replenishment is gut feel and a min/max list that hasn't been updated in two years. Some items are lot tracked, like alloys with mill certs. We keep the certs in a filing cabinet.

**[00:42] Priya Shah:** Aerospace and medical customers ask for mill certs. It would be nice if they were available online, but it's not a go-live thing.

**[00:44] Priya Shah:** Portal users are mostly buyers. Some customers have several buyers, and a few want their AP person to see invoices only. So we'd need different access levels.

**[00:46] Angela Ruiz:** Customers can't see anything outside their own account, obviously. Greg in IT should weigh in on single sign-on. He's out this week.

**[00:49] Rick Halvorsen:** I'd rather not add custom integrations unless we have to. If there's a standard connector for the EDI provider, use that.

**[00:50] Priya Shah:** Quotes are in Word documents. If a quote could turn into an order without re-keying, that would save time. Not critical, but nice.

**[00:52] Tom Becker:** Shipping labels are printed from each of three carrier websites. If the new system could print labels, great.

**[00:55] Rick Halvorsen:** Training. My people have used the old system for fifteen years. Training has to be practical.

**[00:56] Angela Ruiz:** And data. Customer master is messy. Duplicates everywhere.

**[00:57] Maya Chen:** Thank you. We'll send notes and a draft requirements list by Friday, and set up a session with purchasing and IT.

**[00:58] End of recording.**
