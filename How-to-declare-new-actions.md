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

## Existing actions
