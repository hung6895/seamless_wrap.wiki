Integrate with Make
This guide will walk you through the process of converting your crew into an API and integrating it seamlessly with Make.

Prerequisites
Built Your Crew: Make sure you have [[built your crew](https://github.com/hung6895/seamless_wrap/wiki/Using-your-crew's-API)](https://github.com/hung6895/seamless_wrap/wiki/Using-your-crew's-API) and [[deployed it on AIxBlock](https://github.com/hung6895/seamless_wrap/wiki/Using-your-crew's-API)](https://github.com/hung6895/seamless_wrap/wiki/Using-your-crew's-API).
API Access: Once your crew is live, you will receive a Base URL and a Token—these are essential for accessing your crew's API.
1. Example Workflow
Here's a simple example of how the workflow will operate:

The first Trigger Scenario assign task input to AIxBlock crew:
Google Forms (Trigger/Input) → HTTP(POST) (Trigger/Input) → Crew Scoring Lead (Task/Output) 
![Screenshot 2025-02-22 084254](https://github.com/user-attachments/assets/4667bcf7-9a72-4266-9af3-58f2a5b45809)




The second Receiver Scenario
Crew Scoring Lead (Task/Output) → Receiver Scenario (Webhook/Output) → Google Mail (Send Email/Output)

![Screenshot 2025-02-22 084208](https://github.com/user-attachments/assets/f43c767a-8a2c-479b-9f4d-46eda06d264d)


2. Set Up Receiver Scenario
2.1 Create a New  Scenario
Log into your Make account.
Click Create Scenario.
2.2 Add a Webhook
Select Custom Webhook.

Copy the generated webhook URL (e.g., https://hooks.zapier.com/hooks/catch/xxx/yyy/).
Tip: Save this URL for later—it will be needed in your crew API configuration.
Then Click Redetermin data structure

2.3 Go to AIxBlock Crew Publish Page 
We need to submit the test data to Make Webhook Receiver.
- Click on the test mode. Add the test data and webhook URL. Then click Test Crew.
![Screenshot 2025-02-22 083537](https://github.com/user-attachments/assets/50397a0c-fc07-4375-bb4b-702f5157b979)

2.4 Go back to Make/Scenario Receiver 
Add Gmail and fill in the variable get from Webhook Data
![Screenshot 2025-02-22 083802](https://github.com/user-attachments/assets/6bf8eb92-ec5b-4cdb-bf1d-0a5ab7e8cb0c)



3. Set Up Trigger Scenario
Open [[Google Forms](https://forms.google.com/)](https://forms.google.com/).
Create a form with the necessary fields (e.g., name, email, lead score).
Submit a test response to verify the integration later.

3.1 Add Google Forms Trigger
In Make, add Google Forms as a trigger.
Select the Google Form you just created.
3.2 Add HTTP/POST
Add a HTTP.
Select POST as the HTTP method.
Enter your crew's Base URL.
![Screenshot 2025-02-22 084354](https://github.com/user-attachments/assets/026c6578-132e-4e9f-8d5a-4120265e69d8)

4.3 Map Variables from Google Form
Map the form fields to the request body as follows:

lead_name → What is your name?
lead_title → What is your job title?
company_size → What is the size of your company?
company_name → What is the name of your company?
annual_revenue → What is your company size?
linkedin → What is your LinkedIn
![Screenshot 2025-02-22 084432](https://github.com/user-attachments/assets/ba01b02b-de38-4be8-9bee-1b8247536ba7)

Use the corresponding fields from the Google Form's dynamic data.


5. Final Steps
Once you've completed the setup:

Submit a test response via Google Forms.
Check if Zapier triggers the webhook correctly.
Confirm that the crew processes the lead scoring task.
Verify the email is sent correctly via Google Mail.
If everything works, you should see a successful flow like this:

Workflow Success

Congratulations! 🎉 Your crew is now integrated with Zapier, enabling automated workflows with ease.