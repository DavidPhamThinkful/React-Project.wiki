![Capture](https://user-images.githubusercontent.com/85271707/156850150-1e48cb1a-22ca-4a44-8d05-9ac32339b692.PNG)

# Users
| column name    | data type      |  details         |
|----------------|----------------|------------------|
| id             | integer        | not null, PK     |
| userName       | string(25)     | not null, unique |
| email          | string(255)    | not null, unique |
| hashedPassword | binary string  | not null         |
| createdAt      | timestamp      | not null         |
| updatedAt      | timestamp      | not null         |

# Answer
| column name    | data type      |  details         |
|----------------|----------------|------------------|
| id             | integer        | not null, PK     |
| userId         | integer        | not null, unique, fk |
| questionId     | integer        | not null, unique, fk |
| answer         | text           | not null         |
| createdAt      | timestamp      | not null         |
| updatedAt      | timestamp      | not null         |

# Question
| column name    | data type      |  details         |
|----------------|----------------|------------------|
| id             | integer        | not null, PK     |
| ownerId        | integer        | not null, unique, fk |
| title          | varchar        | not null, unique |
| description    | text           | not null         |
| createdAt      | timestamp      | not null         |
| updatedAt      | timestamp      | not null         |



