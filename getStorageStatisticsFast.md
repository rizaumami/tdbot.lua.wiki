Quickly returns approximate storage usage statistics.

```lua
getStorageStatisticsFast()
```

## Example
  
* get approximate storage usage statistics.
  
  ```lua
  getStorageStatisticsFast()
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "storageStatisticsFast",
    database_size = 5764236,
    file_count = 189,
    files_size = 229815
  }  
  ```  
