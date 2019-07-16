### SpecFlow configuration
***

#### IMPORTANT
If for any reason after installing the package with the adapter, the `specflow.json` file will not added automatically in the project, add it manually with the following content:
```
{
  "stepAssemblies": [
    {
      "assembly": "Allure.SpecFlowPlugin"
    }
  ]
}
```
Also, after adding the file manually, set `Copy to Output Directory` to `Copy if newer` for it.
***


#### About configuration
If you use [SpecFlow3 Allure Adaptor](https://www.nuget.org/packages/Noksa.NUnit.SpecFlow3/), you need to add a `specflow` block to the [config](https://github.com/Noksa/Allure.NUnit/wiki/AllureConfig-description) file.

SpecFlow section example:
```
 "specflow": {
    "stepArguments": {
      "convertToParameters": "true",
      "paramNameRegex": "^a.*",
      "paramValueRegex": "^v.*"
    },
    "grouping": {
      "suites": {
        "parentSuite": "^(ui|api)",
        "suite": "^(core|sales|aux)",
        "subSuite": "^(create|update|delete)"
      },
      "behaviors": {
        "epic": "^epic:?(.+)",
        "story": "^story:?(.+)"
      },
      "packages": {
        "package": "^package:?(.+)",
        "testClass": "^class:?(.+)",
        "testMethod": "^method:?(.+)"
      }
    },
    "labels": {
      "owner": "^owner:?(.+)",
      "severity": "^(normal|blocker|critical|minor|trivial)"
    },
    "links": {
      "link": "^link:(.+)",
      "issue": "^issue:(.+)",
      "tms": "^tms:(.+)"
    }
  }
```