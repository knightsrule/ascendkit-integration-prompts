# Testing AscendKit — Prompts & Walkthrough

A simple, copy-paste experiment to see what [AscendKit](https://ascendkit.dev)
can do. You spin up a **pretend startup**, let AscendKit read its README, and watch
it configure all the resources the project needs — auth flows, lifecycle journeys,
email templates, surveys, and sender identities — through the AscendKit CLI.

No real product required. Once the pretend run works, point the same prompts at a
real project of yours.

---

## What is AscendKit?

AscendKit reads your project's overview and provisions the customer-facing
infrastructure a product needs (authentication, lifecycle/onboarding journeys,
transactional + lifecycle emails, surveys, and sender identities) using its CLI —
so you don't wire each piece by hand.

---

## Prerequisites

1. Sign up at **[ascendkit.dev](https://ascendkit.dev)**. You'll land on a
   waitlist that gets approved manually — so do step 2 while you wait.
2. An IDE or AI coding assistant you can paste prompts into.

---

## Steps

### 1. Sign up (then wait for approval)

Request access at [ascendkit.dev](https://ascendkit.dev). You'll get an
approval email with a document link you'll need in step 3.

### 2. While you wait — generate a pretend project README

Run **[prompts/01-generate-pretend-readme.md](prompts/01-generate-pretend-readme.md)**
in your assistant. It produces a realistic `README.md` for a made-up startup,
complete with onboarding, auth, lifecycle journeys, email templates, and surveys.
Save the output as `README.md` in a fresh project folder.

### 3. After approval — let AscendKit configure everything

With your approval email in hand and the README from step 2 in your project, run
**[prompts/02-configure-with-ascendkit.md](prompts/02-configure-with-ascendkit.md)**.

The prompt:

> My project's overview is in the README. Use the document link shared by
> ascendkit.dev and configure all necessary resources that this project needs
> using the AscendKit CLI.

This is where you see AscendKit provision the whole stack from a plain-English
overview.

### 4. Try it on a real project

Once the pretend experiment clicks, point prompt 2 at one of your existing projects.

> **Assumption:** Prompt 2 expects the project to have a comprehensive README that
> describes the product. Real projects often don't. When the README is thin or
> missing, use **[prompts/03-analyze-then-configure.md](prompts/03-analyze-then-configure.md)**
> instead — it analyzes the codebase to infer the product first, then configures.
> Review the inferred summary before it provisions anything.

---

## Repo contents

| File | Purpose |
|------|---------|
| [prompts/01-generate-pretend-readme.md](prompts/01-generate-pretend-readme.md) | Generate a realistic pretend-startup README |
| [prompts/02-configure-with-ascendkit.md](prompts/02-configure-with-ascendkit.md) | Have AscendKit configure all project resources (needs a good README) |
| [prompts/03-analyze-then-configure.md](prompts/03-analyze-then-configure.md) | Backup: analyze the codebase first, then configure (thin/missing README) |
