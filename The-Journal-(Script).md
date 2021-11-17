The journal is made up of two classes. The Jornal itself and Entries in the journal. Here's a quick rundown of the API for the two.

# Table of Contents
* [Journal](https://github.com/trashyvoid-art/Mystery_Manor/wiki/The-Journal-(Script)#journal)
* [Entry](https://github.com/trashyvoid-art/Mystery_Manor/wiki/The-Journal-(Script)#entry)
* [Examples](https://github.com/trashyvoid-art/Mystery_Manor/wiki/The-Journal-(Script)#examples)

# Journal
Namespace Notes

### Description
The Journal stores entries and can find/modify those entries based on the properties of the entries themselves.


### Public Property
| Return Type | Property Name | Description |
| -- | -- | -- |
| int | EntryCount | The number of entries held in the journal. |

### Public Methods 
| Return Type | Method Name | Description | Example Usage C# |
| -- | -- | -- | -- |
| void | AddEntry(string note) | Adds a new entry to the journal. This entry is not editable. | `journal.AddEntry("I ate a bar of chocolate");` |
| void | AddCustomEntry(string note) | Similar to AddEntry, it adds an editable entry to the journal. | `journal.AddCustomEntry("Note-To-Self: Don't.");` |
| [Entry](https://github.com/trashyvoid-art/Mystery_Manor/wiki/The-Journal-(Script)#entry) | GetEntry(int id) | Returns an entry with the same id | `Entry e = journal.GetEntry(1);` |
| [Entry](https://github.com/trashyvoid-art/Mystery_Manor/wiki/The-Journal-(Script)#entry) | GetEntryAtIndex(int index) | Returns an entry at the index | `for(int i = 0; i < journal.EntryCount; i++) { Entry e = journal.GetEntryAtIndex(i); }` |
| bool | RemoveEntry(int id) | Removes entry with the same id. Requires the entry to be editable. Returns true if successful. | `journal.RemoveEntry(2);` |
| bool | RemoveEntryAtIndex(int index) | Removes entry at index. Requires the entry to be editable. Returns true if successful. | `journal.RemoveEntryAtIndex(1);`

# Entry
Namespace Notes

### Description
This is an entry for the journal. It can be listed as non-editable to prevent tampering/deleting of the entry.

### Public Property
| Return Type | Property Name | Description |
| -- | -- | -- |
| int | Id | (ReadOnly) The id of the entry. This is set when created (typically by the journal itself). |
| string | Note | (ReadOnly) The content of the entry itself. |
| bool | CanEdit | (ReadOnly) Lists whether this entry can be edited or not. | 

### Public Methods 
| Return Type | Method Name | Description | 
| -- | -- | -- | 
| string | UpdateNote(string NewNote) | Updates the note if the note can be edited. Returns the new note string. |

# Examples 

## How to grab the global journal
The global journal will be stored in the `Utility.Toolbox` singleton class.
``` C#
Notes.Journal j = Utility.Toolbox.Instance.Journal;
```
This code can be used in the Variable Section of a Dialogue Tree and then you can use `j` to add new entries in the Dialogue

## Dialogue Entry Update Example
