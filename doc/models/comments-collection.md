
# Comments Collection

## Structure

`CommentsCollection`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `count` | `int` | Optional | Nember of comments available, data does not necessary contain all comments |
| `data` | [`List[CommentEntry]`](../../doc/models/comment-entry.md) | Optional | Collection of comment entries; **warning:** deprecated for Apps [created on or after Nov 17, 2015](http://instagram.com/developer/changelog/) |

## Example (as JSON)

```json
{
  "count": 228,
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
  ]
}
```

