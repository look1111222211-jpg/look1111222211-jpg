# Which support calls need a second listen?

I built a tool that helps support managers choose which recorded calls to revisit. It scores each call against eight criteria and explains every score. The manager makes the final judgement.

## Five sample calls, three alerts

The review produced **40 scores and 40 comments**. Three calls fell below the alert threshold of 3 out of 5. All three alerts reached Telegram.

I ran the same recordings through the review again. It created no extra rows or repeat alerts.

[See the review criteria, results and alerts](https://nova-slice-e68.notion.site/3fbf35dfa98a81b5bc53dc0abd06f342)

<details>
<summary>How I checked the recordings and alerts</summary>

I used n8n to collect recordings from Google Drive, check the audio format, transcribe the conversations and filter out voicemail or unusable recordings. Google Sheets stores the scores and comments.

Two calls were rated good and three poor. The average score was 3.3 out of 5. I also tested three classification scenarios and ran eleven additional checks using sample data.

This project reviews existing recordings. Five calls are too few to establish accuracy across other types of conversations.

</details>

[More projects on GitHub](../README.md)
