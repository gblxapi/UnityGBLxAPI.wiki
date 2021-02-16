# GBLxAPI.cs API reference

- [GBLxAPI.cs API reference](#gblxapics-api-reference)
  - [Public Variables] (#public-variables)
    - [debugMode](#debugMode)
  - [Public Properties](#public-properties)
    - [LrsURL](#lrsurl)
    - [IsInit](#isinit)
    - [Configuration](#configuration)
    - [Timers](#timers)
    - [StandardsJson](#standardsjson)
    - [Agent](#agent)
    - [Verb](#verb)
    - [Activity](#activity)
    - [ActivityDefinition](#activitydefinition)
    - [Context](#context)
    - [Result](#result)
    - [Extensions](#extensions)
    - [ChoiceInteraction](#choiceinteraction)
    - [Statement](#statement)
  - [Public Functions:](#public-functions)
    - [void Init(GblConfig config, int queueDepth = 1000)](#init)
    - [void EnqueueStatement(Statement statement, Action<bool, string> sendCallback = null)](#enqueuestatement)
    - [string GetVocabURI(string type, string name)](#getvocaburi)
    - [string GenerateActorUUID(string name)](#generateactoruuid)

## Public Variables:
### static bool debugMode

## Public Properties:
### const string LrsURL
### static bool IsInit
### static GblConfig Configuration
### static DurationSlotTracker Timers
### static JObject StandardsJson

### static AgentBuilder.IUUID Agent
### static VerbBuilder.IStatement Verb
### static ActivityBuilder.IUri Activity
### static ActivityDefinitionBuilder.IType ActivityDefinition
### static ContextBuilder.IParents Context
### static ResultBuilder.ICompleted Result
### static ExtensionsBuilder Extensions
### static ChoiceInteractionBuilder.IID ChoiceInteraction
### static StatementBuilder.IAgent Statement

## Public Functions:
### void Init(GblConfig config, int queueDepth = 1000)
  Initializes the GBLXAPI object, configuring it to push to the correct Learning Record Store.

### void EnqueueStatement(Statement statement, Action<bool, string> sendCallback = null)
  Sends a created statement to the LRS queue.

### string GetVocabURI(string type, string name)
  Gets the URI associated with the vocabulary term specified in _name_.

### string GenerateActorUUID(string name)
  Hashes the passed-in string and creates a hex string to represent the actor with a UUID.



	



