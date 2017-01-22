## URL: `api.php/packages/setup/source`
## GET - Retrieve the content of app_package.json file
### Request
**Parameters**  

| Name | Value | Détails | Mandatory |
|:-:|:-:|---|:-:|
| `source` | `/path/to/app_package.json` | Source setup file | Yes |

**Payload**  
_Empty_

### Answer
**200 - Success**  
Payload = Content of the file

## PUT - Update app_package.json file
### Request
**Parameters**  

| Name | Value | Détails | Mandatory |
|:-:|:-:|---|:-:|
| `source` | `/path/to/app_package.json` | Source setup file | Yes |

**Payload**  
Updated content.

### Answer
**200 - Success**  
_Empty_