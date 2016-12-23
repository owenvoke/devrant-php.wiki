## `__construct($return_object)`

The `__construct()` function will initialise the class. It has a single, optional parameter named `$return_object`.

The parameter `$return_object` determines whether a `PHP object` or a `JSON response string` will be returned from function calls. By default, this is set to false, which will output a JSON string.

## `getRants()`

The `getRants()` function will return an object of rants.

It returns the following values:
- success
- rants

## `getRantById($id)`

The `getRantsById()` function will return data for a specific rant. It requires the ID to be specified. IDs must be an integer or a string formatted integer.

This function returns the following values:
- success
- rant
- comments

## `getUserById($id)`

The `getUserById()` function is used to retrieve data about a specific user. This contains:
- success
- profile
  - username
  - score
  - about
  - location
  - created_time
  - skills
  - github
  - website
  - content
    - content
      - rants
      - upvoted
      - comments
      - favorites
    - counts
  - avatar

## searchRants($query)

- success
- results
  - id
  - text
  - num_upvotes
  - num_downvotes
  - score
  - created_time
  - attached_image
    - url
    - width
    - height
  - num_comments
  - tags
  - vote_state
  - edited
  - user_id
  - user_username
  - user_score
  - user_avatar

## getUsersId($username)

The `getUsersId()` function will get a users id from their username. This gets the following data:
- success
- user_id

## postSignIn($username, $password)

The `postSignIn()` function gets session data by logging a user in. This can be used for advanced functions such as `postNewRant()`.

It returns the following values:
- success
- auth_token
  - id
  - key
  - expire_time
  - user_id

## postNewRant($rant_content, $user_id, $token_id, $token_key, $tags)

The `postNewRant()` allows a logged in user to post a new rant via the API. This requires the `auth_token.user_id`, `auth_token.id`, `auth_token.key` from the `postNewRant()` function.

The function returns the following values:
- success
- rant_id