# `users`
| column name | data type |      details        |
|-------------|-----------|---------------------|
| id          | integer   | not null, primary key|
| username    | string    | not null, unique |
| email       | string    | not null, unique |
| password    | binary(hashed) | not null |
| firstName   | string    | not null |
| lastName    | string    | not null |
| handicap    | integer   ||
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |
* unique: true on `username` and `email`

# `clubs`
| column name | data type |      details        |
|-------------|-----------|---------------------|
| id          | integer   | not null, primary key|
| name        | string    | not null, unique|    
| address     | string    | not null | 
| city        | string    | not null | 
| state       | string    | not null | 
| zipCode     | string    | not null |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null | 
* unique: true on `name`    

# `events`
| column name | data type |      details        |
|-------------|-----------|---------------------|
| id          | integer   | not null, primary key |
| hostId      | integer   | not null, foreign key |
| clubId      | integer   | not null, foreign key |
| groupId     | integer   | foreign key |
| name        | string    | not null, unique|
| date        | datetime  | not null |     
| capacity    | integer   | not null |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null | 
* unique: true on `name`        
* `hostId` references `users` table   
* `clubId` references `clubs` table 
* `groupId` references `groups` table

# `rsvps`
| column name | data type |      details        |
|-------------|-----------|---------------------|
| id          | integer   | not null, primary key |
| eventId     | integer   | not null, foreign key |
| userId      | integer   | not null, foreign key |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |
* `eventId` references `events` table 
* `userId` references `users` table     

# `userGroups`
| column name | data type |      details        |
|-------------|-----------|---------------------|
| id          | integer   | not null, primary key|
| userId      | integer   | not null, foreign key |
| groupId     | integer   | foreign key |
| created_at  | datetime  | not null |
| updated-at  | datetime  | not null | 
* `userId` references `users` table  
* `groupId` references `groups` table
       

# `groups`
| column name | data type |      details        |
|-------------|-----------|---------------------|
| id          | integer   | not null, primary key|
| name        | string    | not null, unique|
| created_at | datetime | not null |
| updated-at | datetime | not null |
* unique: true on `name`        



