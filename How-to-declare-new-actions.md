# Actions

This section explains how to add custom adapters in order to create your own actions.

## Add an Action Adapter

An Action Adapter is a Java Class annotated with the `@ActionAdapter` annotation.  
An Action Adapter annotation is composed of the following parameters:
- **value**: the Action Adapter kind (service, swing and web)
- **name**: the Action Adapter name (used as a unique identifier)
- *description*: the Action Adapter description

An Action Adapter is composed of several Actions.

## Add an Action to an Action Adapater

An Action is Java method annotated with the `@Action` annotation.
An Action method has to be declared within an action adapter.
An Action annotation is composed of the following parameters:
- **id**: the Action id, to be used as a unique id within an Action Adapter.
- **action**: the "sentence template" against which a scenario step shall be matched.
- **description**: the Action description.
- *examples*: A list of examples the action's "sentence template" must be matched with.
- *display*: An optional parameter.  

## Add an Action Item to an Action

The "sentence template" can be enriched with parameters.  
Within the "sentence template", the parameters are called "Action Items".  

For the time being, the framework supports following action items:
```
| category | kind | description |
| value | string | A string value |
| value | xml | An XML value to serialize as a Java Bean |
| value | json | A JSON value to serialize as a Java Bean |
| component | web | A Web Repository Element to serialize as a WebAutoElement Bean  |
| component | swing| A SwingRepository Element to serialize as a SwingAutoElement Bean  |
```

The syntax used to include an action item in a "sentence template" is: {{name?|**category**|kind?}}  
The name and kind part are optionnal since {{value}} is considered by default as a 'string'.

Example of an action including two action items:
```
@Action(action="Verify that {{value:string}} is equal to {{value}}"
```
In this example, we are declaring an action with "Verify that.." as sentence template. The sentence contains 2 action items of kind "string". Hence the signature method would be:
```
@Action(action="Verify that {{value:string}} is equal to {{value}}", description="Match two string values")
**public TestResult verify(String value1, String value2)**
...
```

Here after an example of sentence that will be matched against this action method:  
`Verify that *cheese* is equal to *beacon*`
The verify method will be passed `value1 = "cheese"` and `value2 = "beacon"`.   
This method is expected to return a TestResult object containing the assertion result.