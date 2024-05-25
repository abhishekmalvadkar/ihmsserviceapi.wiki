### Service
ihmsserviceapi

### Endpoint URL

```yml
/api/ihms/feedback/update-feedback-review
```

### Http Method
PATCH

### Request Payload
[Request Payload](https://github.com/abhishekmalvadkar/ihmsserviceapi/wiki/Update-Feedback-Review-API-Request-Payload)


### Response Payload
[Response Payload](https://github.com/abhishekmalvadkar/ihmsserviceapi/wiki/Update-Feedback-Review-API-Response-Payload)

### Backend
* After updating feedback review comment and status , send email to user who has created this feedback so he will know that someone reviewed his/her submitted feedback
* Email template should be like below 

### Email template
```yml
Subject : Your feedback has been reviewed (<feedback_id>)

To : <user_email_who_has_created_feedback>
CC : <user_email_who_has_reviewed>

Email body : 

Hi Abhishek,

Your feedback has beed reviewed, please find reviewed details below :

Feedback Id : <feedback_staus_id>

Feedback Title : <feedback_title>

Feedback Status : <feedback_status>

Review Comment : 
<reciew_comment_in_html>

Reviewed By : <user_full_name_who_has_reviewed>

Thanks & Regards,
IHMS Team
```

### Roles & Permission
* Only admin can update feedback review