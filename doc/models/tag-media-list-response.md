
# Tag Media List Response

## Structure

`TagMediaListResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`List[MediaEntry]`](../../doc/models/media-entry.md) | Optional | List of media entries with this tag |
| `meta` | [`MetaData`](../../doc/models/meta-data.md) | Optional | - |
| `pagination` | [`TagPaginationInfo`](../../doc/models/tag-pagination-info.md) | Optional | - |

## Example (as JSON)

```json
{
  "data": [
    {
      "attribution": "attribution0",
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
      "created_time": "created_time0",
      "filter": "filter6"
    }
  ],
  "meta": {
    "code": 176
  },
  "pagination": {
    "deprecation_warning": "deprecation_warning0",
    "min_tag_id": "min_tag_id4",
    "next_max_id": "next_max_id2",
    "next_max_tag_id": "next_max_tag_id0",
    "next_min_id": "next_min_id8"
  }
}
```

