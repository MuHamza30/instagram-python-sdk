
# Location Search Response

## Structure

`LocationSearchResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`List[LocationInfo]`](../../doc/models/location-info.md) | Optional | List of found locations |
| `meta` | [`MetaData`](../../doc/models/meta-data.md) | Optional | - |

## Example (as JSON)

```json
{
  "data": [
    {
      "id": "id0",
      "latitude": 34.34,
      "longitude": 32.14,
      "name": "name0"
    },
    {
      "id": "id0",
      "latitude": 34.34,
      "longitude": 32.14,
      "name": "name0"
    },
    {
      "id": "id0",
      "latitude": 34.34,
      "longitude": 32.14,
      "name": "name0"
    }
  ],
  "meta": {
    "code": 176
  }
}
```

