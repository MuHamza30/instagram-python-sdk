# Relationships

Relationships to other users outgoing and incoming

```python
relationships_controller = client.relationships
```

## Class Name

`RelationshipsController`

## Methods

* [List the Users Who Have Requested This User S Permission to Follow](../../doc/controllers/relationships.md#list-the-users-who-have-requested-this-user-s-permission-to-follow)
* [Get the List of Users This User Is Followed By](../../doc/controllers/relationships.md#get-the-list-of-users-this-user-is-followed-by)
* [Get the List of Users This User Follows](../../doc/controllers/relationships.md#get-the-list-of-users-this-user-follows)
* [Get Information About a Relationship to Another User](../../doc/controllers/relationships.md#get-information-about-a-relationship-to-another-user)
* [Modify the Relationship Between the Current User and the Target User](../../doc/controllers/relationships.md#modify-the-relationship-between-the-current-user-and-the-target-user)


# List the Users Who Have Requested This User S Permission to Follow

List the users who have requested this user's permission to follow.

```python
def list_the_users_who_have_requested_this_user_s_permission_to_follow(self)
```

## Requires scope

### instagram_auth

`follower_list`

## Response Type

[`UsersInfoResponse`](../../doc/models/users-info-response.md)

## Example Usage

```python
result = relationships_controller.list_the_users_who_have_requested_this_user_s_permission_to_follow()
print(result)
```


# Get the List of Users This User Is Followed By

Get the list of users this user is followed by. To get users followed by the owner of the access token, you
can use **self** instead of the `user-id`.

```python
def get_the_list_of_users_this_user_is_followed_by(self,
                                                  user_id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `user_id` | `str` | Template, Required | The ID of a user, or **self** to retrieve information about authenticated user. |

## Requires scope

### instagram_auth

`follower_list`

## Response Type

[`UsersPagingResponse`](../../doc/models/users-paging-response.md)

## Example Usage

```python
user_id = 'user-id8'

result = relationships_controller.get_the_list_of_users_this_user_is_followed_by(user_id)
print(result)
```


# Get the List of Users This User Follows

Get the list of users this user follows. To get follows of the owner of the access token, you can use **self**
instead of the `user-id`.

```python
def get_the_list_of_users_this_user_follows(self,
                                           user_id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `user_id` | `str` | Template, Required | The ID of a user, or **self** to retrieve information about authenticated user. |

## Requires scope

### instagram_auth

`follower_list`

## Response Type

[`UsersPagingResponse`](../../doc/models/users-paging-response.md)

## Example Usage

```python
user_id = 'user-id8'

result = relationships_controller.get_the_list_of_users_this_user_follows(user_id)
print(result)
```


# Get Information About a Relationship to Another User

Get information about a relationship to another user.

```python
def get_information_about_a_relationship_to_another_user(self,
                                                        user_id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `user_id` | `str` | Template, Required | The ID of a user to get information about. |

## Requires scope

### instagram_auth

`follower_list`

## Response Type

[`RelationshipResponse`](../../doc/models/relationship-response.md)

## Example Usage

```python
user_id = 'user-id8'

result = relationships_controller.get_information_about_a_relationship_to_another_user(user_id)
print(result)
```


# Modify the Relationship Between the Current User and the Target User

Modify the relationship between the current user and the target user.

```python
def modify_the_relationship_between_the_current_user_and_the_target_user(self,
                                                                        user_id,
                                                                        action)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `user_id` | `str` | Template, Required | The ID of the target user. |
| `action` | [`ActionEnum`](../../doc/models/action-enum.md) | Query, Required | Type of action to apply for relationship with the user. |

## Requires scope

### instagram_auth

`relationships`

## Response Type

[`RelationshipPostResponse`](../../doc/models/relationship-post-response.md)

## Example Usage

```python
user_id = 'user-id8'

action = ActionEnum.FOLLOW

result = relationships_controller.modify_the_relationship_between_the_current_user_and_the_target_user(
    user_id,
    action
)
print(result)
```

