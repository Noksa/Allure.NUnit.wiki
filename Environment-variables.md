#### Using `allureConfig.json`, you can add environment variables to the report.
You can add both constants and system/CI server variables in this way:
* Constants:<br/><br/> ![alt text](https://github.com/Noksa/Allure.NUnit/blob/master/TestsSamples/ScreenshotsReadme/ConstantsEnvExample.png)<br/>
* Runtime variables in `environment.runtime` block, syntax: `Namespace.ClassName.MemberName`:<br/></br> ![alt text](https://github.com/Noksa/Allure.NUnit/blob/master/TestsSamples/ScreenshotsReadme/RuntimeVariablesExample.png)<br/>
<br/>__Works with public/internal/private static fields, static properties and with constants.__<br/>
* System or CI server variables in `environment.runtime` block, syntax `System.Environment.NameOfVariable`:<br/><br/>
![alt text](https://github.com/Noksa/Allure.NUnit/blob/master/TestsSamples/ScreenshotsReadme/SystemVariablesExample.png)
<br/><br/>
Example of Environment widget in the report with variables:<br/></br>
![alt text](https://github.com/Noksa/Allure.NUnit/blob/master/TestsSamples/ScreenshotsReadme/EnvironmentWidgetExample.PNG)

