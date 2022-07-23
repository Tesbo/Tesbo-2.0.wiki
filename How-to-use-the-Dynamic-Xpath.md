Dynamic xpath are the useful when you need to find element based on the run time values.

e.g like have to today's date from the date selector. 

In Test Man, to use the dynamic xpath, 

### Step 1 : Declaring dynamic xpath in locator file

use the 
```
"locator_type": "dyn-xpath",
```
then for the web_locator, use `${varible_name}` for the declaring the dynamic vales in xpath, you can define as many as variable 

```
 "web_locator": "//a[contains(text(),'${element1}')]/${element2}"
```

```
 "test_providers_link": {
    "objectGenerate": "generate",
    "locator_type": "dyn-xpath",
    "element_type": "link",
    "platform": "web",
    "web_locator": "//a[contains(text(),'${element1}')]/${element2}"
  }

```

### Step 2 : Use the dynamic xpath and find the element in java file

```
Map dynamic_value = new HashMap();
dynamic_value.put("element1","provider");
dynamic_value.put("element2","all");

try {
   element.find_element_using_dynamic_xpath("test_providers_link",dynamic_value).click();
} catch (locator_validation_exception e) {
   e.printStackTrace();
}
```

