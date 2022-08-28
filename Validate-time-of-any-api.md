For Validating the time, 

1. Define time assertion preference in configuration file
     
```
 "timeAssertion" : {
        "enable" : true,
        "timeToCompareInMs" : 500
      }
```

e.g. 

```
"API_Regression": {
      "platform": "api",
      "enable": true,
      "env": "https://v3api.lifeisgoodforlearner.com",
      "testNGsuite": [
        "sequence.xml"
      ],
      "timeAssertion" : {
        "enable" : true,
        "timeToCompareInMs" : 500
      }
    }
```

2. get the API Response time

``` 
 JSONObject response = builder.performRequest("login/login_with_valid_credentials");
 ResponseValidator validator = new ResponseValidator(response);
 validator.validateResponseTime((Long)response.get("responseTime"));

```


_This Feature available in Test man from v2.0.34_