The `bootTitle` function has 3 parameters. It causes the specified app to be launched.

- `TitleID` -> The Title ID of the app to boot
- `NAND` -> Whether the app is installed to NAND
- `message` -> The message to show before booting

Example:
```json
{
    "type": "bootTitle",
    "TitleID": "0x0004000004391700",
    "NAND": false
}
```