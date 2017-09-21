Returns network data usage statistics.  
Can be called before authorization.

```lua
getNetworkStatistics(only_current)  
```

Field|Type|Description  
-----|----|-----------  
`only_current` | Bool | If true, returns only data for the current library launch    

## Example
  
  * Get current network data usage statistics.  
  
  ```lua
  getNetworkStatistics(1)  
  ```
  
  Response:
  
  ```js
  {
    _ = "networkStatistics",
    entries = {
      [0] = {
        _ = "networkStatisticsEntryFile",
        file_type = {
          _ = "fileTypeNone"
        },
        network_type = {
          _ = "networkTypeOther"
        },
        received_bytes = 1292,
        sent_bytes = 476
      }
    },
    since_date = 1505744066
  }
  ```
