#### New tuning methods
* `AllureLifecycle.Instance.SetGlobalActionInException (Action action)`
* `AllureLifecycle.Instance.SetCurrentTestActionInException (Action action)`<br/>

You can specify which actions you need to additionally perform if an error occurred in the `RunStep` method or in the checks in the `Verify` class.<br/>

For example, you can add a screenshot to attach to the report:
```
AllureLifecycle.Instance.SetCurrentTestActionInException(() =>
    {
        DriverManager.MakeScreenshotAtStep ();
    });
```