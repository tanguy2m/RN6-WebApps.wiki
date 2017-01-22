## URL: `api.php/packages/setup/logo`
## GET - Retrieve an existing logo
### Request
**Parameters**  

| Name | Value | Détails | Mandatory |
|:-:|:-:|---|:-:|
| `source` | `/path/to/app_package.json` | Source setup file | Yes |

**Payload**  
_Empty_

### Answer
**200 - Success**  
Payload = image file

## POST - Upload a new logo
### Request
**Parameters**  

| Name | Value | Détails | Mandatory |
|:-:|:-:|---|:-:|
| `source` | `/path/to/app_package.json` | Source setup file | Yes |

**Payload**  
The image file

### Answer
**200 - Success**  
_Empty_