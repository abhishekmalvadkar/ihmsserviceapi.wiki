| name  | type | null | PK | default | FK | unique |
| ------------- | ------------- | ---------- | ---------- | ---------- | ----------- | ---------- |
| id  | varchar(50)  | | YES |
| batch_job_id | varchar(50) | not null | | | FK_batch_job_id
| start_date_time  | datetime  | not null |
| end_date_time | datetime | null |
| status | varchar(20) | not null |
| remarks | varchar(5000) | null |
| delete_flag | bit(1) | not null | | 0 |
| created_on | datetime | not null |
| created_by | bigint | not null | | | FK_users_id
| updated_on | datetime | null |
| updated_by | bigint | null | | | FK_users_id
