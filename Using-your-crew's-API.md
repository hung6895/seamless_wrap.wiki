
# Using Your Crew as an API in AIxBlock

## Turn Your Crew into an API in Seconds

This guide will show you how to quickly convert your crew into an API and use it effortlessly.

**Prerequisites**: 
- You should already have [built your crew]() and [deployed it on AIxBlock]().

Once your crew is live, you will receive a **Base URL** and a **Token**. These are essential for accessing your crew's API.

---

## API Overview

Your crew functions as an API and can be accessed via two primary REST endpoints:

### 1. [GET] `/inputs`
**Purpose**: Retrieve a list of required inputs for crew kickoff.

### 2. [POST] `/api/v1/execute/result`
**Purpose**: Start a crew by passing the necessary inputs along with optional callbacks. This endpoint returns a `task_id` for tracking execution progress.

**Security**: All endpoints are protected by a token unique to your application.

---

## Endpoint Details

### 📥 Inputs Endpoint

Use this endpoint to programmatically discover the inputs required for your crew's kickoff.

**Example Request:**
```http
GET /inputs
Host: {your_base_url}
Authorization: Bearer {your_token}
```

**Example Response:**
```json
{
  "required_inputs": [
    "lead_name",
    "company_name",
    "lead_title",
    "company_employees",
    "company_revenue"
  ]
}
```

---

### 🚀 Kickoff Endpoint

This endpoint initiates a crew's execution.

**Required Parameters:**
- **`message`**: A dictionary containing the expected input attributes.
- **`crewWebhookUrl`**: A callback URL to receive the execution result.

**Example Request:**
```http
POST /api/v1/execute/result
Host: {your_base_url}
Authorization: Bearer {your_token}
Content-Type: application/json

{
  "message": {
    "lead_name": "Elon Musk",
    "company_name": "SpaceX",
    "lead_title": "CPO",
    "company_employees": "100-200",
    "company_revenue": ">100 million USD"
  },
  "crewWebhookUrl": "https://yourapp.com/webhook"
}
```

**Example Response:**
```json
{
  "task_id": "123e4567-e89b-12d3-a456-426614174000"
}
```

---

## 🌐 Webhook Response

Once the crew execution completes, the provided `crewWebhookUrl` will receive the result.

**Example Webhook Payload:**
```json
{
  "task_id": "123e4567-e89b-12d3-a456-426614174000",
  "status": "completed",
  "result": {
    "next_steps": "Follow up with the lead within 48 hours",
    "confidence": "85%"
  }
}
```

---

## 🛠️ Troubleshooting

- **Invalid Token**: Ensure you are using the correct `Authorization` token.
- **Missing Inputs**: Call the `/inputs` endpoint to verify required inputs.
- **Webhook Not Triggered**: Check the availability and correctness of the `crewWebhookUrl`.

---

With these simple steps, your crew becomes a fully operational API within seconds. Happy integrating! 🚀
