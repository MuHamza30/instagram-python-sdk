
# Comment Entry

## Structure

`CommentEntry`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `created_time` | `str` | Optional | Comment creation UNIX timestamp |
| `mfrom` | [`UserShortInfo`](../../doc/models/user-short-info.md) | Optional | - |
| `id` | `str` | Optional | ID of this comment |
| `text` | `str` | Optional | Text of the comment |

## Example (as JSON)

```json
{
  "created_time": "created_time4",
  "from": {
    "full_name": "full_name8",
    "id": "id2",
    "profile_picture": "profile_picture6",
    "username": "username2"
  },
  "id": "id4",
  "text": "text4"
}
```

