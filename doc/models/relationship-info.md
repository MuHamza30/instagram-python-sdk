
# Relationship Info

## Structure

`RelationshipInfo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `incoming_status` | [`IncomingStatusEnum`](../../doc/models/incoming-status-enum.md) | Optional | Status of incoming relationship |
| `outgoing_status` | [`OutgoingStatusEnum`](../../doc/models/outgoing-status-enum.md) | Optional | Status of outgoing relationship |
| `target_user_is_private` | `bool` | Optional | Indicates whether target user is private or not |

## Example (as JSON)

```json
{
  "incoming_status": "requested_by",
  "outgoing_status": "follows",
  "target_user_is_private": false
}
```

