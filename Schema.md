# Schema:
Users:

| Column Name  | data type | details |
| -----------  | --------- | ------ |
| id  | integer | not null, primary key|
| username | string  | not null, indexed, unique |
| email | string  | not null, indexed, unique |
| cart | array | not null |
| password_digest | string  | not null |
| session_token | string  | not null, indexed, unique |
| timestamps | datetime  | not null |

***


Listings:

| Column Name  | data type | details |
| -----------  | --------- | ------ |
| id  | integer | not null, primary key|
| title | string  | not null |
| body | string  | not null |
| author_id | string  | not null, indexed, foreign key |
| timestamps | datetime  | not null |

***


Reviews:

| Column Name  | data type | details |
| -----------  | --------- | ------ |
| id  | integer | not null, primary key|
| title | string  | not null |
| body | string  | not null |
| author_id | string  | not null, indexed, foreign key |
| listing_id | string | not null, indexed, foreign key |
| timestamps | datetime  | not null |