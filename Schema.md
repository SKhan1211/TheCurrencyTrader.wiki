# Database Schema
## `users`
|column name|data type|details|
|-|-|-|
|`id`|integer|serial, primary key|
|`email`|string|not null|
|`username`|string|not null, citext|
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

## `trade_information`
|column name|data type|details|
|-|-|-|
|`id`|integer|serial, primary key|
|`user_id`|integer|foreign key|
|`date`|string||
|`time`|string||
|`lot_size`|string||
|`entry_price`|string|not null|
|`exit_price`|string|not null|
|`dollar_gained_lost`|string|not null|
|`pips_gained_lost`|string|not null|
|`pair`|string|not null|
|`direction`|string|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* index on `user_id`

## `notes`
|column name|data type|details|
|-|-|-|
|`id`|integer|serial, primary key|
|`trade_id`|integer|not null|
|`title`|string||
|`body`|string|not null|
|`photo_id`|integer|foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* index on `trade_id`
* index on `photo_id`

## `photos`
|column name|data type|details|
|-|-|-|
|`id`|integer|serial, primary key|
|`note_id`|integer|foreign key|
|`photo_url`|string|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* index on `note_id`

## `chats`
|column name|data type|details|
|-|-|-|

## `livestream chat`
|column name|data type|details|
|-|-|-|