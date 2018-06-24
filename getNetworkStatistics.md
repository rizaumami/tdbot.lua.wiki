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
    ["@type"] = "networkStatistics",
    entries = {
      {
        ["@type"] = "networkStatisticsEntryFile",
        file_type = {
          ["@type"] = "fileTypeNone"
        },
        network_type = {
          ["@type"] = "networkTypeOther"
        },
        received_bytes = 1832,
        sent_bytes = 848
      }
    },
    since_date = 1529822268
  }
  ```
