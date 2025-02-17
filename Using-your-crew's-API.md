Using your crew's API in AIxBlock
How to turn your crew into an API within seconds and use it
This article assumes you already [build your crew]() and [deployed it on AIxBlock]()
Assuming you have your crew live, you should have a base URL and a Token that got generated for you. 

Now your crew is basically an API and you call it using two main REST endpoints:

[GET] /inputs - List all required inputs for the crew kickoff
[POST] /api/v1/execute/result - Starts a crew passing it's inputs and optional callbacks, you get back a task_id
All endpoints are protected by a token that is unique to your app.

Inputs Endpoint 
The inputs endpoint is useful for you to programmatically learn the required inputs for your crew.

Kickoff Endpoint
The kickoff endpoint requires at least one attribute called input this input should be a dictionary with all the attributes the crew expects, anything you interpolated on the agents or tasks.

The kickoff endpoint also required argument:
crewWebhookUrl - Callback that will be executed upon the end of the crew execution. You must define this endpoint to receive the result of crew. 

Here is an example of an input for a SalePipeLine crew:

{
  "message": {
    "lead_name": "Elon Mask",
    "company_name": "SpaceX2",
    "lead_title": "CPO",
    "company_employees": "100-200",
    "company_revenue":">$100 millions USD"
  },
  "crewWebhookUrl": "https://..."
}