List of endpoints available in the API Base.

***

### `info`
List all available API endpoints.
```python
result = client.base.info()
```
```javascript
{
    "SYNO.API.Auth": {
        "maxVersion": 3,
        "minVersion": 1,
        "path": "auth.cgi"
    },
    "SYNO.API.Encryption": {
        "maxVersion": 1,
        "minVersion": 1,
        "path": "encryption.cgi"
    },
    ...
}
```