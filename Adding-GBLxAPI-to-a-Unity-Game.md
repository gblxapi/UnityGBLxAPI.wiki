Welcome! This document will help you start using GBLxAPI to track learning events in your Unity game.

## Table of Contents

- [Implementing GBLxAPI in a Unity Game](#implementing-gblxapi-in-a-unity-game)
    - [Setup](#setup)
    - [Implementation](#implementation)
    - [Writing a Statement in Unity](#writing-a-statement-in-unity)
        - [Tracking Time](#tracking-time)
            - [Resetting Duration Slots](#resetting-duration-slots)
            - [Fetching Duration Slots](#fetching-duration-slots)
        - [Using Context to Track Learning Standards](#using-context-to-track-learning-standards)
            - [Context Activities](#context-activities)
            - [Context Extensions](#context-extensions)
                - [Other Context Extensions](#other-context-extensions)
            - [Finalizing Context](#finalizing-context)
    - [More Statement Examples](#more-statement-examples)
        - [Reporting Results](#reporting-results)

## Setup

1. Download the GBLxAPI project from the provided link. If you do not have a link, fill out the [beta access form](https://gblxapi.org/unity-xAPI-beta) to receive one.
2. Copy the _Assets/Scripts/GBLXAPI_ folder from the cloned repository into the Assets folder of the project to which you're adding GBLxAPI. Within this folder, you will interact with the following files:
    - _GBLXAPI.cs_
    - _GBL_Interface.cs_
3. Copy the _Vocabulary_ folder from the cloned repository into the root folder of the project to which you're adding GBLxAPI. Within this folder, you will interact with the following files:
    - _GBLxAPI_Vocab_Default.xlsx_
    - _GBLxAPI_Vocab_User.xlsx_
    - _GBLxAPI_Json_Parser.py_
4. _GBLxAPI_Vocab_Default.xlsx_ contains the default verbs, activity types, and context extensions for GBLxAPI. To override one of these values, create an entry with the same 'Name' field in _GBLxAPI_Vocab_User.xlsx_. To add a new vocabulary term, create an entry with a unique 'Name' field in _GBLxAPI_Vocab_User.xlsx_.
     - (Note: DO NOT edit _GBLxAPI_Vocab_Default.xlsx_. This file may be changed in new versions, and any changes made to it will be lost!)
5. Once you have finished making any custom entries, run _GBL_Json_Parser.py_. This script will use the excel files to make two JSON files, _GBLxAPI_Vocab_Default.json_ and _GBLxAPI_Vocab_User.json_. Move these files to the _Assets/Resources/Data_ folder of your Unity project.
     - You will need to have the 'xlrd' and 'jsonmerge' python modules installed. These can easily be installed with pip on MacOS or another package manager on Windows. If you are having trouble installing the packages, consider using these resources to update your Python version ([MacOS](https://docs.python-guide.org/starting/install3/osx/)) ([Windows](https://docs.python-guide.org/starting/install3/win/)) ([Linux](https://docs.python-guide.org/starting/install3/linux/)).
     - (Note: You can make changes to _GBLxAPI_Vocab_User.xlsx_ at any time, just be sure to run the parser and move the files.)
6. Find _GBL_Interface.cs_. This is the script you will be interacting with the most while using GBLxAPI. At the top, there are static variables and functions that will be used throughout the GBLxAPI process.

    Make sure you assign the following 3 variables using the information from your chosen LRS. 
    If you are using Learning Locker, this information can be found in the Client card under the Settings/Clients tab. The endpoint is your _lrsURL_, key is your _lrsUser_, and secret is your _lrsPassword_.

    ```csharp
    public static string lrsURL = "[UNIQUE TO YOUR LRS]";
    public static string lrsUser = "[UNIQUE TO YOUR LRS]";
    public static string lrsPassword = "[UNIQUE TO YOUR LRS]";
    ```

    If you leave these variables unassigned, no data will be sent to your LRS.
  
## Implementation

1. Initialize GBLxAPI by making this call:

    ```csharp
    if (!GBLXAPI.Instance.IsInit()) {
    GBLXAPI.Instance.init(GBL_Interface.lrsURL, GBL_Interface.lrsUser, GBL_Interface.lrsPassword, GBL_Interface.standardsConfigDefault, GBL_Interface.standardsConfigUser);
    }
    ```

    The check for IsInit() will ensure that you do not initialize the singleton twice and accidentally destroy any enqueued statements.

    If you'd like to see GBLxAPI statements printed in the Unity console, also enable debug statements by making this call:
  
    ```csharp
    GBLXAPI.Instance.debugStatement = true;
    ```

2. Set up your user's UUID. This can be done by calling _GBLXAPI.Instance.GenerateActorUUID(string name)_ with a _name_ being a unique identifier for the user.
  
3. Navigate back to _GBL_Interface.cs_. This is where all of your custom statement code will go by default. Every time you want an event to trigger a statement, you should make a call to a method within this script. Feel free to make other scripts containing statement code, but try to separate GBLxAPI methods from your game methods for clarity. At first, you will only find example statement methods. Populate this script with [statement methods](#writing-a-statement-in-unity) for your game.

4. In any script that defines a GBLxAPI function, you will need the following _using_ statements:

    ```csharp
    using DIG.GBLXAPI;
    using TinCan;
    using Newtonsoft.Json.Linq;
    ```

    The included _GBL_Interface.cs_ has these already.

5. The GBLXAPI class is instantiated as a singleton. Because of this, when calling any methods from the _GBLXAPI.cs_ script, call the **_instance_** of the class rather than the class itself. For example:

    ```csharp
    GBLXAPI.Instance.SomeFunction();
    ```

## Writing a Statement in Unity

  If you haven't already, read [Statements 101](https://xapi.com/statements-101/) on xAPI's website. This will give you an understanding of what you need to make a statement in GBLxAPI. Here's a simple example that we'll walk through, highlighting the different parts:

  ```csharp
  public static void SendLevelStarted (int level)
  {
      string playerUUID = PlayerState.playerUUID;
      Agent statementActor = GBLXAPI.Instance.CreateActorStatement (playerUUID, GBL_Interface.companyURI);
      Verb statementVerb = GBLXAPI.Instance.CreateVerbStatement ("started");
      Activity statementObject = GBLXAPI.Instance.CreateObjectActivityStatement (GBL_Interface.gameURI + "/" + level, "level", GBL_Interface.gameName + " - Level " + level);
  
      Result statementResult = null;

      GBLXAPI.Instance.ResetDurationSlot ((int)GBL_Interface.durationSlots.Level);
      statementContext = CreateLevelContext();

      GBLXAPI.Instance.QueueStatement (statementActor, statementVerb, statementObject, statementResult, statementContext);
    }
  ```

1. All xAPI statements have an Actor, a Verb, and an Object. The first two lines of this method set the player as the Actor, serializing this information into JSON using _CreateActorStatement(string name, string homepage)_.

    ```csharp
    string playerUUID = PlayerState.playerUUID;
    Agent statementActor = GBLXAPI.Instance.CreateActorStatement (playerUUID, GBL_Interface.companyURI);
    ```

    This will create a Json object with the following template:

    ```json
    "actor": {
        "objectType": "Agent",
        "account": {
            "name": "f1cd58aa-ad22-49e5-8567-d59d97d3b209",
            "homePage": "http://dig-itgames.com/"
        }
    }
    ```

2. The next line creates the Verb, in this case "started". The method _CreateVerbStatement(string statementVerb)_ will use the JSON files you made during setup to serialize the verb with its corresponding URI.

    ```csharp
    Verb statementVerb = GBLXAPI.Instance.CreateVerbStatement ("started");
    ```

    which yields:

    ```json
    "verb": {
      "display": {
        "en-US": "started"
      },
      "id": "https://w3id.org/xapi/dod-isd/verbs/started"
    }
    ```

3. Then the Object is created using _CreateObjectActivityStatement(string activityURI, string activityType = null, string activityName = null)_.

    ```csharp
    Activity statementObject = GBLXAPI.Instance.CreateObjectActivityStatement (GBL_Interface.gameURI + "/" + level, "level", GBL_Interface.gameName + " - Level " + level);
    ```

    This results in the following Json object:

    ```json
    "object": {
        "definition": {
            "name": {
            "en-US": "Three Digits - Level 1"
            },
            "type": "https://w3id.org/xapi/seriousgames/activity-types/level"
        },
        "id": "http://dig-itgames.com/three-digits/level/1",
        "objectType": "Activity"
        }
    }
    ```

    Note that this object has 2 URIs. The URI for "type" is determined by the optional argument for _activityType_, and is serialized using the excel-generated json. 

    The URI for "id" is a custom URI that you will use to uniquely identify your Activity, and is passed as the _activityURI_ argument. _activityURI_ does NOT have to be in the GBLxAPI or xAPI catalogs.

4. Statements can also report a Result. Since this is the start of the level, there is no result - so the value can be set to null.

    ```csharp
    Result statementResult = null;
    ```

5. It is often useful to track the time a learner spends on an activity. GBLxAPI uses a system of slots holding timestamps to keep track of this time. I recommend keeping an enum of the duration slots you plan to use in _GBL_Interface.cs_. Whenever the player starts a game, level, question, or other time-sensitive activity, reset the duration slot using _resetDurationSlot(int slotNumber)_. [Read more about Tracking Time.](#tracking-time)

    ```csharp
    GBLXAPI.Instance.ResetDurationSlot ((int)GBL_Interface.durationSlots.Level);
    ```

6. All of the learning standards reporting happens within the statements Context, so there's a whole section for that too: [Creating Context](#creating-context)
  
7. Finally, concatenate the various parts of the statement and send it to to the learning record store assigned in _GBL_Interface.cs_ using _QueueStatement(Agent statementActor, Verb statementVerb, Activity statementObject, Result statementResult, Context statementContext, StatementCallbackHandler sendCallback = null)_. Queued statements will be sent asynchronously whenever the device is connected to the internet.

    ```csharp
    GBLXAPI.Instance.QueueStatement (statementActor, statementVerb, statementObject, statementResult, statementContext);
    ```

### Tracking Time

  It is often useful to track the time a learner spends on an Activity. GBLxAPI uses a system of slots holding timestamps to keep track of this time. Best practice for this is to keep an enum of the duration slots you plan to use in _GBL_Interface.cs_. Here is an example:

  ```csharp
  public static class GBL_Interface
  {
    public enum durationSlots
    {
      Application,
      Game,
      Tutorial,
      Level,
      Guess
    };

    ...

  };
  ```

  Once you have created your duration slots, there are two ways in which you will use them: resetting them at the start of an Activity and fetching their data at the end of the Activity.

#### Resetting Duration Slots

  To reset a duration slot, make a call to _GBLXAPI.Instance.ResetDurationSlot(int slotNumber)_ with your slot, casted as an int. This function will set the value of that duration slot to the current time, keeping track of when the player started the Activity. Here is an example of resetting the Application's duration slot when the game is started:

  ```csharp
  public static void SendGameStarted()
  {
    ...

    GBLXAPI.Instance.ResetDurationSlot((int)GBL_Interface.durationSlots.Game);

    ...
  }
  ```

#### Fetching Duration Slots

  Once the Activity is completed, make a call to _GBLXAPI.Instance.GetDurationSlot(int slotNumber)_. This function will get the difference between the current time and the timestamp in the slot, returning the time the learner spent on the activity.

  ```csharp
  public static void SendGameExited()
  {
    ...

    float durationSeconds = GBLXAPI.Instance.GetDurationSlot ((int)GBL_Interface.durationSlots.Game)

    ...
  }
  ```

  You can then use this value as an argument to _GBLXAPI.Instance.CreateResultStatement(bool completed, bool success, float duration, string response = null, Nullable<int> score = null, TinCan.Extensions extensions = null)_ to store the duration of the Activity in the Statement.

### Using Context to Track Learning Standards

  In GBLxAPI, all xAPI learning standards are reported using Context. Each part of Context is used in a different way. The following table outlines the different sections of Context and how they are used in GBLxAPI.

  | Context Section | Usage                                                                                                 |
  |-----------------|-------------------------------------------------------------------------------------------------------|
  | Parent          | (as in spec) an Activity with direct relation to the Activity which is the Object of the Statement.   |
  | Grouping        | (as in spec) Activities with indirect relations to the Activity which is the Object of the statement. |
  | Category        | The educational subject area that relates to Object of the Statement.     |
  | Extensions      | Educational standards that are addressed by the Object of the Statement.              |

#### Context Activities

  Context Activities, just like regular Activities, are created with a call to _GBLXAPI.Instance.CreateObjectActivityStatement(string activityURI, string activityType = null, string activityName = null)_. Unlike regular Activities, however, Context Activities must be contained within a list (even if they are only of size 1).

  Here is an example of creating Parent, Grouping, and Category Context Activities for a Statement.

  ```csharp
  // parent
  List<Activity> parentList = new List<Activity>();
  parentList.Add(GBLXAPI.Instance.CreateObjectActivityStatement("https://gblxapi.org/activities/journal",
      "journal",
        GBL_Interface.gameName + " - Journal"));

  // grouping
  List<Activity> groupingList = new List<Activity>();
  groupingList.Add(GBLXAPI.Instance.CreateObjectActivityStatement(GBL_Interface.companyURI));
  groupingList.Add(GBLXAPI.Instance.CreateObjectActivityStatement(GBL_Interface.gameURI, "serious game", GBL_Interface.gameName));

  // category
  List<Activity> categoryList = new List<Activity>();
  categoryList.Add(GBLXAPI.Instance.CreateObjectActivityStatement("https://gblxapi.org/socialstudies"));
  categoryList.Add(GBLXAPI.Instance.CreateObjectActivityStatement("https://gblxapi.org/ela"));
  ```

#### Context Extensions

  Context Extensions will comprise the bulk of your educational reporting using GBLxAPI. They, too, must be made as lists (of type JToken) even for single entries.  

  All of the information to build Context Extensions is stored in the JSON files you created when you set up GBLxAPI. To build a context extension, utilize the method _CreateContextExtensionStatement(string extensionType, string extensionName)_. 

  For example, take the following call:

  ```csharp
  CreateContextExtensionStatement("focus", "addition/subtraction");
  ```

  This will yield:

```json
"name": {
    "en-US": "addition/subtraction"
},
"id": "https://gblxapi.org/focus/addition-subtraction",
"description": {
    "en-US": "actor has been presented or interacted in math experiences involving the focus area of: addition/subtraction"
}
```

  Creating Context Extensions is a three step process. 
  
  1. Firstly, create the JToken lists and add the standards you wish to track:

        ```csharp
        // domain
        List<JToken> domainList = new List<JToken>();
        domainList.Add(GBLXAPI.Instance.CreateContextExtensionStatement("Domain", "History"));
        domainList.Add(GBLXAPI.Instance.CreateContextExtensionStatement("Domain", "Number and Operations in Base Ten"));

        // subdomain
        List<JToken> subdomainList = new List<JToken>();
        subdomainList.Add(GBLXAPI.Instance.CreateContextExtensionStatement("Subdomain", "Problem Solving"));

        // skill
        List<JToken> skillList = new List<JToken>();
        skillList.Add(GBLXAPI.Instance.CreateContextExtensionStatement("Skill","Patterns and Relationships"));
        skillList.Add(GBLXAPI.Instance.CreateContextExtensionStatement("Skill","Calculation and Computation"));

        // topic
        List<JToken> topicList = new List<JToken>();
        topicList.Add(GBLXAPI.Instance.CreateContextExtensionStatement("Topic","Arithmetic"));

        // focus
        List<JToken> focusList = new List<JToken>();
        focusList.Add(GBLXAPI.Instance.CreateContextExtensionStatement("Focus","Addition/Subtraction"));

        // action
        List<JToken> actionList = new List<JToken>();
        actionList.Add(GBLXAPI.Instance.CreateContextExtensionStatement("Action","Solve Problems"));

        // c3/ccss
        List<JToken> c3List = new List<JToken>(); 
        c3List.Add(GBLXAPI.Instance.CreateContextExtensionStatement("C3 Framework", "d2.His.13.6-8."));

        List<JToken> ccList = new List<JToken>();
        ccList.Add(GBLXAPI.Instance.CreateContextExtensionStatement("CC-MATH", "CCSS.Math.Content.4.NBT.B.4"));
        ccList.Add(GBLXAPI.Instance.CreateContextExtensionStatement("CC-MATH", "CCSS.Math.Content.5.NBT.A.1"));
        ```

  2. Secondly, create the TinCan.Extensions object that the lists will be packed into:

        ```csharp
        TinCan.Extensions contextExtensions = new TinCan.Extensions();
        ```

  3. Finally, pack the JOBject into a _TinCan.Extensions_ object using _PackExtension(string extensionType, List\<JToken> trackedStandards, TinCan.Extensions target)_:

        ```csharp
        GBLXAPI.Instance.PackExtension("domain", domainList, contextExtensions);
        GBLXAPI.Instance.PackExtension("subdomain", subdomainList, contextExtensions);
        GBLXAPI.Instance.PackExtension("topic", topicList, contextExtensions);
        GBLXAPI.Instance.PackExtension("focus", focusList, contextExtensions);
        GBLXAPI.Instance.PackExtension("action", actionList, contextExtensions);
        GBLXAPI.Instance.PackExtension("skill", skillList, contextExtensions);
        // GBLXAPI.Instance.PackExtension("grade", gradeList, contextExtensions);
        GBLXAPI.Instance.PackExtension("cc", ccList, contextExtensions);
        GBLXAPI.Instance.PackExtension("c3", c3List, contextExtensions);
        ```

##### Other Context Extensions

Sometimes you will want to track extensions that are not learning standards, such as the number of collectibles a player finds throughout a level, the amount of resources they use, or their progress through the game. To add these miscellaneous extensions, you will use the _Add(string uri, string value)_ method of the _TinCan.Extensions_ class. In order to get the URI for a given vocabulary term, use _GBLXAPI.Instance.GetVocabURI(string type, string name)_.  For example:

```csharp
float progress = .5 // player's progress throughout game
string progressURI = GBLXAPI.Instance.GetVocabURI("extension", "progress");

TinCan.Extensions contextExtensions = new TinCan.Extensions();
contextExtensions.Add(progressURI, progress.ToString());
```

#### Finalizing Context

  Once you have your Context Activities and Context Extensions prepared, a Context object can be created with one call to _CreateContextActivityStatement(List<Activity> parentList, List<Activity> groupingList = null, List<Activity> categoryList = null, TinCan.Extensions contextExtensions = null)_:

  ```csharp
  Context statementContext = GBLXAPI.Instance.CreateContextActivityStatement(parentList, groupingList, categoryList, contextExtensions);
  ```

  You can then use this Context object in your call to _GBLXAPI.Instance.QueueStatement()_ to report educational standards.

## More Statement Examples

### Reporting Results

Here is an example of a statement that reports a result:

```csharp
private void GBL_SendLocationCompleted()
{
    // Get the location name and number for use in the Activity statement
    int locationNumber = GBL_Interface.LocationToLocationNumber(DATA.instance.currentLocation);
    string locationName = GBL_Interface.LocationToLocationName(DATA.instance.currentLocation);

    string playerUUID = PlayerPrefs.GetString("UUID");

    Agent statementActor = GBLXAPI.Instance.CreateActorStatement(playerUUID, GBL_Interface.companyURI);
    Verb statementVerb = GBLXAPI.Instance.CreateVerbStatement("completed");
    Activity statementObject = GBLXAPI.Instance.CreateObjectActivityStatement(GBL_Interface.gameURI + "/" + locationNumber, "level", GBL_Interface.gameName + " - " + locationName);

    // The duration that the player has been in this location is obtained by accessing the duration slot where location information is stored
    float durationSeconds = GBLXAPI.Instance.GetDurationSlot((int)GBL_Interface.durationSlots.Location);

    // This simple result call reports that the activity is complete and successful and passes the duration of the activity
    Result statementResult = GBLXAPI.Instance.CreateResultStatement(true, true, durationSeconds);

    List<Activity> contextList = new List<Activity>();
    contextList.Add(GBLXAPI.Instance.CreateObjectActivityStatement(GBL_Interface.companyURI));
    contextList.Add(GBLXAPI.Instance.CreateObjectActivityStatement(GBL_Interface.gameURI, "application", GBL_Interface.gameName));

    // Create the context with both the context list and the list of educational standards
    Context statementContext = GBLXAPI.Instance.CreateContextActivityStatement(contextList, standardsList);

    GBLXAPI.Instance.QueueStatement(statementActor, statementVerb, statementObject, statementResult, statementContext);
}
```

Now here's a more complicated example:

```csharp
// If there is a statementResult passed in, then the question has been completed
// Otherwise, the question has been started
private void GBL_SendQuizQuestion(Result statementResult = null)
{
    string playerUUID = PlayerState.playerUUID;

    // Get the current question
    Question currQuestion = currentQuestion;

    // If the question is being started, reset the question duration slot so duration can be tracked for this question
    if(statementResult == null)
    {
	GBLXAPI.Instance.ResetDurationSlot((int)GBL_Interface.durationSlots.Question);
    }

    Agent statementActor = GBLXAPI.Instance.CreateActorStatement(playerUUID, GBL_Interface.companyURI);

    // Set the default verb to "started"
    string questionVerb = "started";

    // But if there is a result, change the verb to "completed"
    if(statementResult != null)
    {
	questionVerb = "answered";
    }

    Verb statementVerb = GBLXAPI.Instance.CreateVerbStatement(questionVerb);

    // An InteractionComponent represents that there was an interaction between the player and the game
    // In this case, the game presented the player with a multiple-choice question, and the player answered it
    List<InteractionComponent> interaction = new List<InteractionComponent>();

    // Create the structure for all choices in the current multiple-choice question
    for(int i = 0; i < currQuestion.choices.Count; i++)
    {
	string option = currQuestion.choices[i];
	interaction.Add(GBLXAPI.Instance.CreateChoiceStatement(i.ToString(), option));
    }

    // Create a list containing indices of all correct responses to the current multiple-choice question
    List<string> correctResponsesPattern = new List<string>();

    for(int i = 0; i < currQuestion.correct_indexes.Count; i++)
    {
	string answer = currQuestion.correct_indexes[i].ToString();
	correctResponsesPattern.Add(answer);
    }

    // A URI for the object that is being acted on in this statement
    string objectID = GBL_Interface.gameURI +
	"/" +
	GBL_Interface.NormalizeString(currQuestion.location) +
	"/" +
	currQuestion.layer.ToString() +
	"/quiz/" +
	currQuestion.id.ToString();

    // A name for the object that is being acted upon in this statement
    string objectName = GBL_Interface.gameName +
	" - " +
	currQuestion.location +
	" - Stratum " +
	currQuestion.layer.ToString() +
	" - Quiz - Question " +
	currQuestion.id.ToString();

    // Pass the object's URI, the type of object it is, the object's name, the current question, the type of question it is (multiple-choice), the correct response(s), and the InteractionComponent that contains all of the choices
    Activity statementObject = GBLXAPI.Instance.CreateObjectStatement(objectID,
	GBL_Interface.xapiURI + "/question",
	objectName,
	currQuestion.question,
	"choice",
	correctResponsesPattern,
	interaction);

    List<Activity> contextList = new List<Activity>();
    contextList.Add(GBLXAPI.Instance.CreateObjectActivityStatement(GBL_Interface.companyURI));
    contextList.Add(GBLXAPI.Instance.CreateObjectActivityStatement(GBL_Interface.gameURI, "application", GBL_Interface.gameName));

    contextList.Add(GBLXAPI.Instance.CreateObjectActivityStatement(GBL_Interface.gameURI + "/" + GBL_Interface.NormalizeString(currQuestion.location) + "/" + currQuestion.layer.ToString(),
	"level",
	GBL_Interface.gameName + " - " + currQuestion.location + " - Stratum " + currQuestion.layer.ToString()));

    Context statementContext = GBLXAPI.Instance.CreateContextActivityStatement(contextList);

    GBLXAPI.Instance.QueueStatement(statementActor, statementVerb, statementObject, statementResult, statementContext);
}
```