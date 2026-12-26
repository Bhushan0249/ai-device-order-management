<div align="center">
  <img src="images/hero.png" alt="AI Device Order Management, a ServiceNow scoped application" width="100%">
</div>

<p align="center">
  <img alt="ServiceNow" src="https://img.shields.io/badge/ServiceNow-PDI-62D84E?style=for-the-badge&labelColor=0B1C26">
  <img alt="Automated Test Framework" src="https://img.shields.io/badge/ATF-9%20tests%20passing-62D84E?style=for-the-badge&labelColor=0B1C26">
  <img alt="REST" src="https://img.shields.io/badge/REST-inbound%20and%20outbound-3BD6D0?style=for-the-badge&labelColor=0B1C26">
</p>

<p align="center">
  <a href="#the-problem">The problem</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#order-lifecycle">Lifecycle</a> ·
  <a href="#data-model">Data model</a> ·
  <a href="#security-model">Security</a> ·
  <a href="#integrations">Integrations</a> ·
  <a href="#dashboard">Dashboard</a> ·
  <a href="#testing">Testing</a> ·
  <a href="#platform-topics-in-depth">Platform topics</a>
</p>

I am a ServiceNow developer with about two years of professional experience, and I built this app on my own Personal Developer Instance to go deeper than the day to day tickets. It answers a small but real problem: when a company buys AI hardware, the order starts in an email and ends in a spreadsheet, so nobody can say what was requested, who approved it, what it cost, or whether it shipped. AI Device Order Management puts that whole path into one scoped application: a catalog item for the request, Flow Designer for approval and dispatch, record level security for the three teams involved, and a dashboard that answers the three questions a manager actually asks.

It is a personal project. Every record, role, flow and test in this README exists on the instance and is described as built.

---

## The problem

| What happens today | What it costs | What this app does |
| --- | --- | --- |
| Orders arrive by email, phone call and a shared spreadsheet. | No single record of what was asked for, by whom, or in what quantity. | One catalog item captures the request, the device and the business justification. |
| Approvals live in an inbox. | Nobody can prove who approved what, or when. | Flow Designer creates a real approval record and keeps the decision on the order. |
| Costs are added up by hand at the end of the month. | The total is late, wrong, or both. | A before rule calculates device price x quantity on every save. |
| Dispatch is tracked in chat. | The requester has to chase, and the manager cannot see the backlog. | A catalog task, a notification and a dashboard give each person the same view. |

**Who uses it:** a requester who orders a device, an approver who signs off on the spend, a dispatcher who prepares and ships it, and a manager who watches volume, cost and pending approvals.

---

## Architecture

<div align="center">
  <img src="images/architecture.png" alt="Architecture: experience, automation, data and integration layers" width="100%">
</div>

The app is small on purpose. Four layers, and the Device Request table is the one place every layer agrees on.

| Layer | What lives there |
| --- | --- |
| Experience | Service Portal catalog item, My Approvals and the approval email, Platform Analytics dashboard |
| Automation | Flow Designer flow, the total cost business rule, the device details client script and UI policies, the warranty scheduled job |
| Data | AI Devices (extends cmdb_ci), Device Request (extends task), the import staging table |
| Integration | Inbound Scripted REST API, outbound REST call on delivery, import set with its transform map |

---

## Order lifecycle

<div align="center">
  <img src="images/lifecycle.png" alt="Four step order lifecycle: order, approve, fulfil, deliver" width="100%">
</div>

1. **Order.** The requester opens **AI Device Order** in the portal, picks a device, sets the quantity and writes the business justification. A UI policy makes the justification mandatory once the quantity goes over two.
2. **Approve.** Flow **AI Device Order Fulfillment** runs on the catalog item request, reads the variables, looks up the device and creates the Device Request. An approval goes to the approver, and the requester is notified.
3. **Fulfil.** On approval the request moves to **Work in Progress** and a catalog task, **Prepare and dispatch the device**, is created for the dispatch team.
4. **Deliver.** When the request reaches **Delivered**, a UI policy makes the delivery date mandatory, so an order cannot be closed without a shipping date. A business rule fires the outbound REST call at this point, and total cost stays on the record for reporting.

