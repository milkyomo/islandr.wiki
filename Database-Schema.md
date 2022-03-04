Users
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| username       | varchar   | not null, unique      |
| email          | varchar   | not null, unique      |
| hashedPassword | varchar   | not null              |
| email          | varchar   | not null, unique      |

Images
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| userId         | integer   | references User (user.id)|
| imageUrl       | varchar   | not null              |
| content        | text      | not null              |

Comments
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| userId         | integer   | references User (user.id)|
| imageId        | integer   | references Image (image.id)|
| comment        | text      | not null              |

![islandrschema](https://user-images.githubusercontent.com/89059894/156478399-d5d98310-71ea-4be6-98b1-6ea9fdeaf54d.png)
