# DurationSlotTracker.cs API reference
#### namespace DIG.GBLXAPI.Internal
- [Public Functions:](#public-functions)
  - [float GetSlot(int index)](#getslot)
  - [void ResetSlot(int index)](#resetslot)
  - [void ResetAllSlots()](#resetallslots)

## Public Functions
### GetSlot
  #### float GetSlot(int index)
  Gets the elapsed time since slot has been reset. Returns -1 if index is out of range.
### ResetSlot
  #### void ResetSlot(int index)
  Resets the time to `DateTime.Now` in the specified slot. If index is larger than the currently allotted slots, new slots up to that index are created and set to `DateTime.Now`.
  #### IOptional WithID(Uri uri)
  Adds a URI id to the Activity.
### ResetAllSlots
  #### void ResetAllSlots()
  Resets all currently set slots to `DateTime.Now`.