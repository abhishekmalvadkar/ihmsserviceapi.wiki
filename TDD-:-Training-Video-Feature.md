### Service
ihmsserviceapi

### Http Method
POST

### Endpoint URL

```yml
/api/ihms/trainingvideo/fetch-training-videos
```

### Request Payload
[Request Payload ](https://github.com/abhishekmalvadkar/ihmsserviceapi/wiki/Fetch-Training-Videos-API-Request-Payload)

### Response Payload
[Response Payload](https://github.com/abhishekmalvadkar/ihmsserviceapi/wiki/Fetch-Training-Videos-API-Response-Payload)

### Explanation 
- Use spring data jpa specification to create dynamic query 


----------

### Service
ihmsserviceapi

### Http Method
POST

### Endpoint URL

```yml
/api/ihms/trainingvideo/view-training-video
```

### Request Payload
[Request Payload ](https://github.com/abhishekmalvadkar/ihmsserviceapi/wiki/View-Training-Video-Request-Payload)

### Response Payload
[Response Payload](https://github.com/abhishekmalvadkar/ihmsserviceapi/wiki/View-Training-Video-API-Response-Payload)

### Explanation

- When user click on video to watch it then call this API
- In this API fetch data from training video meta data table
- Create signed url based on path of video which is stored in training video meta data table
- Update view count of this video in training video meta data table in asynchronous way
- Update view count using SQL query means at db level not using JPA object level update to get consistency in count
- Prepare response and send to frontend

--------

### Database Design

- [training_video_category](https://github.com/abhishekmalvadkar/ihmsserviceapi/wiki/TBL-:--training_video_category)
- [training_video_metadata](https://github.com/abhishekmalvadkar/ihmsserviceapi/wiki/TBL-:-training_video_metadata)
