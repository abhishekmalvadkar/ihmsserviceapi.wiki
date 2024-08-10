### Response Body

```json
{
  "data": {
    "content": {
      "isFirstLogin": true,
      "menus" :
         [
            {
               "id" : "01HXG3VPWKKZAZ5134DYBTPDPF",
               "name" : "Home",
               "route" : "/home"
               "children" : null
            },
            {
               "id" : "01HSG3VPFKKZAZ5134DYBTPDPF",
               "name" : "Holiday",
               "route" : null
               "children" : [
                   {
                      "id" : "01HXG3VQFKKZAZ5134DYBTPDPF",
                      "name" : "Overview",
                      "route" : "/holiday/overview",
                      "children" : null
                   },
                    {
                      "id" : "01HXG3SPFKKZAZ5134DYBTPDPF",
                      "name" : "Add Holiday",
                      "route" : "/holiday/add-holiday",
                      "children" : null
                   },
                    {
                      "id" : "01HXGSVPFKKZAZ5134DYBTPDPF",
                      "name" : "Import Holidays",
                      "route" : "/holiday/import-holidays",
                      "children" : null
                   }
               ]
            },
            {
               "id"   : "01HXK3VPFKKZAZ5134DYBTPDPF",
               "name" : "Feedback",
               "route" : null
               "children" : [
                   {
                      "id" : "01HXD3VPFKKZAZ5134DYBTPDPF",
                      "name" : "All Feedbacks",
                      "route" : "/feedback/all-feedbacks",
                      "children" : null
                   },
                    {
                      "id" : "01HXE3VPFKKZAZ5134DYBTPDPF",
                      "name" : "Give Feedback",
                      "route" : "/feedback/give-feedback",
                      "children" : null
                   },
                    {
                      "id" : "01HXG3HPFKKZAZ5134DYBTPDPF",
                      "name" : "Check Feedback Status",
                      "route" : "/feedback/check-feedback-status",
                      "children" : null
                   }
               ]
            },
            {
               "id" : "01HXG9VPFKKZAZ5134DYBTPDPF",
               "name" : "Policy",
               "route" : null
               "children" : [
                   {
                      "id" : "01HXG8VPFKKZAZ5134DYBTPDPF",
                      "name" : "Overview",
                      "route" : "/policy/overview",
                      "children" : null
                   }
               ]
            },
            {
               "id" : "01HXG3VPFKHZAZ5134DYBTPDPF",
               "name" : "Trainig",
               "route" : null
               "children" : [
                   {
                      "id" : "01HXG3VPFKKZAZ5134DYBTPDPF",
                      "name" : "Videos",
                      "route" : "/training/videos",
                      "children" : null
                   }
               ]
            }

         ],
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