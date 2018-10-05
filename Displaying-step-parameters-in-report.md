#### Displaying step parameters in report

You can add parameters to a specific step using the [`RunStep`](https://github.com/Noksa/Allure.NUnit/wiki/AllureLifecycle.Instance.RunStep-method) method and some methods from [`Verify`](https://github.com/Noksa/Allure.NUnit/wiki/AllureLifecycle.Instance.Verify-class) class.<br/>
Simply add the variables you want to display as step pameters as last arguments of the method.

Examples:
<br/><br/>
`RunStep`:<br/>
```
[TestCase("login1", "password1")]
public void LoginToApp(string login, string password)
    {
        AllureLifecycle.Instance.RunStep("This is parametrized step", () => 
      {
          // some code here
      }, login, password);
    }
```
`Verify`:<br/>
```
[TestCase("login1", "password1")]
public void LoginToApp(string login, string password)
    {
        AllureLifecycle.Instance.Verify.That("This is parametrized step", 5, Is.GreaterThan(2), login, password);
    }
```
<br/>
Result:<br/>

![alt text](https://github.com/Noksa/Allure.NUnit/blob/master/TestsSamples/ScreenshotsReadme/StepParamExample.PNG)