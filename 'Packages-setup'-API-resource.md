## URL: `api.php/packages/setup`
## GET - List available package setups
### Request
**Parameters**  
_None_

**Payload**  
_Empty_

### Answer
**200 - Success**
* For valid setups:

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

* For not-valid setups:

  ```json
  [{
    "path" : "/path/to/app_package.json",
    "valid": false
  }]
  ```

## POST - Create folder with sample set-up
### Request
**Parameters**  
_None_

**Payload**  
```json
"Folder-name"
```

### Answer
**200 - Success**  
_Empty_