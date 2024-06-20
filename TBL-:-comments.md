| name  | type | null | PK | default | FK | unique |
| ------------- | ------------- | ---------- | ---------- | ---------- | ----------- | ---------- |
| id  | varchar(50)  | | YES |
| category | varchar(45)  | not null | | | 
| record_id | bigint | not null | | | 
| content | varchar(2000) | not null | | | |
| delete_flag | bit(1) | not null | | 0 |
| created_on | datetime | not null |
| created_by | bigint | not null | | | FK_users_id
| updated_on | datetime | null |
| updated_by | bigint | null | | | FK_users_id
