Testman Framework is a wrapper around the Selenium and TestNG. We are using Page Object Model for managing the test scripts. 

To start working with the Testman, 
* Clone the Testman Skeleton repository from [here](https://github.com/QAbleHQ/TestMan-skeleton) 
* Testman Skeleton is a template repository as well so you can create a new repository directly on GitHub. To know more how to create a repository using a template repository [visit](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template)

Now, After Clone, Let's understand the folder structure. 

# Folder structure

![TestMan-Framework - Folder Structure](https://user-images.githubusercontent.com/17898412/156915647-9ebf9217-9c78-4445-a054-c16d6c812050.jpg)


# Steps to create test script in Testman for Web Application

1. Once the Clone is done, Open `TestConfig.json`
2. Create/Update the config based on required. The following property should be updated based on your requirement
    - env
    - browser
    - platform
3. Now We need Locators of the Page, There are two ways we can define the locators into the Testman-Framework. We are using the `.json` file 
    1. Automatic generate using locator library. Find out how to generate a locator file for the page from here
    2. Manually Create a JSON file.
4. We are ready to generate methods automatically. For How to generate the methods, find out the details from here 
5. Now As Object Repository is ready, We are good to go for the developing Test. 
    1. Inside `web > tests ` folder create DemoTest Class
    2. Define the testing test with the `@Test` tag and create an object of the locator page class. 
```
   login_test_steps login_steps;

    @Test
    public void perform_login() {
        login_steps = new login_test_steps(driver);
        //login_steps.perform_login();
        login_steps.verify_login_with_google_is_present_on_page();
        login_steps.login_on_app();
        login_steps.verify_homepage_title_is_displayed();
        login_steps.logout();
    }
```
 6. Now open the `test >> java >> runner >> runner` class and run the main method for the run the test. 





