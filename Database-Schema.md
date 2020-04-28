# Quora Full-Stack Schema
 
**`users`**

| Variable Name  |    Type     |  Parameters |
|----------|:-------------:|------:|
| `id` | integer | unique, not null, indexed, primary key |
| `email` | string | unique, not null |
| `username` | string | not null |
| `password_digest` | string | not null |
| `session_token` | string | unique, not null |
| `credentials` | string | none |

***

**`questions`**

| Variable Name  |    Type     |  Parameters |
|----------|:-------------:|------:|
| `id` | integer | unique, not null, indexed, primary key |
| `title` | string |  not null  |
| `body` | string |  not null  |
| `topic` | string |  not null  |
| `author_id` | integer |  not null, indexed, foreign key  |

* `author_id` references `users.id`

***

**`comments`**
| Variable Name  |    Type     |  Parameters |
|----------|:-------------:|------:|
| `id` | integer | unique, not null, indexed, primary key |
| `body` | string | none |
| `post_id` | integer | not null, indexed, foreign key |
| `author_id` | integer | not null, indexed, foreign key |

* `author_id` references `users.id`
* `post_id` references `posts.id`

***

**`likes`**

| Variable Name  |    Type     |  Parameters |
|----------|:-------------:|------:|
| `id` | integer | unique, not null, indexed, primary key |
| `post_id` | integer | not null, indexed, foreign key |
| `user_id` | integer | not null, indexed, foreign key |

* `post_id` references `posts.id`
* `user_id` references `users.id`

***

**`shares`**

| Variable Name  |    Type     |  Parameters |
|----------|:-------------:|------:|
| `id` | integer | unique, not null, indexed, primary key |
| `post_id` | integer | not null, indexed, foreign key |
| `user_id` | integer | not null, indexed, foreign key |

* `post_id` references `posts.id`
* `user_id` references `users.id`