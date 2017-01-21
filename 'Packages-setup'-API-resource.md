## URL: `api.php/packages/setup`
## GET - List available package setups
### Request
**Parameters**  
_None_

**Payload**  
_Empty_

### Answer
**200 - Success**
* For valid setup files:

  ```json
  [{
    "path" : "/path/to/app_package.json",
    "valid": true,
    "appname": "APP",
    "version": "0.x.y",
    "description": "Description of the application",
    "relatedFile": "/path/to/custom_script"
  }]
  ```

* For not-valid setup files:

  ```json
  [{
    "path" : "/path/to/app_package.json",
    "valid": false
  }]
  ```