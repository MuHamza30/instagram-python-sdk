# Tags

Get information about tags

```python
tags_controller = client.tags
```

## Class Name

`TagsController`

## Methods

* [Search for Tags by Name](../../doc/controllers/tags.md#search-for-tags-by-name)
* [Get Information About a Tag Object](../../doc/controllers/tags.md#get-information-about-a-tag-object)
* [Get a List of Recently Tagged Media](../../doc/controllers/tags.md#get-a-list-of-recently-tagged-media)


# Search for Tags by Name

Search for tags by name.

```python
def search_for_tags_by_name(self,
                           q)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `q` | `str` | Query, Required | A valid tag name without a leading \#. (eg. snowy, nofilter) |

## Requires scope

### instagram_auth

`public_content`

## Response Type

[`TagSearchResponse`](../../doc/models/tag-search-response.md)

## Example Usage

```python
q = 'q0'

result = tags_controller.search_for_tags_by_name(q)
print(result)
```


# Get Information About a Tag Object

Get information about a tag object.

```python
def get_information_about_a_tag_object(self,
                                      tag_name)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tag_name` | `str` | Template, Required | The tag name. |

## Requires scope

### instagram_auth

`public_content`

## Response Type

[`TagInfoResponse`](../../doc/models/tag-info-response.md)

## Example Usage

```python
tag_name = 'tag-name8'

result = tags_controller.get_information_about_a_tag_object(tag_name)
print(result)
```


# Get a List of Recently Tagged Media

Get a list of recently tagged media. Use the `max_tag_id` and `min_tag_id` parameters in the pagination
response to paginate through these objects.

```python
def get_a_list_of_recently_tagged_media(self,
                                       tag_name,
                                       count=None,
                                       min_tag_id=None,
                                       max_tag_id=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tag_name` | `str` | Template, Required | The tag name. |
| `count` | `int` | Query, Optional | Count of tagged media to return. |
| `min_tag_id` | `str` | Query, Optional | Return media before this `min_tag_id`. |
| `max_tag_id` | `str` | Query, Optional | Return media after this `max_tag_id`. |

## Requires scope

### instagram_auth

`public_content`

## Response Type

[`TagMediaListResponse`](../../doc/models/tag-media-list-response.md)

## Example Usage

```python
tag_name = 'tag-name8'

result = tags_controller.get_a_list_of_recently_tagged_media(tag_name)
print(result)
```

