Declare the Query parameter into the Request File 

- endpoint will be like

```
"endPoint": "/admin-auth/login?name=${name}&products=${products}",
```

```
"queryParameter": {
    "name": "Branch",
    "products" : "[Journeys,Email,Universal%20Ads]"
  }
```

Now End Point will be

```
/admin-auth/login?name=Branch&products=[Journeys,Email,Universal%20Ads]
```

