Internal Training Session Brief: Workflows (Nexudus Admin v.5)

Session dates: [TBC]
Customer-facing roles — [date], [in-person / remote]

Objectives:
Learners will:
- Understand what Workflows are and the two kinds — a **workflow** (creates a record) and an **automation** (runs actions only)
- Explain the different ways a workflow or automation can start, grouped by **who or what starts it** (your team, customers/visitors, or automatically)
- Match each trigger to the real-world scenario it's best for
- Understand the workflow editor: triggers, actions, branches, loops, waits, and the "tools" that make workflows rich (time difference, math, handing off to a custom AI agent)
- Use the **AI builder** to draft and refine a workflow from plain-language descriptions — and know when to check its work
- Be able to validate, publish and review the run history of a workflow
- Explain the loop-protection rules so workflows don't set each other off

Considerations for this session:
- The **record-change trigger** ("Zapier-like" workflows) is the newest part of the module — give it the most time in the triggers section.
- Marketing steps (audience trigger, marketing templates, marketing actions) are gated behind the `Workflows.MarketingSteps.Enabled` setting. Only cover them if the demo space has that enabled.
- Keep the "stay in Nexudus vs. use Zapier/webhooks" guidance clear: if both ends of the automation live in Nexudus, do it in Nexudus; only reach for Zapier/webhooks when the other end is a different app (Slack, Sheets, Mailchimp, etc.).
- Reference docs: https://flow-docs.nexudus.site/workflows/triggers/record-change

Required set up:
- A demo space with the **Workflows** module enabled
- **Pre-built example workflows** (already created and published) so you can show them running:
  1. *Customer created → generate & send document to sign* (admin form trigger)
  2. *Invoice 7 days overdue → add late fees* (record-change trigger, with a loop over invoices)
  3. *Checkout abandoned → send discount code* (checkout-abandoned trigger)
- At least one existing customer record and one invoice that can be made overdue
- A checkout session that can be abandoned
- If covering marketing: the `Workflows.MarketingSteps.Enabled` setting turned on, plus an audience
- If covering "Ask an agent": at least one **custom agent** created under **Your agents** (AI Agents page)
- Confirm the **AI builder** works in the demo space (test "Describe it and let AI choose" on the New workflow dialog and the **Build with AI** panel in the editor)
- Backup screenshots of the editor and the Start panel in case of connectivity issues

---

Script:

## Intro

Thanks for joining today.

Our focus in this session is **Workflows** — how to automate the repetitive bits of your day inside Nexudus, without writing any code. Think of it as Zapier-like automations living inside Nexudus.

This will be a mix of explanation and a live demo, so please feel free to ask questions throughout. We'll work through three parts:

**Learn:**
- What Workflows are and the two kinds — workflows and automations
- The different ways they can start (triggers), grouped by who or what starts them
- How the editor works — triggers, actions, branches, loops, waits — and the tools that make workflows rich, including building with AI

**Demonstrate:**
- Walk through the pre-built example workflows
- Actually run them and review what happened in the Run history

**Apply:**
- Point everyone to the Basecamp project where they can keep asking questions and sharing workflow ideas

---

## Section 1: Learn — Triggers (15 minutes)

### What Workflows are (quick framing)

A **workflow** is a set of steps and actions that Nexudus runs for you, starting from a **trigger**. There are **two kinds**:

| Kind | What it does | Target record |
| --- | --- | --- |
| **Workflow** | Creates a record (a visitor, a booking, a customer) and then runs actions around it | Has a target record — "what record would you like to create?" |
| **Automation** | Creates nothing of its own; it only runs actions when something happens | No record — pick "No record: automation" |

Every workflow starts as a **draft** — nothing runs until you **publish** it. Status moves **Draft → Published → Archived**.

> Trainer note: Land this in 60 seconds. The rest of the session is about *how they start* (triggers) and *what they do* (steps).

### How a workflow starts: triggers

A **trigger** is the thing that makes a workflow start. Each trigger has its own enable switch, and you can change a live trigger's settings **without republishing** the whole workflow.

The main trigger types fall into three groups, based on **who or what starts them**. For each, think about the scenario it's built for.

#### 1. Your team starts it

These fire when someone on the team does something in the Admin Panel.

- **Admin Panel form** — an admin completes a designed form in the Admin Panel.
  - *Scenario:* An admin fills in a "New customer" form for a customer with a private office plan assigned. The workflow **automatically generates and sends the customer document to sign** — no copy-pasting, no forgetting the paperwork.
