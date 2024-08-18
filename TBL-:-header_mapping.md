| name  | type | null | PK | default | FK | unique | AI
| ------------- | ------------- | ---------- | ---------- | ---------- | ----------- | ---------- | -------- |
| id  | bigint  | | YES | | | | YES
| header_config_id | varchar(50) | not null | | | FK_header_config_id
| role_menu_id | varchar(50) | not null | | | FK_role_menu_id
| editable | bit(1) | not null | | 0 |
| display_order | decimal(5,2) | not null |
| is_default | bit(1) | not null | | 0 |
| delete_flag | bit(1) | not null | | 0 |
| created_on | datetime | not null |
| created_by | bigint | not null | | | FK_users_id
| updated_on | datetime | not null |
| updated_by | bigint | not null | | | FK_users_id
