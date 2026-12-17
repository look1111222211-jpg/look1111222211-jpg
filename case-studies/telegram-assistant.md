# Answer common questions in Ukrainian and English on Telegram

A team that answers the same questions every day can keep approved replies in one place. I built a Telegram assistant that returns a saved answer when it recognises the question.

For a new request, the team can ask for a draft or an image and review it in the same chat.

[Watch the assistant respond in Telegram](https://www.loom.com/share/9474b7fe28b64340b0fed43bc34c9890)

## What I checked

I used sample requests to test both image formats. A portrait image for Instagram and a landscape image for Facebook arrived in the chat for review.

Each request starts fresh. The assistant cannot refer back to previous messages, interpret an uploaded image or process a voice note.

<details>
<summary>How the assistant chooses a response</summary>

The n8n workflow checks for an approved answer first. It can return a match in either language without generating a new reply.

For new content, the assistant can draft text or create an image. The two sizes are 1024 × 1536 pixels for portrait and 1536 × 1024 for landscape. The chat shows a typing indicator while the assistant works and a message if image generation fails.

I used the Telegram Bot API, GPT-4o mini and GPT Image 1 Mini. This version has no connection to an external knowledge base.

</details>

[More projects on GitHub](../README.md) · [Full portfolio](https://nova-slice-e68.notion.site/Vadym-Dudka-3b7f35dfa98a80d485cfdf6ecab41b67)
