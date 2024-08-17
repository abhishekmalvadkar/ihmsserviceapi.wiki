| name  | type | null | PK | default | FK | unique |
| ------------- | ------------- | ---------- | ---------- | ---------- | ----------- | ---------- |
| id  | varchar(50)  | | YES |
| header_name  | varchar(50)  | not null | | | |
| header_type | varchar(50) | not null | | | |
| mapping_name | varchar(50) | not null |
| mapping_column | varchar(50) | not null |
| mapping_table | varchar(50) | not null |
| sortable | bit(1) | not null | | 0 |
| confirm_need | bit(1) | not null | | 0 |
| blankable | bit(1) | not null | | 0 |
| delete_flag | bit(1) | not null | | 0 |
| created_on | datetime | not null |
| created_by | varchar(50) | not null | | | FK_users_id
| updated_on | datetime | not null |
| updated_by | varchar(50) | not null | | | FK_users_id
