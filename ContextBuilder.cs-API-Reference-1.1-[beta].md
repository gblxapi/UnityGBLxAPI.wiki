# ContextBuilder.cs API reference
#### namespace DIG.GBLXAPI.Builders
- [Public Functions:](#public-functions)
  - [static ContextBuilder Start()](#start)
  - [ContextBuilder WithParents(List\<Activity\> parents)](#withparents)
  - [ContextBuilder WithGroupings(List\<Activity\> groupings)](#withgroupings)
  - [ContextBuilder WithCategories(List<Activity> categories)](#withcategories)
  - [ContextBuilder WithExtensions(TinCan.Extensions extensions)](#withextensions)
  - [Context Build()](#build)

## Public Functions
### Start
  #### static ContextBuilder Start()
  Entry point for building a Context object.
### WithParents
  #### ContextBuilder WithParents(List\<Activity\> parents)
  Adds a list of parent activities to the Context.
### WithGroupings
  #### ContextBuilder WithGroupings(List\<Activity\> groupings)
  Adds a list of grouping activities to the Context.
### WithCategories
  #### ContextBuilder WithCategories(List\<Activity\> categories)
  Adds a list of category activities to the Context.
### WithExtensions
  #### ContextBuilder WithExtensions(TinCan.Extensions extensions)
  Adds extensions to the Context.
### WithResponses
  #### ContextBuilder WithResponses(List\<string\> responses)
  Adds a list of correct response patterns to the Activity's definition.
### WithExtensions
  #### ContextBuilder WithExtensions(TinCan.Extensions extensions)
  Adds Extensions to the Activity's definition.
### Build
  #### Context Build()
  Creates and returns a new Context object.