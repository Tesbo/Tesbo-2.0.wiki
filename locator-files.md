We are managing the Locators in the .json file. So when any design changes, we just need to go to the .json file and change the value.

Sample locator files

```
{
  "password_password": {
    "objectGenerate": "generate",
    "locator_type": "xpath",
    "element_type": "text_box",
    "platform": "web",
    "web_locator": "//input[@name='password']"
  },
  "login_with_your_register_email_and_password_text": {
    "objectGenerate": "generate",
    "locator_type": "xpath",
    "element_type": "text",
    "platform": "web",
    "web_locator": "//p[contains(text(),'Login with your register email and password')]"
  },
  "email_text_box": {
    "objectGenerate": "generate",
    "locator_type": "xpath",
    "element_type": "text_box",
    "platform": "web",
    "web_locator": "//input[@name='email']"
  },
  "log_in_button": {
    "objectGenerate": "generate",
    "locator_type": "xpath",
    "element_type": "button",
    "platform": "web",
    "web_locator": "//button[contains(.,'Log In')]"
  },
  "log_in_title": {
    "objectGenerate": "generate",
    "locator_type": "xpath",
    "element_type": "text",
    "platform": "web",
    "web_locator": "//h1[contains(text(),'Log In')]"
  }
}

```

For every element, we have to define the JSON object with the `objectGenerate`, `locator_type`, `element_type`, `platform`, `web_locator` or `android_locator` or `iOS_locator`.


ObjectGenerate : 


