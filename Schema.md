# Database Schema
## `users`
|column name|data type|details|
|-|-|-|
|`id`|integer|serial, primary key, indexed|
|`email`|string|not null|
|`username`|string|not null|
|`password_digest`|string|not null|
|`first_name`|string|not null|
|`last_name`|string|not null
|`is_verified`|boolean|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
|`loggedIn`|boolean|frontend only|
|`token`|string|frontend only|
* index on `email, unique: true`
* index on `username, unique: true`
