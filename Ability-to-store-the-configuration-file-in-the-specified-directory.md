#### Ability to store the configuration file in the specified directory

_Available from version 2.6._

If for some reason you cannot store the [configuration file](https://github.com/Noksa/Allure.NUnit/wiki/AllureConfig-description) in the project's build directory, you can specify where to find it.

To do this, in your startup project (usually a project with tests), add to any class a static field or static property or constant, with the name as shown below:<br/>
`private static string AllureConfigDir = @"C:\SomeFolderWithConfig\";`<br/>
or<br/>
`protected static string AllureConfigDir { get; } = @"C:\SomeFolderWithConfig\";`<br/>
or<br/>
`public const string AllureConfigDir = @"C:\SomeFolderWithConfig\";`<br/>

Where value is the path to the folder where [allureConfig.json](https://github.com/Noksa/Allure.NUnit/wiki/AllureConfig-description) is stored.<br/>
If there is a member with the name `AllureConfigDir`, the config path will be its value.<br/><br/>
Also, you can use any modifier from the presented.