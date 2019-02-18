List of endpoints available in the API Base.

***

### `encryption`
Get the API encryption information.
```python
result = client.base.encryption()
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