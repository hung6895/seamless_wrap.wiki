# Integrate with Zapier

This guide will walk you through the process of converting your crew into an API and integrating it seamlessly with Zapier.

## Prerequisites

1. **Built Your Crew**: Make sure you have [[built your crew](https://github.com/hung6895/seamless_wrap/wiki/Using-your-crew's-API)](https://github.com/hung6895/seamless_wrap/wiki/Using-your-crew's-API) and [[deployed it on AIxBlock](https://github.com/hung6895/seamless_wrap/wiki/Using-your-crew's-API)](https://github.com/hung6895/seamless_wrap/wiki/Using-your-crew's-API).
2. **API Access**: Once your crew is live, you will receive a **Base URL** and a **Token**—these are essential for accessing your crew's API.

---

## 1. Example Workflow

Here's a simple example of how the workflow will operate:

- The first Zapier(Zapier Trigger) assign task input to AIxBlock crew 
- AIxBlock crew return task output via webhook to the second Zapier (Zapier Receiver)
More details:

**Google Forms (Trigger/Input)** → **Zapier Trigger (Trigger/Input)** → **Crew Scoring Lead (Task/Output)** → **Zapier Receiver (Webhook/Output)** → **Google Mail (Send Email/Output)**

---

## 2. Set Up Zapier Webhook Receiver

### 2.1 Create a New Zap

1. Log into your Zapier account.
2. Click **Create Zap**.

### 2.2 Add a Webhook Trigger

1. Choose **Webhook by Zapier**.
2. Select **Catch Hook**.
3. Copy the generated webhook URL (e.g., `https://hooks.zapier.com/hooks/catch/xxx/yyy/`).

> **Tip:** Save this URL for later—it will be needed in your crew API configuration.

![Webhook Setup](https://github.com/user-attachments/assets/7640c2c1-bb0e-4f35-bb39-68e44b876fb4)

---

## 3. Create Google Form

1. Open [[Google Forms](https://forms.google.com/)](https://forms.google.com/).
2. Create a form with the necessary fields (e.g., name, email, lead score).
3. Submit a test response to verify the integration later.

---

## 4. Set Up Zapier Trigger

### 4.1 Add Google Forms Trigger

1. In Zapier, add **Google Forms** as a trigger.
2. Select the Google Form you just created.

### 4.2 Add Crew POST URL

1. Add a **Webhook Action**.
2. Select **POST** as the HTTP method.
3. Enter your crew's **Base URL**.
4. Add your **Token** to the headers for authentication.

### 4.3 Map Variables from Google Form

1. Map the form fields to the request body as follows:
    - **lead_name** → `What is your name`
    - **lead_title** → `What is your title`
    - **company_size** → `What is the size of your company`
    - **company_name** → `What is your company name`
    - **annual_revenue** → `What is your company annual revenue`
    - **linkedin** → `What is your LinkedIn`

   Use the corresponding fields from the Google Form's dynamic data, as shown in the Zapier interface.

![Variable Mapping](https://github.com/user-attachments/assets/a44840c9-f511-47f7-93c0-fd0c3def2443)

---

## 5. Final Steps

Once you've completed the setup:

1. Submit a test response via Google Forms.
2. Check if Zapier triggers the webhook correctly.
3. Confirm that the crew processes the lead scoring task.
4. Verify the email is sent correctly via **Google Mail**.

If everything works, you should see a successful flow like this:

![Workflow Success](https://github.com/user-attachments/assets/dd653e46-6ed2-4fac-b2a9-4587ab43b867)

---

Congratulations! 🎉 Your crew is now integrated with Zapier, enabling automated workflows with ease.