Rejected orders close as **Cancelled**, and the approval record keeps the reason.

---

## Data model

<div align="center">
  <img src="images/data-model.png" alt="Data model: AI Devices and Device Request tables" width="100%">
</div>

| Table | Extends | What it holds |
| --- | --- | --- |
| **AI Devices** | cmdb_ci | Device category (Safety drone, AI glasses, Smart hat, Environmental sensor) and Price. Four demo devices loaded. |
| **Device Request** | task, prefix DR | Device name (reference), quantity, requester, requester company, model, device description, price, warranty expiration, delivery date, total cost and state. |

States on Device Request: **New = 1**, **Work in Progress = 2**, **Delivered = 10**, **Cancelled = 11**. The device reference is what lets one order carry the model, the price and the warranty date without retyping them.

---

## Security model

<div align="center">
  <img src="images/security.png" alt="Security matrix: three roles against read, create, write and delete" width="100%">
</div>

| Role | Read | Create | Write | Delete |
| --- | --- | --- | --- | --- |
| Device manager | Yes | Yes | Yes | Yes |
| Release manager | Yes | No | No | No |
| Dispatch manager | Yes | No | Yes | No |

Three scoped roles, three groups (**Device Management**, **Release Management**, **Dispatch Management**), each group holding its app role plus itil so the teams can still work normal ITSM tickets. The catalog item is limited by a **Device Managers** user criteria, so only that group sees it in the portal.

Two decisions worth naming:

- The stock auto-generated user and admin ACLs were removed from both tables, so no row is open by default. Access now comes only from the three roles.
- Release can read a request and nothing else, because the release team needs visibility of what is going out, not the ability to change an order.

Two of the nine automated tests prove this: release cannot write, dispatch cannot create.

---

## Integrations

<div align="center">
  <img src="images/integrations.png" alt="Integrations: portal, inbound REST, outbound REST and import set feeding Device Request" width="100%">
</div>

| Path | Direction | What it does |
| --- | --- | --- |
| Portal catalog order | In | The normal path. Catalog item to flow to Device Request. |
| Scripted REST API | In | Accepts a POST with basic auth, validates the payload and rejects a zero quantity. |
| Import set | In | Bulk onboarding. Rows land in a staging table and the transform map creates Device Requests. |
| REST call on delivery | Out | Posts the delivered request to an external endpoint when the state reaches Delivered. |

**On the import path, honestly:** the transform map **import device request data** maps justification to description, plus requester, quantity, device name and delivery date. The transform itself was run with a real import of 12 rows. The automated test cannot run that transform, because a scoped server side ATF step is stopped by the platform, so the test asserts the staged row and the map's source table, target table and field maps instead. The testing section says the same thing in the same words.

---

## Dashboard

<div align="center">
  <img src="images/dashboard.png" alt="Platform Analytics dashboard for AI Device Order Management" width="100%">
</div>

A Platform Analytics dashboard with three KPI cards and two breakdowns:

- **Total requests**, the volume the manager needs for capacity.
- **Total cost of delivered devices**, the spend that actually left the budget.
- **Approvals waiting**, the one number that creates a nudge.
- **Requests by state** as a donut, and **requests by device** as a bar chart, so the mix is visible without opening a single record.

The screenshot is the live dashboard on my instance: 28 requests, 240.00 of delivered cost, one approval waiting.

---

## Testing

<div align="center">
  <img src="images/tests.png" alt="Nine automated tests and what each one proves" width="100%">
</div>

Nine tests in the Automated Test Framework, all passing. The suite is what keeps the app honest: when the warranty job changed shape, the tests caught it.

| Test | What it proves |
| --- | --- |
| Catalog order creates a device request and an approval | The portal path works end to end, including the approval record. |
| Total cost is calculated from device price | The before rule computes price x quantity. |
| Quantity over two makes justification mandatory | The variable UI policy enforces the threshold. |
| Delivery date is required once the order is delivered | The form policy holds on the Delivered state. |
| Warranty scan flags a device expiring within 30 days | The scheduled job and its script include find the right devices. |
| Inbound REST rejects a zero quantity | The API validates its payload instead of trusting it. |
| Release role cannot write to a device request | The ACL denies a write the role should not have. |
| Dispatch role cannot create a device request | The ACL denies a create the role should not have. |
| transform map import device request data | The staged row lands and the map is wired to the right tables with its field maps. |

