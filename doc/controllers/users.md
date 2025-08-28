# Users

Get information about users

```python
users_controller = client.users
```

## Class Name

`UsersController`

## Methods

* [Search for a User by Name](../../doc/controllers/users.md#search-for-a-user-by-name)
* [See the Authenticated User S Feed](../../doc/controllers/users.md#see-the-authenticated-user-s-feed)
* [See the List of Media Liked by the Authenticated User](../../doc/controllers/users.md#see-the-list-of-media-liked-by-the-authenticated-user)
* [Get Basic Information About a User](../../doc/controllers/users.md#get-basic-information-about-a-user)
* [Get the Most Recent Media Published by a User](../../doc/controllers/users.md#get-the-most-recent-media-published-by-a-user)


# Search for a User by Name

Search for a user by name.

```python
def search_for_a_user_by_name(self,
                             q,
                             count=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `q` | `str` | Query, Required | A query string. |
| `count` | `int` | Query, Optional | Number of users to return. |

## Requires scope

### instagram_auth

`basic`

## Response Type

[`UsersInfoResponse`](../../doc/models/users-info-response.md)

## Example Usage

```python
q = 'q0'

result = users_controller.search_for_a_user_by_name(q)
print(result)
```


# See the Authenticated User S Feed

**This endpoint is deprecated.**

See the authenticated user's feed.

**Warning:** [Deprecated](http://instagram.com/developer/changelog/) for Apps created **on or after** Nov 17, 2015

```python
def see_the_authenticated_user_s_feed(self,
                                     count=None,
                                     min_id=None,
                                     max_id=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `count` | `int` | Query, Optional | Count of media to return. |
| `min_id` | `str` | Query, Optional | Return media later than this `min_id`. |
| `max_id` | `str` | Query, Optional | Return media earlier than this `max_id`. |

## Requires scope

### instagram_auth

`basic`

## Response Type

[`MediaListResponse`](../../doc/models/media-list-response.md)

## Example Usage

```python
result = users_controller.see_the_authenticated_user_s_feed()
print(result)
```


# See the List of Media Liked by the Authenticated User

See the list of media liked by the authenticated user. Private media is returned as long as the authenticated
user has permission to view that media. Liked media lists are only available for the currently authenticated
user.

```python
def see_the_list_of_media_liked_by_the_authenticated_user(self,
                                                         count=None,
                                                         max_like_id=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `count` | `int` | Query, Optional | Count of media to return. |
| `max_like_id` | `str` | Query, Optional | Return media liked before this id. |

## Requires scope

### instagram_auth

`basic`

## Response Type

[`MediaListResponse`](../../doc/models/media-list-response.md)

## Example Usage

```python
result = users_controller.see_the_list_of_media_liked_by_the_authenticated_user()
print(result)
```


# Get Basic Information About a User

Get basic information about a user. To get information about the owner of the access token, you can use
**self** instead of the `user-id`.

Security scope `public_content` is required to read information about other users.

```python
def get_basic_information_about_a_user(self,
                                      user_id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `user_id` | `str` | Template, Required | The ID of a user to get information about, or **self** to retrieve information about authenticated user. |

## Requires scope

### instagram_auth

`basic`, `public_content`

## Response Type

[`UserResponse`](../../doc/models/user-response.md)

## Example Usage

```python
user_id = 'user-id8'

result = users_controller.get_basic_information_about_a_user(user_id)
print(result)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Not Found, user with such ID does not exist. | `APIException` |


# Get the Most Recent Media Published by a User

Get the most recent media published by a user. To get the most recent media published by the owner of the
access token, you can use **self** instead of the `user-id`.

Security scope `public_content` is required to read information about other users.

```python
def get_the_most_recent_media_published_by_a_user(self,
                                                 user_id,
                                                 count=None,
                                                 max_timestamp=None,
                                                 min_timestamp=None,
                                                 min_id=None,
                                                 max_id=None)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `user_id` | `str` | Template, Required | The ID of a user to get recent media of, or **self** to retrieve media of authenticated user. |
| `count` | `int` | Query, Optional | Count of media to return. |
| `max_timestamp` | `int` | Query, Optional | Return media before this UNIX timestamp. |
| `min_timestamp` | `int` | Query, Optional | Return media after this UNIX timestamp. |
| `min_id` | `str` | Query, Optional | Return media later than this `min_id`. |
| `max_id` | `str` | Query, Optional | Return media earlier than this `max_id`. |

## Requires scope

### instagram_auth

`basic`, `public_content`

## Response Type

[`MediaListResponse`](../../doc/models/media-list-response.md)

## Example Usage

```python
user_id = 'user-id8'

result = users_controller.get_the_most_recent_media_published_by_a_user(user_id)
print(result)
```

