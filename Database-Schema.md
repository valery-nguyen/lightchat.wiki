
# Database Schema

## users

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| email  | string  | not null, unique  |
| password  | string  | not null  |
| name  | string  | not null  |
| channels | [integer] | not null |
| date  | datetime  | not null |

## channels

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key |
| host_id | integer | not null |
| name | string | not null |
| users | [integer] | not null |
| messages | [integer] | not null |
| created_at  | datetime  | not null |

## messages

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| channel  | integer  | not null |
| user_id  | integer  | not null |
| body  | integer  | not null |
| directMessage  | integer  | not null |
| date  | datetime  | not null |

## directMessages

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| users | [integer] | not null |
| messages | [integer] | not null |
| created_at  | datetime  | not null |