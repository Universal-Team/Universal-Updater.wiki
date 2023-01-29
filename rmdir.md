The `rmdir` function has 1 required parameter and one optional. It removes a directory.

- `directory` -> The Directory which should be removed/deleted with all it's Content. A warning Message will also appear
- **[optional]** `required` -> If true, the script will error if the folder doesn't exist, if false it will silently continue
  - Default: `false`

You can find an example here:
```json
{
    "type": "rmdir",
    "directory": "sdmc:/3ds/oldFolder/unndeded",
    "required": false
}
```