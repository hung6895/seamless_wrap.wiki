Integrate to Zapier
This guide will show you how to quickly convert your crew into an API and use it effortlessly.

Prerequisites:

You should already have [built your crew](https://github.com/hung6895/seamless_wrap/wiki/Using-your-crew's-API) and [deployed it on AIxBlock](https://github.com/hung6895/seamless_wrap/wiki/Using-your-crew's-API).
Once your crew is live, you will receive a Base URL and a Token. These are essential for accessing your crew's API.

1. Example Flow:Google Forms( trigger + input) ->Zappier Trigger (trigger + input)-> Crew Scoring Lead( do task, output) ->  Zappier Receiver(webhook, output)-> Google Mail (send email, output)

2. Create Zappier Receiver webhook
2.1 Create new Zapier
2.2 Add Webhook by Zapier
2.3 Copy https://hooks.zapier.com/hooks/catch/xxx/yyy/
![image](https://github.com/user-attachments/assets/7640c2c1-bb0e-4f35-bb39-68e44b876fb4)

3. Create Google Form
4. Create new Zappier Trigger
4.1 Add Google Form
4.2 Add crew POST URL
4.3 Add variable from Google form. For Example:

![image](https://github.com/user-attachments/assets/a44840c9-f511-47f7-93c0-fd0c3def2443)

Complete these step we got 
![image](https://github.com/user-attachments/assets/dd653e46-6ed2-4fac-b2a9-4587ab43b867)

