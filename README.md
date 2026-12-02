# Salida prototypes (LTV final project)

Salida helps collection agencies reach fair, affordable payment plans with the people who owe them. This repo holds two separate clickable prototypes: one for the **consumer** who owes the balance, and one for the **collector** (the agency and its agents, Salida's customer).

## ▶ View the apps

| | Who it's for | Open it |
|---|---|---|
| **Consumer app** | The person who owes the balance | **[Open the consumer app](https://YOUR-USERNAME.github.io/salida-prototypes/consumer/)** |
| **Collector portal** | Collection agency agents | **[Open the collector portal](https://YOUR-USERNAME.github.io/salida-prototypes/collector/)** |

Both apps run in the browser with nothing to install. A landing page that links to both is at **[YOUR-USERNAME.github.io/salida-prototypes](https://YOUR-USERNAME.github.io/salida-prototypes/)**.

---

## Consumer app — `consumer/index.html`

What a consumer sees after their collector invites them to Salida. It follows one sample consumer, Marcus, from sign-up to a payment plan.

1. **Sign up:** continue with Apple, Google, Microsoft, email or phone, then confirm identity with date of birth and ZIP code. Salida then loads the account data from the collector.
2. **Profile:** balance, original creditor, account number, days past due, last payment, contact details and credit score, with links to dispute the debt or contact a lawyer.
3. **Questionnaire:** take-home pay, pay frequency, essential expenses, available lump sum and any hardship.
4. **Plans:** four payment plans (A–D) tailored to those answers, from a single lump-sum settlement to a full-balance or hardship plan.
5. **Plan page:** compare plans side by side, switch plans (with undo) and change plans later.
6. **Credit page:** score factors, ways to improve, a spending tracker, bill reminders and an emergency fund.

## Collector portal — `collector/index.html`

What an agent at a collection agency uses. The sample agent is Alex Rivera at the fictional Keystone Recovery Partners. Salida plugs into the agency's existing collection system rather than replacing it; the prototype uses Latitude as the example and shows a "Synced with Latitude" indicator.

- **Sign in:** Google Workspace, Microsoft, company SSO, or email and password (pre-filled for the demo).
- **Agent dashboard:** KPIs (balance assigned, accounts on a plan, collected to date, needs action), a list of 12 sample consumers with status and plan progress, filters and search, and a "Today" task list.
- **Client detail** (click any client), with tabs for:
  - *Overview:* account facts, the consumer's questionnaire answers and affordability, current plan, plan options with expected recovery, and requests to approve or counter.
  - *Contact history:* calls, emails, texts, letters, app activity and in-app chat in one timeline, plus contact preferences and calls in the last 7 days against the Reg F limit.
  - *Payments:* received, missed and scheduled payments, and plan progress.
  - *Documents:* validation notice, payment agreement, settlement letter, dispute and attorney documents.
- **Negotiation assistant:** a chat button on every page that suggests offers and responses to objections within the agency's plan rules (40% max discount, 24-month max term, $50 minimum payment) and cites relevant FDCPA and Reg F rules.

## Notes

- All names, accounts and figures are fictional.
- The two prototypes are not connected: actions taken in one don't appear in the other.

## Repo layout

```
index.html            Landing page linking to both apps
consumer/index.html   Consumer app
collector/index.html  Collector portal
.nojekyll             Tells GitHub Pages to serve the files as-is
```
