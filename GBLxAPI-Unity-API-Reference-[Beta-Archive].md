# GBLxAPI.cs API reference

- [GBLxAPI.cs API reference](#gblxapics-api-reference)
  - [Public Functions:](#public-functions)
    - [IsActive](#isactive)
    - [init](#init)
    - [ResetDurationSlots](#resetdurationslots)
    - [ResetDurationSlot](#resetdurationslot)
    - [GetDurationSlot](#getdurationslot)
    - [QueueStatement](#queuestatement)
    - [Update](#update)
    - [GenerateActorUUID](#generateactoruuid)
    - [CreateActorStatement](#createactorstatement)
    - [CreateVerbStatement](#createverbstatement)
    - [CreateContextActivityStatement](#createcontextactivitystatement)
    - [CreateContextExtensionStatement](#createcontextextensionstatement)
    - [PackExtension](#packextension)
    - [GetVocabURI](#getvocaburi)
    - [CreateObjectActivityStatement](#createobjectactivitystatement)
    - [CreateActivityDefinitionStatement](#createactivitydefinitionstatement)
    - [CreateResultStatement](#createresultstatement)
    - [CreateObjectStatement](#createobjectstatement)
    - [CreateChoiceStatement](#createchoicestatement)

## Public Functions:

### IsActive

- Parameters:
    None

- Description:
  Returns whether or not the GameObject associated with this instance of GBLXAPI exists

### init

- Parameters:
  - (string) lrsURL : the URL of the Learning Record Store the data should be sent to
  - (string) lrsUser : the username that will be used to log into the LRS
  - (string) lrsPassword : the password that will be used to long into the LRS
  - (string) standardsConfigDefault : Default standards JSON file (defined by API)
  - (string) standardsconfigUser : Overrides for default standards JSON (defined by user)
  - (int) queueDepth : the size of the ringbuffer queue that is created to manage the sequential sending of statements (default 1000)

- Description:
  Initializes the GBLXAPI object, configuring it to push to the correct Learning Record Store

### ResetDurationSlots

- Parameters:
  None

- Description:
  Clears all of the previously set duration slots.

### ResetDurationSlot

- Parameters:
  - (int) slotNumber : the number slot that you want to reset.

- Description:
  Sets the value of the given slot to the current time.

### GetDurationSlot

- Parameters:
  - (int) slotNumber : the number of the slot that you want to query

- Description:
  Returns the difference between the current time and the queried slot's time, or -1.0 if the function fails.

### QueueStatement

- Parameters:
  - (Agent) statementActor : the person/agent doing the statement action ("I" in "I did this")
  - (Verb) statementVerb : the type of action committed ("did" in "I did this")
  - (Activity) statementObject : the activity being affected by the statement ("this" in "I did this")
  - (Result) statementResult : information regarding the outcome of the statement (optional)
  - (Context) statementContext : parent/related activities to the statement (optional)
  - (StatementCallbackHandler) sendCallback : Callback error handler (optional)

- Description:
  Creates and enqueues a QueuedStatement object with the passed-in arguments to be sent to the LRS. If any information is invalid or the queue is full, this function will fail and push a warning or error.

### Update

- Parameters:
  None

- Description:
 Checks if the API is ready to send info to the LRS. If it is, and there are packets in the queue, stops all coroutines and starts a SendStatementCoroutine.

### GenerateActorUUID

- Parameters:
  - (string) name : A string that uniquely identifies the Actor. Could use email, ID number, etc.

- Description:
  Hashes the passed-in string and creates a hex string to represent the actor with a UUID.

### CreateActorStatement

- Parameters:
  - (string ) UUID : The Actor's generated UUID
  - (string) homepage : the URI associated with the Actor. (e.g. company/school homepage)
  - (string) name : A display name for the Actor (optional). 

- Description:
  Serializes the Actor with UUID and Homepage fields for JSON reporting. Can optionally include a display name for ease-of-us with data visualization.

### CreateVerbStatement

- Parameters:
  - (string) statementVerb : the standardized verb name to describe the statement

- Description:
  Serializes the Verb with Name and URI fields for JSON reporting.

### CreateContextActivityStatement

- Parameters:
  - (List\<Activity>) parentList : a one-item list of the activity that is in direct relation to the activity which is the Object of the Statement.
  - (List\<Activity>) groupingList : a list of activities that relate to the activity which is the Object of the Statement.
  - (List\<Activity>) categoryList : a list of 'tags' that describe the activity. In GBLxAPI, this is used to report an activity's Subject Area.

- Description:
  Creates a context JSON document holding subject area information and related activities to the Object of a Statement.

### CreateContextExtensionStatement

- Parameters:
  - (string) extensionType : The type of extension. This must be one of ["grade", "domain", "subdomain", "topic", "focus", "skill", "action", "cc-ela", "cc-math", "ngss", "c3 framework"] and is NOT case-sensitive.
  - (string) extensionName : The name of the extension. This must be an object within the generated _GBLxAPI_Vocab_Default.json_ or _GBLxAPI_Vocab_User.json_ files.
  
- Description:
  Creates a JToken grouping different Context Extensions of the same type into one object.

### PackExtension

- Parameters:
  - (string) extensionType : The type of extension. This must be one of ["grade", "domain", "subdomain", "topic", "focus", "skill", "action", "cc-ela", "cc-math", "ngss", "c3 framework"] and is NOT case-sensitive.
  - (List\<JToken>) trackedStandards : The list of extensions under the defined extensionType to be used.
  - (TinCan.Extensions) target : The object to place the extensions within. This should be an empty Tincan.Extensions object instantiated in the same function.
  
- Description:
  Packs the _trackedStandards_ list into _target_, to be used in a _CreateContextActivityStatement()_ call.

### GetVocabURI

- Parameters:
  - (string) type: The type of vocab term. This must be one of ["verb", "activity", "extension", "grade", "domain", "subdomain", "topic", "focus", "skill", "action", "cc-ela", "cc-math", "ngss", "c3 framework"] and is NOT case-sensitive.
  - (string) name: The name of the vocab term.

- Description:
  Gets the URI associated with the vocabulary term specified in _name_.

### CreateObjectActivityStatement

- Parameters:
  - (string) activityURI : the URI associated with the activity interacted with
  - (string) activityType : the standardized type assigned to the activity (optional)
  - (string) activityName : the actual name of the activity interacted with (optional)

- Description:
  Creates a JSON document describing the activity by its URI, optionally embedding a definition document using CreateActivityDefinitionStatement

### CreateActivityDefinitionStatement

- Parameters:
  - (string) activityType : the standardized type assigned to the activity
  - (string) activityName : the actual name of the activity interacted with

- Description:
  Serializes the definition value for an activity for JSON reporting.

### CreateResultStatement

- Parameters:
  - (bool) completed : whether or not the activity was completed
  - (bool) success : whether or not the activity succeeded
  - (float) duration : time taken to complete the activity
  - response : TODO (optional)
  - (Nullable\<int>) score : the score the player finished with (optional)
  - (TinCan.Extensions) extensions : any applicable extensions with extra info about the result (optional)

- Description:
  Serializes the Result of a Statement for JSON reporting.

### CreateObjectStatement

- Parameters:
  - (string) objectId : the URI of the object
  - (string) objectType : the type of object (most often an activity - for example: "question", "level", "quiz")
  - (string) objectName : the name of the object
  - (string) objectDescription : a description/text about the object
  - (string) interactionType : the type of activity (choice, likert, matching, performance, sequencing)
  - (List\<String>) objectResponses : a list of possible correct responses to the object, if it is a question (optional)
  - (List\<InteractionComponent>) objectResponseOptions :	a list of all responses to the object, if it is a question (optional)
  - (List\<InteractionComponent>) objectResponseTargets :	a list of possible targets to be matched to (optional)
  - (Tincan.Extensions) extensions : any applicable extensions

- Description:
  Creates a JSON Document describing a question activity of many possible types, including its description, possible choices, and correct responses.

### CreateChoiceStatement

- Parameters:
  - (string) choiceID : the number ID of the choice
  - (string) choiceDescription : a description of the choice

- Description:
  Creates a JSON document describing the choice.



	



