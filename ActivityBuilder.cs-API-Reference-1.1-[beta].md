# ActivityBuilder.cs API reference
#### namespace DIG.GBLXAPI.Builders
- [Public Functions:](#public-functions)
  - [static IUri Start(JObject standardsObject)](#start)
  - [IOptional WithID(string uriString)](#withid)
  - [IOptional WithID(Uri uri)](#withid)
  - [IOptional WithType(string type)](#withtype)
  - [IOptional WithValue(string value)](#withvalue)
  - [IOptional WithDefinition(ActivityDefinition definition)](#withdefinition)
  - [IOptional WithChoiceInteraction(List\<InteractionComponent\> choices)](#withchoiceinteraction)
  - [IOptional WithLikertInteraction(List\<InteractionComponent\> scale)](#withlikertinteraction)
  - [IOptional WithMatchingInteraction(List\<InteractionComponent\> sources, List\<InteractionComponent\> targets)](#withmatchinginteraction)
  - [IOptional WithPerformanceInteraction(List\<InteractionComponent\> steps)](#withperformanceinteraction)
  - [IOptional WithSequencingInteraction(List\<InteractionComponent\> sequence)](#withsequencinginteraction)
  - [IOptional WithResponses(List\<string\> responses)](#withresponses)
  - [IOptional WithExtensions(TinCan.Extensions extensions)](#withextensions)
  - [Activity Build()](#build)

## Public Functions
### Start
  #### static IUri Start(JObject standardsObject)
  Entry point for building an Activity object.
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