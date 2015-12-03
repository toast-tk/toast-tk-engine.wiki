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
