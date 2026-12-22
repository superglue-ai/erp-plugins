# Finance for Sage Intacct

Ask Claude or ChatGPT for financial statements, aging and any record in Sage Intacct, find out what changed, and save drafts. This plugin is made by superglue. It is not a Sage product.

## Install

```bash
claude plugin marketplace add superglue-ai/erp-plugins
claude plugin install superglue-intacct@superglue
```

## Connect

1. In Claude Code, run `/mcp`, select `superglue-intacct` and choose to authenticate. In the Claude or ChatGPT app, choose Connect.
2. Choose if it may save drafts, then sign in to Sage Intacct.

The first person in a company needs an Intacct administrator to allow the app. The sign-in page shows the steps and the client ID.

## Try it

- "Show the P&L for this year by quarter and explain the largest changes."
- "Which vendor bills are open and overdue?"
- "Which ten vendors did we spend the most on, by month?"
- "Who changed vendor records since Monday, and what did they change?"
- "Enter this vendor invoice as a draft bill."
- "Create a journal entry that accrues 1,250.00 of legal fees for this month."

## What it runs and sends

- The plugin contains skills and one remote MCP server. It runs no code on your computer.
- The server calls the Sage Intacct REST API with your user's permissions. The records you ask for pass through the server to your AI app.
- The server stores your company ID, user ID, the email address of your Intacct user and encrypted Intacct sign-in tokens. It never receives your Intacct password.
- For each draft it saves, the server keeps the record key and a fingerprint of the content for 30 days, so the same draft is not saved twice. It does not keep the content. Encrypted backups are deleted after 14 days.
- The server counts how many calls each user makes per day and keeps the counts for 90 days.
- To disconnect, clear the authentication in `/mcp`, or disconnect in the Claude or ChatGPT app. The server deletes the Intacct tokens when no other app of yours uses them, or at the latest 30 days after the last use.
- superglue's [privacy policy](https://superglue.ai/privacy_policy/) applies. For questions or to delete your data, write to security@superglue.ai.

## Changes

The assistant can save journal entries, bills, invoices, purchase orders, sales orders, expense reports and other records as drafts. It shows you the record and asks first. The draft is saved with your Intacct user, and a person posts or submits it in Intacct. Payments and refunds are not possible. To allow reading only, untick "Let it save drafts" when you connect.

## Problems

- **Error `invalid_client` in Sage Intacct:** the app is not allowed in your company yet. An administrator adds the client ID from the sign-in page under Authorized client applications. A new entry can take a few minutes to work. Then go back to the sign-in page and continue again.
- **Sign in again:** in the Claude or ChatGPT app, open the connector settings and connect again. In Claude Code, run `/mcp`, select `superglue-intacct` and authenticate.
