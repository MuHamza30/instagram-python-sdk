# Geographies

Get geographies

```python
geographies_controller = client.geographies
```

## Class Name

`GeographiesController`


# Get Recent Media From a Custom Geo-Id

**This endpoint is deprecated.**

Get recent media from a geography subscription that you created.

**Note:** You can only access Geographies that were explicitly created by your OAuth client. Check the
Geography Subscriptions section of the [real-time updates page](https://instagram.com/developer/realtime/).
When you create a subscription to some geography that you define, you will be returned a unique `geo-id` that
can be used in this query. To backfill photos from the location covered by this geography, use the
[media search endpoint](https://instagram.com/developer/endpoints/media/).

**Warning:** [Deprecated](http://instagram.com/developer/changelog/) for Apps created **on or after** Nov 17, 2015

```python
def get_recent_media_from_a_custom_geo_id(self,
                                         geo_id,
                                         count=None,
                                         min_id=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `geo_id` | `str` | Template, Required | The geography ID. |
| `count` | `int` | Query, Optional | Max number of media to return. |
| `min_id` | `str` | Query, Optional | Return media before this `min_id`. |

## Requires scope

### instagram_auth

`basic`

## Response Type

[`MediaListResponse`](../../doc/models/media-list-response.md)

## Example Usage

```python
geo_id = 'geo-id4'

result = geographies_controller.get_recent_media_from_a_custom_geo_id(geo_id)
print(result)
```

