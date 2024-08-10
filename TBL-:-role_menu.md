| name  | type | null | PK | default | FK | unique |
| ------------- | ------------- | ---------- | ---------- | ---------- | ----------- | ---------- |
| id  | varchar(50)  | | YES |
| role_id | bigint | not null | | | FK_role_id
| menu_id | bigint | not null | | | FK_menu_id
| delete_flag | bit(1) | not null | | 0 |
| created_on | datetime | not null |
| created_by | bigint | not null | | | FK_users_id
| updated_on | datetime | not null |
| updated_by | bigint | not null | | | FK_users_id
