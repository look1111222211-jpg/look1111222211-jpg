# Which customer needs an answer first?

One shopper reports a broken lamp. Another asks when an order will arrive. I built an n8n automation for an online shop’s shared inbox. It gives the damage report priority and assigns both requests to the right people.

A manager gets an alert if a reply is overdue.

## What happened with 17 sample emails

- **15 requests** reached the right teams.
- **2 spam messages** stayed out of the support queue.
- Processing the same emails again created **no duplicate tickets**.

[See the sample inbox and the checks I ran](https://nova-slice-e68.notion.site/3fbf35dfa98a81aba5e1d06da1704c54)

<details>
<summary>How the team tracks overdue replies</summary>

I used n8n to sort messages from Gmail, keep a record of each request in Google Sheets and notify the person responsible in Telegram. Managers can request a summary in Google Docs.

I checked three stages of escalation manually. The scheduled check is paused. These tests cover assignment and alerts. I did not measure response times in a live shop.

</details>

[More projects on GitHub](../README.md)
