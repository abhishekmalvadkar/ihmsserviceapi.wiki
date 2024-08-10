| name  | type | null | PK | default | FK | unique |
| ------------- | ------------- | ---------- | ---------- | ---------- | ----------- | ---------- |
| id  | varchar(50)  | | YES |
| name  | varchar(100)  | not null | | | | YES
| code | varchar(100) | not null | | | | YES
| route | varchar(1000) | null | | | |
| description | varchar(500) | null |
| parent_id | bigint | null |
| menu_order | decimal(5,2) | not null |
| device | varchar(20) |  null | | web
| delete_flag | bit(1) | not null | | 0 |
| created_on | datetime | not null |
| created_by | bigint | not null | | | FK_users_id
| updated_on | datetime | not null |
| updated_by | bigint | not null | | | FK_users_id
