### Context

We need to show menus on header part of
Ihms website based on role , something like
Role based access control.

### Database changes

Create department table with below departments entries 

1) HR
2) Engineering
3) Infrastructure
4) Account

Create role table with below roles enteries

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

Create menu table with below menus hierarchy entries using parent_id and menu_order ( mentioned in below )

- Home : 1
- Holiday : 2
  - Overview : 1
  - Add Holiday : 2
  - Import Holidays : 3
- Feedback : 3
  - All Feedbacks : 1
  - Give Feedback  : 2
  - Check Feedback Status : 3
- Policy : 4 
  - Overview : 1
- Training : 5
  - Videos : 1

Add required entries in role_menu table


### Backend Changes

In /signin api response we need to send menus.

Take role_id after authentication successfully
in sign in API and fetch role menus list from
role_menu table using role_id.

Create required response for menus using
recursion on menu list children and also
Achive above mentioned order in response using 
menu_order.

### Frontend changes

Take menus from sign in API response.

Use that menu and route in your primeNG menu bar.

Create component for specific menu route.

