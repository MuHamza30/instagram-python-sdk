
# Users Paging Response

## Structure

`UsersPagingResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`List[UserShortInfo]`](../../doc/models/user-short-info.md) | Optional | List of user short information entries |
| `meta` | [`MetaData`](../../doc/models/meta-data.md) | Optional | - |
| `pagination` | [`CursorPaginationInfo`](../../doc/models/cursor-pagination-info.md) | Optional | - |

## Example (as JSON)

```json
{
  "data": [
    {
      "full_name": "full_name6",
      "id": "id0",
      "profile_picture": "profile_picture4",
      "username": "username0"
    }
  ],
  "meta": {
    "code": 176
  },
  "pagination": {
    "next_cursor": "next_cursor2",
    "next_url": "next_url2"
  }
}
```

