Returns saved animations.

```lua
getSavedAnimations()
```  

## Example

* Get saved animations.
  
  ```lua
  getSavedAnimations()
  ```  
  
  Response:
  
  ```js
  {
    _ = "animations",
    animations = {
      {
        -- animations array --
      },
      [0] = {
        _ = "animation",
        animation = {
          _ = "file",
          id = 2,
          is_being_downloaded = false,
          is_being_uploaded = false,
          local_size = 0,
          path = "",
          persistent_id = "CgADBQADCQADtIohVfgqav7bE2KJAg",
          remote_size = 96053,
          size = 96053
        },
        duration = 21,
        file_name = "tdbot.mp4",
        height = 818,
        mime_type = "video/mp4",
        thumb = {
          _ = "photoSize",
          height = 90,
          photo = {
            _ = "file",
            id = 1,
            is_being_downloaded = false,
            is_being_uploaded = false,
            local_size = 0,
            path = "",
            persistent_id = "AAQFABOdRtAyAAQQQY90mbjoSD5FAAIC",
            remote_size = 893,
            size = 893
          },
          type = "s",
          width = 87
        },
        width = 792
      }
    }
  }
  ```
