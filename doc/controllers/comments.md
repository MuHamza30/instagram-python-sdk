# Comments

Manage comments

```python
comments_controller = client.comments
```

## Class Name

`CommentsController`

## Methods

* [Get a List of Recent Comments on a Media Object](../../doc/controllers/comments.md#get-a-list-of-recent-comments-on-a-media-object)
* [Create a Comment on a Media Object](../../doc/controllers/comments.md#create-a-comment-on-a-media-object)
* [Remove a Comment](../../doc/controllers/comments.md#remove-a-comment)


# Get a List of Recent Comments on a Media Object

Get a list of recent comments on a media object.

```python
def get_a_list_of_recent_comments_on_a_media_object(self,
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

[`CommentsResponse`](../../doc/models/comments-response.md)

## Example Usage

```python
media_id = 'media-id8'

result = comments_controller.get_a_list_of_recent_comments_on_a_media_object(media_id)
print(result)
```


# Create a Comment on a Media Object

Create a comment on a media object with the following rules:

* The total length of the comment cannot exceed 300 characters.
* The comment cannot contain more than 4 hashtags.
* The comment cannot contain more than 1 URL.
* The comment cannot consist of all capital letters.

```python
def create_a_comment_on_a_media_object(self,
                                      media_id,
                                      text)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `media_id` | `str` | Template, Required | The ID of the media resource. |
| `text` | `str` | Query, Required | Text to post as a comment on the media object as specified in `media-id`. |

## Requires scope

### instagram_auth

`comments`

## Response Type

[`StatusResponse`](../../doc/models/status-response.md)

## Example Usage

```python
media_id = 'media-id8'

text = 'text0'

result = comments_controller.create_a_comment_on_a_media_object(
    media_id,
    text
)
print(result)
```


# Remove a Comment

Remove a comment either on the authenticated user's media object or authored by the authenticated user.

```python
def remove_a_comment(self,
                    media_id,
                    comment_id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `media_id` | `str` | Template, Required | The ID of the media resource. |
| `comment_id` | `str` | Template, Required | The ID of the comment entry. |

## Requires scope

### instagram_auth

`comments`

## Response Type

[`StatusResponse`](../../doc/models/status-response.md)

## Example Usage

```python
media_id = 'media-id8'

comment_id = 'comment-id0'

result = comments_controller.remove_a_comment(
    media_id,
    comment_id
)
print(result)
```

