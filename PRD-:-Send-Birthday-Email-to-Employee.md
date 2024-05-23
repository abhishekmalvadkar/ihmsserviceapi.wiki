### Functional Requirements

- System should send birthday email to employees who has birthday at today
- Other employees also should receive that birthday email so they will also known that who has birthday today
- This email send process should happen every day at 9 AM , and it should complete before 10 AM because employee starts their day at 10 AM so they will not impact to use system
- Birthday email should contain below things : 
```yml
1. Birthday greetings message with employee name
2. Happy birthday image
```

### Email template
```yml
Subject : Happy Birthday Abhishek

To : <birthday_employee_email>
Bcc : <other_all_employee_emails>

Email body : 

Hi Abhishek,

Wish you many happy returns of the day, Abhishek 🎉🎉

<happy_birthday_image>

Thanks & Regards,
IHMS Team
```