<div align="center">
  <img src="images/atf-tests.png" alt="The nine tests in the Automated Test Framework list" width="100%">
</div>

The test list on the instance, all nine in the app package and active.

<div align="center">
  <img src="images/atf-run.png" alt="A passing ATF run for the catalog order test, five steps green" width="100%">
</div>

A full run of the catalog order test: impersonate the device manager, open the catalog item, set the variables, order it, then a server side check that the request and approval exist.

> **About the import test.** A scoped server side ATF step cannot run a transform. The platform stops it with "Transform map record not provided" even though the cross scope privilege was granted. So the test asserts the staged row plus the map's source table, target table and field maps, and the transform itself was proven with a real import of 12 rows. I would rather write that down than claim a green test that does not do what its name says.

---

## Platform topics, in depth

The first half of this README is the product. This half is the platform work behind it, one topic at a time, so a reviewer can see depth per area rather than a feature list. Each section covers what the area is, how this app uses it, what I ran into while building it, and one question I would expect in an interview with the answer I would give.

1. Service Catalog
2. Flow Designer
3. Business Rules
4. Client Scripts
5. Script Includes
6. UI Policies
7. GlideRecord and the Glide APIs
8. Roles, Groups and ACLs
9. REST inbound
10. REST outbound
11. Import Sets and Transform Maps
12. Scheduled Jobs
13. Events and Notifications
14. Platform Analytics and Dashboards
15. Automated Test Framework
16. Source Control and Update Sets

---

### 1. Service Catalog

<details>
<summary><b>Catalog items, variables, variable UI policies, user criteria, and why there is no order guide</b></summary>

**What it is.** The Service Catalog is the storefront. A catalog item collects the request in variables before any record exists, a variable UI policy can change those fields on the portal, and a user criteria record decides who is allowed to see the item at all.

**In this app.** The item is **AI Device Order**. It has three variables: Device name (reference to AI Devices, mandatory), Quantity (mandatory) and Business justification (multi line text). The variable UI policy **Justification above two** makes the justification mandatory when Quantity is over 2 and reverses it on load when the condition no longer holds. The item is available only for the user criteria **Device Managers**. I did not use an order guide, because one order is one device: a guide would add a step and ask a question the record already answers.

**What I learned.** The user criteria table is `user_criteria`, not `sys_user_criteria`. That cost me a search when I went looking for the record I had just created. The other lesson is that a variable UI policy belongs to the catalog item, not to the task table, so the same rule has to be repeated for the task form if the field is edited there.

**Interview question.** How do you make a catalog variable mandatory only in some conditions?
**Answer.** With a variable UI policy on the catalog item: condition on the other variable (Quantity over 2), set Mandatory to true, and tick Reverse if false so the field clears when the condition stops applying. No script needed, and it is easier to hand over than an onChange client script.

</details>

### 2. Flow Designer

<details>
<summary><b>Trigger, actions, approval branch, catalog task and fire event</b></summary>

**What it is.** Flow Designer is the platform's automation builder. A flow has a trigger, then actions that read and write records, and branches that decide what happens next. An approval is an action that creates a real approval record, not a flag on the order.

**In this app.** The flow is **AI Device Order Fulfillment**, triggered by the catalog item request. It gets the catalog variables, looks up the AI Device by sys id, creates the Device Request, then asks for approval. On approved it updates the request to Work in Progress and creates the catalog task **Prepare and dispatch the device**. On rejected it cancels the request. The last step fires the event that drives the notification.

**What I learned.** A flow run sits in Waiting at the approval step until a human answers, so nothing after that step happens, and no event or email appears, before the decision. I also learned that client scripts never fire on records a flow writes, which is why the flow fills the device details itself instead of relying on the form script.

