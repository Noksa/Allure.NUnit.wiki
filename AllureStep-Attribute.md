#### [AllureStep] Attribute - forget about wrapping test methods with RunStep

_Available since 3.0 version_.
***

##### IMPORTANT
1. At the moment this attribute does not work in assemblies with TargetFramework netstandard or netcoreapp.

Steps discovering will be performed in all assemblies (exclude some commons assemblies) in the output directory.

2. If you use your own package (for example, core of all tests projects) and in tests projects only references your own package, then you don't directly install the package with the allure in the test project.
For this reason you need to change the import of the allure package in the your own package after installing as follows:
```
<PackageReference Include="Noksa.NUnit.Allure" Version="...some version here...">
    <PrivateAssets>contentfiles;analyzers</PrivateAssets>
</PackageReference>
```
So, if you install this package directly in test project, you dont need to do it.

##### HOW TO USE
***

Just apply the attribute to any method, that should be a report step.
If you want the parameter values of the method to be used in the text of the step, use the parameter names.

`&parameter&` - parameter name as in the method.

Example:
```
[AllureStep("Try login to office with bad credentials (&login&, &password&)")]
public LoginPage TryLogin(string login, string password)
{
    // some code here        
}
```

In the report:

![](https://snag.gy/pKaMW7.jpg)

All other actions in the step (for example, errors, etc.) remain the same, since you configured it using the [tuning methods](https://github.com/Noksa/Allure.NUnit/wiki/Tuning-methods).