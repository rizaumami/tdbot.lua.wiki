Adds specified data to data usage statistics.  
Can be called before authorization  

```lua
addNetworkStatistics(entry, file_type, network_type, sent_bytes, received_bytes, duration)
```

Field|Type|Description  
-----|----|-----------  
`entry` | string | Contains information about total received and sent files data. entry: `File` or `Call`.
`file_type` | string | Type of a file the data is part of. `fileType`: `None`, `Animation`, `Audio, `Document`, `Photo`, `ProfilePhoto`, `Secret`, `Sticker`, `Thumb`, `Unknown`, `Video`, `VideoNote`, `Voice`, `Wallpaper`, `SecretThumb`
`network_type` | Type of a network the data was sent through. Call `setNetworkType` to maintain actual network type. `networkType`: `None`, `Mobile`, `MobileRoaming`, `WiFi`, `Other`
`sent_bytes` | Total number of sent bytes. 
`received_bytes` | Total number of received bytes
`duration` | Total calls duration in seconds
