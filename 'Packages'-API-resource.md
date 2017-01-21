## URL: `api.php/packages`
## GET - List already built packages
### Request
**Parameters**  
_None_

**Payload**  
_Empty_

### Answer
**Success**

| Code | Payload |
|:-:|:-:|
| 200 | `[{ path : "/path/to/package.deb" }]` |

## POST - Build a package
### Request
**Parameters**

| Name | Value | Détails | Mandatory |
|:-:|:-:|---|:-:|
| `method` | `serverSetupFile` | Provision for other methods (setup file in payload, attached deb file...) | Yes |

**Payload**  
```javascript
"/path/to/app_package.json"
```

### Answer
**Success**

| Code | Payload |
|:-:|:-:|
| 200 | `["/path/to/app_0.0.1.deb"]` |
