# Users
| Column Name   | Data Type     | Validations  |
| ------------- |:-------------:| -----:|
| id       | integer| not null|
| username      | string      |   not null, unique |
| password_digest | string      |    not null|
| email      | string      |   not null, unique |
| location | string      |    not null|

# Restaurant
| Column Name   | Data Type     | Validations  |
| ------------- |:-------------:| -----:|
| id       | integer| not null|
| name      | string      |   not null, unique |
| location | string      |    not null|
| menu_id      | integer      |   not null |
| user_id | integer      |    not null|

# Post/Review
| Column Name   | Data Type     | Validations  |
| ------------- |:-------------:| -----:|
| id       | integer| not null|
| title      | string      |   not null |
| body | text      |    not null|
| user_id | integer      |    not null|

# Bookings
| Column Name   | Data Type     | Validations  |
| ------------- |:-------------:| -----:|
| id       | integer| not null|
| user_id      | integer      |   not null |
| restaurant_id | integer      |    not null|
| book_time | Date      |    not null|