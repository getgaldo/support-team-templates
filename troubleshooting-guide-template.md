# Troubleshooting guide template for support teams

For one hard ticket that is solved now. Write it the same day, and keep the dead ends in.

| Part | What you write |
|---|---|
| Name | The problem in the words of the customer |
| How to spot it | What you see in the ticket and in the account |
| What you need first | Access and tools |
| First check | The one check that tells you most |
| Steps with the reason | One action per step. Add why where it is not obvious. |
| Dead ends | What somebody tried that did not help, and the reason |
| Exceptions | "If ... then ...", under the step it belongs to |
| When to hand it over | What tells you to stop, and who gets it |
| When it is done | What you check before you mark the ticket as solved |
| Owner and next check | One named person and a date |

## Copy this

```text
TROUBLESHOOTING GUIDE

Name
[The problem in the words of the customer.]

Owner and next check
[One named person, and the date they check it again.]

How to spot it
[What the customer says. What you see in the account.]

What you need first
[Access, tools and what to ask the customer.]

First check
[The one check that tells you most. What you expect to see.]

Steps
1. [One action per step.]
   Reason: [Why, where it is not obvious.]
   If [exception], then [what to do].
2. [One action per step.]
   Reason: [Why, where it is not obvious.]
   If [exception], then [what to do].
3. [One action per step.]

Dead ends
- [What somebody tried.] It did not help because [reason].
- [What somebody tried.] It did not help because [reason].

When to hand it over
[What tells you to stop. Who gets the ticket. What you send with it.]

When it is done
[What you check before you mark the ticket as solved.]

What was different last time
[Date, name and one line. The owner moves it under the right step.]
```

## Which tickets need a guide?

A ticket needs a guide if one of three things is true. One yes is enough.

- It took much longer than a normal ticket.
- It went to somebody senior.
- It will come back.

## What does a filled-in guide look like?

Here are the ten parts for one demo ticket. The data is made up and Stripe is in test mode.

| Part | In the demo ticket |
|---|---|
| Name | Customer paid for Pro but still on Starter |
| How to spot it | The customer says they paid for Pro. The account in Admin still says Starter. |
| What you need first | The open ticket. Access to Admin, Feature flags and Stripe. |
| First check | Open Billing in Admin and view the payment in Stripe. In the demo ticket it succeeded. |
| Steps with the reason | 1. In Stripe open Webhooks and click "Account plan updates". The error rate was 100 %, so the update from Stripe failed. 2. In Admin click "Sync plan from Stripe" and confirm. 3. Check that the plan says Pro. 4. Reply and mark the ticket as solved. |
| Dead ends | Delete the cached plan. The plan was still Starter. Remove the old override in Feature flags. It was not blocking the account. |
| Exceptions | The demo ticket had none, so we made one up. If the plan still says Starter after the sync, then hand the ticket over. |
| When to hand it over | Not in the demo ticket. One agent solved it. |
| When it is done | The plan says Pro. The reply is sent. The ticket is marked as solved. |
| Owner and next check | Not in the demo ticket |

## Three questions for the person who solved it

1. Where did you look first?
2. What did you try that did not help?
3. In which case would you do something else?

Word file: [word/troubleshooting-guide-template.docx](word/troubleshooting-guide-template.docx). Why the dead ends stay in: https://getgaldo.com/guides/troubleshooting-guide-template
