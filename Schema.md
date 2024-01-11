# Database Schema for QuantumShop - Amazon clone

## `users`

| Column Name    | Data Type | Details                                  |
|-----------------|-----------|------------------------------------------|
| `id`            | bigint    | not null, primary key                     |
| `name`           | string    | not null, indexed, unique                 |
| `email`           | string    | not null, indexed, unique                 |
| `password_digest`| string    | not null                                 |
| `session_token`  | string    | not null, indexed, unique                |
| `created_at`     | datetime  | not null                                 |
|` updated_at`     | datetime  | not null                                 |

- Index on `username, unique: true`
- Index on `email, unique: true`
- `has_one :cart`

---

## `products`

| Column Name | Data Type | Details                           |
|-------------|-----------|-----------------------------------|
| `id`          | bigint    | not null, primary key              |
| `name`       | string    | not null                           |
| `description` | text      | not null                           |
| `price`      | integer   | not null                           |
| `created_at`  | datetime  | not null                           |
| `updated_at`  | datetime  | not null                           |

- `has_many :reviews`
---

## `carts`

| Column Name | Data Type | Details                           |
|-------------|-----------|-----------------------------------|
| `id`          | bigint    | not null, primary key              |
| `user_id`     | bigint    | not null, indexed, foreign key     |
| `created_at`  | datetime  | not null                           |
| `updated_at`  | datetime  | not null                           |

- Index on `user_id`
- `belongs_to :user`
- `has_many cart_items`

---

## `cart_items`

| Column Name | Data Type | Details                           |
|-------------|-----------|-----------------------------------|
| `id`          | bigint    | not null, primary key              |
| `cart_id`     | bigint    | not null, indexed, foreign key     |
| `product_id`  | bigint    | not null, indexed, foreign key     |
| `quantity`    | integer   | not null                           |
| `created_at`  | datetime  | not null                           |
| `updated_at`  | datetime  | not null                           |

- Index on `cart_id, unique: true`
- `belongs_to :cart`

---

## `reviews`

| Column Name  | Data Type | Details                           |
|--------------|-----------|-----------------------------------|
| `id`          | bigint    | not null, primary key              |
| `user_id`      | bigint    | not null, indexed, foreign key     |
| `product_id`   | bigint    | not null, indexed, foreign key     |
| `rating`       | integer   | not null                           |
| `title`        | string    | not null                           |
| `content`      | text      | not null                           |
| `created_at`   | datetime  | not null                           |
| `updated_at`   | datetime  | not null                           |

- Index on `product_id`
- `belongs_to :product`