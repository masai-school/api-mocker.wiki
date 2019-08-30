### OS Codenames
GET URL - `/codenames/<os_name>`  
Allowed values for <os_name> - `android`, `ubuntu`, `windows`, `macos`  
RESPONSE  
Success (Status Code - `200`)
```
{
    "codenames": [
        {
            "version": 9,
            "name": "Pie"
        },
        {
            "version": 8,
            "name": "Oreo"
        },
        {
            "version": 7,
            "name": "Nougat"
        }
    ],
    "os": "android"
}
```