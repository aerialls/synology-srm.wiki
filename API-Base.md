List of endpoints available in the API Base.

***

### `getinfo_encryption`
Get the API encryption information.
```python
result = client.base.getinfo_encryption()
```
```javascript
{
    'cipherkey': '__cIpHeRtExT',
    'ciphertoken': '__cIpHeRtOkEn',
    'public_key': '[...]',
    'server_time': 1550255617
}
```

***

### `query_info`
List all available API endpoints.
```python
result = client.base.query_info()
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