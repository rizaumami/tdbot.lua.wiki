Returns information about a sticker set by its identifier. 

```lua
getStickerSet(set_id, callback, data)
``` 

Field|Type|Description  
-----|----|-----------  
`set_id` | int64 | Identifier of the sticker set.

## Example

* Get information about sticker set `106963033770688513`.
  
  ```lua
  getStickerSet(106963033770688513)
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "stickerSet",
    emojis = {
      {
        ["@type"] = "stickerEmojis",
        emojis = {
          [0] = "☺"
        }
      },
      {
        ["@type"] = "stickerEmojis",
        emojis = {
          [0] = "👌"
        }
      },
      {
        ["@type"] = "stickerEmojis",
        emojis = {
          [0] = "😑"
        }
      },
      [0] = {
        ["@type"] = "stickerEmojis",
        emojis = {
          [0] = "🤔"
        }
      }
    },
    id = "106963033770688513",
    is_archived = false,
    is_installed = false,
    is_masks = false,
    is_official = false,
    is_viewed = true,
    name = "kabayankababayan",
    stickers = {
      {
        ["@type"] = "sticker",
        emoji = "☺️",
        height = 512,
        is_mask = false,
        set_id = "106963033770688513",
        sticker = {
          ["@type"] = "file",
          expected_size = 21696,
          id = 992,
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
            id = "CAADBQADfQMAAlACfAFtN6AMLk0ldQI",
            is_uploading_active = false,
            is_uploading_completed = true,
            uploaded_size = 21696
          },
          size = 21696
        },
        thumbnail = {
          ["@type"] = "photoSize",
          height = 128,
          photo = {
            ["@type"] = "file",
            expected_size = 3492,
            id = 991,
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
              id = "AAQFABOp6MsyAARJVZCf78pQyTc1AAIC",
              is_uploading_active = false,
              is_uploading_completed = true,
              uploaded_size = 3492
            },
            size = 3492
          },
          type = "m",
          width = 71
        },
        width = 285
      },
      {
        ["@type"] = "sticker",
        emoji = "👌",
        height = 512,
        is_mask = false,
        set_id = "106963033770688513",
        sticker = {
          ["@type"] = "file",
          expected_size = 27614,
          id = 995,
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
            id = "CAADBQADfwMAAlACfAGaLLFhuPCP4wI",
            is_uploading_active = false,
            is_uploading_completed = true,
            uploaded_size = 27614
          },
          size = 27614
        },
        thumbnail = {
          ["@type"] = "photoSize",
          height = 128,
          photo = {
            ["@type"] = "file",
            expected_size = 4612,
            id = 996,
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
              id = "AAQFABPtocoyAASEFJzwAAGtuKysAwACAg",
              is_uploading_active = false,
              is_uploading_completed = true,
              uploaded_size = 4612
            },
            size = 4612
          },
          type = "m",
          width = 128
        },
        width = 512
      },
      {
        ["@type"] = "sticker",
        emoji = "😑",
        height = 512,
        is_mask = false,
        set_id = "106963033770688513",
        sticker = {
          ["@type"] = "file",
          expected_size = 26196,
          id = 997,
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
            id = "CAADBQADgAMAAlACfAFhtXqG7gU9hQI",
            is_uploading_active = false,
            is_uploading_completed = true,
            uploaded_size = 26196
          },
          size = 26196
        },
        thumbnail = {
          ["@type"] = "photoSize",
          height = 128,
          photo = {
            ["@type"] = "file",
            expected_size = 4624,
            id = 998,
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
              id = "AAQFABOYkMoyAAS-gsg55MJperYLAAIC",
              is_uploading_active = false,
              is_uploading_completed = true,
              uploaded_size = 4624
            },
            size = 4624
          },
          type = "m",
          width = 128
        },
        width = 512
      },
      [0] = {
        ["@type"] = "sticker",
        emoji = "🤔",
        height = 512,
        is_mask = false,
        set_id = "106963033770688513",
        sticker = {
          ["@type"] = "file",
          expected_size = 31946,
          id = 993,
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
            id = "CAADBQADfAMAAlACfAEv6rD_7YKNPAI",
            is_uploading_active = false,
            is_uploading_completed = true,
            uploaded_size = 31946
          },
          size = 31946
        },
        thumbnail = {
          ["@type"] = "photoSize",
          height = 128,
          photo = {
            ["@type"] = "file",
            expected_size = 5360,
            id = 994,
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
              id = "AAQFABMH98syAASVtpnZW0dNyk0fAAIC",
              is_uploading_active = false,
              is_uploading_completed = true,
              uploaded_size = 5360
            },
            size = 5360
          },
          type = "m",
          width = 128
        },
        width = 512
      }
    },
    title = "kabayankababayan"
  }
  ```
  
