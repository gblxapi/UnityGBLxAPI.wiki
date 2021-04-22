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

1. Download the GBLxAPI project master from this site. Please note the the wiki includes information from the beta version and you should only be using wiki pages that reference 1.1
2. Copy the _Assets/GBLXAPI_ folder from the cloned repository into the Assets folder of the project to which you're adding GBLxAPI. Within this folder, you will interact with the following files:
    - _GBLXAPI.cs_
    - _GBL_Interface.cs_
3. Copy the _Vocabulary_ folder from the cloned repository into the root folder of the project to which you're adding GBLxAPI. Within this folder, you will interact with the following files:
    - _GBLxAPI_Vocab_Default.xlsx_
    - _GBLxAPI_Vocab_User.xlsx_
    - _GBLxAPI_Json_Parser.py_
4. _GBLxAPI_Vocab_Default.xlsx_ contains the default verbs, activity types, and context extensions for GBLxAPI. To override one of these values, create an entry with the same 'Name' field in _GBLxAPI_Vocab_User.xlsx_. To add a new vocabulary term, create an entry with a unique 'Name' field in _GBLxAPI_Vocab_User.xlsx_.
     - (Note: DO NOT edit _GBLxAPI_Vocab_Default.xlsx_. This file may be changed in new versions, and any changes made to it will be lost!)
