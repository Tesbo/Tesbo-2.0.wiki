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


_This Feature available in Test man from v2.0.34_