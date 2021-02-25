# AgentBuilder.cs API reference
#### namespace DIG.GBLXAPI.Builders
- [Public Functions:](#public-functions)
  - [static IInverseIdentifier Start()](#start)
  - [IOptional WithMbox(string mboxIRI)](#withmbox)
  - [IHomePage WithUUID(string uuid)](#withuuid)
  - [IOptional WithHomePage(string homepage)](#withhomepage)
  - [IOptional WithHomePage(Uri homepage)](#withhomepage)
  - [IOptional WithName(string name)](#withname)
  - [Agent Build()](#build)

## Public Functions
### Start
  #### static IInverseIdentifier Start()
  Entry point for building an Agent object.
### WithMbox
  #### IOptional WithMbox(string mboxIRI)
  Adds an email identifier to the Agent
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