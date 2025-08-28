
# Tag Pagination Info

## Structure

`TagPaginationInfo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `deprecation_warning` | `str` | Optional | The deprication warning, if information is available |
| `min_tag_id` | `str` | Optional | The min ID of a tag for the next page |
| `next_max_id` | `str` | Optional | Depricated. Use min_tag_id instead |
| `next_max_tag_id` | `str` | Optional | The max ID of a tag for the next page |
| `next_min_id` | `str` | Optional | Depricated. Use max_tag_id instead |
| `next_url` | `str` | Optional | URL to retrieve next page of entries |

## Example (as JSON)

```json
{
  "deprecation_warning": "deprecation_warning0",
  "min_tag_id": "min_tag_id6",
  "next_max_id": "next_max_id2",
  "next_max_tag_id": "next_max_tag_id0",
  "next_min_id": "next_min_id2"
}
```

