Integrating Your Crew with Zapier and Telegram
This guide will walk you through the process of converting your Crew into an API and seamlessly integrating it with Zapier to interact with Telegram Bot.

Prerequisites
Before you begin, ensure you have the following:

Built & Deployed Your Crew

Follow the guide on [Using Your Crew's API](https://github.com/hung6895/seamless_wrap/wiki/Using-your-crew's-API) to set up and deploy your crew on AIxBlock.
API Access

Once deployed, you will receive a Base URL and Payload format, which are essential for API communication.
Telegram Bot API Knowledge

Familiarize yourself with the following Telegram Bot API functionalities:
setWebhook: To configure a webhook for receiving messages.
sendMessage: To send messages to users.
Ensure you have a valid Telegram Bot Token.
Zapier Setup
You will need to set up three Zapier integrations to handle the end-to-end communication:

1. Telegram Webhook Setup (Optional)
This Zapier automation is responsible for setting the webhook for the Telegram Receiver Zapier.
This step can be skipped if you manually POST the webhook configuration to the Telegram Bot API.
<img width="846" alt="Screenshot 2025-03-02 at 14 37 28" src="https://github.com/user-attachments/assets/f1bfccad-d9b4-4670-ba2d-ac9615e9f130" />

2. Telegram Receiver Zapier
Handles receiving messages from Telegram and forwarding them to your AIxBlock Crew API.

Zap 1: Webhook Trigger
Captures incoming messages from Telegram Bot via Webhook.
<img width="920" alt="Screenshot 2025-03-02 at 14 40 02" src="https://github.com/user-attachments/assets/860958aa-b586-49e1-90c1-378ae9ca5b3b" />

Zap 2: POST Request
Sends the received message to the AIxBlock Crew API for processing.
<img width="921" alt="Screenshot 2025-03-02 at 14 41 11" src="https://github.com/user-attachments/assets/a5b5c695-24eb-4a6c-aab3-d77783021568" />

3. Telegram Chatbot Sender Zapier
Handles sending AI-generated responses from AIxBlock Crew API back to Telegram.

Zap 1: Webhook Trigger
Captures the response from the AIxBlock Crew API.
<img width="975" alt="Screenshot 2025-03-02 at 14 43 09" src="https://github.com/user-attachments/assets/7307a6ec-a74f-4d8f-af59-8e6fa52640e3" />

Zap 2: POST Request
Sends the AI-generated response to the Telegram Bot API to reply to the user.
<img width="999" alt="Screenshot 2025-03-02 at 14 43 58" src="https://github.com/user-attachments/assets/0e7a8986-b951-429c-bf6a-71fb6651fd96" />

By following this guide, you can seamlessly integrate AIxBlock Crew with Zapier and Telegram, enabling automated chatbot interactions. 🚀