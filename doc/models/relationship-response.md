
# Relationship Response

## Structure

`RelationshipResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`RelationshipInfo`](../../doc/models/relationship-info.md) | Optional | - |
| `meta` | [`MetaData`](../../doc/models/meta-data.md) | Optional | - |

## Example (as JSON)

```json
{
  "data": {
    "incoming_status": "none",
    "outgoing_status": "requested",
    "target_user_is_private": false
  },
  "meta": {
    "code": 176
  }
}
```