- **Admin chat** — a conversation happens in chat.
  - *Scenario:* A host messages "visitor arriving at 2pm" and the workflow creates the visit and notifies the desk.
- **Admin URL** — someone opens a link (e.g. a button on another screen).
  - *Scenario:* A "Log delivery" button on the mailroom screen starts the delivery workflow.

#### 2. Customers or visitors start it

These fire when a customer or visitor completes something.

- **Public workflow form** — a customer fills in a public form (the URL is shared, access can be anonymous or authenticated, with optional captcha).
  - *Scenario:* A "Book a tour" form on your website creates the booking and emails a confirmation.
- **Completed Form** — someone completes one of your **Forms** (the form you pick in the trigger).
  - *Scenario:* Answers to an enquiry form create a lead, so every submission turns into a record you can work from.
- **Completed survey** — a customer completes a survey.
  - *Scenario:* After a support survey, a low score automatically raises a flag for the CSM.

#### 3. Starts automatically

These fire on their own, driven by data, time, or external events. This is where the "Zapier-like" power lives.

- **Checkout abandoned** — a checkout session is left unfinished.
  - *Scenario:* A customer abandons checkout; the workflow **sends a discount code** to nudge them back. (Under the hood this is a preset of the record-change trigger — checkout session, Updated, status = Abandoned.)
- **When a record changes** *(new — the headline)* — a record of one type is created, updated or deleted, from anywhere (Admin Panel, Members Portal, API, imports, or another workflow).
  - *Scenario:* **Add late fees when an invoice is 7 days overdue.** Watch the Invoice record, Updated event, field **daysOverdue**, with the condition *"daysOverdue is now 7."* The workflow adds the late-fee charge to the account.
- **Schedule** — on a recurring cron schedule (presets or custom, with a time zone and missed-run policy).
  - *Scenario:* Every Monday 8am, generate last week's occupancy report.
- **CRM stage reached** — a lead moves to the stage you pick on the CRM board.
  - *Scenario:* When a lead reaches "Qualified," the workflow assigns an owner and creates a follow-up task.
- **Webhook** — another system sends Nexudus a signed HTTP call.
  - *Scenario:* Your booking engine posts a new booking straight into Nexudus.
- **Person joins an audience** *(marketing)* — someone newly matches a marketing audience.
  - *Scenario:* A customer enters the "Inactive 60 days" audience; the workflow kicks off a win-back email.

> Trainer note: Don't lecture through all eleven. Pick the three worked examples (admin form, record change, checkout abandoned) and go deeper on those; let the rest be a quick "and there's also…" pass. Ask the group to guess the scenario for a couple before you reveal it.

### Deep-dive: "When a record changes"

Because this is the newest and most powerful trigger, spend extra time here. In the **Start** panel you make **three decisions**:

**1. What to watch.** Pick a **record type** (customers, bookings, contracts, invoices, tickets, leads, events, checkouts — pretty much everything; settings and logins are excluded) and tick which events count: **Created**, **Updated**, **Deleted**. One record type per workflow.

**2. Which updates count.** For "Updated," catch **any field** change, or narrow to **specific fields**. Add an **"Only start when…"** condition checked against the record's values.
> Example: watch **Invoice**, **Updated**, field **daysOverdue**, condition *"daysOverdue is now 7"* — so it fires exactly when an invoice crosses into late territory.

**3. Use the record in the steps.** Inside the steps you reference:
- **`record.<field>`** — the record's current values
- **`previous.<field>`** — the value *before* the update (only for changed fields)
- **`event.*`** — what happened and who did it

So the late-fees workflow can read `record.amountDue`, compute the fee, and log `event.who` made the change.

### Keeping workflows from looping

