# Which Zoho CRM deals need a call today?

I built a daily brief and a weekly review for sales managers. Each flagged deal comes with a reason and a suggested next step, based on the team’s notes, calls and open tasks.

## What the reports showed

**Daily brief.** The summary covered 12 sample deals. Seven received a more detailed review.

**Weekly review.** Of eight deals in a separate review, three needed urgent attention. The report marked three as medium priority and two as normal.

**Repeat check.** I ran the update again. Google Sheets still held eight rows, one for each deal.

[View the reports and sample results](https://nova-slice-e68.notion.site/3ecf35dfa98a80688d0ee26e116d66d2)

<details>
<summary>How I checked for duplicate rows</summary>

I connected Zoho CRM to n8n. The daily brief, weekly review and Friday forecast draw on the same records. The workflow checks the AI assessment, matches the deal ID to its row in Google Sheets and sends the report or alert to Telegram.

I verified that each update kept the existing row. The screenshot shows eight rows, eight unique deals and zero duplicates.

![The repeated update left eight rows for eight deals in Google Sheets.](../assets/sales-replay-proof.png)

I checked the reports using sample data. I did not measure forecast accuracy or changes in sales.

</details>

[More projects on GitHub](../README.md)

[original-cover]: ../assets/crm-sales-reporting-cover.png
