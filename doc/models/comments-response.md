
# Comments Response

## Structure

`CommentsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`List[CommentEntry]`](../../doc/models/comment-entry.md) | Optional | Collection of comments |
| `meta` | [`MetaData`](../../doc/models/meta-data.md) | Optional | - |

## Example (as JSON)

```json
{
  "data": [
    {
      "created_time": "created_time0",
      "from": {
        "full_name": "full_name8",
        "id": "id2",
        "profile_picture": "profile_picture6",
        "username": "username2"
      },
      "id": "id0",
      "text": "text0"
    },
    {
      "created_time": "created_time0",
      "from": {
        "full_name": "full_name8",
        "id": "id2",
        "profile_picture": "profile_picture6",
        "username": "username2"
      },
      "id": "id0",
      "text": "text0"
    },
    {
      "created_time": "created_time0",
      "from": {
        "full_name": "full_name8",
        "id": "id2",
        "profile_picture": "profile_picture6",
        "username": "username2"
      },
      "id": "id0",
      "text": "text0"
    }
  ],
  "meta": {
    "code": 176
  }
}
```

