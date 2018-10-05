### Hide or Remove test-cases parameters in the report</br>

***
#### Hide params
***
It is not always appropriate to show the value of all parameters in the report (for example, passwords).
<br/>So you can use the attribute `[AllureHideParam]` relative to the test method, which takes as input the parameter numbers separated by commas, which should be hidden.

Example:
```
[AllureHideParams(2)]
public void LoginToApp(string login, string password)
    {
        // some code here
    }
```

In this case, password parameter will be hidden in the report:<br/><br/>
![alt text](https://github.com/Noksa/Allure.NUnit/blob/master/TestsSamples/ScreenshotsReadme/HideParamExample.PNG)<br/><br/>
You can specify a comma which parameters should be hidden, starting from one.

Example:
```
[AllureHideParams(1, 2)]
public void LoginToApp(string login, string password)
    {
        Pages.GetPage<AuthorizationPage>().LoginToApp(login, password);
    }
```

In this case, login and password parameters will be hidden in the report:<br/><br/>
![alt text](https://github.com/Noksa/Allure.NUnit/blob/master/TestsSamples/ScreenshotsReadme/AllureHideParamExample2.PNG)

***
#### Remove params
***
If you want to delete parameter(s), use the attribute `[AllureRemoveParams]`, as well as `[AllureHideParam]`.

Example:
```
[AllureRemoveParams(2)]
public void LoginToApp(string login, string password)
    {
        Pages.GetPage<AuthorizationPage>().LoginToApp(login, password);
    }
```

In this case, the password parameter will not be displayed in the report.<br/>
![alt text](https://github.com/Noksa/Allure.NUnit/blob/master/TestsSamples/ScreenshotsReadme/AllureRemoveParamExample.PNG)

