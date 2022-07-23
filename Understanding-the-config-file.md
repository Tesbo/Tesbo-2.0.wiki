The configuration file is the most important part of the Testman framework, It controls almost all the features to operate the framework. We are targeted to add more and more configurations to control Testman Features so that Test Engineer can feel the flexibility to design their test. 

If you need any kind of configuration to control any feature, feel free to raise an issue [here](https://github.com/QAbleHQ/TestMan-Framework/issues) or start a discussion [here](https://github.com/QAbleHQ/TestMan-Framework/discussions)


**Basic Config file Example:** 

`run` is defining which config object to run. `Config` is the object where you can define the multiple configurations which you need to run. 

```
{
  "run": "abcd",
  "config": {
    "chromeConfig": {
      "platform": "web",
      "browser": "chrome",
      "capabilities": {},
      "env": "https://app-lab.responser.com/login",
      "isGrid": false,
      "gridURL": "http://208.87.133.122:4444/wd/hub",
      "viewPort": "",
      "testNGsuite": [
        "smoke.xml","sanity.xml"
      ]
    },
    "smokeConfig": {
      "platform": "web",
      "browser": "chrome",
      "capabilities": {},
      "env": "",
      "isGrid": "",
      "gridURL": "",
      "viewPort": "",
      "suite": [
        "smoke.xml"
      ]
    },
    "abcd": {
      "platform": "android",
      "capabilities": {
        "platformName": "android",
        "appium:app": "/Users/viralpatel/Viral/QAbleAutomation/src/test/java/suites/FLappv1.41.0(421).apk",
        "appium:deviceName": "emulator-5554",
        "appium:platformVersion": "12.0",
        "appium:automationName": "UiAutomator2",
        "appium:adbExecTimeout": 30000
      },
      "suite": [],
      "appiumURL": "http://0.0.0.0:4723/wd/hub"
    },
    "iOS": {
      "platform": "iOS",
      "capabilities": {
        "platformName": "iOS",
        "app": "/Users/viralpatel/Downloads/Upwork/App/FreelancersDM-iphonesimulator-iOS14-1.38.0.14.app",
        "deviceName": "iPhone 13",
        "platformVersion": "15.2",
        "automationName": "XCUITest"
      },

      "appiumURL": "http://0.0.0.0:4723/wd/hub"
    }
  }
}
```


| Config Name  | Data Type | Possible Value                  | Example                                                                                                                                                                                                                                                                        | Description                                                                                                                                                                                          |
|--------------|-----------|---------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| run          | string    |                                 |                                                                                                                                                                                                                                                                                | Provide configuration name which is already declared into the config object                                                                                                                          |
| config       | object    |                                 | ``` "config": { "chromeConfig": { "platform": "web", "browser":"chrome", "capabilities": {}, "env": "https://app-lab.responser.com/login", "isGrid": false, "gridURL": "http://208.87.133.122:4444/wd/hub", "viewPort": "", "testNGsuite": ["smoke.xml","sanity.xml"]  } } ``` | list of the test run configuration with name                                                                                                                                                         |
| Platform     | String    | web, android, iOS               | "platform": "web"                                                                                                                                                                                                                                                              | web : for running test into the browser. android : for running test into the Android device. iOS : for running test into the iOS device.                                                             |
| browser      | String    | chrome,  firefox,  edge,  opera , chrome-headless | "browser": "chrome"                                                                                                                                                                                                                                                            | chrome : for running test inside chrome browser firefox : for running test inside fire fox browser edge : for running test inside the edge browser opera : for running test inside the opera browser |
| env          | String    |                                 | "env": "https://app-lab.xyt.com/login"                                                                                                                                                                                                                                         | Starting URL of the Application                                                                                                                                                                      |
| capabilities | Object    |                                 |                                                                                                                                                                                                                                                                                | Define the selenium support Capabilities with the key-value pair   find the details list of the capabilities from here : https://www.selenium.dev/documentation/webdriver/capabilities/shared/       |
| isGrid       | boolean   | true, false                     | "isGrid": false                                                                                                                                                                                                                                                                | make it true, if you wanted to run the test on the cloud platform like browserstack or on Selenium grid  make it false, if you wanted to run the test on the local machine                           |
| gridURL      | String    |                                 | "gridURL": "http://remoteserver.com/wd/hub"                                                                                                                                                                                                                                    | Url of the Remote Cloud Platform or Selenium grid server                                                                                                                                             |
| testNGsuite  | Array     |                                 | ["smoke.xml","sanity.xml"]                                                                                                                                                                                                                                                     | List all the suite which you need to run                                                                                                                                                             |
| appiumURL    | String    |                                 | "appiumURL": "http://0.0.0.0:4723/wd/hub"                                                                                                                                                                                                                                      | Appium URL for running test into the Mobile                                                                                                                                                          |

