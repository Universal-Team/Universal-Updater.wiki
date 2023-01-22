The `downloadRelease` function has 3 required parameters and 1 optional one. It downloads a file from a GitHub repository's releases.

- `repo` -> The Repository from which to download
- `file` -> The Name of the File
- `output` -> Where should the File be placed?
- **[optional]** `includePrereleases` -> `true` / `false`, defaults to `false`

Example:
```json
{
    "type": "downloadRelease",
    "repo": "Universal-Team/Universal-Updater",
    "file": "Universal-Updater.cia",
    "output": "sdmc:/Universal-Updater.cia",
    "includePrereleases": false
}
```