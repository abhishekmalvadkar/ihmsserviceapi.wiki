## If files meta data available for given record id
```json
{
  "data": {
    "content": [
      {
        "fileId": "01HXG3VPFKKZAZ5134YBTPDPF",
        "fileName": "img_1.png",
        "uploadedBy": "user full name",
        "uploadedOn": "2007-11-03T16:18:05Z"
      },
      {
        "fileId": "01HXG3VPHKKZAZ5134YBTPDPF",
        "fileName": "img_2.png",
        "uploadedBy": "user full name",
        "uploadedOn": "2007-12-03T16:18:05Z"
      }
    ]
  },
  "success": true,
  "code": 200,
  "message": "Fetched Successfully"
}
```

---

## If files meta data not available for given record id
```json
{
    "data": {
        "content": []
    },
    "message": "No Files",
    "success": true,
    "code": 200
}
```