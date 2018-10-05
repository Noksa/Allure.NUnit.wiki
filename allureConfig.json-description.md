[source, json]
----
{
  "allure": {
    "directory": "allure-results",  <1>
    "allowEmptySuites": true, (2)
    "enableParameters": true, (3)
    "allowLocalHistoryTrend": false, (4)
  },

  "categories": [ (5)
    {
      "name": "Problems with locators",
      "messageRegex": ".*NoSuchElementException.*"
    },
    {
      "name": "Problems with DOM",
      "messageRegex": ".*StaleElementReferenceException.*"
    },
    {
      "name": "Problems with timeout",
      "messageRegex": ".*timed out.*",
      "traceRegex": ".*"
    },
    {
      "name": "Broken tests",
      "matchedStatuses": ["broken"]
    },
    {
      "name": "Ignored tests",
      "matchedStatuses": ["skipped"]
    },
    {
      "name": "Defected tests",
      "matchedStatuses": ["failed"]
    },
    {
      "name": "Passed tests",
      "matchedStatuses": ["passed"]
    }
  ],

  "environment": { (6)
    "runtime": [
      {
        "BrowserVersion": "IML.QA.Core.Core.ParametersCmd.BrowserVersion",
        "Browser": "IML.QA.Core.Core.ParametersCmd.BrowserType",
        "Stand": "IML.QA.Core.Core.ParametersCmd.Environment"
      }
    ]
  }
}
----