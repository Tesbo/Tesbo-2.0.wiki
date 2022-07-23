For Endpoint, in Json file, follow the formate :

```	
"endPoint": "/admin-auth/login/${mahesh}/${test}",
```	
	
Define Path Parameter

```	
"pathParameter": {
  "mahesh": "123",
  "test": "456"
}
```
	 
		
Update the Body, Header or Path Parameter in test by this way
```	
String abc = builder.updateRequestObject("admin_auth/admin_auth", pathParamter, header, body);
JSONObject response = builder.performRequest(abc);
```