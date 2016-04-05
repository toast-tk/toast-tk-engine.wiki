# How to create a scenario

A scenario is defined by a default type and a set of steps (@Actions)

```
|| scenario || {{type}} ||
|{{action(1)}}|
|{{action(2)}}|
...
|{{action(n)}}|
```

The following example illustrates a scenario of type 'web' with 2 action steps.
```
|| scenario || web ||
|Open browser at *http://www.google.com*|
|Type *test* in *GoogleSearchPage.search*|
```

To process a given action step, i.e "Open browser at *http://www.google.com*", the engine will:  
1. Collect all Java classes annotated with @ActionAdapter of value 'ActionAdapterKind.web'  
2. Match "Open browser at *http://www.google.com*" against the "action" value of every single method annotated with @Action.  
3. Call the matching method passing in "http://www.google.com" as a parameter.

Each one of the lines following the title is a test step that will be executed by the engine.
See the actions part to know more about the sentences that can be used to write tests steps.

## Scenario types

Service scenarios can be used for backend testing, database checks, REST services testing…
Web scenarios can be used for web page testing

# Variables

Variables help reusing a scenario with different data sets from a scenario execution to another.

## Single line variable
To declare a variable named $testVar with value 30/11/2015
```
$testVar:=30/11/2015
```

## Multi-line variable

To declare a variable with a multi-line value:

```
$var:="""
    select * from table
    where val = 0
"""
```

## Nested variables

To declare a variable named $testVar with a nested variable $var

Input: 
```
$var:=value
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

## Use a variable in a scenario action
In a scenario of type swing, we will type 30/11/2015 in Dialog.someField

```
$testVar:=30/11/2015 
|| scenario || swing ||
|Type *$testVar* in *Dialog.someField*|
```