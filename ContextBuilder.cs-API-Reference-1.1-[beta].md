# ContextBuilder.cs API reference
#### namespace DIG.GBLXAPI.Builders
- [Public Functions:](#public-functions)
  - [static IParents Start()](#start)
  - [IOptional WithParents(List\<Activity\> parents)](#withparents)
  - [IOptional WithGroupings(List\<Activity\> groupings)](#withgroupings)
  - [IOptional WithCategories(List<Activity> categories)](#withcategories)
  - [IOptional WithExtensions(TinCan.Extensions extensions)](#withextensions)
  - [Context Build()](#build)

## Public Functions
### Start
  #### static IParents Start()
  Entry point for building a Context object.
### WithParents
  #### IOptional WithParents(List\<Activity\> parents)
  Adds a list of parent activities to the Context.
### WithGroupings
  #### IOptional WithGroupings(List\<Activity\> groupings)
  Adds a list of grouping activities to the Context.
### WithCategories
  #### IOptional WithCategories(List\<Activity\> categories)
  Adds a list of category activities to the Context.
### WithExtensions
  #### IOptional WithExtensions(TinCan.Extensions extensions)
  Adds extensions to the Context.
### WithResponses
  #### IOptional WithResponses(List\<string\> responses)
  Adds a list of correct response patterns to the Activity's definition.
### WithExtensions
  #### IOptional WithExtensions(TinCan.Extensions extensions)
  Adds Extensions to the Activity's definition.
### Build
  #### Context Build()
  Creates and returns a new Context object.