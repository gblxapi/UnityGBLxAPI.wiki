# ResultBuilder.cs API reference
#### namespace DIG.GBLXAPI.Builders
- [Public Functions:](#public-functions)
  - [static ResultBuilder Start()](#start)
  - [ResultBuilder WithCompletion(bool completed)](#withcompletion)
  - [ResultBuilder Complete()](#withcompletion)
  - [ResultBuilder Incomplete()](#withcompletion)
  - [ResultBuilder WithSuccess(bool successful)](#withsuccess)
  - [ResultBuilder Successful()](#withsuccess)
  - [ResultBuilder Failed()](#withsuccess)
  - [ResultBuilder WithDuration(float duration)](#withduration)
  - [ResultBuilder WithResponse(string response)](#withresponse)
  - [ResultBuilder WithScore(int? score)](#withscore)
  - [ResultBuilder WithExtensions(TinCan.Extensions extensions)](#withextensions)
  - [Result Build()](#build)

## Public Functions
### Start
  #### static ResultBuilder Start()
  Entry point for building a Result object.
### WithCompletion
  #### ResultBuilder WithCompletion(bool completed)
  Sets the Result as completed or not
  #### ResultBuilder Complete()
  Sets the Result's completion to true. Equivalent to `WithCompletion(true)`.
  #### ResultBuilder Incomplete()
  Sets the Result's completion to false. Equivalent to `WithCompletion(false)`.
### WithSuccess
  #### ResultBuilder WithSuccess(bool successful)
  Sets the Result as successful or not.
  #### ResultBuilder Successful()
  Sets the Result's success to true. Equivalent to `WithSuccess(true)`.
  #### ResultBuilder Failed()
  Sets the Result's success to false. Equivalent to `WithSuccess(false)`.
### WithDuration
  #### ResultBuilder WithDuration(float duration)
  Sets the duration of the Result. Duration is in seconds.
### WithResponse
  #### ResultBuilder WithResponse(string response)
  Adds a response to the Result.
### WithScore
  #### ResultBuilder WithScore(int? score)
  Adds a score to the Result.
### WithExtensions
  #### ResultBuilder WithExtensions(TinCan.Extensions extensions)
  Adds Extensions to the Result.
### Build
  #### Result Build()
  Creates and returns a new Result object.