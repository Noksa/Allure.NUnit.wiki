#### New `AllureLifecycle.Instance.RunStep` method for easy recording of steps.<br/> 
Same as [`Verify`](https://github.com/Noksa/Allure.NUnit/wiki/AllureLifecycle.Instance.Verify-class), but stops the test if an error occurred in the step.<br/><br/>
You can also use method `AllureLifecycle.Instance.RunStep` and `AllureLifecycle.Instance.Verify` methods inside each other as many times as you like.<br/><br/>
To perform additional actions in case of an error, such as taking a screenshot, you need to configure these actions using the [tuning methods](https://github.com/Noksa/Allure.NUnit/wiki/Tuning-methods).

Example, test stopped after fail:<br/><br/>
![alt text](https://github.com/Noksa/Allure.NUnit/blob/master/TestsSamples/ScreenshotsReadme/RunStepExample.PNG)
<br/><br/>