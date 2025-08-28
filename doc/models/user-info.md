
# User Info

## Structure

`UserInfo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bio` | `str` | Optional | User biography |
| `counts` | [`UserCounts`](../../doc/models/user-counts.md) | Optional | - |
| `full_name` | `str` | Optional | User full name |
| `id` | `str` | Optional | User ID |
| `profile_picture` | `str` | Optional | URL to user profile picture |
| `username` | `str` | Optional | User name, nickname |
| `website` | `str` | Optional | URL to user web-site |

## Example (as JSON)

```json
{
  "bio": "bio6",
  "counts": {
    "followed_by": 90,
    "follows": 180,
    "media": 46
  },
  "full_name": "full_name2",
  "id": "id6",
  "profile_picture": "profile_picture0"
}
```

