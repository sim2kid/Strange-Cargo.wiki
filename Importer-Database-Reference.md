# Importer Reference
## About
The Importing.Importer is a class that allows you to prebake assets and folders to later be used in-game. There are a few related methods.

## Import(string ParentFolder, Database db, string TopLevelLocation, param string[] FileExtensions)
| Parameter | Definition |
| -- | -- |
| ParentFolder | The parent folder under the TopLevelLocation that the database is in. |
| db | The database to amend when building (used for recursion) |
| TopLevelLocation | This is the path to the directory that you want to add to the database. Typically this is something like the StreammingAssets folder.|
| FileExtensions | All of the extensions for the files you want to load. Eg: ".mp3", ".avi" |
### Return
You'll get a Database back that's fully populated.

## Reference Files (.ref)
Reference files (.ref) can be used to redirect the importer to another file in the save Top Level Location.
The reference file itself is just a json file with the Path attribute.

<details>
<summary>Reference File Example</summary>

```json
{
    "Path": "Audio/OtherFile.mp4"
}
```
</details>

It's important to make sure the files are properly related under the Top Level Location otherwise the file may not get added at all. In addition, all of these files should have the extension '.ref' as well. Without it, it'll be ignored by the importer altogether.