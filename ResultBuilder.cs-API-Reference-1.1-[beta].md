# ResultBuilder.cs API reference
#### namespace DIG.GBLXAPI.Builders
- [Public Functions:](#public-functions)
  - [static ICompleted Start()](#start)
  - [ISuccessful WithCompletion(bool completed)](#withcompletion)
  - [ISuccessful Complete()](#withcompletion)
  - [ISuccessful Incomplete()](#withcompletion)
  - [IDuration WithSuccess(bool successful)](#withsuccess)
  - [IDuration Successful()](#withsuccess)
  - [IDuration Failed()](#withsuccess)
  - [IOptional WithDuration(float duration)](#withduration)
  - [IOptional WithResponse(string response)](#withresponse)
  - [IOptional WithScore(int? score)](#withscore)
  - [IOptional WithExtensions(TinCan.Extensions extensions)](#withextensions)
  - [Result Build()](#build)

## Public Functions
### Start
  #### static ICompleted Start()
  Entry point for building a Result object.
### WithCompletion
  #### ISuccessful WithCompletion(bool completed)
  Sets the Result as completed or not
  #### ISuccessful Complete()
  Sets the Result's completion to true. Equivalent to `WithCompletion(true)`.
  #### ISuccessful Incomplete()
  Sets the Result's completion to false. Equivalent to `WithCompletion(false)`.
### WithSuccess
  #### IDuration WithSuccess(bool successful)
  Sets the Result as successful or not.
  #### IDuration Successful()
  Sets the Result's success to true. Equivalent to `WithSuccess(true)`.
  #### ISuccessful Failed()
  Sets the Result's success to false. Equivalent to `WithSuccess(false)`.
### WithDuration
  #### IOptional WithDuration(float duration)
  Sets the duration of the Result. Duration is in seconds.
### WithResponse
  #### IOptional WithResponse(string response)
  Adds a responce to the Result.
### WithScore
  #### IOptional WithScore(int? score)
  Adds a score to the Result.
### WithExtensions
  #### IOptional WithExtensions(TinCan.Extensions extensions)
  Adds Extensions to the Result.
### Build
  #### Result Build()
  Creates and returns a new Result object.