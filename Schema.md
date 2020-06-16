## `Users`
| column name       | data type | details                       |
|-------------------|-----------|-------------------------------|
| `id`              | bigint    | not null, unique, primary key |
| `username`        | string    | not null, unique, indexed     |
| `email`           | string    | not null, unique, indexed     |
| `display_name`    | string    | not null                      |
| `password_digest` | string    | not null                      |
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

## `Sessions`
| column name   | data type  | details                       |
|---------------|------------|-------------------------------|
| `id`            | bigint     | not null, unique, primary key |
| `user`          | references | not null                      |
| `session_token` | string     | not null, unique, indexed     |
| `info`          | text       | not null                      |
| `created_at`      | datetime  | not null                     |
| `updated_at`      | datetime  | not null                     |

## `Revisions`
| column name | type       | details             |
|-------------|------------|---------------------|
| `id`          | bigint     | primary key       |
| `user`        | references | not null, indexed |
| `note`        | string     | not null          |
| `title`       | string     |                   |
| `body`        | string     | not null          |
| `target_id`   | bigint     | not null          |
| `target_type` | string     | not null          |
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

index on `target_id, target_type`

`target_type: "questions" | "answers" | "comments"`

## `Questions`
| column name | type       | details     |
|-------------|------------|-------------|
| `id`        | bigint     | primary key |
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

## `Answers`
| column name | type       | details     |
|-------------|------------|-------------|
| `id`        | bigint     | primary key |
| `question`  | references | not null    |
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

## `Votes`
| column name | type       | details     |
|-------------|------------|-------------|
| `id`        | bigint     | primary key |
| `user`      | references | not null    |
| `amount`    | number     | not null    |
| `target_id`   | bigint     | not null    |
| `target_type` | string     | not null    |
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

index on `target_id, target_type, user_id, unique: true`

`target_type: "questions" | "answers" | "comments"`

## `Comments`
| column name | type       | details     |
|-------------|------------|-------------|
| `id`          | bigint     | primary key |
| `target_id`   | bigint     | not null    |
| `target_type` | string     | not null    |
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |

index on `target_id, target_type`

`target_type: "questions" | "answers"`

## `Tags`
| column name | type   | details          |
|-------------|--------|------------------|
| `id`          | bigint | primary key      |
| `name`        | string | not null, unique |
| `description` | text   | not null         |

## `QuestionTags`
| column name | type       | details     |
|-------------|------------|-------------|
| `id`          | bigint     | primary key |
| `question`    | references | not null    |
| `tag`         | references | not null    |