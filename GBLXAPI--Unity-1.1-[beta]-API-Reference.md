# GBLxAPI.cs API reference

- [GBLxAPI.cs API reference](#gblxapics-api-reference)
  - [Public Functions:](#public-functions)
    - [void Init(GblConfig config, int queueDepth = 1000)](#static-void-init(gblconfig-config-int-queuedepth-1000))
    - [void EnqueueStatement(Statement statement, Action<bool, string> sendCallback = null)](#enqueuestatement)
    - [string GetVocabURI(string type, string name)](#getvocaburi)
    - [string GenerateActorUUID(string name)](#generateactoruuid)

## Public Variables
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
### static void Init(GblConfig config, int queueDepth = 1000)
  Initializes the GBLXAPI object, configuring it to push to the correct Learning Record Store.

### static void EnqueueStatement(Statement statement, Action<bool, string> sendCallback = null)
  Sends a statement to the LRS queue.

### static string GetVocabURI(string type, string name)
  Gets the URI associated with the vocabulary term specified in _name_.

### static string GenerateActorUUID(string name)
  Hashes the passed-in string and creates a hex string to represent the actor with a UUID.



	



