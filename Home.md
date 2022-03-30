### Welcome to the Appium-BDD-mobile wiki!

#### Structure of the framework
- images

    Contains screenshots or other files used by wiki
- feature

  Contains feature files, steps implementaion files and environment file.
  - steps
    - steps.py
      
      Contains all Given, When, Then, step implementation functions.
  - environment.py

    Includes BDD Hooks functions(before_all, after_all, before_scenario, after_scenario, before_step, after_step, before_tag, after_tag) definition. 

  - search.feature

    Feature file. BDD cucumber test scenarios files. 
- pages
  - Android

    - reddit_home_page.py

      Each file stands for one specific page on Android App. Element(Object) ID, operation on page are defined in this file.

  - iOS
 
     - reddit_home_page.py (TBD)

       The specific page on iOS App. Element(Object) ID, operation on the page are defined in this file.
- utils

  Utility tool folder. It contains some non-page related operation for example: send out reports as email, initialize web driver, base page.

- reports

  This folder will be generated after "run.sh" script. It will contain screenshot and test report .json format files.
#### How to run
1. Setup the running ENV
2. Open a terminal and run _"./run.sh"_

Then the test report is open automatically.

Below are example of the test report.
![Report-dashboard](https://github.com/olololoe110399/Appium-BDD-mobile/blob/main/images/dashboard1.png)

![Report-dashboard](https://github.com/olololoe110399/Appium-BDD-mobile/blob/main/images/dashboard2.png)
