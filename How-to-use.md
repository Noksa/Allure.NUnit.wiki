#### How to use
Just inherit your base class or test class from `[AllureReport]`<br/>
Everything else is optional and is not required to enable reporting.

To create steps use [`Verify`](https://github.com/Noksa/Allure.NUnit/wiki/AllureLifecycle.Instance.Verify-class) class or [`RunStep`](https://github.com/Noksa/Allure.NUnit/wiki/AllureLifecycle.instance.RunStep-method) method.
<br/>
***
Until 2.6 version do not forget to copy `allureConfig.json` into test output folder.<br/>
Since 2.6, then you can use your custom path to config file. See [here](https://github.com/Noksa/Allure.NUnit/wiki/Ability-to-store-the-configuration-file-in-the-specified-directory).
***
More info [here](https://github.com/Noksa/Allure.NUnit/wiki).