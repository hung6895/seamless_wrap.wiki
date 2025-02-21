
# Using Your Crew as an API in AIxBlock

## Turn Your Crew into an API in Seconds

This guide will show you how to quickly convert your crew into an API and use it effortlessly.

**Prerequisites**: 
- You should already have [built your crew]() and [deployed it on AIxBlock]().

Once your crew is live, you will receive a **Base URL** and a **Token**. These are essential for accessing your crew's API.

---

## API Overview

Your crew functions as an API and can be accessed via two primary REST endpoints:

### 1. [POST] `[/api/v1/execute/result`]
**Purpose**: Start a crew by passing the necessary inputs along with optional callbacks. This endpoint returns a `task_id` for tracking execution progress.

**Security**: All endpoints are protected by a token unique to your application.

---

## Endpoint Details
### 🚀 Execute Endpoint

This endpoint initiates a crew's execution. Here is the sample
<img width="869" alt="Screenshot 2025-02-21 at 15 45 25" src="https://github.com/user-attachments/assets/d7abeba7-094d-49f7-84d5-ace8a40415d0" />



## 🌐 Webhook Response

Once the crew execution completes, the provided `webhook` will receive the result. webhook depend on the output ò

**Example webhook Payload:**
```json
{
  "email_title": "...",
  "email_content": "...",
}
```

---

## 🛠️ Troubleshooting

- **Invalid Token**: Ensure you are using the correct `Authorization` token.
- **Missing Inputs**: Call the `/inputs` endpoint to verify required inputs.
- **Webhook Not Triggered**: Check the availability and correctness of the `webhook `.
- **Crew may take minutes to complete their tasks**: take some coffee and come back later.

---

With these simple steps, your crew becomes a fully operational API within seconds. Happy integrating! 🚀
