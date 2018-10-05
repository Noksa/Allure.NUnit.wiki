#### New `AllureLifecycle.Instance.RunStep` method for easy recording of steps.<br/> 
Same as methods [Verify](https://github.com/Noksa/Allure.NUnit/wiki/AllureLifecycle.Instance.Verify-class), but stops the test if an error occurred in the step.<br/>
You can also use method `AllureLifecycle.Instance.RunStep` and `AllureLifecycle.Instance.Verify` methods inside each other as many times as you like.

Example, test stopped after fail:<br/><br/>
![alt text](https://github.com/Noksa/Allure.NUnit/blob/master/TestsSamples/ScreenshotsReadme/RunStepExample.PNG)
<br/><br/>