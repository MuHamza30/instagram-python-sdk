
# Media Search Response

## Structure

`MediaSearchResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`List[MediaEntry]`](../../doc/models/media-entry.md) | Optional | Found media entries; some end-points do not return likes informtaion |
| `meta` | [`MetaData`](../../doc/models/meta-data.md) | Optional | - |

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
    },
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
  }
}
```