Because a record change can come from *another workflow*, Nexudus has **loop protection that's always on**:
- A record-triggered workflow **never restarts itself**.
- Two record-triggered workflows don't ping-pong each other — **unless** a trigger explicitly allows it ("Also start when another record-triggered workflow makes the change").
- Chains stop at **3**; changes to the same record within **60 seconds** merge into one run; after **10 runs in a day** for the same record the trigger **auto-pauses** and tells you why.
- Runs act as the **chosen execution user** (there's no "signed-in user" at trigger time), and **Run history** shows every run and **why it started**.

> Trainer note: Land the *idea* — "you can't get stuck in an infinite loop, and if something gets noisy it pauses itself and explains why."

---

## Section 2: Learn — The editor & making workflows rich (15 minutes)

### The interface

Open one of the pre-built workflows so the group can see the layout:

- **Top bar** — Draft vN, save states, Undo/Redo, Auto layout, **Save**, **Validate**, **Preview**, **Publish**.
- **Canvas** — the visual flow of steps, top to bottom.
- **Outline** — a text list of every step for quick navigation.
- **Inspector** — click any step to edit its settings on the right.
- Autosave + local recovery, and a conflict banner if two people edit at once.

### Two ways to build: by hand or with AI

You don't have to start from an empty canvas. The **AI builder** is part of the normal build process:

- **When you create a workflow** — in the *New workflow* dialog you can pick a template, or choose **"Not sure? Describe it and let AI choose"** and write what you want in plain language (e.g. "when a booking is cancelled more than 24h ahead, email the customer a refund confirmation"). The AI picks the record type, builds a draft for you, and opens it in the editor.
- **Inside the editor — "Build with AI"** — the sparkles button next to Publish. It's a conversation about the draft you're editing: describe what to add or change ("after creating the record, add a follow-up task for the team"), and it comes back with a **proposal**.
- **Every AI answer is a proposal, not a done deal.** You review exactly what it would change, then **apply** it (one undoable edit) or discard it. New triggers it adds come in **switched off**, so nothing goes live without you saying so.
- **It remembers the conversation** — follow-ups like "make that optional" read in context, so you can refine over several turns.

The pattern to teach: **describe → review the proposal → apply → validate → publish.** The AI does the first draft; you stay in control of every step after that.

> Trainer note: Demo this live — either start a workflow from a description, or open one of the examples and ask Build with AI for a small change (e.g. "add a wait of 1 day before the email"). Point out the proposal diff before applying.

### The building blocks

A workflow is a chain of these:

- **Trigger** — the start (covered above).
- **Action** — a tool that does something: create/update a record, send an email, add a charge, notify. Picked from the **Admin Tool picker**.
- **Branch** — a **Conditional branch** with an **Otherwise** / **Fallback** path, using operators (e.g. "if `record.status = Abandoned`, do X, otherwise do Y").
- **Loop** — **repeat an action for each item** in a list.
  - *Example:* the late-fees workflow loops over **each overdue invoice** and adds the fee to each one.
- **Wait** — pause the workflow for a set time (1 min–30 days), until a date, or until sending hours. (Not allowed inside a loop, and not with admin form/chat/link triggers.)
- **Completion / success route** — where a record-creating workflow finishes (which page to open after saving).

### The "tools" that make workflows rich

Beyond basic actions, you can enrich a workflow with:

- **Value conversions** on any parameter mapping: **Match values, Use a default, Use another input, Multiply, Add number, Wrap in list** — i.e. simple **math** on the way in (e.g. `amountDue × 0.05` for the late-fee percentage).
- **Time / date values** — date context values and **time-difference** calculations (e.g. "days since the invoice was due," or "how long between created and now") to drive conditions and messages.
- **Parameter mappings** — every input can be **Not mapped, Input, Result, Context, or Literal**, so you can feed the right value from the trigger, a previous step's result, or a fixed value.
- **The AI builder** — draft the whole workflow (or any part of it) from a plain-language description, then refine it conversationally with Build with AI (see above).
- **Handing off to a custom AI agent ("Ask an agent")** — when a step needs *judgement* rather than a fixed rule, hand it to one of the location's **custom agents**. You give the agent the record and a question; its answer comes back as values the rest of the workflow can use.
  - *Example:* read a new lead's message and decide whether they want a tour and which day suits them; the workflow only creates a sales task **when the answer is yes**.
  - Custom agents run as their own user with only the access you give them; out of the box they **ask before they act** (changes wait in the Inbox for approval). Docs: https://flow-docs.nexudus.site/ai/agents/custom-agents

> Trainer note: This is the "how flexible is this, really?" moment. Show the conversions dropdown on a real field, and the Ask-an-agent step, so the group sees it's not just if/then.

### Validate, preview and publish

- **Validate** — catches wiring problems before you go live.
- **Preview** — walks through what a run would do (nothing executes).
- **Publish** — moves the workflow to **Published** and makes the trigger live. Live trigger settings apply without republishing.

---

## Section 3: Do — Watch the examples run (20 minutes)

Trainer note: The three example workflows are already built and published. The point here is to **run each one for real** and then **review what happened in Run history** — that's the "aha" moment. Narrate each step.

### Example 1 — Admin form: customer created, document sent to sign

1. Open the *New customer* workflow (admin form trigger).
2. Fill in the form for a customer with a **private office plan** assigned.
3. Submit. Watch the workflow create the customer and **generate + send the document to sign**.
4. Open **Run history** → find the run → see **why it started** (the form submission) and each action it took.

### Example 2 — Record change: late fees on an overdue invoice

1. Open the *Late fees* workflow (record-change trigger on **Invoice**, field **daysOverdue**, condition = 7).
2. Make an invoice **7 days overdue** (update the record so it crosses the threshold).
3. Wait ~a minute, then open **Run history**.
4. Review the run — note how it **looped over the invoice(s)** and added the fee, and how `record.*` / `event.*` values were used.

### Example 3 — Checkout abandoned: send discount code

1. Open the *Checkout abandoned* workflow.
2. Start a checkout and **abandon** it (leave it unpaid).
3. Wait ~a minute, then open **Run history**.
4. Review the run — the discount-code step fired because `record.status` became **Abandoned**.

### Reviewing Run history (the payoff)

For each run, walk the group through:
- **Why it started** — which trigger, which record/event, which fields changed.
- **Each action** it took, in order, and the inputs/outputs.
- The **status** — Pending, Running, Waiting, Succeeded, Failed, Cancelled, Action required (you can **Cancel** a Waiting or Action-required run).
- Any **rollback** if a step failed part-way.

> Trainer note: Encourage the group to spot something in the run detail before you point it out — "what made this one start? what did it actually do?"

---

## Section 4: Apply (10 minutes)

### Basecamp project — keep the conversation going

Introduce the **Basecamp project** we've set up for this group (link: <TBD — paste the Basecamp project link>):

- **Questions** — anything that came up today, or anything that hits you later while you're trying to build something.
- **Ideas** — workflows you'd like to automate in your own space. Post them as they come to you; we'll review them together and pick candidates to build.
- **Sharing** — once you've built (or tweaked) a workflow, share it here so the rest of the group can see how you solved it.

> Trainer note: Frame it as the place to post an idea *before* you try to build it — a one-line description of the trigger and the outcome is enough for us to help.

### Optional hands-on activity

In pairs, using the demo space:
- Duplicate one of the example workflows and tweak the trigger condition (e.g. late fees at **14** days instead of 7).
- Publish it, make the change, and confirm the run appears in Run history.

---

## Wrap-up

Recap the key takeaways:
1. **Two kinds** — workflows create records, automations just run actions.
2. **Triggers, by who starts them** — your team (admin form/chat/URL), customers (public form, completed form, survey), or automatically (checkout abandoned, record change, schedule, CRM stage, webhook, audience).
3. **The editor** — trigger → actions → branches → loops → waits, enriched with math, time-difference, and "Ask an agent" for judgement.
4. **The AI builder** — describe what you want, review the proposal, apply it; it drafts, you decide.
5. **Safe by design** — drafts don't run until published, loop protection is always on, and everything is logged in Run history.

Share the docs links (https://flow-docs.nexudus.site/workflows/triggers/record-change and https://flow-docs.nexudus.site/ai/agents/custom-agents), point everyone to the Basecamp project for follow-up questions and ideas, and close out.

---

## Facilitator checklist

### Before the session
- [ ] Confirm demo space has the Workflows module enabled
- [ ] Build/publish the three example workflows (customer→document, late fees, checkout abandoned)
- [ ] Prepare a customer record, an invoice that can be made 7 days overdue, and an abandonable checkout
- [ ] Decide whether to cover marketing steps (check `Workflows.MarketingSteps.Enabled`)
- [ ] If covering "Ask an agent": create at least one custom agent under Your agents
- [ ] Prepare backup screenshots of the editor and Start panel
- [ ] Test screen sharing and demo account access
- [ ] Smoke-test the AI builder in the demo space (describe → proposal → apply)
- [ ] Create the Basecamp project for questions/ideas and add all attendees

### During the session
- [ ] Keep an eye on timing — signal section transitions clearly
- [ ] Give a 5-minute warning before the hands-on activity ends
- [ ] Capture questions and friction points for follow-up

### After the session
- [ ] Share the session recording and docs links
- [ ] Document any product insights or training gaps
