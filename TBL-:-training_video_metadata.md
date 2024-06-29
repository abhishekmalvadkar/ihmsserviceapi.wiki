| name  | type | null | PK | default | FK | unique |
| ------------- | ------------- | ---------- | ---------- | ---------- | ----------- | ---------- |
| id  | varchar(50)  | | YES |
| title  | varchar(255)  | not null | | | |
| description | varchar(500) | null |
| view_count | bigint | null | | 0
| thumbnail_url | varchar(1000) | not null | | | |
| path | varchar(1000) | not null | | | |
| category_id| bigint | not null | | | FK_training_video_category_id
| delete_flag | bit(1) | not null | | 0 |
| created_on | datetime | not null |
| created_by | bigint | not null | | | FK_users_id
| updated_on | datetime | null |
| updated_by | bigint | null | | | FK_users_id
