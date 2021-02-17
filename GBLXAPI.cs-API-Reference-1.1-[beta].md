# GBLxAPI.cs API reference
- [Public Functions:](#public-functions)
  - [void Init(GblConfig config, int queueDepth = 1000)](#static-void-init(gblconfig-config-int-queuedepth-1000))
  - [void EnqueueStatement(Statement statement, Action<bool, string> sendCallback = null)](#enqueuestatement)

## Public Variables
### static bool debugMode

## Public Properties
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

## Public Functions
### static void Init(GblConfig config, int queueDepth = 1000)
  Initializes the GBLXAPI object, configuring it to push to the correct Learning Record Store.

### static void EnqueueStatement(Statement statement, Action<bool, string> sendCallback = null)
  Sends a statement to the LRS queue.



	



