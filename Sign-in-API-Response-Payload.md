### Response Body

```json
{
  "data": {
    "content": {
      "isFirstLogin": true,
      "menus" : {
          "Home" : {},
          "Holiday" : {
             "Overview" : {},
             "Add Holiday" : {},
             "Import Holidays" : {}
          },
          "Feedback" : {
             "All Feedbacks" : {},
             "Give Feedback " : {},
             "Check Feedback Status" : {}
          }
         "Policy" : {
            "Overview" : {}
         },
         "Training" : {
            "Videos" : {}
         }
      }
      "lastLoginTime": "2007-11-03T16:18:05Z",
      "metaData": {
        "trainingVideoDropdownOptions": [
          {
            "key": "01HXG3VPFKKZAZ5134YBTPDPF",
            "value": "Java"
          },
          {
            "key": "01HXG3VPHKKZAZ5134YBTPDPF",
            "value": ".NET"
          }
        ]
      }
    }
  },
  "success": true,
  "code": 200,
  "message": "LoggedIn Successfully"
}
```

----

### Response Header

``` yml
Authorization : <JWT_TOKEN>