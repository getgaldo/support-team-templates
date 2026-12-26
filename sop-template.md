# SOP template

| Part | What to write |
|---|---|
| Title | The task as a person would ask for it |
| Owner | One named person who keeps this SOP correct |
| Last checked | The date the owner last ran through the steps |
| Purpose | One sentence on why this task exists and who it affects |
| When to use it | The trigger. What has to be true before you start |
| What you need first | Tools, access and information |
| Steps | A numbered list. One action in each step |
| Exceptions | Cases where a step is different, written under that step |
| When to escalate | The point where you stop and who you hand it to |
| When it is done | How you know the task is finished |

## Filled in

This example comes from the sample case on our site. It is demo data, with no real customer in it.

| Part | Example |
|---|---|
| Title | Customer paid for Pro but still on Starter |
| Owner | Support lead |
| Last checked | 25 December 2026 |
| Purpose | The customer gets the plan they paid for on the same day. |
| When to use it | A customer paid for Pro but the account still says Starter. |
| What you need first | The open ticket and access to Admin, Feature flags and Stripe. |
| When to escalate | Not set in the sample. A lead adds it before approving. |
| When it is done | You synced the plan from Stripe, sent the reply and marked the ticket as solved. |

1. Open the ticket and go to the account of the customer in Admin.
2. Open Billing and view the payment in Stripe.
3. Check the webhook for account plan updates.
4. Click "Sync plan from Stripe" in Admin and confirm.
5. Reply to the customer and mark the ticket as solved.

Word file: [word/sop-template.docx](word/sop-template.docx). How to use it: https://getgaldo.com/guides/sop-template-word
