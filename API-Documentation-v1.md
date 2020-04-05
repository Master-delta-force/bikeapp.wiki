Bikes
======
## Endpoint to get a bike

This endpoint gets a bike from firestore in _**«bikes»**_ entity.  
The endpoint has the following structure at least at this moment.

### Endpoint

bikeapp.herokuapp.com/  
Method: GET  

### URL Syntax

[Endpoint]api/v1/bike/{uid}

## In Parameters

This parameter will be received in the URL.

|Parameter|Mandatory|Detail|
|---------|---------|------|
|uid      |Yes      |string|

## Out Parameters

|Parameter|type|Mandatory|Detail|
|---------|----|-----|------|
|response |JSON|Yes| |

## Example response

```
{
"bike_aka": ”Tornado”,
"brand,,": “Benotto”,
"type":,
"wheel_rim": “17”,
"frame": “” ,
"color": “negro”,,
"particular_sign": “,,,llantas cara blanca”,
“bike_images”: [ ],
“status”: “active”
}
```

## Endpoint to create new a bike

This endpoint creates a bike from firestore in _**«bikes»**_ entity.  
The endpoint has the following structure at least at this moment.

### Endpoint

bikeapp.herokuapp.com/  
Method: POST  

### URL Syntax

[Endpoint]api/v1/bike

## In Parameters

This parameter will be received in body request.

|Parameter|Mandatory|Detail|
|---------|---------|------|
|bike_aka | Yes | string|
|brand|No|string|
|type|No|string|
|wheel_rim|No|string|
|frame|No|string|
|color|Yes|string|
|particular_sign|Yes|string|
|bike_images|Yes|Array|

## Out Parameters

|Parameter|type|Mandatory|Detail|
|---------|----|-----|------|
|response |JSON|Yes| |

## Example response

```
{
"bike_aka": ”Tornado”,
"brand,,": “Benotto”,
"type":,
"wheel_rim": “17”,
"frame": “” ,
"color": “negro”,,
"particular_sign": “,,,llantas cara blanca”,
“bike_images”: [ ],
“status”: “active”
}
```
## Endpoint to update bike information

This endpoint updates information about a bike from firestore in _**«bikes»**_ entity.  
The endpoint has the following structure at least at this moment.

### Endpoint

bikeapp.herokuapp.com/  
Method: PUT  

### URL Syntax

[Endpoint]api/v1/bike

## In Parameters

This parameter will be received in the body request.

|Parameter|Mandatory|Detail|
|---------|---------|------|
|uid|Yes|string|
|bike_aka | No | string|
|brand|No|string|
|type|No|string|
|wheel_rim|No|string|
|frame|No|string|
|color|No|string|
|particular_sign|No|string|
|bike_images|No|Array|

## Out Parameters

|Parameter|type|Mandatory|Detail|
|---------|----|-----|------|
|response |JSON|Yes| |

## Example response

```
{
"result":0,
"message": "success"
}
```

## Endpoint to delete a bike

This endpoint deletes information about a bike from firestore in _**«bikes»**_ entity.   
The endpoint has the following structure at least at this moment.

### Endpoint

bikeapp.herokuapp.com/  
Method: DELETE  

### URL Syntax

[Endpoint]api/v1/bike

## In Parameters

This parameter will be received in the body request.

|Parameter|Mandatory|Detail|
|---------|---------|------|
|uid|Yes|string|

## Out Parameters

|Parameter|type|Mandatory|Detail|
|---------|----|-----|------|
|response |JSON|Yes| |

## Example response

```
{
"result":0,
"message": "success"
}
```

Users
======
## Endpoint to get a bike

This endpoint gets a user from firestore in _**«users»**_ entity.  
The endpoint has the following structure at least at this moment.

### Endpoint

bikeapp.herokuapp.com/  
Method: GET  

### URL Syntax

[Endpoint]api/v1/user/{uid}

## In Parameters

This parameter will be received in the URL.

|Parameter|Mandatory|Detail|
|---------|---------|------|
|uid      |Yes      |string|

## Out Parameters

|Parameter|type|Mandatory|Detail|
|---------|----|-----|------|
|response |JSON|Yes| |

## Example response

```

{
"uid": “2134tyhgdft45u75352”,
"name": "John",
"last_name": "Doe",
"email": "john@doe.com",
"avatar": "",
}

```

## Endpoint to create new a user

