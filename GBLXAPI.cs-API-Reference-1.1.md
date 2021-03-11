# GBLxAPI.cs API reference
#### namespace DIG.GBLXAPI
- [Public Functions:](#public-functions)
  - [void Init(GblConfig config, int queueDepth = 1000)](#init)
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
### Init
  #### static void Init(GblConfig config, int queueDepth = 1000)
  Initializes the GBLXAPI object, configuring it to push to the correct Learning Record Store.

### EnqueueStatement
  #### static void EnqueueStatement(Statement statement, Action<bool, string> sendCallback = null)
  Sends a statement to the LRS queue.



	



