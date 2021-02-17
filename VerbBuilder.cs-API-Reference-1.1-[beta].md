# VerbBuilder.cs API reference
#### namespace DIG.GBLXAPI.Builders
- [Public Functions:](#public-functions)
  - [static IAction Start(JObject standardsObject)](#start)
  - [IOptional WithAction(string action)](#withaction)
  - [Verb Build()](#build)

## Public Functions
### Start
  #### static IAction Start(JObject standardsObject)
  Entry point for building a Verb object.
### WithAction
  #### IOptional WithAction(string action)
  Adds the displayed action to the verb. Action is taken from the standards JSON, using _action_ as the lookup value.
### Build
  #### Verb Build()
  Creates and returns a new Verb object.