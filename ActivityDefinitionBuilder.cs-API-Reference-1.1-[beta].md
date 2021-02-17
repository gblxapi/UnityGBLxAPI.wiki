# ActivityDefinitionBuilder.cs API reference
#### namespace DIG.GBLXAPI.Builders
- [Public Functions:](#public-functions)
  - [static IType Start(JObject standardsObject)](#start)
  - [IOptional WithType(string type)](#withtype)
  - [IOptional WithName(string name, string language = "en-US")](#withname)
  - [IOptional WithDescription(string description, string language = "en-US")](#withdescription)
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
  #### static IType Start(JObject standardsObject)
  Entry point for building an ActivityDefinition object.
### WithType
  #### IName WithType(string type)
  Adds a type to the ActivityDefinition. Type is pulled from the standards using _type_ as a key.
### WithName
  #### IOptional WithName(string name, string language = "en-US")
  Adds a name in specified language to the ActivityDefinition's name language map.
### WithDescription
  #### IOptional WithDescription(string description, string language = "en-US")
  Adds a description in specified language to the ActivityDefinition's description language map.
### WithChoiceInteraction
  #### IOptional WithChoiceInteraction(List\<InteractionComponent\> choices)
  Adds an interaction to the ActivityDefinition where `interactionType = "choice"`.
### WithLikertInteraction
  #### IOptional WithLikertInteraction(List\<InteractionComponent\> scale)
  Adds an interaction to the ActivityDefinition where `interactionType = "likert"`.
### WithMatchingInteraction
  #### IOptional WithMatchingInteraction(List\<InteractionComponent\> sources, List\<InteractionComponent\> targets)
  Adds an interaction to the ActivityDefinition where `interactionType = "matching"`.
### WithPerformanceInteraction
  #### IOptional WithPerformanceInteraction(List\<InteractionComponent\> steps)
  Adds an interaction to the ActivityDefinition where `interactionType = "performance"`.
### WithSequencingInteraction
  #### IOptional WithSequencingInteraction(List\<InteractionComponent\> sequence)
  Adds an interaction to the ActivityDefinition where `interactionType = "sequencing"`.
### WithResponses
  #### IOptional WithResponses(List\<string\> responses)
  Adds a list of correct response patterns to the ActivityDefinition.
### WithExtensions
  #### IOptional WithExtensions(TinCan.Extensions extensions)
  Adds Extensions to the ActivityDefinition.
### Build
  #### ActivityDefinition Build()
  Creates and returns a new ActivityDefinition object.