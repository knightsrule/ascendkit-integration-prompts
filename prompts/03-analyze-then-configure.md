# Prompt 3 — Analyze the Codebase, then Configure (Backup)

Use this when running AscendKit on a **real project that lacks a comprehensive
README**. Instead of relying on a written overview, the assistant first analyzes
the code to infer the product, then configures resources via the AscendKit CLI.

This is the backup for [Prompt 2](02-configure-with-ascendkit.md). If your project
already has a rich README, use Prompt 2 directly.

Copy the block below into your IDE/AI assistant.

---

```prompt
This project does not have a comprehensive README. First, analyze the codebase to infer the product: its purpose, target users, authentication and signup flows, customer lifecycle and onboarding journeys, transactional and lifecycle emails, surveys, and sender identities. Summarize what you find and state your assumptions.

Then, using the document link shared by ascendkit.dev, configure all necessary resources that this project needs using the AscendKit CLI, based on that analysis.
```

---

## Notes

- Review the assistant's inferred summary before it provisions anything — code
  analysis is a best guess, not a spec.
- Make sure the AscendKit CLI is installed and you are authenticated first.
- The "document link shared by ascendkit.dev" is available after you sign up (open public beta).
