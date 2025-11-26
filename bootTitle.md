The `bootTitle` function has 2 parameters. It launches the app specified by `TitleID`.

- `TitleID` -> The Title ID of the app to boot
- `NAND` -> Whether the app is installed to NAND

Example:
```json
{
    "type": "bootTitle",
    "TitleID": "0x0004000004391700",
    "NAND": false
}
```

Titleid can be found in online databases like:
https://3dsdb.com/

