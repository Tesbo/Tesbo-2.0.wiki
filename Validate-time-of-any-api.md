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
 ResponseValidator validator = new ResponseValidator(response);
 System.out.println("I mean for it : " + response.get("responseTime"));
 validator.validateResponseTime((Long)response.get("responseTime"));

```


_Feature available in Testman from v2.0.34 _