This endpoint creates a user from firestore in _**«user»**_ entity.  
The endpoint has the following structure at least at this moment.  

### Endpoint

bikeapp.herokuapp.com/  
Method: POST  

### URL Syntax

[Endpoint]api/v1/user

## In Parameters

This parameter will be received in the body request.

|Parameter|Mandatory|Detail|
|---------|---------|------|
|name | Yes | string|
|last_name|No|string|
|email|Yes|string|
|password|Yes|string|
|avatar|No|string|


## Out Parameters

|Parameter|type|Mandatory|Detail|
|---------|----|-----|------|
|response |JSON|Yes| |

## Example response

```
{
"uid": “2134tyhgdft45u75352”,
"name": "John",
"last_name": "Doe",
"email": "john@doe.com",
"avatar": "",
}
```
## Endpoint to update user information

This endpoint updates information about a bike from firestore in _**«users»**_ entity.  
The endpoint has the following structure at least at this moment.  

### Endpoint

bikeapp.herokuapp.com/  
Method: PUT  

### URL Syntax

[Endpoint]api/v1/bike

## In Parameters

This parameter will be received in the body request.

|Parameter|Mandatory|Detail|
|---------|---------|------|
|name | No | string|
|last_name|No|string|
|email|No|string|
|password|No|string|
|avatar|No|string|

## Out Parameters

|Parameter|type|Mandatory|Detail|
|---------|----|-----|------|
|response |JSON|Yes| |

## Example response

```
{
"result":0,
"message": "success"
}
```

## Endpoint to delete a user

This endpoint deletes information about a user from firestore in _**«users»**_ entity.   
The endpoint has the following structure at least at this moment.  

### Endpoint

bikeapp.herokuapp.com/  
Method: DELETE  

### URL Syntax

[Endpoint]api/v1/user

## In Parameters

This parameter will be received in the body request.

|Parameter|Mandatory|Detail|
|---------|---------|------|
|uid|Yes|string|

## Out Parameters

|Parameter|type|Mandatory|Detail|
|---------|----|-----|------|
|response |JSON|Yes| |

## Example response

```
{
"result":0,
"message": "success"
}
```

Reports
======
## Endpoint to get a report

This endpoint gets a report from firestore in _**«reports»**_ entity.  
The endpoint has the following structure at least at this moment.

### Endpoint

bikeapp.herokuapp.com/  
Method: GET  

### URL Syntax

[Endpoint]api/v1/report/{uid}

## In Parameters

This parameter will be received in the URL.

|Parameter|Mandatory|Detail|
|---------|---------|------|
|uid      |Yes      |string|

## Out Parameters

|Parameter|type|Mandatory|Detail|
|---------|----|-----|------|
|response |JSON|Yes| |

## Example response

```
{
"bike_id": "",
"user_id": "",
"bike_images": [],
"bike_aka": "Tornado",
"owner": { user },
"status": active,
"updated_at": "",
"reporter_user": { user }
}

```

## Endpoint to create new a report

This endpoint creates a report from firestore in _**«reports»**_ entity.  
The endpoint has the following structure at least at this moment.  

### Endpoint

bikeapp.herokuapp.com/  
Method: POST  

### URL Syntax

[Endpoint]api/v1/report

## In Parameters

This parameter will be received in the body request.

|Parameter|Mandatory|Detail|
|---------|---------|------|
|bike_id | Yes | string|
|user_id|Yes|string|
|bike_images|No|Array|
|bike_aka|Yes|string|
|owner|Yes|User Object|
|status|Yes|string|
|reporter_user|Yes|User Object|


## Out Parameters

|Parameter|type|Mandatory|Detail|
|---------|----|-----|------|
|response |JSON|Yes| |

## Example response

```
{
"bike_id": "",
"user_id": "",
"bike_images": [],
"bike_aka": "Tornado",
"owner": { user },
"status": active,
"updated_at": "",
"reporter_user": { user }
}
```

## Endpoint to update report information

This endpoint updates information about a report from firestore in _**«reports»**_ entity.  
The endpoint has the following structure at least at this moment.  

### Endpoint

bikeapp.herokuapp.com/  
Method: PUT  

### URL Syntax

[Endpoint]api/v1/report

## In Parameters

This parameter will be received in the body request.

|Parameter|Mandatory|Detail|
|---------|---------|------|
|bike_images | No | string|
|status|Yes|string|