**Interview question.** Why use an approval action instead of a business rule that sets the state to approved?
**Answer.** Because the approval action creates an approval record with an approver, a state and comments. It appears in My Approvals, it can be rejected, and the decision is auditable months later. A business rule writing a state would leave no trail of who approved anything.

</details>

### 3. Business Rules

<details>
<summary><b>Before insert and update, and why the total cost rule runs before the save</b></summary>

**What it is.** A business rule is server side logic that runs on a database operation: before or after insert, update, delete or query. A before rule can change the record before it is written, so the change lands in the same save.

**In this app.** **Calculate total cost** runs before insert and before update on Device Request and sets total cost to device price x quantity. It runs before, not after, for three reasons: the value is written in the same database operation, so there is no moment when a saved order has a null total; there is no second update to audit; and a rule that called `update()` on the record it is already writing would fire itself again.

**What I learned.** The rule can only multiply numbers that are on the record, and the price arrives from the device reference. That is why the flow fills price from the device lookup before insert, and why the client script does the same on the form. The rule is the source of truth for the arithmetic, and both front ends just make sure the inputs are there.

**Interview question.** Before or after, and how do you decide?
**Answer.** Before insert or update when the rule computes a value that must be stored with the record, like a total or a normalised field. After, when the rule needs the record to exist first, like creating a task, sending a notification or calling another system.

</details>

### 4. Client Scripts

<details>
<summary><b>onChange on device name, and why a client script never runs on a record a flow writes</b></summary>

**What it is.** A client script runs in the browser on form events: onLoad, onChange, onSubmit, onCellEdit. It is the fastest way to make a form feel finished, and it is the least trustworthy place to put a rule, because it only runs when a person is looking at the form.

**In this app.** **Fill device details** is an onChange script on device_name. When the requester picks a device, it reads the AI Device and fills model, price, warranty expiration and description, so nobody retypes what the CMDB already knows and the total cost rule has a price to multiply.

**What I learned.** Client scripts fire on form edits only, never on records written by a flow, an import or a REST call. My first flow-created requests had a device and no model, price or warranty, because the script that fills them had no browser to run in. The fix was to fill the same fields in the flow, and to keep the client script as a convenience for people editing the form.

**Interview question.** A field fills correctly when I edit the form, but the same field is empty on records a flow creates. Why?
**Answer.** Because the client script runs in the browser and a flow has no browser. Anything that must be true on every record belongs on the server, in a business rule or a flow action, with the client script as a nicety.

</details>

### 5. Script Includes

<details>
<summary><b>DeviceWarrantyChecker, reuse and testability</b></summary>

**What it is.** A script include is server side code that other server side code can call: business rules, scheduled jobs, scripted REST resources, ATF steps. It is where logic goes when more than one caller needs it, or when you want to test it without running the thing that schedules it.

**In this app.** **DeviceWarrantyChecker** holds the warranty query: find AI Devices whose warranty expiration falls inside the next 30 days and flag them. The daily scheduled job **Flag expiring warranties** calls it. The ATF test calls the same include directly, so the test asserts the code the job actually runs.

**What I learned.** The job originally did the date arithmetic itself with GlideDate `addDays`, and the scoped app blocked it. `addDaysLocalTime` worked. GlideDateTime has no `addSecondsLocalTime` in this scope either, so the test was rewritten to avoid date maths entirely and check the flagged result instead. Moving the query into an include is what made that possible: I could change how the date is calculated without touching the schedule.

**Interview question.** Why put a query in a script include when the scheduled job could hold it?
**Answer.** Reuse and testability. The job becomes a schedule plus one call, the ATF test can call the include directly, and any future caller gets the same logic instead of a copy that drifts.

</details>

### 6. UI Policies

<details>
<summary><b>Justification over two, delivery date on Delivered, and the line between a policy and a script</b></summary>

**What it is.** A UI policy changes field state, mandatory, read only or visible, from a condition, without code. It is declarative, it is easy to hand to another admin, and it can be reversed automatically when the condition stops being true.

