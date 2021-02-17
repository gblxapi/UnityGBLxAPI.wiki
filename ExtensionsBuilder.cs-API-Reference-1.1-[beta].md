# ExtensionsBuilder.cs API reference
#### namespace DIG.GBLXAPI.Builders
- [Public Functions:](#public-functions)
  - [static ExtensionsBuilder Start(JObject standardsObject)](#start)
  - [ExtensionBuilder WithStandard(string standardType, string standardName, string extensionType = null)](#withstandard)
  - [Extensions Build()](#build)

## Public Functions
### Start
  #### static ExtensionsBuilder Start(JObject standardsObject)
  Entry point for building an Extension object.
### WithStandard
  #### public ExtensionsBuilder WithStandard(string standardType, string standardName, string extensionType = null)
  Adds a standard to the Extension. Standards are read from the JSON, and mapped based on _standardType_ or _extensionType_, if specified.
### Build
  #### Extensions Build()
  Creates and returns a new Extensions object.