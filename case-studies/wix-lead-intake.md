# From a Wix quote request to the sales team

When a customer asks for a quote on a service company’s website, the sales team needs the details in Zoho CRM. I used n8n to send them there directly from the Wix form.

[Watch the request move through the four services](https://www.loom.com/share/a1f5f580da6949aa96f9aa5ede2e1563)

## Where the enquiry goes

I followed one sample request through the system.

- **Sales** receives the lead in Zoho CRM and a Telegram alert.
- **Operations** gets a copy in Google Sheets.
- **Marketing** sees a suggested priority in Klaviyo and the reason behind it.

**Before launch**, I’d check what should happen when a customer submits the form twice. This version can create an extra lead, spreadsheet row and alert.

<details>
<summary>How the form connects to each service</summary>

Wix sends the form to n8n. The workflow sends the relevant fields to each destination. It checks the email address on the Klaviyo branch, where it also creates or updates the customer profile and adds it to the selected list.

Before connecting a live form, I’d move the checks for required fields ahead of all four destinations, use the submission ID to recognise repeats, and test a second order from the same customer. This project covers form intake. [Email approval and reminders](https://nova-slice-e68.notion.site/405f35dfa98a81f2b2b0c76ecaa12165) are a separate project.

![The Wix form connects to Google Sheets, Telegram, Zoho CRM and Klaviyo in n8n.](../assets/wix-workflow.jpg)

</details>

[More projects on GitHub](../README.md) · [Full portfolio](https://nova-slice-e68.notion.site/Vadym-Dudka-3b7f35dfa98a80d485cfdf6ecab41b67)

[original-cover]: ../assets/wix-lead-intake-cover.png
