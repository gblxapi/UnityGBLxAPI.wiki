# AgentBuilder.cs API reference
#### namespace DIG.GBLXAPI.Builders
- [Public Functions:](#public-functions)
  - [static IUUID Start()](#start)
  - [IHomepage WithUUID(string uuid)](#withuuid)
  - [IOptional WithHomePage(string homepage)](#withhomepage)
  - [IOptional WithHomePage(Uri homepage)](#withhomepage)
  - [IOptional WithName(string name)](#withname)
  - [Agent Build()](#build)

## Public Functions
### Start
  #### static IUUID Start()
  Entry point for building an Agent object.
### WithID
  #### IOptional WithID(string uriString)
  Adds a URI id to the Activity
  #### IOptional WithID(Uri uri)
  Adds a URI id to the Activity.
### WithType
  #### IOptional WithType(string type)
  Adds a type to the activity's definition. Type is pulled from the standards using _type_ as a key.
### WithValue
  #### IOptional WithValue(string value)
  Appends _value_ to the name of the name of the definition, allowing for additional activity data to be sent.
### WithDefinition
  #### IOptional WithDefinition(ActivityDefinition definition)
  Adds an ActivityDefinition to the Activity
### WithChoiceInteraction
  #### IOptional WithChoiceInteraction(List\<InteractionComponent\> choices)
  Adds an interaction to the activity's definition where `interactionType = "choice"`.
### WithLikertInteraction
  #### IOptional WithLikertInteraction(List\<InteractionComponent\> scale)
  Adds an interaction to the activity's definition where `interactionType = "likert"`.
### WithMatchingInteraction
  #### IOptional WithMatchingInteraction(List\<InteractionComponent\> sources, List\<InteractionComponent\> targets)
  Adds an interaction to the activity's definition where `interactionType = "matching"`.
### WithPerformanceInteraction
  #### IOptional WithPerformanceInteraction(List\<InteractionComponent\> steps)
  Adds an interaction to the activity's definition where `interactionType = "performance"`.
### WithSequencingInteraction
  #### IOptional WithSequencingInteraction(List\<InteractionComponent\> sequence)
  Adds an interaction to the activity's definition where `interactionType = "sequencing"`.
### WithResponses
  #### IOptional WithResponses(List\<string\> responses)
  Adds a list of correct response patterns to the activity's definition.
### WithExtensions
  #### IOptional WithExtensions(TinCan.Extensions extensions)
  Adds Extensions to the activity's definition.
### Build
  #### Activity Build()
  Creates and returns a new Activity object.