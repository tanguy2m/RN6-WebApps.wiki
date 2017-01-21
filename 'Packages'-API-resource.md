## URL: `api.php/packages`
## GET - List already built packages
### Request
**Parameters**  
_None_

**Payload**  
_Empty_

### Answer
**Success - 200**
```json
[{
  "path" : "/path/to/package.deb"
}]
```

## POST - Build a package
### Request
**Parameters**

| Name | Value | Détails | Mandatory |
|:-:|:-:|---|:-:|
| `method` | `serverSetupFile` | Provision for other methods (setup file in payload, attached deb file...) | Yes |

**Payload**  
```json
"/path/to/app_package.json"
```

### Answer
**Success - 200**
```json
[
  "/path/to/app_0.0.1.deb"
]
```
