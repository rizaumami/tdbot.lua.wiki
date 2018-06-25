Returns saved animations.

```lua
getSavedAnimations(callback, data)
```  

## Example

* Get saved animations.
  
  ```lua
  getSavedAnimations()
  ```  
  
  Response:
  ```js
  {
    ["@type"] = "animations",
    animations = {
      [0] = {
        ["@type"] = "animation",
        animation = {
          ["@type"] = "file",
          expected_size = 89906,
          id = 176,
          ["local"] = {
            ["@type"] = "localFile",
            can_be_deleted = false,
            can_be_downloaded = true,
            downloaded_prefix_size = 0,
            downloaded_size = 0,
            is_downloading_active = false,
            is_downloading_completed = false,
            path = ""
          },
          remote = {
            ["@type"] = "remoteFile",
            id = "CgADBAAD9oEAAu4cZAdMVj7qI9SY5gI",
            is_uploading_active = false,
            is_uploading_completed = true,
            uploaded_size = 89906
          },
          size = 89906
        },
        duration = 3,
        file_name = "giphy.mp4",
        height = 264,
        mime_type = "video/mp4",
        thumbnail = {
          ["@type"] = "photoSize",
          height = 49,
          photo = {
            ["@type"] = "file",
            expected_size = 1980,
            id = 175,
            ["local"] = {
              ["@type"] = "localFile",
              can_be_deleted = false,
              can_be_downloaded = true,
              downloaded_prefix_size = 0,
              downloaded_size = 0,
              is_downloading_active = false,
              is_downloading_completed = false,
              path = ""
            },
            remote = {
              ["@type"] = "remoteFile",
              id = "AAQEABP0WGEZAASV_ulEnlO8qN-yAAIC",
              is_uploading_active = false,
              is_uploading_completed = true,
              uploaded_size = 1980
            },
            size = 1980
          },
          type = "s",
          width = 90
        },
        width = 480
      }
    }
  }
  ```
