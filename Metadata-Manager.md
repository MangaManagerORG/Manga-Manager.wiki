# GUI Metadata Manager
Note: The UI will be reworked to be better looking.

## How to use

The fields that you have modified will be highlighted in a light blue border.

### Modify metadata

1. Run script
2. Select Metadata Manager
3. Modify the entry fields
4. Press `Save` to save changes to ComicInfo.xml

### Remove ComicInfo.xml
1. Run script
2. Select Metadata Manager
3. Use `Open` button to select files you want to remove ComicInfo.xml
4. Press `RemoveComicInfo.xml`

## Conflicts

Conflicts occur when multiple files are opened and a field doesn't match between files.

They will be highlighted with an orange border.

**Modifying this field will cause that the new value will be overwritten in all files.**

If they are not modified, when saving, the original value will be kept.

Modifying `Chapter` or `Volume` is not suggested. For volume its better to use [Volume Manager](https://github.com/ThePromidius/Manga-Manager/wiki/Volume-Manager#settings) with the option to only modify ComicInfo, not rename enabled.

# CLI - Copy command

## Usage

```
usage: MetadataManager.py [-h] [--copyfrom <path>] [--copyto <path> [<path> ...]] [--keepNumeration]

options:
  -h, --help            show this help message and exit
  --copyfrom <path>     The path to the file you want to copy the metatada from. (Volume and number are not parsed)
  --copyto <path> [<path> ...]
                        The path of the files to modify. (Accepts shell-style wildcards)
  --keepNumeration      Should the modified file keep the numbering (volume and number)
```