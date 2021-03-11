# AgentBuilder.cs API reference
#### namespace DIG.GBLXAPI.Builders
- [Public Functions:](#public-functions)
  - [static IInverseIdentifier Start()](#start)
  - [IOptional WithAccount(TinCan.AgentAccount account)](#withaccount)
  - [IOptional WithAccount(string name, Uri homePage)](#withaccount)
  - [IOptional WithAccount(string name, string homePage)](#withaccount)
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
### WithAccount
  #### IOptional WithAccount(TinCan.AgentAccount account)
  #### IOptional WithAccount(string name, Uri homePage)
  #### IOptional WithAccount(string name, string homePage)
  Adds an account identifier to the agent
### WithMbox
  #### IOptional WithMbox(string mboxIRI)
  Adds an email identifier to the Agent
### WithName
  #### IOptional WithName(string name)
  Adds a name to the Agent.
### Build
  #### Agent Build()
  Creates and returns a new Agent object.