**In this app.** Two policies do the enforcing. **Justification needed over 2** sits on the catalog item and makes the business justification mandatory when quantity passes two. **Delivered needs delivery date** sits on the Device Request form and makes delivery date mandatory once the state is Delivered, so an order cannot be closed without a shipping date.

**What I learned.** A UI policy cannot compute or look something up. The moment I needed "fill the price from the device", it stopped being a policy and became a client script, and the moment I needed it to hold for records a flow writes, it became a business rule. Keeping the field state rules in policies means the code is only where the logic really needs it.

**Interview question.** UI policy or client script?
**Answer.** A UI policy when the rule is a field state change driven by a condition, because it needs no code and reverses itself. A client script when you have to compute a value, query another table or set fields the user did not type.

</details>

### 7. GlideRecord and the Glide APIs

<details>
<summary><b>Queries, getValue, getUniqueValue, and the traps in a scoped app</b></summary>

**What it is.** GlideRecord is the server side record API: `addQuery`, `query`, `next`, `getValue`, `getUniqueValue`, `setValue`, `insert`, `update`. Almost everything else on the platform is a wrapper around it.

**In this app.** It is in every server side path: the device lookup behind the flow, the warranty checker, the inbound REST resource, the two transform map field scripts, and every ATF server step. The import test uses `getUniqueValue` to take the transform map's sys id and count the field maps that belong to it.

**What I learned.** Three traps, all in a scoped app. A boolean read across scope can come back as `1` instead of `true`, which broke a test comparison until I compared the value as text. Date arithmetic that works in global scope can be blocked in scope. And a query that returns no rows is not an error, so every script has to check `next()` and throw a message that names what was missing, or the failure shows up three steps later as a null.

**Interview question.** How do you read a field safely when the record might be in another scope?
**Answer.** Use `getValue` and treat the result as text: compare against strings, check for empty, and do not assume a boolean or a number type survives the scope boundary.

</details>

### 8. Roles, Groups and ACLs

<details>
<summary><b>Three roles, three groups, record level ACLs and least privilege</b></summary>

**What it is.** Roles grant capability, groups bundle roles so people can be managed in teams, and ACLs decide who can read, create, write or delete a record or a field. Roles alone do not secure a table; the ACLs are what actually answer the request.

**In this app.** The scoped roles are device manager, release manager and dispatch manager, each held by a matching group (**Device Management**, **Release Management**, **Dispatch Management**) together with itil. On Device Request, read is open to all three, create and delete belong to the device manager, write to the device manager and the dispatch manager. AI Devices follows the same shape. The stock auto-generated user and admin ACLs were removed from both tables, so a row is never open by default, and there is a field ACL on owned_by.

**What I learned.** Creating an ACL needs security_admin elevated first, otherwise the Requires role control simply is not there. The Requires role field is a reference, so you search the scope prefix and pick the role; typing a role name into it does not work, and with over a thousand roles the list is not something you scroll.

**Interview question.** How do you show that this app follows least privilege?
**Answer.** By testing the denials, not the grants. Two ATF tests impersonate the release and dispatch roles and assert that the operation they should not have is refused. An access rule nobody has tested is a guess.

</details>

### 9. REST inbound

<details>
<summary><b>Scripted REST API, basic auth, payload validation and the zero quantity rule</b></summary>

**What it is.** A Scripted REST API is a resource inside the scoped app that other systems can call: a method, a path, a request body, and server side code that decides what to do with it. Authentication comes from the user the caller authenticates as, and that user needs the app role.

**In this app.** One POST resource accepts a device request payload, checks it and creates a Device Request. The rule that matters is the quantity: a zero quantity is rejected with an error instead of creating an empty order. Authentication is basic auth, so the call runs as a named integration user and the ACLs apply to it the same way they apply to a person.

**What I learned.** Validate before you touch the record. It is much easier to return a message that names the bad field than to explain later why the table has empty rows. The other lesson is that the API is only as good as its test: **Inbound REST rejects a zero quantity** posts the bad payload and asserts that nothing was created.

**Interview question.** How do you stop a bad payload from creating a record?
**Answer.** Validate first and return an error with the reason, then create only from validated values. The test posts quantity 0 and asserts the rejection and the empty table, so the rule cannot quietly disappear in a later change.

