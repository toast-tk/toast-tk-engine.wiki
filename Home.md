Welcome to the toast-tk-engine wiki!

# Toast-tk engine documentation
Welcome to the Toast-tk Engine wiki! Here are some resources to help you get started.
README please read this first.
CONTRIBUTING in case you want to help us

# Use toast in your project
maven…

# Create a test suite
A test suite is a plain text file, describing one or more test campaigns.

# Create a test script
A script is a plain text file that represents a full or partial test case. It can contain setup blocks, variable declaration, scenario blocks, and comments.
## Comments
Everything that is not a block (setup or scenario), a variable declaration, or an include, will be considered as a comment. For the moment, comments are not visible in the test reports.
## Setup block - ui object repository
```
|| auto setup ||
| web page | GoogleSearchPage  |      
| name   | type  | locator | method | position |
| search | input | lst-ib  | ID     | 0        |
```

The title line must contain “auto setup”...

##Import a script
```
#include testFile.script
#include someOtherFolder/testFile2.script
```

To include another script, type #include followed by the relative path of the script. During the test execution, the 
`#include` line will be replaced by the imported file.

# How to create a scenario
```
|| scenario || web ||
|Open browser at *http://www.google.com*|
|Type *test* in *GoogleSearchPage.search*|
```

The title line must begin with a cell containing “scenario”, the second cell contains the scenario type (which defines the default adapter for the following test steps).
Each one of the lines following the title is a test step that will be executed by the engine.
See the actions part to know more about the sentences that can be used to write tests steps.

## Scenario types

Service scenarios can be used for backend testing, database checks, REST services testing…
Web scenarios can be used for web page testing

# Variables

Variables help reusing a scenario with different data sets from a scenario execution to another.

## Single line variable
```
// declare a variable named $testVar with value 30/11/2015
$testVar:=30/11/2015
```
## Multi-line variable
```
$var:="""
    select * from table
    where val = 0
"""
```

## Nested variables
```
$var:=value
// declare a variable named $testVar with a nested variable $var
$testVar:='this is a nested $var'
```

Output: 

```
'this is a nested value'
```

## From a file
The content of a file can be set in a variable using the following syntax:

```
$varName:=file('data/flux.xml')
```

## Use a variable in a scenario

```
// In a scenario of type swing, we will type 30/11/2015 in Dialog.someField

|| scenario || swing ||
|Type $testVar in *Dialog.someField*|
```

# Actions
## Declare a new action adapter

## Declare a new action

## Add a parameter to an action

## Existing actions

## Run a test suite
### Without history

### With execution history

## Run a test script

# Reports
## Test suite report

## Test script report