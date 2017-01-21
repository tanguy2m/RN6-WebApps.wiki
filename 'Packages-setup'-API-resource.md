## URL: `api.php/packages/setup`
## GET - List package setup files
### Request
**Parameters**  
_None_

**Payload**  
_Empty_

### Answer
**200 - Success**
* If setup file is valid:

  ```json
  [{
    "path" : "/path/to/app_package.json",
    "value": true,
    "appname": "APP",
    "version": "0.x.y",
    "description": "Description of the application"
  }]
  ```