5. Once you have finished making any custom entries, run _GBL_Json_Parser.py_. This script will use the excel files to make two JSON files, _GBLxAPI_Vocab_Default.json_ and _GBLxAPI_Vocab_User.json_. Move these files to the _Assets/Resources/Data_ folder of your Unity project.
     - You will need to have the 'openpyxl' and 'jsonmerge' python modules installed. These can easily be installed with pip on MacOS or another package manager on Windows. Note: you will need Python 3 to run these modules correctly, consider using these resources to update your Python version ([MacOS](https://docs.python-guide.org/starting/install3/osx/)) ([Windows](https://docs.python-guide.org/starting/install3/win/)) ([Linux](https://docs.python-guide.org/starting/install3/linux/)).
     - (Note: You can make changes to _GBLxAPI_Vocab_User.xlsx_ at any time, just be sure to run the parser and move the files.)
6. Find _GBLConfig.cs_. Make sure you assign the LRS URL using the information from your chosen LRS. Also assign the LRS username and password.
    If you are using Learning Locker, this information can be found in the Client card under the Settings/Clients tab. The endpoint is your _lrsURL_, key is your _lrsUser_, and secret is your _lrsPassword_.

    ```csharp
    // In GBLConfig.cs
    public static string LrsURL = "[UNIQUE TO YOUR LRS]";

    public string lrsUser = "[UNIQUE TO YOUR LRS]";
    public string lrsPassword = "[UNIQUE TO YOUR LRS]";
    ```

    If you leave these variables unassigned, no data will be sent to your LRS.

**Known Issue:**  Some users have reported issues using the parser and associated libraries.  This is optional as you can directly modify the json files yourself keeping the same format.  Note these will be overwritten anytime you run the parser in the future.
  
## Implementation

1. Initialize GBLxAPI by making this call:

    ```csharp
    GBLXAPI.Init(new GBLConfig());
    ```

    If the GBLXAPI is already initialized, Init() will immediately exit without re-initializing.

    If you'd like to see GBLxAPI statements printed in the Unity console, also enable debug statements by making this call:
  
    ```csharp
    GBLXAPI.debugMode = true;
    ```

2. Set up your user's UUID. This can be done by calling `GBLXAPI.GenerateActorUUID(string name)` with a _name_ being a unique identifier for the user.
  
3. Navigate back to _GBL_Interface.cs_. This is where all of your custom statement code will go by default. Every time you want an event to trigger a statement, you should make a call to a method within this script. Feel free to make other scripts containing statement code, but try to separate GBLxAPI methods from your game methods for clarity. At first, you will only find example statement methods. Populate this script with [statement methods](#writing-a-statement-in-unity) for your game.

4. In any script that defines a GBLxAPI function, you will need the following _using_ statements:

    ```csharp
    using DIG.GBLXAPI;
    using TinCan;
    ```

5. The GBLXAPI class is static. Because of this, all methods and properties are called from `GBLXAPI` instead of an object of that type. For example:

    ```csharp
    GBLXAPI.SomeFunction();
    ```

## Writing a Statement in Unity

  If you haven't already, read [Statements 101](https://xapi.com/statements-101/) on xAPI's website. This will give you an understanding of what you need to make a statement in GBLxAPI. Here's a simple example that we'll walk through, highlighting the different parts:

  ```csharp
  public static void SendLevelStarted(int level)
  {
      GBLXAPI.Statement
            .WithActor(GBLXAPI.Agent
                  .WithUUID("Player012345")
                  .WithHomePage("https://company-site.com/")
                  .Build())
            .WithVerb("started")
            .WithTargetActivity(GBLXAPI.Activity
                  .WithID("https://game-site")
                  .WithType("level")
                  .WithValue(level.ToString())
                  .Build())
            .WithContext(CreateLevelContext())
            .Enqueue();

      GBLXAPI.Timers.ResetSlot(1);
    }
  ```

1. All xAPI statements have an Actor, a Verb, and an Object. The first two lines of this method set the player as the Actor, serializing this information into JSON using the `GBLXAPI.Agent` builder.

    ```csharp
    GBLXAPI.Agent
        .WithUUID("Player012345"
        .WithHomePage("https://company-site.com/")
        .Build()
    ```

    This will create a Json object with the following template:

    ```json
    "actor": {
        "objectType": "Agent",
        "account": {
            "name": "Player012345",
            "homePage": "https://company-site.com/"
        }
    }
    ```

2. The next line creates the Verb, in this case "started". The method `Statement.WithVerb(string verb)` will use the JSON files you made during setup to serialize the verb with its corresponding IRI. Verbs can also be created through the `GBLXAPI.Verb` builder and passed into `Statement.WithVerb(Verb verb)` as an object.

    ```csharp
    .WithVerb("started");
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

3. Then the main activity Object is created using the `GBLXAPI.Activity` builder.

    ```csharp
    GBLXAPI.Activity
        .WithID("https://game-site/level/1")
        .WithType("level")
        .WithValue(1)
        .Build()
    ```

    This results in the following Json object:

    ```json
    "object": {
        "definition": {
            "name": {
            "en-US": "Level - 1"
            },
            "type": "https://w3id.org/xapi/seriousgames/activity-types/level"
        },
        "id": "https://game-site/level/1",
        "objectType": "Activity"
        }
    }
    ```

    Note that this object has 2 IRIs. The IRI for "type" is determined by the optional method for `Activity.WithType(string type)`, and is serialized using the excel-generated json. Using the `Activity.WithValue(string value)` method allows you to add extra data to the definition's name if more clarity is required.

    The IRI for "id" is a custom IRI that you will use to uniquely identify your Activity, and is passed through the `Activity.WithID(string id)` method. This id does NOT have to be in the GBLxAPI or xAPI catalogs.

4. Statements can also report an optional Result using the `Statement.WithResult(Result result)` method. Since starting a level does not require a result, the method can be left out of the statement creation. [Result Builder Documentation]()

5. It is often useful to track the time a learner spends on an activity. GBLxAPI uses a system of slots holding timestamps to keep track of this time. Whenever the player starts a game, level, question, or other time-sensitive activity, reset the duration slot using `GBLXAPI.Timers.ResetSlot(int slotNumber)`. [Read more about Tracking Time.](#tracking-time)

    ```csharp
    GBLXAPI.Timers.ResetSlot(1);
    ```

6. All of the learning standards reporting happens within the statements Context, so there's a whole section for that too: [Creating Context](#creating-context)
  
7. Finally, concatenate the various parts of the statement and send it to to the assigned learning record store using `GBLXAPI.EnqueueStatement(Statement statement, Action<bool, string> sendCallback = null)`. This can also be done immediately at the end of a StatementBuilder chain by calling `Statement.Enqueue(Action<bool, string> sendCallback = null)` instead of `Statement.Build()`. Queued statements will be sent asynchronously whenever the device is connected to the internet.

    ```csharp
    GBLXAPI.EnqueueStatement(statement);
    // Equivalent to:
    GBLXAPI.Statement.[Builder chain].Enqueue();
    ```
### Tracking Time

  It is often useful to track the time a learner spends on an Activity. GBLxAPI uses a system of slots holding timestamps to keep track of this time. Best practice for this is to keep an enum of the duration slots you plan to use. Here is an example:

  ```csharp
  public enum durationSlots
  {
    Application,
    Game,
    Tutorial,
    Level,
    Guess
  };
  ```

  Once you have created your duration slots, there are two ways in which you will use them: resetting them at the start of an Activity and fetching their data at the end of the Activity.

#### Resetting Duration Slots

  To reset a duration slot, make a call to `GBLXAPI.Timers.ResetSlot(int slotNumber)`. This function will set the value of that duration slot to the current time, keeping track of when the player started the Activity. Here is an example of resetting the Application's duration slot when the game is started:

  ```csharp
  public static void SendGameStarted()
  {
    ...

    GBLXAPI.Timers.ResetSlot(0);

    ...
  }
  ```

#### Fetching Duration Slots

  Once the Activity is completed, make a call to `GBLXAPI.Timers.GetSlot(int slotNumber)`. This function will get the difference between the current time and the timestamp in the slot, returning the time the learner spent on the activity.

  ```csharp
  public static void SendGameExited()
  {
    ...

    float durationSeconds = GBLXAPI.Timers.GetSlot(0)

    ...
  }
  ```

  You can then use this value as an argument in `GBLXAPI.Result.WithDuration(float duration)` to store the duration of the Activity in the result of a Statement.

### Using Context to Track Learning Standards

  In GBLxAPI, all xAPI learning standards are reported using Context. Each part of Context is used in a different way. The following table outlines the different sections of Context and how they are used in GBLxAPI.

  | Context Section | Usage                                                                                                 |
  |-----------------|-------------------------------------------------------------------------------------------------------|
  | Parent          | (as in spec) an Activity with direct relation to the Activity which is the Object of the Statement.   |
  | Grouping        | (as in spec) Activities with indirect relations to the Activity which is the Object of the statement. |
  | Category        | The educational subject area that relates to Object of the Statement.     |
  | Extensions      | Educational standards that are addressed by the Object of the Statement.              |

#### Context Activities

  Context Activities are created normally through the `GBLXAPI.Activity` builder and then consolidated through the `GBLXAPI.Context` builder. Unlike regular Activities, Context Activities must be contained within a list (even if they are only of size 1).

  Here is an example of creating Parent, Grouping, and Category Context Activities for a Statement.

  ```csharp
  // Parent
  List<Activity> parentList = new List<Activity>();
  parentList.Add(GBLXAPI.Activity
      .WithID("https://gblxapi.org/activities/journal")
      .WithType("journal")
      .WithValue("Game Title")
      .Build());

  // Grouping
  List<Activity> groupingList = new List<Activity>();
  groupingList.Add(GBLXAPI.Activity
      .WithID("https://company-site/")
      .Build());
  groupingList.Add(GBLXAPI.Activity
      .WithID("https://game-site/")
      .WithType("serious game")
      .WithValue("Game Title")
      .Build());

  // Category
  List<Activity> categoryList = new List<Activity>();
  categoryList.Add(GBLXAPI.Activity.WithID("https://gblxapi.org/socialstudies").Build());
  categoryList.Add(GBLXAPI.Activity.WithID("https://gblxapi.org/ela").Build());

  GBLXAPI.Context
      .WithParents(parentList)
      .WithGroupings(groupingList)
      .WithCategories(categoryList)
      .Build();
  ```

#### Context Extensions

  Context Extensions will comprise the bulk of your educational reporting using GBLxAPI. All of the information to build Context Extensions is stored in the JSON files you created when you set up GBLxAPI. To build a context extension, utilize the `GBLXAPI.Extensions` builder, chaining together `Extension.WithStandard(string standardType, string standardName, string extensionType = null)` method calls

  For example, take the following call:

  ```csharp
  GBLXAPI.Extensions.WithStandard("focus", "addition/subtraction").Build();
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
  If there are multiple standards with the same type, they will be packed automatically into the proper extensions format when built

  ```csharp
  GBLXAPI.Extensions
      .WithStandard("domain", "history")
      .WithStandard("domain", "number and operations in base ten")
      .Build();
  ```

##### Other Context Extensions

Sometimes you will want to track extensions that are not learning standards, such as the number of collectibles a player finds throughout a level, the amount of resources they use, or their progress through the game. To add these miscellaneous extensions, you will use the `TinCan.Extensions.Add(string uri, string value)` method on the built object. In order to get the IRI for a given vocabulary term, use `GBLXAPI.GetVocabIRI(string type, string name)`.  For example:

  ```csharp
  float progress = 0.5f // player's progress throughout game
  string progressIRI = GBLXAPI.GetVocabIRI("extension", "progress");

  TinCan.Extensions contextExtensions = new TinCan.Extensions();
  contextExtensions.Add(progressIRI, progress.ToString());
  ```

#### Finalizing Context

  Once you have your Context Activities and Context Extensions prepared, a Context object can be created with the `GBLXAPI.Context` builder:

  ```csharp
  Context statementContext = GBLXAPI.Context.WithParents(parentList)
      .WithGroupings(groupingList)
      .WithCategories(categoryList)
      .WithExtensions(contextExtensions)
      .Build();
  ```

  You can then use this Context object in `Statement.WithContext(Context context)` to report educational standards.

## More Statement Examples

### Reporting Results

Here is an example of a statement that reports a result:

  ```csharp
  private void GBL_SendLocationCompleted(int locationNumber, string locationName)
  {
      string playerUUID = PlayerPrefs.GetString("UUID");

      Agent statementActor = GBLXAPI.Agent
          .WithUUID(playerUUID)
          .WithHomepage(GBL_Interface.companyURI)
          .Build();

      Activity statementObject = GBLXAPI.Activity
          .WithID("https://company-site/game-site/" + locationNumber)
          .WithType("level")
          .WithValue(locationName)
          .Build();

    // This simple result call reports that the activity is complete and successful and passes the duration of the activity
    Result statementResult = GBLXAPI.Result
          .Complete()
          .Successful()
          .WithDuration(GBLXAPI.Timers.GetSlot(2)) // The duration that the player has been in the location is obtained by accessing the 
 assigned slot
          .Build();

      List<Activity> contextList = new List<Activity>
      {
          GBLXAPI.Activity.WithId("https://company-site/").Build(),
          GBLXAPI.Activity
              .WithID("https://company-site/game-site/")
              .WithType("application")
              .WithValue("Game Title")
              .Build()
      };

      // Create the context with both the context list and the list of educational standards
      Context statementContext = GBLXAPI.Context.WithParents(contextList).Build();

      GBLXAPI.Statement
          .WithActor(statementActor)
          .WithVerb("completed")
          .WithTargetActivity(statementObject)
          .WithContext(statementContext)
          .WithResult(statementResult)
          .Enqueue();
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
	  GBLXAPI.Timers.ResetSlot(1);
      }

      Agent statementActor = GBLXAPI.Agent
          .WithUUID(playerUUID)
          .WithHomePage("https://company-site/")
          .Build();

      // Choose the verb based on if there is a result
      string questionVerb = (statementResult != null)
          ? "answered"
          : "started";

      // An InteractionComponent represents that there was an interaction between the player and the game
      // In this case, the game presented the player with a multiple-choice question, and the player answered it
      List<InteractionComponent> interaction = new List<InteractionComponent>();

      // Create the structure for all choices in the current multiple-choice question
      for(int i = 0; i < currQuestion.choices.Count; i++)
      {
	  interaction.Add(GBLXAPI.ChoiceInteraction
              .WithID(i.ToString())
              .WithDescription(currQuestion.choices[i])
              .Build());
      }

      // Create a list containing indices of all correct responses to the current multiple-choice question
      List<string> correctResponsesPattern = new List<string>();

      for(int i = 0; i < currQuestion.correct_indexes.Count; i++)
      {
	  correctResponsesPattern.Add(currQuestion.correct_indexes[i].ToString());
      }

      // A URI for the object that is being acted on in this statement
      string objectId = GBL_Interface.gameIRI +
	  "/" +
	  currQuestion.location +
	  "/" +
	  currQuestion.layer.ToString() +
	  "/quiz/" +
	  currQuestion.id.ToString();

      // A name for the object that is being acted upon in this statement
      string objectValue = currQuestion.location +
	  " - Stratum " +
	  currQuestion.layer.ToString() +
	  " - Quiz - Question " +
	  currQuestion.id.ToString();

      // Pass the object's URI, the type of object it is, the object's name, the current question, the type of question it is (multiple-choice), the correct response(s), and the InteractionComponent that contains all of the choices
      Activity statementObject = GBLXAPI.Activity
          .WithID(objectId)
          .WithType("question")
          .WithValue(objectValue)
          .WithChoiceInteraction(interaction)
          .WithResponses(correctResponsesPattern)
          .Build();

      List<Activity> contextList = new List<Activity>
      {
          GBLXAPI.Activity.WithId("https://company-site/").Build(),
          GBLXAPI.Activity
              .WithID("https://company-site/game-site/")
              .WithType("application")
              .WithValue("Game Title")
              .Build(),
          GBLXAPI.Activity
              .WithID("https://company-site/game-site/" + currQuestion.location + "/" + currQuestion.layer.ToString())
              .WithType("level")
              .WithValue(currQuestion.location + " - Stratum " + currQuestion.layer.ToString())
              .Build()
      };

      Context statementContext = GBLXAPI.Context.WithParents(contextList).Build();

      GBLXAPI.Statement
          .WithActor(statementActor)
          .WithVerb(questionVerb)
          .WithTargetActivity(statementObject)
          .WithContext(statementContext)
          .WithResult(statementResult)
          .Enqueue();
}
```