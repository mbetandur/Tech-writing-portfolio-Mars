# Quickstart: Create and Track Support Tickets via REST API

**Portfolio Context:** Written for third-party developers and internal IT automation engineers integrating external monitoring tools with a help desk ticketing platform. Demonstrates endpoint documentation, authentication setup, JSON payload specification, and HTTP error handling.

---

## Overview
The **SupportFlow Tickets API** allows you to programmatically create, query, and update support tickets from automated monitoring scripts or external applications. All requests are served over HTTPS and return JSON-formatted responses.

* **Base URL:** `https://api.supportflow.example.com/v1`
* **Authentication:** Bearer Token (`Authorization: Bearer <YOUR_API_KEY>`)
* **Content Type:** `application/json`

---

## Prerequisites
Before sending your first API request, confirm you have:

1. A **SupportFlow Admin** or **Integration** account.
2. An active API key generated from **Settings → Developer → API Keys**.
3. `curl` (macOS/Linux) or PowerShell (`Invoke-RestMethod`) installed locally to test requests.

---

## Step 1: Authenticate Your Request
Include your API key in the `Authorization` header of every request. Never commit API keys to public repositories or client-side code; store them as environment variables.

    export SUPPORTFLOW_API_KEY="sf_live_98a7b6c5d4e3f2a1"

---

## Step 2: Create a Support Ticket (`POST /tickets`)
Send a `POST` request to `/tickets` to open a new incident and assign a priority level.

### Request Parameters

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `subject` | `string` | Yes | Short summary of the issue (max 120 characters). |
| `description` | `string` | Yes | Detailed diagnostic context, error logs, or reproduction steps. |
| `priority` | `string` | No | Ticket urgency: `low`, `normal` (default), `high`, or `critical`. |
| `requester_email` | `string` | Yes | Email address of the affected user or monitoring service. |
| `tags` | `array` | No | List of string labels for routing (e.g., `["network", "vpn"]`). |

### Example Request (`curl`)

    curl -X POST "https://api.supportflow.example.com/v1/tickets" \
      -H "Authorization: Bearer $SUPPORTFLOW_API_KEY" \
      -H "Content-Type: application/json" \
      -d '{
        "subject": "Branch office VPN tunnel unreachable",
        "description": "Automated health check failed ping to gateway 10.24.0.1 for 3 consecutive intervals.",
        "priority": "high",
        "requester_email": "netops-alerts@example.com",
        "tags": ["network", "vpn", "automated"]
      }'

### Example Response (`201 Created`)

    {
      "ticket_id": "TCK-40928",
      "status": "open",
      "priority": "high",
      "subject": "Branch office VPN tunnel unreachable",
      "requester_email": "netops-alerts@example.com",
      "created_at": "2026-12-06T21:15:00Z",
      "links": {
        "self": "https://api.supportflow.example.com/v1/tickets/TCK-40928"
      }
    }

---

## Step 3: Verify Ticket Status (`GET /tickets/{ticket_id}`)
Retrieve the current status and assigned queue for an existing ticket using its `ticket_id`.

### Example Request

    curl -X GET "https://api.supportflow.example.com/v1/tickets/TCK-40928" \
      -H "Authorization: Bearer $SUPPORTFLOW_API_KEY"

### Example Response (`200 OK`)

    {
      "ticket_id": "TCK-40928",
      "status": "in_progress",
      "assigned_team": "Tier 2 Network Operations",
      "updated_at": "2026-12-06T21:18:42Z"
    }

---

## Error Handling
If a request fails, the API returns a standard HTTP status code along with a structured error object:

    {
      "error": {
        "code": "invalid_parameter",
        "message": "Field 'priority' must be one of: low, normal, high, critical."
      }
    }

| HTTP Status | Error Code | Common Cause | Resolution |
| :--- | :--- | :--- | :--- |
| `400 Bad Request` | `invalid_parameter` | Malformed JSON or an unsupported field value. | Validate your JSON syntax and confirm enum values match the parameter table. |
| `401 Unauthorized` | `invalid_token` | Missing, expired, or revoked API key. | Verify the `Authorization: Bearer` header and regenerate the key if needed. |
| `404 Not Found` | `ticket_not_found` | The specified `ticket_id` does not exist. | Confirm the exact `ticket_id` string returned in the `201 Created` response. |
| `429 Too Many Requests` | `rate_limit_exceeded` | Exceeded 60 requests per minute per API key. | Pause requests for the duration specified in the `Retry-After` response header. |
