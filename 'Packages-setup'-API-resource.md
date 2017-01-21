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
    "source" : "/path/to/app_package.json",
    "valid": true,
    "appname": "APP",
    "version": "0.x.y",
    "description": "Description of the application",
    "logo": "/path/to/logo",
    "script": {
      "declared_name": "custom_script.sh",
      "existing": true
    },
    "archive": {
      "declared_name": "appli_releaseN.zip",
      "existing": true
    }
  }]
  ```
  `"logo"` attribute is added to the output only if **one** file `logo.png` is located in the same folder as `app_package.json`.
* For non-valid setups:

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