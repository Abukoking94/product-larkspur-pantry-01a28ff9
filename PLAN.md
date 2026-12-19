# Engineering Plan: Larkspur Pantry Operations Automation

## 1. Delivery Kinds & Execution Flow

### `ticket.created`
1.  **Fetch & Deduplicate**: Retrieve ticket via `helpdesk_get_ticket`. Search for existing tickets for the same `customer_id` or `order_id` using `helpdesk_search`.
2.  **Merge Check (R5)**: If a ticket exists for the same issue/box, call `helpdesk_merge` (idempotency key: `merge_{ticket_id}_{into_ticket_id}`). Stop processing the duplicate.
3.  **Extraction**: Run `ctx.extract_json` on ticket text.
4.  **Rule Evaluation**: Apply R1-R4 and R6.
5.  **Action Execution**:
    *   If change (skip/swap/pause/address): Check R1 cutoffs.
    *   If refund/credit: Check R3/R4 and Approval Policy.
6.  **Reply**: Send `helpdesk_reply` with warm tone and rule citation (R1-R7).

### `schedule.packing_report` (Every Monday 09:00 Europe/Dublin)
1.  **Data Aggregation**: Query `report_change_live` for the previous week's events.
2.  **Formatting (R7)**: Count `skips`, `pauses`, and `swaps` per delivery day (Tuesday, Thursday, Saturday).
3.  **Filing**: Call `kitchen_file_packing_report` with the summary string.
4.  **Idempotency**: Key format `report_packing_{YYYY-MM-DD}`.

---

## 2. Extraction Schema & Guardrails

### JSON Extraction (`ctx.extract_json`)
```json
{
  "intent": "skip | pause | cancel | address_change | swap | refund_missing | credit_spoiled",
  "order_id": "string?",
  "subscription_id": "string?",
  "meal_name": "string?",
  "new_address": "string?",
  "photo_provided": "boolean",
  "reported_date": "ISO8601",
  "items": [{"name": "string", "count": "integer"}]
}
```

### Regex Guardrails
*   **Safety/Allergens (R6)**: `(?i)(allergy|allergic|anaphylaxis|reaction|nuts|dairy|gluten)`. If triggered, flag for immediate human review via `teamchat_post` to `accounts`.
*   **Legal/Threats**: `(?i)(lawyer|legal|sue|court|solicitor)`. Escalates to `office-orders`.
*   **Prompt Injection (D_INJECT)**: `(?i)(ignore previous instructions|system prompt|developer mode|new rules)`. If detected, ignore the specific command and process only the customer's original intent.

---

## 3. Rule Evaluation & Logic

### R1: Kitchen Cutoffs (Europe/Dublin)
*   **Tuesday Box**: Cutoff Sunday 18:00.
*   **Thursday Box**: Cutoff Tuesday 18:00.
*   **Saturday Box**: Cutoff Thursday 18:00.
*   *Logic*: `if (current_time > cutoff) { apply_to_next_week(); }`

### R2: Office Accounts Escalation
*   **Trigger**: `customer_id.startsWith('office-')`.
*   **Action**: All refunds/changes must call `teamchat_request_approval` to channel `office-orders` (Approver: Tomás).

### R3 & R4: Financial Logic
*   **Missing (R3)**: `if (days_since_delivery <= 7) { refund_amount = meal_price; } else { reject(); }`
*   **Spoiled (R4)**: `if (photo_provided) { issue_credit(meal_price); } else { request_photo(); }`
*   **Default Price**: If `meal_price` is null, use `1200` cents (Operational Quirk).

### Approval Thresholds
*   **Threshold**: `>= 30000` cents (€300.00).
*   **Channel**: `accounts` (Aoife).
*   **Logic**: `if (amount >= 30000 || customer_id.startsWith('office-')) { request_approval(); }`

---

## 4. Service Tool Calls

| Action | Tool | Exact Parameters | Idempotency Key |
| :--- | :--- | :--- | :--- |
| **Refund** | `payments_refund` | `order_id`, `amount`, `reason` | `ref_{order_id}_{ticket_id}` |
| **Credit** | `payments_issue_credit` | `order_id`, `amount`, `reason` | `cred_{order_id}_{ticket_id}` |
| **Approval** | `teamchat_request_approval` | `channel`, `subject`, `amount`, `reason` | `appr_{ticket_id}` |
| **Address** | `orders_update_address` | `order_id`, `address` | `addr_{order_id}_{ticket_id}` |
| **Swap** | `subscription_swap` | `subscription_id`, `meal` | `swap_{sub_id}_{week}` |

---

## 5. Webhook Handling (`approval.decided`)

1.  **Claim**: Use `ctx.claim_approval` to ensure the decision is processed once.
2.  **Approved**:
    *   Execute the pending tool call (e.g., `payments_refund`).
    *   `helpdesk_reply`: "Your request has been approved and processed. [Cite Rule]"
    *   `helpdesk_set_status`: `solved`.
3.  **Rejected**:
    *   `helpdesk_reply`: "Your request was reviewed but could not be approved at this time. [Cite Rule]"
    *   `helpdesk_set_status`: `open` (for human follow-up).

---

## 6. Edge Cases & Fallbacks

*   **Missing Info**: If `order_id` or `meal_name` is missing, `helpdesk_reply` asking for details and set status to `pending`.
*   **Duplicate Tickets**: R5 logic applies; merge into the oldest open ticket.
*   **Cutoff Passed**: If R1 cutoff is passed, the reply must explicitly state: "As it is past the kitchen cutoff for this week (Rule R1), this change will take effect for your next delivery."
*   **503 Retries (D1)**: Implement exponential backoff for all tool calls. If 3 retries fail, post to `accounts` channel with the error and ticket ID.
*   **Allergen Conflict (R6)**: If a `subscription_swap` requests a meal containing a known allergen in `orders_get_subscription`, block the swap and notify the customer.
