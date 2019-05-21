#### Ability to store the configuration file in the specified directory

_Available from version 2.5.3._

If for some reason (for example, if you want to use one config for several projects) you cannot store the [configuration file](https://github.com/Noksa/Allure.NUnit/wiki/AllureConfig-description) in the project's build directory, you can specify where to find it.<br/><br/>
To do this, in your tests assembly, add to any class a static field or static property or constant, with the name as shown below:<br/><br/>
`private static string AllureConfigDir = @"C:\SomeFolderWithConfig\";`<br/>
or<br/>
`protected static string AllureConfigDir => //some code to return path here` (if path of directory with config is dynamic)<br/>
or<br/>
`public const string AllureConfigDir = @"C:\SomeFolderWithConfig\";`<br/><br/>

Where value is the path to the folder where [allureConfig.json](https://github.com/Noksa/Allure.NUnit/wiki/AllureConfig-description) is stored.<br/>
Therefore, if there is a member named `AllureConfigDir`, the config will be searched
in the directory he provided.<br/><br/>
Also, you can use any modifier from the presented.