## Out Parameters

|Parameter|type|Mandatory|Detail|
|---------|----|-----|------|
|response |JSON|Yes| |

## Example response

```
{
"result":0,
"message": "success"
}
```

## Endpoint to delete a user

This endpoint deletes information about a report from firestore in _**«reports»**_ entity.   
The endpoint has the following structure at least at this moment.  

### Endpoint## 

bikeapp.herokuapp.com/  
Method: DELETE  

### URL Syntax

[Endpoint]api/v1/reports

## In Parameters

This parameter will be received in the body request.

|Parameter|Mandatory|Detail|
|---------|---------|------|
|uid|Yes|string|

## Out Parameters

|Parameter|type|Mandatory|Detail|
|---------|----|-----|------|
|response |JSON|Yes| |

## Example response

```
{
"result":0,
"message": "success"
}
```

Reports Logs
=============
## Endpoint to get a report log

This endpoint gets a report log from firestore in _**«reports_logs»**_ entity.  
The endpoint has the following structure at least at this moment.

### Endpoint

bikeapp.herokuapp.com/  
Method: GET  

### URL Syntax

[Endpoint]api/v1/report_log/{uid}

## In Parameters

This parameter will be received in the URL.

|Parameter|Mandatory|Detail|
|---------|---------|------|
|uid      |Yes      |string|

## Out Parameters

|Parameter|type|Mandatory|Detail|
|---------|----|-----|------|
|response |JSON|Yes| |

## Example response

```
{
"adress": "",
"comment": "",
"create_date": "4 de abril de 2020 a las 23:00:00 UTC-6",
"id_report": "",
"id_user_report_log": "",
"image": active,
"location": [42.334334º N, 4.6949494º E]
"updated_date": "",
}

```

## Endpoint to create new a report log

This endpoint creates a report from firestore in _**«reports_logs»**_ entity.  
The endpoint has the following structure at least at this moment.  

### Endpoint

bikeapp.herokuapp.com/  
Method: POST  

### URL Syntax

[Endpoint]api/v1/report_log

## In Parameters

This parameter will be received in the body request.

|Parameter|Mandatory|Detail|
|---------|---------|------|
|adress | Yes | string|
|comment|Yes|string|
|create_date|Yes|Date|
|id_report|Yes|string|
|id_user_report_log|Yes|User Object|
|images|No|Array|
|reporter_user|Yes|User Object|
|location|No|string|
|updated_date|No|Date|

## Out Parameters

|Parameter|type|Mandatory|Detail|
|---------|----|-----|------|
|response |JSON|Yes| |

## Example response

```
{
"bike_id": "",
"user_id": "",
"bike_images": [],
"bike_aka": "Tornado",
"owner": { user },
"status": active,
"updated_at": "",
"reporter_user": { user }
}
```

## Endpoint to update report log information

This endpoint updates information about a report log from firestore in _**«reports_logs»**_ entity.  
The endpoint has the following structure at least at this moment.  

### Endpoint

bikeapp.herokuapp.com/  
Method: PUT  

### URL Syntax

[Endpoint]api/v1/report_log

## In Parameters

This parameter will be received in the body request.

|Parameter|Mandatory|Detail|
|---------|---------|------|
|uid|Yes|string|
|adress | No | string|
|comment|No|string|
|create_date|No|Date|
|id_report|No|string|
|id_user_report_log|No|User Object|
|images|No|Array|
|reporter_user|No|User Object|
|location|No|string|
|updated_date|No|Date|

## Out Parameters

|Parameter|type|Mandatory|Detail|
|---------|----|-----|------|
|response |JSON|Yes| |

## Example response

```
{
"result":0,
"message": "success"
}
```

## Endpoint to delete a report log

This endpoint deletes information about a report log from firestore in _**«reports_logs»**_ entity.   
The endpoint has the following structure at least at this moment.  

### Endpoint## 

bikeapp.herokuapp.com/  
Method: DELETE  

### URL Syntax

[Endpoint]api/v1/report_log

## In Parameters

This parameter will be received in the body request.

|Parameter|Mandatory|Detail|
|---------|---------|------|
|uid|Yes|string|

## Out Parameters

|Parameter|type|Mandatory|Detail|
|---------|----|-----|------|
|response |JSON|Yes| |

## Example response

```
{
"result":0,
"message": "success"
}
```