</details>

### 10. REST outbound

<details>
<summary><b>Calling an external endpoint on delivery, and choosing the trigger</b></summary>

**What it is.** An outbound REST call is the platform acting as a client: a REST message with an endpoint and a method, called from server side code, with a response you can log or branch on.

**In this app.** When the request reaches **Delivered**, a business rule posts it to an external endpoint. The trigger is the state transition, not the record save. An order is saved many times while it is being prepared and approved, but it is only ready to tell another system about once, and that moment is delivery.

**What I learned.** A business rule on every update is wrong twice: it multiplies traffic, and it can post the same order again and again. The condition has to be the transition into **Delivered**, plus a check that this record has not already been sent. The other half is failure handling: an external call can time out or return an error, so the response is worth recording instead of assuming success.

**Interview question.** Where do you fire an outbound call, and why there?
**Answer.** At the business event that makes it true, here the move to **Delivered**, so it fires once and sends a fact rather than an intention. Not on every update of the record, which would send the same order repeatedly, and not at approval, which would tell the carrier about a shipment that has not happened yet.

</details>

### 11. Import Sets and Transform Maps

<details>
<summary><b>Staging table, transform map, coalesce thinking and field maps</b></summary>

**What it is.** An import set lands rows in a staging table exactly as they arrived. A transform map then maps source fields to target fields and creates or updates the real records. Coalesce decides whether a matching row updates an existing record or inserts a new one.

**In this app.** Rows land in a staging table for device request data, and the transform map **import device request data** maps justification to description, plus requester, quantity, device name and delivery date. Two of those field maps use scripts to resolve the value rather than copy it. The transform was verified with a real import of 12 rows.

**What I learned.** Coalesce thinking matters even on a first import, because the second run of the same file should not double the table. The other lesson is a platform limit: a scoped server side ATF step cannot run a transform. The call runs without an error and the platform stops it with "Transform map record not provided". So the test asserts the staged row and the map's source table, target table and field maps, and the transform itself was proven by hand.

**Interview question.** How do you stop an import from creating duplicates?
**Answer.** Set a coalesce on the field that identifies the row, so a matching row updates instead of inserting. Without it, every run of the same file adds another copy and the table is wrong before anyone notices.

</details>

### 12. Scheduled Jobs

<details>
<summary><b>The daily warranty job, frequency, and keeping logic in an include</b></summary>

**What it is.** A scheduled job runs a script on a schedule inside the app scope. It is the right tool for a scan that nobody should have to remember to run, and the wrong tool for anything a person is waiting on.

**In this app.** **Flag expiring warranties** runs daily and calls DeviceWarrantyChecker, which finds AI Devices expiring inside 30 days and flags them. Daily is enough because a warranty date changes once a day at most, and the job is a scan of a small table.

**What I learned.** The schedule and the logic are two different things, and mixing them makes both harder. Keeping the query in the include meant I could change the date handling after the scoped app blocked `addDays` without touching the job, and it meant the ATF test could call the same code the job runs.

**Interview question.** How often would you run this job, and what would make you change it?
**Answer.** Daily, because the data changes at most once a day and the job is a scan. I would move it only if the table grew enough that the scan needed a time window, and then I would still keep the schedule separate from the query.

</details>

### 13. Events and Notifications

<details>
<summary><b>The approval event, the requester notification, and the empty email field</b></summary>

**What it is.** An event is a named signal the platform registers, and a notification is a record that decides who hears about it, with what subject and body. The flow fires the event, the email engine processes it, and the notification does the sending.

**In this app.** The flow fires `x_2312087_ai_dev_0.ai_dev.order.approved` when the approval passes. The notification **AI Device order approved** goes to the requester. Nothing is hard coded in the flow: the message, the recipients and the conditions live on the notification.

**What I learned.** A notification can look right, the event can process, and still no email row appears, if the user's email field is empty. On my instance the email field is relabelled "Manager Email", which made it easy to miss on the test users. Now I check the user record before I doubt the notification.

