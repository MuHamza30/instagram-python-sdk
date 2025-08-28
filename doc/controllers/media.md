# Media

Get information about media

```python
media_controller = client.media
```

## Class Name

`MediaController`

## Methods

* [Get a List of Currently Popular Media](../../doc/controllers/media.md#get-a-list-of-currently-popular-media)
* [Search for Media in a Given Area](../../doc/controllers/media.md#search-for-media-in-a-given-area)
* [Get Information About a Media Object](../../doc/controllers/media.md#get-information-about-a-media-object)
* [Get Information About a Media Object 1](../../doc/controllers/media.md#get-information-about-a-media-object-1)


# Get a List of Currently Popular Media

**This endpoint is deprecated.**

Get a list of what media is most popular at the moment. Can return mix of `image` and `video` types.

**Warning:** [Deprecated](http://instagram.com/developer/changelog/) for Apps created **on or after** Nov 17, 2015

```python
def get_a_list_of_currently_popular_media(self)
```

## Requires scope

### instagram_auth

`basic`

## Response Type

[`MediaSearchResponse`](../../doc/models/media-search-response.md)

## Example Usage

```python
result = media_controller.get_a_list_of_currently_popular_media()
print(result)
```


# Search for Media in a Given Area

Search for media in a given area. The default time span is set to 5 days. The time span must not exceed 7 days.
Defaults time stamps cover the last 5 days. Can return mix of `image` and `video` types.

```python
def search_for_media_in_a_given_area(self,
                                    lat,
                                    lng,
                                    min_timestamp=None,
                                    max_timestamp=None,
                                    distance=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `lat` | `float` | Query, Required | Latitude of the center search coordinate. If used, `lng` is required. |
| `lng` | `float` | Query, Required | Longitude of the center search coordinate. If used, `lat` is required. |
| `min_timestamp` | `int` | Query, Optional | A unix timestamp. All media returned will be taken later than this timestamp. |
| `max_timestamp` | `int` | Query, Optional | A unix timestamp. All media returned will be taken earlier than this timestamp. |
| `distance` | `int` | Query, Optional | Default is 1km (distance=1000), max distance is 5km. |

## Requires scope

### instagram_auth

`public_content`

## Response Type

[`MediaSearchResponse`](../../doc/models/media-search-response.md)

## Example Usage

```python
lat = 78.08

lng = 89.38

result = media_controller.search_for_media_in_a_given_area(
    lat,
    lng
)
print(result)
```


# Get Information About a Media Object

This endpoint returns the same response as `GET /media/{media-id}`.

A media object's shortcode can be found in its shortlink URL. An example shortlink is
`http://instagram.com/p/D/`, its corresponding shortcode is `D`.

```python
def get_information_about_a_media_object(self,
                                        shortcode)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `shortcode` | `str` | Template, Required | The short code of the media resource. |

## Requires scope

### instagram_auth

`basic`, `public_content`

## Response Type

[`MediaEntryResponse`](../../doc/models/media-entry-response.md)

## Example Usage

```python
shortcode = 'shortcode8'

result = media_controller.get_information_about_a_media_object(shortcode)
print(result)
```


# Get Information About a Media Object 1

Get information about a media object. The returned type key will allow you to differentiate between image and
video media.

**Note:** if you authenticate with an OAuth Token, you will receive the user_has_liked key which quickly tells
you whether the current user has liked this media item.

```python
def get_information_about_a_media_object_1(self,
                                          media_id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `media_id` | `str` | Template, Required | The ID of the media resource. |

## Requires scope

### instagram_auth

`basic`, `public_content`

## Response Type

[`MediaEntryResponse`](../../doc/models/media-entry-response.md)

## Example Usage

```python
media_id = 'media-id8'

result = media_controller.get_information_about_a_media_object_1(media_id)
print(result)
```

