# GBLUtils.cs API reference
#### namespace DIG.GBLXAPI
- [Public Functions:](#public-functions)
  - [string GetVocabURI(string type, string name)](#getvocaburi)
  - [string GenerateActorUUID(string name)](#generateactoruuid)
## Public Functions
### GetVocabURI
  #### static string GetVocabURI(string type, string name)
  Gets the URI associated with the vocabulary term specified in _name_.
### GenerateActorUUID
  #### static string GenerateActorUUID(string name)
  Hashes the passed-in string and creates a hex string to represent the actor with a UUID.