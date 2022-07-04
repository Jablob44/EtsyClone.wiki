# Schema:
Users:

| Column Name  | data type | details |
| -----------  | --------- | ------ |
| `id`  | integer | not null, primary key|
| `username` | string  | not null, indexed, unique |
| `email` | string  | not null, indexed, unique |
| `password_digest` | string  | not null |
| `session_token` | string  | not null, indexed, unique |
| `timestamps` | datetime  | not null |

* Index on `username`, unique: true
* Index on `email`, unique: true
* Index on `session_token`, unique: true

***


Listings:

| Column Name  | data type | details |
| -----------  | --------- | ------ |
| `id`  | integer | not null, primary key|
| `title` | string  | not null |
| `body` | string  | not null |
| `price` | integer | not null |
| `author_id` | string  | not null, indexed, foreign key |
| `timestamps` | datetime  | not null |

* Index on `title`, unique: true
* Index on `author_id`, unique: true

***


Reviews:

| Column Name  | data type | details |
| -----------  | --------- | ------ |
| `id`  | integer | not null, primary key|
| `title` | string  | not null |
| `body` | string  | not null |
| `rating` | integer | not null, range (0-5) |
| `author_id` | string  | not null, indexed, foreign key |
| `listing_id` | string | not null, indexed, foreign key |
| `timestamps` | datetime  | not null |

* Index on `author_id`, unique: true
* Index on `listing_id`, unique: true


***


Cart Items:
| Column Name  | data type | details |
| -----------  | --------- | ------ |
| `id`  | integer | not null, primary key|
| `quantity` | integer | not null|
| `author_id` | string  | not null, indexed, foreign key |
| `listing_id` | string | not null, indexed, foreign key |
| `timestamps` | datetime  | not null |

* Index on `author_id`, unique: true
* Index on `listing_id`, unique: true