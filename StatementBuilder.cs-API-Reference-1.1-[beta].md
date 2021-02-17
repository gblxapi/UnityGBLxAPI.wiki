# StatementBuilder.cs API reference
#### namespace DIG.GBLXAPI.Builders
- [Public Functions:](#public-functions)
  - [static IAgent Start()](#start)
  - [IVerb WithActor(Agent actor)](#withactor)
  - [IActivity WithVerb(Verb verb)](#withverb)
  - [IActivity WithVerb(string verb)](#withverb)
  - [IOptional WithTargetActivity(Activity activity)](#withtargetactivity)
  - [IOptional WithContext(Context context)](#withcontext)
  - [IOptional WithResult(Result result)](#withresult)
  - [Statement Build()](#build)
  - [void Enqueue(Action<bool, string> sendCallback = null)](#enqueue)

## Public Functions
### Start
  #### static IAgent Start()
  Entry point for building a Statement object.
### WithActor
  #### IVerb WithActor(Agent actor)
  Adds an Agent to the Statement.
### WithVerb
  #### IActivity WithVerb(Verb verb)
  Adds a Verb to the Statement.
  #### IActivity WithVerb(string verb)
  Adds a Verb to the Statement. Verb is created from the standards JSON with _verb_ as the lookup value.
### WithTargetActivity
  #### IOptional WithTargetActivity(Activity activity)
  Adds an Activity to the Statement.
### WithContext
  #### IOptional WithContext(Context context)
  Adds a Context to the Statement.
### WithResult
  #### IOptional WithResult(Result result)
  Adds a Result to the statement.
### Build
  #### Statement Build()
  Creates and returns a new Statement object.
### Enqueue
  #### Enqueue(Action<bool, string> sendCallback = null)
  Creates a new Statement object and immediately sends it to GBLXAPI to be transmitted to the LRS. Equivalent to `GBLXAPI.EnqueueStatement(statement, sendCallback)`.