
# Tag Search Response

## Structure

`TagSearchResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`List[TagInfo]`](../../doc/models/tag-info.md) | Optional | List of found tags with brief statistics |
| `meta` | [`MetaData`](../../doc/models/meta-data.md) | Optional | - |

## Example (as JSON)

```json
{
  "data": [
    {
      "media_count": 168,
      "name": "name0"
    },
    {
      "media_count": 168,
      "name": "name0"
    },
    {
      "media_count": 168,
      "name": "name0"
    }
  ],
  "meta": {
    "code": 176
  }
}
```