**Interview question.** Why fire an event instead of sending the email from the flow?
**Answer.** The event decouples the decision from the message. The notification holds the template, the recipients and the conditions, so the wording can change without editing the flow, and the same event can drive more than one notification later.

</details>

### 14. Platform Analytics and Dashboards

<details>
<summary><b>Three KPI cards and two breakdowns, and what a manager actually asks</b></summary>

**What it is.** Platform Analytics is the current reporting surface: data sources, indicators and visualisations arranged on a dashboard canvas. The work is less in the chart and more in choosing the number.

**In this app.** Three KPI cards: total requests, total cost of delivered devices, and approvals waiting. Two breakdowns: requests by state as a donut, requests by device as a bar chart. Each one answers a question a manager asks out loud: how much is coming in, what did we actually spend, and what is stuck on a decision.

**What I learned.** A dashboard of everything is noise. The useful test for a card is whether someone would act differently if the number moved. "Approvals waiting" passes that test, because it creates a nudge. A count of records created on a Tuesday does not.

**Interview question.** What would you put on a manager's dashboard for this process?
**Answer.** Volume, spend that actually landed, and the queue that needs a decision, with breakdowns only where they change a decision. Here that is state and device, because both change where the next order goes.

</details>

### 15. Automated Test Framework

<details>
<summary><b>Nine tests, server side steps, security as tests, and the limits I hit</b></summary>

**What it is.** ATF records tests as steps. Client steps drive a real browser through the Client Test Runner. Server side steps run a script and assert with an exception. A suite runs on demand, and the same tests are what make a rebuild safe.

**In this app.** Nine tests cover the catalog path, the total cost rule, the two UI policies, the warranty scan, the inbound REST validation, the two ACL denials and the import wiring. Two of them are security tests, which is the part I would point at first: they impersonate a role and assert that the operation it should not have is refused.

**What I learned.** A server side step needs an explicit `return true` or it fails even when the script did its job. "Waiting for a browser to pick up this test" means the Client Test Runner tab is not open, not that the test hung. Set Field Values fails if the field is not on the form. Field State Validation uses the padlock on each row for visible, read only, mandatory and not mandatory. And a transform cannot be run from a scoped server side step, which is why that test checks the staging row and the map instead.

**Interview question.** What do you test first in a scoped app?
**Answer.** The security boundaries and the derived values. Those are the two places where a wrong build still looks fine in a demo and fails in production, and they are the two places nobody checks by hand.

</details>

### 16. Source Control and Update Sets

<details>
<summary><b>Studio to GitHub, a branch per day, pull requests, and the update set backup</b></summary>

**What it is.** ServiceNow Studio can link a scoped app to a Git repository. Commits carry the app files, branches let a day of work stay separate, and a pull request is where the change gets read before it lands on main. Update sets are the other axis: they are how a finished app moves to another instance.

**In this app.** The repository is linked over HTTPS with a stored credential, one branch per build day, a pull request into main, then Pull from repository on the instance. The application files in this repository are the ones Studio writes from that link, so the app is versioned next to this README.

**What I learned.** Studio on a Personal Developer Instance labels things differently from the older course material: source control sits under App Engine > ServiceNow Studio > Source control, and "Apply remote changes" is now "Pull from repository". The practical lesson is smaller and more useful: commit at the end of each day, because a week of uncommitted changes is a merge problem, not a backup.

**Interview question.** Source control or update sets?
**Answer.** Both, for different jobs. Source control versions the app while it is being built and gives you a review step. An update set is the deployment artefact for moving a finished app to another instance, and it is the backup I would keep before a risky change.

</details>

---

## What I would add next

- A coalesce key on the import so re-running the same file updates rows instead of inserting duplicates.
- A real external endpoint behind the outbound call, with the response logged on the request.
- The warranty job extended to notify the device owner, not only flag the record.

## About

**Bhushan Galphade**, ServiceNow developer. Built on my own Personal Developer Instance as a personal project, with no client data and no employer systems involved.

[GitHub](https://github.com/Bhushan0249) · [LinkedIn](https://www.linkedin.com/in/bhushan0242/)
