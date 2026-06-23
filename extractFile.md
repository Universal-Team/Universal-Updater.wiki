The `extractFile` function has 3 parameters. It extracts files matching a RegExp from an archive.

- `file` -> The Path to the Archive
- `input` -> What exactly in the Archive should be extracted? This will be parsed as a RegExp
- `output` -> Where should it be extracted?

Example for extracting a folder:
```json
{
    "type": "extractFile",
    "file": "/Spritesheets.zip",
    "input": "",
    "output": "/LeafEdit/"
}
{
    "type": "extractFile",
    "file": "/Spritesheets.zip",
    "input": "^LeafEdit",
    "output": "/LeafEdit"
}
```
⚠️ *Note that the output folders **must** end in a `/` if they do not match the input name*

Example for extracting a file, `^` can be used to indicate the archive root:
```json
{
    "type": "extractFile",
    "file": "/LeafEdit.7z",
    "input": "^LeafEdit.3dsx",
    "output": "/3ds/LeafEdit.3dsx"
}
```