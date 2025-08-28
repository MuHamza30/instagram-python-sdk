# Locations

Get information about locations

```python
locations_controller = client.locations
```

## Class Name

`LocationsController`

## Methods

* [Search for a Location by Geographic Coordinate](../../doc/controllers/locations.md#search-for-a-location-by-geographic-coordinate)
* [Get Information About a Location](../../doc/controllers/locations.md#get-information-about-a-location)
* [Get a List of Recent Media Objects From a Given Location](../../doc/controllers/locations.md#get-a-list-of-recent-media-objects-from-a-given-location)


# Search for a Location by Geographic Coordinate

Search for a location by geographic coordinate.

```python
def search_for_a_location_by_geographic_coordinate(self,
                                                  distance=None,
                                                  facebook_places_id=None,
                                                  foursquare_id=None,
                                                  lat=None,
                                                  lng=None,
                                                  foursquare_v_2_id=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `distance` | `int` | Query, Optional | Default is 1000m (distance=1000), max distance is 5000. |
| `facebook_places_id` | `str` | Query, Optional | Returns a location mapped off of a Facebook places id. If used, a Foursquare id and `lat`, `lng` are not required. |
| `foursquare_id` | `str` | Query, Optional | Returns a location mapped off of a foursquare v1 api location id. If used, you are not required to use<br>`lat` and `lng`. Note that this method is deprecated; you should use the new foursquare IDs with V2 of their API. |
| `lat` | `float` | Query, Optional | Latitude of the center search coordinate. If used, `lng` is required. |
| `lng` | `float` | Query, Optional | Longitude of the center search coordinate. If used, `lat` is required. |
| `foursquare_v_2_id` | `str` | Query, Optional | Returns a location mapped off of a foursquare v2 api location id. If used, you are not required to use<br>`lat` and `lng`. |

## Requires scope

### instagram_auth

`public_content`

## Response Type

[`LocationSearchResponse`](../../doc/models/location-search-response.md)

## Example Usage

```python
result = locations_controller.search_for_a_location_by_geographic_coordinate()
print(result)
```


# Get Information About a Location

Get information about a location.

```python
def get_information_about_a_location(self,
                                    location_id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `location_id` | `str` | Template, Required | The location ID. |

## Requires scope

### instagram_auth

`public_content`

## Response Type

[`LocationInfoResponse`](../../doc/models/location-info-response.md)

## Example Usage

```python
location_id = 'location-id0'

result = locations_controller.get_information_about_a_location(location_id)
print(result)
```


# Get a List of Recent Media Objects From a Given Location

Get a list of recent media objects from a given location.

```python
def get_a_list_of_recent_media_objects_from_a_given_location(self,
                                                            location_id,
                                                            min_timestamp=None,
                                                            max_timestamp=None,
                                                            min_id=None,
                                                            max_id=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `location_id` | `str` | Template, Required | The location ID. |
| `min_timestamp` | `int` | Query, Optional | Return media after this UNIX timestamp. |
| `max_timestamp` | `int` | Query, Optional | Return media before this UNIX timestamp. |
| `min_id` | `str` | Query, Optional | Return media before this `min_id`. |
| `max_id` | `str` | Query, Optional | Return media after this `max_id`. |

## Requires scope

### instagram_auth

`public_content`

## Response Type

[`MediaListResponse`](../../doc/models/media-list-response.md)

## Example Usage

```python
location_id = 'location-id0'

result = locations_controller.get_a_list_of_recent_media_objects_from_a_given_location(location_id)
print(result)
```

