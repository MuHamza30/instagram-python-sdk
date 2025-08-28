# Likes

Manage likes

```python
likes_controller = client.likes
```

## Class Name

`LikesController`

## Methods

* [Remove a Like on This Media by the Current User](../../doc/controllers/likes.md#remove-a-like-on-this-media-by-the-current-user)
* [Get a List of Users Who Have Liked This Media](../../doc/controllers/likes.md#get-a-list-of-users-who-have-liked-this-media)
* [Set a Like on This Media by the Current User](../../doc/controllers/likes.md#set-a-like-on-this-media-by-the-current-user)


# Remove a Like on This Media by the Current User

Remove a like on this media by the currently authenticated user.

```python
def remove_a_like_on_this_media_by_the_current_user(self,
                                                   media_id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `media_id` | `str` | Template, Required | The ID of the media resource. |

## Requires scope

### instagram_auth

`likes`

## Response Type

[`StatusResponse`](../../doc/models/status-response.md)

## Example Usage

```python
media_id = 'media-id8'

result = likes_controller.remove_a_like_on_this_media_by_the_current_user(media_id)
print(result)
```


# Get a List of Users Who Have Liked This Media

Get a list of users who have liked this media.

```python
def get_a_list_of_users_who_have_liked_this_media(self,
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

[`UsersInfoResponse`](../../doc/models/users-info-response.md)

## Example Usage

```python
media_id = 'media-id8'

result = likes_controller.get_a_list_of_users_who_have_liked_this_media(media_id)
print(result)
```


# Set a Like on This Media by the Current User

Set a like on this media by the currently authenticated user.

```python
def set_a_like_on_this_media_by_the_current_user(self,
                                                media_id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `media_id` | `str` | Template, Required | The ID of the media resource. |

## Requires scope

### instagram_auth

`likes`

## Response Type

[`StatusResponse`](../../doc/models/status-response.md)

## Example Usage

```python
media_id = 'media-id8'

result = likes_controller.set_a_like_on_this_media_by_the_current_user(media_id)
print(result)
```

