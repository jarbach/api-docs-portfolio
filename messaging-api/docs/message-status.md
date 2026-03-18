# Message Status & Lifecycle

Every message moves through a series of states from creation to final delivery. Understanding these states is essential for building reliable messaging workflows.

## Message Lifecycle

```
[API Request]
     │
     ▼
  queued ──► sending ──► sent ──► delivered
                │                    │
                │                    └──► read (if supported)
                │
                └──► failed
                       │
                     undelivered (after carrier acceptance)
```

## Status Codes

| Status | Description |
|---|---|
| `queued` | Message accepted by the API and waiting for a carrier connection. |
| `sending` | Message is being dispatched to the carrier network. |
| `sent` | Message delivered to carrier. Carrier has not yet confirmed handset delivery. |
| `delivered` | Carrier confirmed delivery to the destination handset. |
| `undelivered` | Carrier accepted the message but could not deliver it to the handset. |
| `failed` | Message could not be sent. Check `error_code` for the reason. |
| `received` | An inbound message was received on one of your numbers. |
| `read` | Recipient opened the message (supported by some carriers and RCS). |

## Terminal States

`delivered`, `undelivered`, `failed`, and `received` are terminal — the status will not change after reaching one of these states.

## Error Codes

When `status` is `failed` or `undelivered`, the `error_code` field contains a numeric code.

### Delivery Failure Codes

| Code | Description | Cause | Retryable? |
|---|---|---|---|
| 30001 | Queue overflow | Message queue is full; too many messages queued simultaneously | ✅ After delay |
| 30002 | Account suspended | Your account is suspended | ❌ |
| 30003 | Unreachable destination | Handset is off or out of coverage | ✅ |
| 30004 | Message blocked | Carrier or recipient blocked the message | ❌ |
| 30005 | Unknown destination | Number is not reachable on any known carrier | ❌ |
| 30006 | Landline or unreachable carrier | Destination is a landline | ❌ |
| 30007 | Carrier violation | Message content violated carrier spam policy | ❌ |
| 30008 | Unknown error | Carrier returned an unclassified error | ✅ Once |
| 30009 | Missing segment | One or more SMS segments were not received | ✅ |
| 30010 | Message price exceeds max price | Message cost exceeded the account's per-message price cap | ❌ Raise cap |
| 21211 | Invalid 'To' phone number | Destination number is not a valid E.164 number | ❌ Fix number |
| 21612 | Cannot route to this number | Number exists but is not SMS-capable | ❌ |
| 21614 | 'To' number not mobile | Number is a VoIP or landline | ❌ |

### Carrier-Specific Behavior

Different carriers handle failures inconsistently. Some key points:

**AT&T and Verizon (US):** Provide reliable DLR (delivery receipts). `delivered` is highly accurate.

**T-Mobile (US):** May report `sent` without a final `delivered` for short-code traffic. Treat `sent` as best-effort delivery confirmation on T-Mobile.

**International carriers:** Delivery receipt availability varies significantly. Many GSM carriers in emerging markets do not return DLRs — messages may show `sent` indefinitely. Use feedback endpoints to reconcile.

**Short code vs. long code:** Short codes have higher throughput but stricter content policies. Long codes (10DLC) require carrier registration in the US; unregistered traffic is subject to filtering.

## Debugging Delivery Failures

### Step 1: Check `error_code` and `error_message`

```bash
curl https://api.messaging.example.com/v2/messages/SM87105da94bff44b999e4e6eb90d8eb6a \
  -u "ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxx:your_auth_token_here"
```

Look for:
```json
{
  "status": "undelivered",
  "error_code": 30004,
  "error_message": "Message blocked"
}
```

### Step 2: Cross-reference the error code table above

Code `30004` means the carrier blocked the message. Check your message content for:
- URL shorteners (often flagged as spam)
- Missing opt-out language (STOP instructions) in marketing messages
- Phishing-like patterns

### Step 3: Validate the destination number

```bash
# Use the Lookup endpoint to verify number type before sending
curl https://api.messaging.example.com/v2/lookup/+14155552671 \
  -u "ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxx:your_auth_token_here"
```

Response includes `line_type` (`mobile`, `landline`, `voip`) and `carrier` name.

### Step 4: Check account health

- Verify your number is provisioned and active
- Check for any account warnings in the dashboard under **Compliance → Carrier Registration**
- Ensure 10DLC registration is complete for US A2P traffic

## Opt-Out Handling

Carriers automatically process opt-out keywords (`STOP`, `UNSUBSCRIBE`, `CANCEL`, `QUIT`, `END`). When a recipient replies with any of these:

1. The inbound message is delivered to your `message.inbound` webhook
2. All future messages to that number are blocked at the carrier level
3. The `error_code` for blocked messages will be `30004`

Always honor opt-outs immediately in your application logic — do not rely solely on carrier-level blocking.

To re-enable messaging after an opt-out, the recipient must text `START` to your number. You cannot re-enable programmatically.

## Message Pricing

Each message has a `price` field populated once the message reaches `sent` status. Pricing is per-segment for SMS (160 chars/segment for ASCII, 70 for Unicode) and per-message for MMS. Check your [rate card](https://dashboard.messaging.example.com/billing/rates) for current prices by destination.
