# ChoiceInteractionBuilder.cs API reference
#### namespace DIG.GBLXAPI.Builders
- [Public Functions:](#public-functions)
  - [static IID Start()](#start)
  - [IDescription WithID(string id)](#withid)
  - [IOptional WithDescription(string description, string language = "en-US")](#withdescription)
  - [InteractionComponent Build()](#build)

## Public Functions
### Start
  #### static IID Start()
  Entry point for building a choice InteractionComponent object.
### WithID
  #### IDescription WithID(string id)
  Adds an id to the InteractionComponent.
### WithDescription
  #### IOptional WithDescription(string description, string language = "en-US")
  Adds a description in the specified language it the InteractionComponent's description language map.
### Build
  #### InteractionComponent Build()
  Creates and returns a new InteractionComponent object.