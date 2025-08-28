
# Likes Collection

## Structure

`LikesCollection`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `count` | `int` | Optional | Nember of likes available, data does not necessary contain all comments |
| `data` | [`List[UserShortInfo]`](../../doc/models/user-short-info.md) | Optional | Collection of users who liked; **warning:** deprecated for Apps [created on or after Nov 17, 2015](http://instagram.com/developer/changelog/) |

## Example (as JSON)

```json
{
  "count": 94,
  "data": [
    {
      "full_name": "full_name6",
      "id": "id0",
      "profile_picture": "profile_picture4",
      "username": "username0"
    },
    {
      "full_name": "full_name6",
      "id": "id0",
      "profile_picture": "profile_picture4",
      "username": "username0"
    },
    {
      "full_name": "full_name6",
      "id": "id0",
      "profile_picture": "profile_picture4",
      "username": "username0"
    }
  ]
}
```

