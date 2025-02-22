# Integrate with Make

This guide will walk you through the process of converting your crew into an API and integrating it seamlessly with Make.

## Prerequisites

### Built Your Crew
Make sure you have [built your crew](https://github.com/hung6895/seamless_wrap/wiki/Using-your-crew's-API) and [deployed it on AIxBlock](https://github.com/hung6895/seamless_wrap/wiki/Using-your-crew's-API).

### API Access
Once your crew is live, you will receive a **Base URL** and a **Token**—these are essential for accessing your crew's API.

---

## 1. Example Workflow

### First Trigger Scenario
Assign task input to AIxBlock crew:

**Google Forms (Trigger/Input) → HTTP(POST) (Trigger/Input) → Crew Scoring Lead (Task/Output)**

![First Trigger Scenario](https://github.com/user-attachments/assets/4667bcf7-9a72-4266-9af3-58f2a5b45809)

### Second Receiver Scenario

**Crew Scoring Lead (Task/Output) → Receiver Scenario (Webhook/Output) → Google Mail (Send Email/Output)**

![Second Receiver Scenario](https://github.com/user-attachments/assets/f43c767a-8a2c-479b-9f4d-46eda06d264d)

---

## 2. Set Up Receiver Scenario

### 2.1 Create a New Scenario
1. Log into your [Make](https://www.make.com/) account.
2. Click **Create Scenario**.

### 2.2 Add a Webhook
1. Select **Custom Webhook**.
2. Copy the generated webhook URL (e.g., `https://hooks.zapier.com/hooks/catch/xxx/yyy/`).
3. **Tip:** Save this URL for later—it will be needed in your crew API configuration.
4. Click **Redetermine data structure**.

### 2.3 Go to AIxBlock Crew Publish Page
We need to submit the test data to the Make Webhook Receiver.

- Click on the **Test Mode**.
- Add the **Test Data** and **Webhook URL**.
- Click **Test Crew**.

![Test Crew](https://github.com/user-attachments/assets/50397a0c-fc07-4375-bb4b-702f5157b979)

### 2.4 Go Back to Make/Scenario Receiver
1. Add **Gmail**.
2. Fill in the variables retrieved from Webhook Data.

![Gmail Setup](https://github.com/user-attachments/assets/6bf8eb92-ec5b-4cdb-bf1d-0a5ab7e8cb0c)

---

## 3. Set Up Trigger Scenario

1. Open [Google Forms](https://forms.google.com/).
2. Create a form with the necessary fields (e.g., name, email, lead score).
3. Submit a test response to verify the integration later.

### 3.1 Add Google Forms Trigger
1. In [Make](https://www.make.com/), add **Google Forms** as a trigger.
2. Select the Google Form you just created.

### 3.2 Add HTTP/POST
1. Add an **HTTP** module.
2. Select **POST** as the HTTP method.
3. Enter your crew's **Base URL**.

![HTTP Setup](https://github.com/user-attachments/assets/026c6578-132e-4e9f-8d5a-4120265e69d8)

### 3.3 Map Variables from Google Form
Map the form fields to the request body as follows:

| Google Form Field                | API Field         |
|---------------------------------|-------------------|
| What is your name?              | `lead_name`       |
| What is your job title?         | `lead_title`      |
| What is the size of your company? | `company_size`   |
| What is the name of your company? | `company_name`   |
| What is your company size?      | `annual_revenue`  |
| What is your LinkedIn?          | `linkedin`        |

Use the corresponding fields from the Google Form's dynamic data.

![Variable Mapping](https://github.com/user-attachments/assets/ba01b02b-de38-4be8-9bee-1b8247536ba7)

---

## 4. Final Steps

Once you've completed the setup:

1. Submit a test response via **Google Forms**.
2. Confirm that the **crew processes the lead scoring task**.
3. Verify that the **email is sent correctly via Google Mail**.

If everything works, you should see a successful flow like this:

### 🎉 Workflow Success!

Congratulations! 🎉 Your crew is now integrated with **Make**, enabling automated workflows with ease.

![Workflow Success](https://github.com/user-attachments/assets/ba01b02b-de38-4be8-9bee-1b8247536ba7)
