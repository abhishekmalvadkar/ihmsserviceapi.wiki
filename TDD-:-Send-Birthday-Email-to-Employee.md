### DB 

* Create batch_job table
* Insert script for new job called BIRTHDAY_EMAIL_SEND
* Create batch_job_status table
* Add birth_date column in users table and this column is mandatory


### Backend

* Create spring scheduler(job) for this process with job code = BIRTHDAY_EMAIL_SEND
* Create separate service called ihmsservicebatch which will have all schedulers(jobs)
*  This scheduler(job) will run every day at 9 AM , and it should complete before 10 AM because employee starts their day at 10 AM so they will not impact to use system
* While sending email set other employees email in Bcc section
* Set happy birthday image firebase could storage public url in email template
* To complete this task in between 9 AM to 10 AM , use executor service with some thread pool size to do this process independently to achieve parallellasim 
* Read thread pool size from yml file
* When job starts, make entry in batch_job_status with IN-PROGRESS status and maintain its status in whole process, if completes make COMPLETED status, if failed then make ERROR status with remarks for failure

### Firebase Could Storage

* Upload manually happy birthday image to firebase could storage and use public url of it in birthday email template in src attribute of img tag

### Frontend

* No changes as this will be trigger by system itself