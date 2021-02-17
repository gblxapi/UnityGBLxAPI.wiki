# AgentBuilder.cs API reference
#### namespace DIG.GBLXAPI.Builders
- [Public Functions:](#public-functions)
  - [static IUUID Start()](#start)
  - [IHomePage WithUUID(string uuid)](#withuuid)
  - [IOptional WithHomePage(string homepage)](#withhomepage)
  - [IOptional WithHomePage(Uri homepage)](#withhomepage)
  - [IOptional WithName(string name)](#withname)
  - [Agent Build()](#build)

## Public Functions
### Start
  #### static IUUID Start()
  Entry point for building an Agent object.
### WithUUID
  #### IHomePage WithUUID(string uuid)
  Adds an account name to the Agent.
### WithHomePage
  #### IOptional WithHomePage(string homepage)
  Adds a uri homepage to the Agent's account.
#### IOptional WithHomePage(Uri homepage)
  Adds a uri homepage to the Agent's account.
### WithName
  #### IOptional WithName(string name)
  Adds a name to the Agent.
### Build
  #### Agent Build()
  Creates and returns a new Agent object.