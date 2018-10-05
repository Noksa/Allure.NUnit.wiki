#### Displaying steps parameters in report

You can add parameters to a specific step using the [`RunStep`](https://github.com/Noksa/Allure.NUnit/wiki/AllureLifecycle.Instance.RunStep-method) method and some methods from [`Verify`](https://github.com/Noksa/Allure.NUnit/wiki/AllureLifecycle.Instance.Verify-class) class.

Examples:
<br/><br/>
`RunStep`:<br/>
```
[TestCase("login1", "password1", TestName = "Params test")]
public void ParamsTest(string login, string password)
    {
        AllureLifecycle.Instance.RunStep("This is sample test with parameters", () => { }, login, password);
    }
```