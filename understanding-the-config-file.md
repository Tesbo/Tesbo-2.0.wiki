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


| Config Name | Data Type| Possible Value | Description |
| --- | --- | ----------- | ------- |
| run | string |  | Provide configuration name which is already declared into the config object|
| config | object |  | define various obe|

