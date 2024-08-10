### Context

We need to show menus on header part of
Ihms website based on role , something like
Role based access control.

### Database changes

Create department table with below departments

1) HR
2) Engineering
3) Infrastructure
4) Account

Create role table with below roles

1) Associate HR - HR
2) Head HR - HR
3) Software Engineer - Engineering 
4) Senior Software Engineer - Engineering
5) Team Lead - Engineering 
6) Associate QA - Engineering 
7) QA Team Lead - Engineering
8) Associate Account Manager - Account
9) Head Account Manager - Account
10) Associate IT Manager - Infrastructure
11) Head IT Manager - Infrastructure

Create menu table with below menus hierarchy

- Home
- Holiday
  - Overview
  - Add Holiday
  - Import Holidays
- Feedback
  - All Feedbacks
  - Give Feedback 
  - Check Feedback Status
- Policy
  - Overview
- Training 
  - Videos