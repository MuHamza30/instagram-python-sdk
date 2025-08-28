
# Media Entry

## Structure

`MediaEntry`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `attribution` | `str` | Optional | ??? Unknown ??? |
| `caption` | [`CaptionData`](../../doc/models/caption-data.md) | Optional | - |
| `comments` | [`CommentsCollection`](../../doc/models/comments-collection.md) | Optional | - |
| `created_time` | `str` | Optional | Media creation UNIX timestamp |
| `filter` | `str` | Optional | Filter of this media entry |
| `id` | `str` | Optional | ID of a media entry |
| `images` | [`ImagesData`](../../doc/models/images-data.md) | Optional | - |
| `likes` | [`LikesCollection`](../../doc/models/likes-collection.md) | Optional | - |
| `link` | `str` | Optional | Fixed URL of this media entry |
| `location` | [`LocationInfo`](../../doc/models/location-info.md) | Optional | - |
| `tags` | `List[str]` | Optional | List of tags assigned to this media |
| `mtype` | [`TypeEnum`](../../doc/models/type-enum.md) | Optional | Type of this media entry |
| `user` | [`UserShortInfo`](../../doc/models/user-short-info.md) | Optional | - |
| `user_has_liked` | `bool` | Optional | Indicates whether authenticated user has liked this media or not |
| `users_in_photo` | [`List[UserInPhoto]`](../../doc/models/user-in-photo.md) | Optional | Users located on this media entry |
| `videos` | [`VideosData`](../../doc/models/videos-data.md) | Optional | - |

## Example (as JSON)

```json
{
  "attribution": "attribution8",
  "caption": {
    "created_time": "created_time4",
    "from": {
      "full_name": "full_name8",
      "id": "id2",
      "profile_picture": "profile_picture6",
      "username": "username2"
    },
    "id": "id4",
    "text": "text4"
  },
  "comments": {
    "count": 134,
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
  },
  "created_time": "created_time2",
  "filter": "filter2"
}
```

