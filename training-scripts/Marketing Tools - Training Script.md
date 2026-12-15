# Internal Training Session Brief: Marketing Tools (Nexudus Flow)

Nexudus Flow & Members Portal · Session dates: [TBC] · Customer-facing roles — [date], [in-person / remote] · 60 minutes

## Objectives

Learners will be able to:

- **Explain** the problem the marketing tools solve, and where each tool sits on the customer's journey: before they buy, at checkout, when they don't complete the purchase, after they buy, and when they stop coming
- **Explain** how the comparison group and **Revenue impact** measure *extra* revenue, and why "after a click" is always the bigger number
- **Point to** where the marketing reports live and what each group of reports measures
- **Identify** which tools send on their own, which wait for review in the inbox, and which send nothing at all
- **Describe** the guardrails every tool shares: consent, the cookie banner, the weekly limit and quiet hours
- **Demonstrate** Checkout recovery, Welcome back and Checkout offers, and build an audience-based campaign
- **Recommend** a sensible rollout order to an operator and handle the most common objections

## Considerations for this session

- **Release status.** The features are **live**: they were merged into the main Nexudus Flow, Members Portal and backend code on **13 November 2026**.
- **Internal source material.** The **Marketing handbook** (11 posts) on the Nexudus Flow Basecamp is internal. Learners can use it for answers but should not forward it to customers. Customer-facing docs are on flow-docs.nexudus.site (e.g. https://flow-docs.nexudus.site/marketing/promotions and https://flow-docs.nexudus.site/marketing/checkout-offers).
- **The scope is wide: 7 agents, plus audiences, campaigns and promotions.** The session gives everyone the map and the positioning, and goes deeper on the starter set (Checkout recovery, Welcome back, Checkout offers). Point people to the handbook for the rest.
- **Two naming gotchas.** **Plan upgrades** is called **Upsell Opportunities** in the agents list. **Win-back** is under **Retention**, not **Revenue**.
- **Consent modes are product defaults, not legal advice.** Use that line whenever privacy comes up.
- This builds on the **Workflows** session: the **Person joins an audience** trigger connects the two.
- Handbook: https://3.basecamp.com/4291976/buckets/48563592/message_boards/10507800872

## Set-up required before each session

- A **demo location** with the marketing tools available, on the Members Portal rather than the classic portal **[TBC: confirm which demo account]**
- An **active discount code** at the location to use as the template for campaign and promotion codes
- **Settings > Sign-up and checkout settings:** **Ask guests for their name and email before payment** turned **on**
- **Checkout recovery** and **Welcome back** switched on **before** you create the demo checkouts below, because checkouts given up before an agent is switched on are ignored
- **A guest checkout left unpaid 1–24 hours before the session**, made with a test email inbox you can open on screen. It needs to show as **Not paid** in **Marketing > Checkouts**, which happens after 60 minutes and only within 48 hours.
- **A signed-in test customer** with an unpaid booking checkout from the last 7 days, so the Welcome back bar shows
- **A meeting room that sells a product (e.g. catering) as a booking add-on**, set to **Visible to customers** on the resource's **Booking add-ons** tab, for the Checkout offers demo **[TBC: resource and product names]**
- **Membership offers** switched on a day early with **Send without waiting for review** left **off**, plus a test customer with no plan and at least 3 paid passes or bookings across 2+ weeks in the last 60 days. That gives you a draft waiting in **Inbox > Suggestions**.
- **Backup screenshots.** Every handbook post has screenshots of the demo location attached (download with `basecamp attachments download <message id>`). Have them ready in case the demo breaks.

---

# Script

## Intro

Thanks for joining today.

Our focus in this session is the new **marketing tools in Nexudus Flow and the Members Portal**. These are the answer to a question operators ask us all the time: *"How do I sell more online?"*

There are agents that follow up checkouts people didn't finish, offer extras and plans, and bring back customers who went quiet. There are also audiences, campaigns and promotions that the operator runs. All of them are measured the same way, so an operator can see what each tool actually added in money, not just every sale that happened after an email.

The session covers:

- **Why we built it**, and the foundations every tool shares
- **The tools themselves**, grouped by how much they do on their own
- **How it's measured**: Revenue impact and the marketing reports
- **A live walk-through**, starting with an operator's own numbers, then recovery, offers, and a campaign

---

## The foundations (15 minutes)

### Why we built it

Operators sell bookings, passes, event tickets, products and plans through the Members Portal, and online sales leak in the same places everywhere.

> **Audience question:** Before I show you, where do you think operators lose online sales? Think about the customers you speak to.
>
> **Answer:** Four places, below. Let the group get two or three before you reveal them.

1. **People start a checkout and leave.** Until now, a guest typed their email only into the payment form. If they didn't pay, nobody knew who they were.
2. **Regular buyers never hear about plans.** Someone buys day passes for months and is never shown that a plan would cost them less.
3. **Customers drift away.** A weekly regular stops coming, and nobody notices for weeks.
4. **Returning visitors start again.** The cart kept in the browser is cleared after 30 minutes.

And when operators *did* market, they couldn't tell what it earned, because a sale after an email might have happened anyway. That's why every tool here is measured against a comparison group.

### The tools along the customer's journey

| When | Tool | What it does |
| --- | --- | --- |
| Before they buy | **Promotions** | A banner under the portal's menu, or a pop-up that swaps a welcome code for an email address |
| Before they buy | **Browse reminders** | One email to a signed-in customer who keeps looking at the same thing without buying |
| At checkout | **Checkout offers** | Offer cards next to the basket, "book for longer" price breaks, and a plan suggestion |
| When they don't complete the purchase | **Checkout recovery** | Emails the basket with a link that puts it back, an hour later and again a day later |
| When they don't complete the purchase | **Welcome back** | A bar on the portal that takes a returning customer straight back to their checkout |
| After they buy | **Membership offers** | Emails customers without a plan the plan that fits how they already buy |
| After they buy | **Plan upgrades** | Emails customers who keep paying for extras the bigger plan that would cover them |
| When they stop coming | **Win-back** | Emails regulars who've gone quiet, with what's new and an optional comeback code |
| Any time | **Audiences + Campaigns** | The operator's own rule-based groups, and offers sent to them by email, banner or both |

> **Trainer note:** Don't explain every row here. The tools section below covers them. This is the map. Leave it on screen while you cover the foundations.

### Foundation 1: Checkout records

Nexudus records a **checkout** every time someone starts paying on the Members Portal, and follows it until it's paid or given up. **Marketing > Checkouts** lists them with who, what, the value, the status, and the campaign or site that brought the visitor.

- **Not paid** means nothing happened for an hour (unless the operator changes it).
- **Paid after a reminder** means a marketing tool brought the customer back.

> **Key point:** Only checkouts where the buyer **said who they are** can be followed up. That's why the new guest **Your details** step matters — without it, a guest checkout is a stranger's basket. It's the **Ask guests for their name and email before payment** toggle in **Settings > Sign-up and checkout > Checkout**.

### Foundation 2: The comparison group

Each tool leaves out a **random 10%** of the people (or checkouts, or visitors) it would reach — the operator can change that to anywhere from 0 to 20%. Those people get nothing from that tool, and Revenue impact compares what the two groups spent, so the sales that would have happened anyway cancel out. That's why every figure is *extra* revenue, not every sale after an email. See **How it's measured** for the Revenue impact page itself.

### Foundation 3: The guardrails

**Consent.** **How customers agree to reminder emails**, in **Settings > Sign-up and checkout settings**, decides who the agents may email:

- **Tell customers, let them opt out** (default): customers are told and can opt out.
- **Ask for an unticked opt-in**: only people who tick the box at checkout, or whose **Marketing emails** switch is on, are emailed.

Campaign emails go only to newsletter subscribers who haven't unsubscribed or opted out. Every marketing email ends with an unsubscribe link, and texts always need the customer's own yes.

The **cookie banner** (**Settings > Legal**) decides whether the portal asks before loading analytics and ad tags: **Off**, **Notice**, **Ask first (opt-in)** or **My own consent tool**. New locations in the EEA and the UK start on **Ask first (opt-in)**.

> **Trainer note:** If privacy questions come up, the line is: "These are product defaults, not legal advice. Operators should check what applies where they operate."

**The weekly limit and quiet hours.**

- **Most marketing messages per person per week** caps the emails and texts one person gets **from every marketing tool together**: **2** unless changed, across the whole network.
- **Quiet hours**: nothing goes out between **21:00 and 08:00** local time unless changed. Messages wait until the morning.
- Invoices, booking emails and newsletters aren't affected. Cards, bars and pop-ups on the portal aren't messages, so they don't count.

Both settings sit on the **Marketing** card in **Settings > Sign-up and checkout settings**, alongside **Treat a checkout as abandoned after**, **How customers agree to reminder emails** and **Ask guests for their name and email before payment**. The weekly limit can be set from 1 to 7, and it's read from the network's main location.

### Foundation 4: Review the inbox

Each emailing agent has **Send without waiting for review**. When it's off, each email waits under **Inbox > Suggestions** for someone to approve it. The emails use the location's own templates in each language, and **Personalise with AI** can add a sentence or two using AI credits.

Texts go through the operator's **own Twilio account**, which bills them directly. Only Checkout recovery's first reminder can be a text. **Settings > Integrations > Marketing and advertising** holds Twilio SMS and the ad tags: Google Ads, Meta Pixel, LinkedIn Insight Tag, Google Analytics 4 and Google Tag Manager. The ad tags follow the cookie banner.

---

## The tools (15 minutes)

The same five stages as the customer's journey — now each tool shows **what it actually triggers** (an email, a text, a banner, or nothing) and **how much work it takes to run** (the letter).

| Letter | What it does on its own | Tools |
| --- | --- | --- |
| **A** | On the portal, sends nothing | Checkout offers, Welcome back |
| **B** | Sends on its own | Checkout recovery, Browse reminders |
| **C** | Waits for review | Membership offers, Plan upgrades, Win-back |
| **D** | Run by the operator | Audiences, Campaigns, Promotions |

All seven agents live in **Agents** (account menu). Six sit under **Revenue**, and Win-back sits under **Retention**. Each has **Run this agent**, a **Comparison group (%)** and a **Results** tab. The emailing agents also have **Try it on real data**, which shows what a customer would get right now, or why they wouldn't.

> **Trainer note:** Aim for about 2 minutes per stage. For each tool, give the one-line job, the scenario, and the “watch out”. The defaults table in the Quick reference at the end is there for questions. Don't read it out.

### 1 · Before they buy

#### Promotions

✉️🖥️ **Trigger:** a banner or pop-up on the portal; a welcome code goes by email only · **Autonomy D** — run by the operator

A **banner** under the portal's menu or a **pop-up** over the page. A pop-up can offer a **welcome code**: the visitor leaves an email address and gets a single-use code **by email only**, which proves the address is real.

- **Who sees it**: everyone, new or returning visitors, visitors who aren't signed in, or **signed-in customers in an audience**.
- They never show during checkout, payment, sign-in or sign-up, and at most once every 7 days per visitor.
- **New customers only** is on to start with. A ticked *Also send me news and offers* box only subscribes them once they open the welcome email.
- **On** starts on, so a promotion shows as soon as it's created. Turn it off to check it first.

> **Trainer note:** If someone asks how promotion codes differ from checkout offer codes: a promotion uses an existing discount code as a **template**, and each person gets their own copy (the template's own usage isn't affected). Checkout offers are separate: you type the discount % on the offer, and it generates and reports its own codes.

#### Browse reminders

✉️ **Trigger:** one email about what they looked at — never a discount · **Autonomy B** — sends on its own

Notices when a recognisable customer keeps looking at the same thing without buying, and sends **one email** about it with a **Take another look** link.

- It triggers when someone looks at the same item on **2 different days within 7 days**, or **3 times within 48 hours**. The email goes 2 hours after their last look.
- Spaces, plans, products, passes and events are on by default; courses are off. **Never a discount**, so what it brings in is at full price.
- Guests and anonymous visitors are never reminded. Where the cookie banner asks first, nothing is noted until the visitor accepts marketing cookies.
- Anyone with a checkout in the last 7 days is left to Checkout recovery.

**Watch out:** Nothing is noted while it's off, so the first reminders go out a day or two after it's switched on. If someone asks "isn't that creepy?": it's one email about one item, and it never says how often they looked.

### 2 · At checkout

#### Checkout offers

🏷️ **Trigger:** offer cards next to the basket and after payment — on the portal, sends nothing · **Autonomy A** — on the portal

Puts a relevant extra in front of customers while they pay and just after: catering with a meeting room, a pack next to a day pass, a plan or an event.

- Up to **two cards** next to the basket (**Add to cart**, **Add to booking**, **See plan**, **See event**), and cards under *You might also like* after payment.
- **Book for longer**: when 4 or 8 hours from the same start costs less per hour, the booking page shows a price break, e.g. *Book for 4h, save 15%*.
- **Plan suggestion**: a signed-in customer without a plan who keeps buying sees *A plan could save you…*, worked out from their last 60 days of purchases.
- **Suggested offers** looks at 180 days of sales for items bought together, and turns a pair into an offer in one click. The new offer starts inactive so the team can check it first.

> **Scenario:** A customer books the boardroom and sees "Add catering for 10, £80" right next to the basket. One click and it's in the booking.

**Watch out:** A booking extra only shows if the resource sells that product on its **Booking add-ons** tab with **Visible to customers** on. Each offer's **Where and when this offer shows** box warns **This offer will never show** if not.

### 3 · When they don't complete the purchase

#### Checkout recovery — the natural first tool

✉️💬 **Trigger:** emails the basket back; the first reminder can be a text · **Autonomy B** — sends on its own

Emails the person what was in their basket with a **Finish your order** link that puts it back.

1. After **60 minutes** of nothing happening, the checkout becomes **Not paid**.
2. **First reminder** about an hour after they stopped, by email, or by text if they agreed to texts and the location chose that.
3. **Second reminder** 24 hours later if still unpaid. It's always an email and can carry a **personal single-use code** (off by default).
4. If they pay, the checkout becomes **Paid after a reminder**.

- Covers bookings, products and passes, event tickets, courses, plan sign-ups and cart checkouts. Links work for 14 days.
- Only one reminder sequence per person per 7 days, so two checkouts in a row don't mean four emails.
- **Send reminder now** on a **Not paid** row in **Marketing > Checkouts** sends the first reminder straight away.

**Watch out:** Check the guest details setting first. **New locations start with it on, existing ones off.** While it's off, the agent's page warns **Guests aren't asked for their email yet**.

> **Audience question:** An operator says a guest left a meeting room booking but never got a reminder. What's the first thing you check?
>
> **Answer:** Whether **Ask guests for their name and email before payment** is on. Without it, guests never give an email, so there's nobody to remind. The playground on the agent's page shows why a checkout wouldn't get one.

#### Welcome back

🖥️ **Trigger:** a bar under the menu for returning members — sends nothing · **Autonomy A** — on the portal

When someone who left a booking or basket unpaid comes back within a few days, a bar under the menu greets them and takes them straight back to their checkout, with the basket put back.

- Only for visitors the portal can recognise: signed-in customers, or people arriving from one of the location's marketing emails.
- Covers checkouts from the last **7 days**. Closing the bar hides it for 14 days. It never shows on checkout or payment pages.
- It's the natural partner to Checkout recovery: **the email brings people back, and the bar catches the ones who come back on their own.**

**Watch out:** Nothing is reserved. When the customer comes back, prices and availability are checked again, and the page offers another time if theirs has gone.

### 4 · After they buy

#### Membership offers

✉️ **Trigger:** an email pitching the plan that fits — waits for review · **Autonomy C** — waits for review

Finds customers **without a plan** who keep buying passes, bookings and extras, works out which plan fits, and emails them the comparison from their own invoices.

- Customers qualify with at least 3 purchases in at least two different weeks over the last 60 days, when a plan would save them money **or** they already spend 60% of its price.
- Every figure says "about". It's an average of past invoices, not a promise.
- With **Add a lead when clicked**, the first click adds them to any CRM stage that has **Clicked a membership offer** turned on.

> **Scenario:** A customer bought nine £20 day passes in each of the last two months, so about £180 a month. Hot Desk is £150 a month and covers those days, so the email says they'd have paid about £30 a month less.

#### Plan upgrades (listed as "Upsell Opportunities")

✉️ **Trigger:** an email with a “Switch to…” button — waits for review · **Autonomy C** — waits for review

Finds customers **on a plan** who keep paying for extras, and emails them the bigger plan that would have covered them, with a **Switch to…** button. If a team pays for the plan, the email goes to the team administrator.

- Changes take effect at the **next renewal**. Nothing is charged on the day.

**Watch out:** Turn on **Let customers change their plan in the Members Portal** (**Settings > Members Portal > Customer account**) **before** switching the agent on. Otherwise every email ends at **Ask to switch** and a support request. With **Changes wait for your team's approval** on, requests land in **Billing & plans > Plan change requests**.

### 5 · When they stop coming

#### Win-back (under Retention)

✉️ **Trigger:** a comeback email, optionally with a code — waits for review · **Autonomy C** — waits for review

Finds regulars who have gone quiet **against their own rhythm** and prepares an email with their last visit, what they used to book, what's new, and an optional comeback code.

- Someone counts as lapsed when the time since their last purchase is **more than twice their usual gap, and at least 21 days**. Customers who stopped more than 150 days ago are left alone.
- It's for pay-as-you-go customers only. Anyone with an active plan or something booked ahead is skipped.
- It **starts with review on** (most agents don't), because it reaches people who haven't been in touch for a while. Drafts expire after 3 days.

> **Scenario:** A customer who books a meeting room every 7 days passes twice their gap at 14 days, but the 21-day minimum applies, so they're noticed after three weeks. A monthly customer is noticed after about 60 days.

> **Trainer note:** Remind the group that all three review agents wait for review by default. "I switched it on and nothing's gone out" usually means the drafts are sitting in **Inbox > Suggestions**.

### ∞ · Any time — the operator's toolkit

#### Audiences

👥 **Trigger:** groups people by rules — sends nothing itself · **Autonomy D** — run by the operator

A group of people chosen by rules that read as sentences, e.g. *Include anyone who bought a booking (Meeting rooms) at least 2 times in the last 30 days*.

- **Made of** either **Customers** or **Newsletter subscribers**, never a mix.
- Rules include **Bought something**, **Hasn't bought for a while**, **Plan**, **Spent**, **Left a checkout**, **Came from**, and **Looked at** (only while Browse reminders is on). A person must match **every** rule, so there's no "or".
- **Who matches** recounts as you edit and shows how many people **can be emailed**.
- An audience sends nothing. Campaigns, promotions and the **Person joins an audience** workflow trigger use it.

#### Campaigns

✉️🖥️ **Trigger:** an offer by email, portal banner, or both — scheduled by the operator · **Autonomy D** — run by the operator

Sends an offer to an audience by **email**, **portal banner**, or both. **Everyone gets their own single-use code.**

- Built in four steps under **Marketing > Campaigns**: Campaign (audience), Offer, Channels, Schedule and measure.
- **Up to three variants (A, B, C)** side by side. A useful test is the same email with and without the discount.
- Variants are compared on **revenue after discounts**, so the winner is the one that earns most, not the one that sells most.
- **Start campaign** needs **two-factor authentication** and shows the numbers first, e.g. "We'll email 151 people… and keep 21 as a comparison group."
- Once started, only the banner's words, picture and button can change. To run it again with other changes, use **Duplicate**.
---

## How it's measured: Revenue impact and the marketing reports (10 minutes)

This is the most important idea in the session, so I'll spend a few minutes on it. It has two halves: **Revenue impact**, which answers *"what did each tool add?"*, and the **marketing reports**, which answer the questions around it.

### Revenue impact and the comparison group

**Marketing > Revenue impact** shows online sales, the checkout funnel with the share not paid, and a weekly chart that marks when each tool was switched on. **It works before any tool is on**, so every location has a baseline.

Each tool leaves out a **random 10%** of the people (or checkouts, or visitors) it would reach. The operator can change that to anywhere from 0 to 20%. Those people get nothing from that tool. Revenue impact then compares what the two groups spent, so sales that would have happened anyway cancel out. The result is stated in words with a likely range, such as *"about £4,320 more than without it."*

Three things to remember:

- **It needs data.** A tool needs **30 people in its comparison group and 30 reached** before it shows a figure. Until then it shows its progress. Small locations should use a **Custom** period of up to 400 days.
- **"After a click" is always bigger.** Purchases after someone followed a link are shown separately and are always higher, because some of those people would have bought anyway. Quote the extra revenue, not the after-a-click number.
- **Revenue is counted after discounts**, so a discount that doesn't pay for itself shows up.

The same figures appear on each agent's **Results** tab, in a summary line on **Home**, and in a results email on the 1st of each month.

> **Audience question:** An operator says, "Why would I leave 10% of people out? That's lost money." How do you answer?
>
> **Answer:** It's the price of knowing. If a tool would add £1,000 a month reaching everyone, keeping 10% back gives up about £100 of it, and in return the operator gets a figure they can defend to their finance team.

### The marketing reports

The **marketing reports** live in **Reports > Browse**, in the **Marketing** folder, and there's also a ready-made **Marketing overview** dashboard that puts the main ones on one screen. Both links sit at the bottom of the Revenue impact page.

The reports group into four families:

- **Online sales** — the revenue from paid invoices on the online channels (Passport, Members Portal and the embedded portal), as a single figure and stacked by channel over time.
- **Checkouts** — how many checkouts started on the Members Portal and how they ended: by status (open, abandoned, completed, recovered, expired), by type (basket, booking, product, event tickets, course, plan sign-up), by UTM source, week by week, and how many came with contact details.
- **Customers** — where new customers came from, by acquisition source (the campaign tag on their first visit).
- **Contacts and conversions** — how many messages each tool sent and offers it showed, beside its comparison group, and how many of the people it contacted went on to buy, with the revenue that followed.

Things to keep straight when someone compares these numbers:

- **Recovered checkouts are counted by when they started**, not when they were paid, so a checkout started last month and recovered this month counts in last month.
- **A checkout's basket value isn't revenue.** The basket total is tax-included; the revenue figures come from the paid invoice.
- **The abandonment *rate* only lives on the Revenue impact page.** The reports show the counts behind it.
- The per-contact conversion reports count **each contact**, so a person reached twice counts twice. That's why their numbers differ from the per-person figures on Revenue impact.

> **Trainer note:** Don't list every report. Show the Marketing folder in Reports > Browse, open the Marketing overview dashboard, and name the four families. The full set is 14 reports plus the dashboard.

---

## Live walk-through (20 minutes)

> **Trainer note:** Narrate as you go and keep to time. If you're running long, cut Scenario 4 to a single sentence and go straight to the campaign. **Do not start the campaign.** That emails real people and needs two-factor authentication. Stop at the start dialog.

### Scenario 1: Start with their own numbers (3 min)

1. Go to **Marketing > Revenue impact**.
2. Point out the figures at the top: online sales and the **checkout funnel** with the share not paid.
   > **Highlight:** "This works before any tool is switched on. It's the first thing to show an operator."
3. Scroll to the tools table. Show a row still collecting data and the progress it reports.
   > **Highlight:** The 30 / 30 rule, and the **After a click** column sitting next to the extra revenue.
4. At the bottom of the page, point to the two links: **Explore the Marketing reports** and the **Marketing overview** dashboard.
   > **Highlight:** "Revenue impact tells you what each tool added. The reports show the sales, checkouts and contacts behind it."
5. Go to **Marketing > Checkouts**. Show the statuses (**Not paid**, **Paid after a reminder**) and the column showing where each visitor came from.

### Scenario 2: Checkout recovery and Welcome back (6 min)

1. Go to **Settings > Sign-up and checkout settings**. Show **Ask guests for their name and email before payment** and **How customers agree to reminder emails**.
2. Open **Agents** from the account menu. Under **Revenue**, open **Checkout Recovery**.
3. Walk through the settings: **First reminder after** (60 min), **Second reminder after** (24 h), **Add a discount code to the second reminder** (off), **Comparison group (%)** (10), **Send without waiting for review** (on).
   > **Highlight:** It sends on its own from day one because the emails are the location's own templates (**Abandoned Checkout** and **Abandoned Checkout Final**).
4. Open the Members Portal in a private window as a guest. Start a meeting room booking, complete the **Your details** step with the test email, then leave without paying.
   > **Highlight:** "This step is new. Without it, a guest is anonymous until they pay."
5. Back in **Marketing > Checkouts**, find the **guest checkout you prepared before the session** (it shows **Not paid**). Choose **Send reminder now**.
6. Open the test inbox. Show the email: the basket with pictures and dates, the total, the **Finish your order** button and the unsubscribe line.
7. Click **Finish your order** and show the basket rebuilt on the portal.
   > **Highlight:** Prices and availability are checked again. Nothing was reserved.
8. Sign in to the portal as the **test customer** with the unpaid booking. Show the **Welcome back** bar under the menu, then click **Finish booking**.
   > **Highlight:** "The email brings them back. The bar catches the ones who come back on their own."

### Scenario 3: Checkout offers (4 min)

1. Go to **Marketing > Checkout offers**. Show **Suggested offers** above the list.
2. Choose **Create offer**: **Booking extra**, the catering product, shown **Next to the basket**, for **everyone**, when the basket has a meeting room. Give it a name and save.
3. Open the offer and scroll to **Where and when this offer shows**.
   > **Highlight:** It lists the resources that qualify, and warns **This offer will never show** if no resource sells the extra.
4. Make sure the offer is active, and that the **Checkout offers** agent is on under **Agents > Revenue**.
5. On the portal, start a booking for the meeting room. Show the card next to the basket and the **Book for longer** price break.

### Scenario 4: Agents that wait for review (3 min)

1. Open **Agents > Revenue > Membership offers**. Use **Try it on real data** on the prepared test customer to show the email they'd get.
2. Go to **Inbox > Suggestions** and open the waiting draft. Show **approve**.
   > **Highlight:** Membership offers, Upsell Opportunities and Win-back all wait here by default, until the team trusts the drafts.
3. Point to **Upsell Opportunities** in the list ("this is Plan upgrades"), and to **Win-back** under **Retention**.

### Scenario 5: Audience, campaign and promotion (4 min)

1. Go to **Marketing > Audiences** and choose **Create audience**. Name it *Day-pass buyers without a plan*, **Made of** **Customers**.
2. Add **Include anyone who** bought a pass at least 2 times in the last 30 days.
3. Add a **Plan** rule for customers with no plan.
   > **Highlight:** The **Who matches** card updates as you edit. Point out **can be emailed** versus the total.
4. Go to **Marketing > Campaigns** and choose **Create campaign**. Pick the audience, choose the discount code for variant A, keep **Send an email**, and accept the default schedule.
5. On the campaign's page, choose **Add variant** and turn **Give a discount** off for variant B.
   > **Highlight:** "Does the discount actually earn its keep? Revenue after discounts decides."
6. Choose **Start campaign** to show the numbers dialog, then **cancel**.
7. Go to **Marketing > Promotions**, open a pop-up with a welcome code, and use **Preview** on **Phone**.

---

## Wrap-up

Recap the key takeaways:

1. **The journey:** before they buy, at checkout, when they don't complete the purchase, after they buy, when they stop coming. There's a tool for each.
2. **Four groups:** portal tools that send nothing, agents that send on their own, agents that wait for review, and the operator's own audiences, campaigns and promotions.
3. **Measured honestly:** every tool keeps a random comparison group back (10% by default). Quote the **extra revenue**, not "after a click".
4. **Guardrails are shared:** consent, cookie banner, a weekly limit of 2 across every tool, quiet hours 21:00–08:00, an unsubscribe link in every email.
5. **Start simple:** Checkout recovery with guest details on, then offers and Welcome back, then the rest.

### How to position it

**Start with their own numbers.** Revenue impact shows online sales and the share of checkouts not paid **before any tool is on**.

**Start simple.** Recommend this rollout order:

1. **Checkout recovery** with the guest details step on
2. **Checkout offers** and **Welcome back**, which send nothing
3. **Membership offers**, **Plan upgrades**, **Win-back** and **Browse reminders**
4. **Audiences, campaigns and promotions**, once someone at the location owns marketing

**Lead with measurement.** The headline figure is extra revenue against a comparison group. "After a click" is shown beside it, labelled as such.

> "You already have people who got to the payment page and left. Turn on Checkout recovery and see what it brings back, compared with people who got no reminder."

> "Every tool reports the extra revenue it made, not every sale that came after an email."

Then work through the objections below together, and close out by sharing the handbook link and the flow-docs links.

### Objections you'll hear

Try answering each one before you reveal it.

- **"We already have an email tool."** It doesn't know who left a basket an hour ago, what a plan would have cost a regular buyer, or whether the booking was paid. These tools work from Nexudus's own checkouts and invoices.
- **"Won't discounts cost us?"** Every discount is off by default, personal and single-use, and revenue is counted after discounts. A campaign variant without a discount shows whether the code earns its keep.
- **"We'll annoy our customers."** Two marketing messages a week at most unless they change it, nothing at night, an unsubscribe link in each, and the portal tools send nothing.
- **"Isn't browse tracking creepy?"** It's one email about one item, never says how often they looked, respects cookie choices and opt-outs, and ignores the customer's own pages.

---

## Quick reference: agent defaults

| Agent | Where | Channel | Out of the box | Key defaults | Measured on |
| --- | --- | --- | --- | --- | --- |
| Checkout recovery | Agents > Revenue | Email; first reminder can be a text | Sends on its own | 1st after 60 min, 2nd after 24 h, code off | Online spend in the 7 days after |
| Checkout offers | Agents > Revenue + Marketing > Checkout offers | Members Portal | Sends nothing | 2 offers at once; plan suggestion looks back 60 days | What the checkout paid |
| Welcome back | Agents > Revenue | Members Portal | Sends nothing | Checkouts from the last 7 days; min value 0 | Checkouts paid within 7 days |
| Browse reminders | Agents > Revenue | Email | Sends on its own | 2 days in 7, or 3 times in 48 h; repeats every 2 weeks; never a discount | Matching purchases in the 7 days after |
| Membership offers | Agents > Revenue | Email | Waits for review (expires in 7 days) | 60 days, 3 purchases, spend at least 60%; once every 30 days | New monthly recurring revenue in 30 days |
| Plan upgrades (Upsell Opportunities) | Agents > Revenue | Email | Waits for review (expires in 7 days) | 3 periods; extras ≥ 50% of the difference and ≥ 20 | Upgrades scheduled within 30 days |
| Win-back | Agents > **Retention** | Email | Waits for review (expires in 3 days) | > 2× usual gap and ≥ 21 days; ≤ 150 days; once every 60 days | All spend in the 14 days after |

All agents: **Comparison group (%)** 10 by default (0–20). A figure needs 30 in the comparison group and 30 reached.

## Questions the group may ask

- **Can I send the handbook to a customer?** No — the handbook is internal. Use flow-docs.nexudus.site for customers.
- **Does any of this connect to the CRM?** Yes, in two places. CRM stages have a **Clicked a membership offer** auto-assignment option, and the **Person joins an audience** workflow trigger can start any action, including adding someone to a CRM stage.
- **Can a campaign send texts?** No. Campaigns use email and the portal banner. Only Checkout recovery's first reminder can be a text.
- **Can we upload an audience to Facebook or Google Ads?** No. Audiences stay in Nexudus. For ads, operators use the Members Portal ad tags.
- **Does Welcome back hold the room?** No. Nothing is reserved. Prices and availability are checked again when the customer comes back.
- **Does a new plan from Plan upgrades start straight away?** No. Every change takes effect at the next renewal. Mid-period prorated switching isn't built.
- **Can someone get a Checkout recovery email and a payment reminder for the same booking?** No. Checkouts with an unpaid invoice are left to the payment reminders.

---

## Facilitator checklist

### Before the session

- [ ] Confirm the demo account and that it uses the Members Portal, not the classic portal
- [ ] Turn on guest details, Checkout recovery and Welcome back, **then** create the demo checkouts
- [ ] Create a guest checkout 1–24 hours before the session with a test inbox you can show on screen
- [ ] Prepare a signed-in test customer with an unpaid booking checkout from the last 7 days
- [ ] Set up a meeting room that sells a visible booking add-on, and switch on the Checkout offers agent
- [ ] Switch on Membership offers a day early (review on) and confirm a draft is waiting in Inbox > Suggestions
- [ ] Have an active discount code ready for the campaign and promotion
- [ ] Download backup screenshots from the handbook posts
- [ ] Open the Marketing folder in Reports > Browse and the Marketing overview dashboard, and confirm both load

### During the session

- [ ] Keep an eye on timing and signal section transitions clearly
- [ ] Don't start the campaign; stop at the start dialog
- [ ] Capture questions and friction points for follow-up

### After the session

- [ ] Share the session recording, the handbook link and the flow-docs links
- [ ] Switch off demo agents and campaigns if the demo account is shared
- [ ] Document any product insights or training gaps
