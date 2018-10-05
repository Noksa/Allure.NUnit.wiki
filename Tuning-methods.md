#### New tuning methods
* `AllureLifecycle.Instance.SetGlobalActionInException (Action action)`
* `AllureLifecycle.Instance.SetCurrentTestActionInException (Action action)`<br/>

You can specify which actions you need to additionally perform if an error occurred in the [`RunStep`](https://github.com/Noksa/Allure.NUnit/wiki/AllureLifecycle.Instance.RunStep-method) method or in the checks in the [`Verify`](https://github.com/Noksa/Allure.NUnit/wiki/AllureLifecycle.Instance.Verify-class) class.<br/>

`AllureLifecycle.Instance.SetGlobalActionInException (Action action)` is set once globally for all tests within test fixture.<br/>
Be careful, if static fields without threadstatic will be used in this method, there may be unexpected behavior with parallel launches.<br/>In this method, it is recommended to use properties that each time receive a value when referring to them.<br/><br/>
`AllureLifecycle.Instance.SetCurrentTestActionInException (Action action)` need to be set for each test.<br/>After passing the test, this action will be deleted.<br/><br/>
You can add as many additional actions as you like by simply calling these methods again.

For example, you can add a screenshot to attach to the report:
```
[Setup]
public void TestSetup()
{
    AllureLifecycle.Instance.SetCurrentTestActionInException(() =>
        {
            DriverManager.MakeScreenshotAtStep ();
        });
}
```
Or, for example, you want to add two current test actions, but adding them will be posted in different methods:
```
[Setup]
public void TestSetup()
{
    AddActionWithStepName("Warning1");
    AddActionWithStepName("Warning2");
}

private void AddActionWithStepName(string stepName)
{
    AllureLifecycle.Instance.SetCurrentTestActionInException(() =>
        {
            AllureLifecycle.Instance.Verify.Warn(stepname);
        });
}
```
Both actions will be executed if there is an error occured.
Accordingly, you can add as many actions as you like from different methods or in same.<br/><br/>
Example of Global action:
```
[OneTimeSetUp]
public void GlobalFixtureSetup()
{
    AllureLifecycle.Instance.SetGlobalActionInException(() =>
        {
            AllureLifecycle.Instance.RunStep("This is just example global step in ex", () => {});
        });
}
```
