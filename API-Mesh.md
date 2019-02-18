List of endpoints available in the API Mesh.

***

### `network_wanstatus`
Get the WAN interface status.
```python
result = client.mesh.network_wanstatus()
```
```javascript
{
    "wan_connected": true
}
```

***

### `network_wifidevice`
Get the list of all devices connected to the Wi-Fi.
```python
result = client.mesh.network_wifidevice()
```
```javascript
[
    {
        "band": "[...]",
        "connection": "[...]",
        "current_rate": [...],
        "hostname": "[...]",
        "is_guest": false,
        "mac": "[...]",
        "max_rate": [...],
        "mesh_node_id": [...],
        "netif": "[...]",
        "rate_quality": "[...]",
        "signalstrength": [...],
        "transferRX": [...],
        "transferRX_rate": [...],
        "transferTX": [...],
        "transferTX_rate": [...]
    },
    [...]
]
```

***

### `system_info`
Get the SRM system info.
```python
result = client.mesh.system_info()
```
```javascript
{
    'nodes': [
        {
            'firmware_ver': 'SRM 1.2-7742 Update 5',
            'is_re': False,
            'model': 'RT2600ac',
            'node_id': 0,
            'sn': '176XXXXXX01',
            'unique': 'synology_ipq806x_rt2600ac',
            'uptime': 1833868
        }
    ],
    'total': 1
}
```