#### New `AllureLifecycle.Instance.Verify` class to add steps without stopping the test, if an exception was thrown or the check failed.
In this case, the error information will be added as a substep in a running step with messages of all nested exceptions.<br/>
This class has same methods like `Assert` from NUnit.
<br/><br/>
To perform additional actions in case of an error, such as taking a screenshot, you need to configure these actions using the [tuning methods](https://github.com/Noksa/Allure.NUnit/wiki/Tuning-methods).<br/><br/>
Example, test not stopped at fail:<br/><br/>
![alt text](https://github.com/Noksa/Allure.NUnit/blob/master/TestsSamples/ScreenshotsReadme/VerifyStepExample.PNG)<br/>
<br/>

Multiple calls example, test collect all errors:<br/><br/>
![alt text](https://github.com/Noksa/Allure.NUnit/blob/master/TestsSamples/ScreenshotsReadme/MultiVerifyExample.PNG)
<br/><br/>