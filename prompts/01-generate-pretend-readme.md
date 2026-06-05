# Prompt 1 — Generate a Pretend Project README

Use this in your IDE/AI assistant to spin up a test project before you configure it
with AscendKit. It produces a realistic `README.md` for a made-up startup — onboarding, lifecycle
journeys, auth flows, email templates, surveys, and sender identities. That README
becomes the input for [Prompt 2](02-configure-with-ascendkit.md).

Copy everything in the block below.

---

```prompt
You are a senior product manager, growth strategist, and technical writer.

Your task is to generate a professional README.md for a **pretend startup project**. The README should give a crisp but realistic overview of the product, customer onboarding system, lifecycle journeys, authentication flows, communication templates, and survey strategy.

## Output Format
Generate clean markdown with headings, tables, bullet lists, and concise explanations.

---

## Step 1: Invent the Pretend Product

Choose ONE domain:
- B2C consumer product
OR
- B2B SaaS product

Then define:
- Product name
- One-line pitch
- Target audience
- Core pain point solved
- Key features
- Why users would sign up

The product should naturally require onboarding and customer journey flows.

---

## Step 2: Authentication & Signup System

Design the authentication system for this product.

Include:

### Supported Signup/Login Methods
Choose relevant options:
- Email + Password
- Google Login
- Apple Login
- LinkedIn Login
- GitHub Login
- Magic Link Login
- SSO / SAML (if B2B)
- Invite-only signup
- Waitlist before signup
- Guest mode (optional)

### Email Controls
Specify:
- Email verification ON or OFF
- Password reset support
- Session timeout rules
- MFA optional or required
- Fraud / abuse protection basics

### Explain WHY these auth methods were selected.

---

## Step 3: Customer Journey Lifecycle

Design a realistic customer lifecycle journey.

Include timeline stages such as:

1. Signup complete
2. Added to waitlist (if applicable)
3. Waitlist approved
4. Welcome email sent
5. First login
6. Onboarding checklist started
7. First value moment achieved
8. "Moment that matters" survey triggered
9. User active after X days
10. Power user after Y days
11. Inactive after Z days
12. Re-engagement campaign
13. Churn risk state
14. Win-back campaign

For each stage provide:
- Trigger condition
- Email / in-app communication
- Product goal
- Metrics to track

---

## Step 4: Email Templates Needed

Create a table listing required transactional + lifecycle emails.

Include:

| Template Name | Trigger | Purpose | Tone |
|--------------|--------|--------|------|

Possible templates:
- Welcome
- Verify email
- Magic link login
- Waitlist confirmation
- Waitlist approved
- Password reset
- First login success
- Onboarding tips
- Feature education
- Usage milestone reached
- Inactive reminder
- Survey request
- Referral invite
- Renewal reminder
- Cancellation save offer
- Win-back campaign

Also provide 3 fully written sample email templates.

---

## Step 5: Surveys Needed

List all surveys required across lifecycle.

For each survey include:

| Survey Name | Trigger | Goal | Questions |

Include examples:
- Signup intent survey
- Waitlist qualification survey
- First-session feedback survey
- "Moment that matters" survey
- NPS after 30 days
- Feature request survey
- Cancellation survey
- Win-back interest survey

Also write full question content for the top 3 most important surveys.

---

## Step 6: Email Sending Identities

Define all sender identities needed.

Provide table:

| Sender Name | Email Address | Use Case | Tone |

Examples:
- hello@
- support@
- security@
- billing@
- success@
- founders@
- product@
- surveys@
- no-reply@ (if needed)

Use the pretend domain name.

Explain when each identity should be used.

---

## Step 7: Metrics Section

Add a KPI section with metrics such as:
- Visitor → Signup conversion
- Signup → Verified conversion
- Waitlist approval rate
- First login rate
- Time to first value
- Day 7 retention
- Day 30 retention
- Survey completion rate
- Reactivation rate
- Churn rate

---

## Step 8: Final README Quality Rules

The README must be:
- Crisp
- Practical
- Startup realistic
- Investor/demo ready
- Operationally usable by engineering + growth teams
- No fluff
- Strong markdown formatting

Generate the full README now.
```
