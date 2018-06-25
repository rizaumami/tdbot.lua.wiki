Returns a list of trending sticker sets. 

```lua
getTrendingStickerSets(callback, data)
```

## Example

* Get list of trending sticker sets.  
  
  ```lua
  getTrendingStickerSets()
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "stickerSets",
    sets = {
      {
        ["@type"] = "stickerSetInfo",
        covers = {
          [0] = {
            ["@type"] = "sticker",
            emoji = "😂",
            height = 512,
            is_mask = false,
            set_id = "510461497399312390",
            sticker = {
              ["@type"] = "file",
              expected_size = 60262,
              id = 5,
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
                id = "CAADAgADawEAAgeGFQf-2Bs6VpjnVAI",
                is_uploading_active = false,
                is_uploading_completed = true,
                uploaded_size = 60262
              },
              size = 60262
            },
            thumbnail = {
              ["@type"] = "photoSize",
              height = 128,
              photo = {
                ["@type"] = "file",
                expected_size = 8896,
                id = 6,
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
                  id = "AAQCABMTp0MOAAS0PKXibEPBySeRAAIC",
                  is_uploading_active = false,
                  is_uploading_completed = true,
                  uploaded_size = 8896
                },
                size = 8896
              },
              type = "s",
              width = 128
            },
            width = 512
          }
        },
        id = "510461497399312390",
        is_archived = false,
        is_installed = false,
        is_masks = false,
        is_official = false,
        is_viewed = true,
        name = "Rich_Uncle",
        size = 40,
        title = "Monopoly"
      },
      {
        ["@type"] = "stickerSetInfo",
        covers = {
          [0] = {
            ["@type"] = "sticker",
            emoji = "😂",
            height = 512,
            is_mask = false,
            set_id = "677815138606120968",
            sticker = {
              ["@type"] = "file",
              expected_size = 51556,
              id = 7,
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
                id = "CAADAgADhgIAAkcVaAmAJ7NbemcocAI",
                is_uploading_active = false,
                is_uploading_completed = true,
                uploaded_size = 51556
              },
              size = 51556
            },
            thumbnail = {
              ["@type"] = "photoSize",
              height = 128,
              photo = {
                ["@type"] = "file",
                expected_size = 7742,
                id = 8,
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
                  id = "AAQCABNMf5oOAATYSiikeC0q57JxAAIC",
                  is_uploading_active = false,
                  is_uploading_completed = true,
                  uploaded_size = 7742
                },
                size = 7742
              },
              type = "s",
              width = 128
            },
            width = 512
          }
        },
        id = "677815138606120968",
        is_archived = false,
        is_installed = false,
        is_masks = false,
        is_official = false,
        is_viewed = true,
        name = "DonutAndCoffee",
        size = 40,
        title = "Donut and Coffee"
      },
      {
        ["@type"] = "stickerSetInfo",
        covers = {
          [0] = {
            ["@type"] = "sticker",
            emoji = "😂",
            height = 512,
            is_mask = false,
            set_id = "765673509304139782",
            sticker = {
              ["@type"] = "file",
              expected_size = 30900,
              id = 9,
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
                id = "CAADAgAD1gEAAzigCu-amghTZZtPAg",
                is_uploading_active = false,
                is_uploading_completed = true,
                uploaded_size = 30900
              },
              size = 30900
            },
            thumbnail = {
              ["@type"] = "photoSize",
              height = 128,
              photo = {
                ["@type"] = "file",
                expected_size = 4982,
                id = 10,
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
                  id = "AAQCABPvdkMOAAQMPxuLmCmcOrOOAAIC",
                  is_uploading_active = false,
                  is_uploading_completed = true,
                  uploaded_size = 4982
                },
                size = 4982
              },
              type = "s",
              width = 128
            },
            width = 512
          }
        },
        id = "765673509304139782",
        is_archived = false,
        is_installed = false,
        is_masks = false,
        is_official = false,
        is_viewed = true,
        name = "Belfort",
        size = 30,
        title = "Belfort"
      },
      {
        ["@type"] = "stickerSetInfo",
        covers = {
          [0] = {
            ["@type"] = "sticker",
            emoji = "😂",
            height = 512,
            is_mask = false,
            set_id = "778160933443731474",
            sticker = {
              ["@type"] = "file",
              expected_size = 45566,
              id = 11,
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
                id = "CAADAgAD3gMAAj-VzAorUmE_XojTGgI",
                is_uploading_active = false,
                is_uploading_completed = true,
                uploaded_size = 45566
              },
              size = 45566
            },
            thumbnail = {
              ["@type"] = "photoSize",
              height = 128,
              photo = {
                ["@type"] = "file",
                expected_size = 6494,
                id = 12,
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
                  id = "AAQCABM90DgOAAQHZPBEImhnN_OIAAIC",
                  is_uploading_active = false,
                  is_uploading_completed = true,
                  uploaded_size = 6494
                },
                size = 6494
              },
              type = "s",
              width = 128
            },
            width = 512
          }
        },
        id = "778160933443731474",
        is_archived = false,
        is_installed = false,
        is_masks = false,
        is_official = false,
        is_viewed = true,
        name = "LadyMarie",
        size = 35,
        title = "Lady Marie"
      },
      {
        ["@type"] = "stickerSetInfo",
        covers = {
          [0] = {
            ["@type"] = "sticker",
            emoji = "😂",
            height = 467,
            is_mask = false,
            set_id = "788973651050364939",
            sticker = {
              ["@type"] = "file",
              expected_size = 34302,
              id = 13,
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
                id = "CAADAgADrAIAAlv_8goWCCEVDCQ4TwI",
                is_uploading_active = false,
                is_uploading_completed = true,
                uploaded_size = 34302
              },
              size = 34302
            },
            thumbnail = {
              ["@type"] = "photoSize",
              height = 117,
              photo = {
                ["@type"] = "file",
                expected_size = 5468,
                id = 14,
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
                  id = "AAQCABPgt0MOAASiV30O_dwZfVJ2AAIC",
                  is_uploading_active = false,
                  is_uploading_completed = true,
                  uploaded_size = 5468
                },
                size = 5468
              },
              type = "s",
              width = 128
            },
            width = 512
          }
        },
        id = "788973651050364939",
        is_archived = false,
        is_installed = false,
        is_masks = false,
        is_official = false,
        is_viewed = true,
        name = "I_am_Beerman",
        size = 25,
        title = "Beerman"
      },
      {
        ["@type"] = "stickerSetInfo",
        covers = {
          [0] = {
            ["@type"] = "sticker",
            emoji = "😂",
            height = 512,
            is_mask = false,
            set_id = "794326550395748357",
            sticker = {
              ["@type"] = "file",
              expected_size = 48152,
              id = 15,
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
                id = "CAADAgADSAEAAsoDBgsnwWZECkjcVwI",
                is_uploading_active = false,
                is_uploading_completed = true,
                uploaded_size = 48152
              },
              size = 48152
            },
            thumbnail = {
              ["@type"] = "photoSize",
              height = 128,
              photo = {
                ["@type"] = "file",
                expected_size = 7476,
                id = 16,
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
                  id = "AAQCABMSY7cNAASoRkYIKqwAASgvmAACAg",
                  is_uploading_active = false,
                  is_uploading_completed = true,
                  uploaded_size = 7476
                },
                size = 7476
              },
              type = "s",
              width = 128
            },
            width = 512
          }
        },
        id = "794326550395748357",
        is_archived = false,
        is_installed = false,
        is_masks = false,
        is_official = false,
        is_viewed = true,
        name = "BenTheBee",
        size = 30,
        title = "Ben The Bee"
      },
      {
        ["@type"] = "stickerSetInfo",
        covers = {
          [0] = {
            ["@type"] = "sticker",
            emoji = "😂",
            height = 512,
            is_mask = false,
            set_id = "794326550395748358",
            sticker = {
              ["@type"] = "file",
              expected_size = 47028,
              id = 17,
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
                id = "CAADAgADbAEAAsoDBgsyBkSeHsYP5gI",
                is_uploading_active = false,
                is_uploading_completed = true,
                uploaded_size = 47028
              },
              size = 47028
            },
            thumbnail = {
              ["@type"] = "photoSize",
              height = 128,
              photo = {
                ["@type"] = "file",
                expected_size = 7290,
                id = 18,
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
                  id = "AAQCABOlKhAOAARZeoOfHtB4Pt2TAAIC",
                  is_uploading_active = false,
                  is_uploading_completed = true,
                  uploaded_size = 7290
                },
                size = 7290
              },
              type = "s",
              width = 128
            },
            width = 512
          }
        },
        id = "794326550395748358",
        is_archived = false,
        is_installed = false,
        is_masks = false,
        is_official = false,
        is_viewed = true,
        name = "MillionaireFox",
        size = 35,
        title = "Millionaire Fox"
      },
      {
        ["@type"] = "stickerSetInfo",
        covers = {
          [0] = {
            ["@type"] = "sticker",
            emoji = "😂",
            height = 512,
            is_mask = false,
            set_id = "822095790297055240",
            sticker = {
              ["@type"] = "file",
              expected_size = 56012,
              id = 19,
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
                id = "CAADAgADbgIAAsSraAtNAcF1u_34ywI",
                is_uploading_active = false,
                is_uploading_completed = true,
                uploaded_size = 56012
              },
              size = 56012
            },
            thumbnail = {
              ["@type"] = "photoSize",
              height = 128,
              photo = {
                ["@type"] = "file",
                expected_size = 7344,
                id = 20,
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
                  id = "AAQCABM-RksNAARoU2w1vnmE3l26AQABAg",
                  is_uploading_active = false,
                  is_uploading_completed = true,
                  uploaded_size = 7344
                },
                size = 7344
              },
              type = "s",
              width = 128
            },
            width = 512
          }
        },
        id = "822095790297055240",
        is_archived = false,
        is_installed = false,
        is_masks = false,
        is_official = false,
        is_viewed = true,
        name = "FairyKyute",
        size = 35,
        title = "Fairy"
      },
      {
        ["@type"] = "stickerSetInfo",
        covers = {
          [0] = {
            ["@type"] = "sticker",
            emoji = "😂",
            height = 512,
            is_mask = false,
            set_id = "1056677446486589448",
            sticker = {
              ["@type"] = "file",
              expected_size = 44652,
              id = 21,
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
                id = "CAADAgADegEAAooSqg7MDFOqbgkFdQI",
                is_uploading_active = false,
                is_uploading_completed = true,
                uploaded_size = 44652
              },
              size = 44652
            },
            thumbnail = {
              ["@type"] = "photoSize",
              height = 128,
              photo = {
                ["@type"] = "file",
                expected_size = 6282,
                id = 22,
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
                  id = "AAQCABMog5oOAASVIaiDzRs1AAGvdQACAg",
                  is_uploading_active = false,
                  is_uploading_completed = true,
                  uploaded_size = 6282
                },
                size = 6282
              },
              type = "s",
              width = 128
            },
            width = 512
          }
        },
        id = "1056677446486589448",
        is_archived = false,
        is_installed = false,
        is_masks = false,
        is_official = false,
        is_viewed = true,
        name = "KermitTheMuppetShow",
        size = 21,
        title = "Kermit the Frog"
      },
      {
        ["@type"] = "stickerSetInfo",
        covers = {
          [0] = {
            ["@type"] = "sticker",
            emoji = "😂",
            height = 512,
            is_mask = false,
            set_id = "1068685509326274574",
            sticker = {
              ["@type"] = "file",
              expected_size = 54242,
              id = 23,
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
                id = "CAADAgADHAIAAs-71A7nEFmE1UGqKgI",
                is_uploading_active = false,
                is_uploading_completed = true,
                uploaded_size = 54242
              },
              size = 54242
            },
            thumbnail = {
              ["@type"] = "photoSize",
              height = 128,
              photo = {
                ["@type"] = "file",
                expected_size = 7920,
                id = 24,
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
                  id = "AAQCABPyn0MOAAS0rIiwPDeZmiqAAAIC",
                  is_uploading_active = false,
                  is_uploading_completed = true,
                  uploaded_size = 7920
                },
                size = 7920
              },
              type = "s",
              width = 128
            },
            width = 512
          }
        },
        id = "1068685509326274574",
        is_archived = false,
        is_installed = false,
        is_masks = false,
        is_official = false,
        is_viewed = true,
        name = "SneakySnakie",
        size = 35,
        title = "Sneaky Snakie"
      },
      {
        ["@type"] = "stickerSetInfo",
        covers = {
          [0] = {
            ["@type"] = "sticker",
            emoji = "😂",
            height = 512,
            is_mask = false,
            set_id = "110438048860209165",
            sticker = {
              ["@type"] = "file",
              expected_size = 53334,
              id = 25,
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
                id = "CAADAgAD7QUAAtJaiAFgqZt-9oIgRAI",
                is_uploading_active = false,
                is_uploading_completed = true,
                uploaded_size = 53334
              },
              size = 53334
            },
            thumbnail = {
              ["@type"] = "photoSize",
              height = 128,
              photo = {
                ["@type"] = "file",
                expected_size = 7948,
                id = 26,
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
                  id = "AAQCABPKr0MOAAQE98HmdmaHHOiTAAIC",
                  is_uploading_active = false,
                  is_uploading_completed = true,
                  uploaded_size = 7948
                },
                size = 7948
              },
              type = "s",
              width = 128
            },
            width = 512
          }
        },
        id = "110438048860209165",
        is_archived = false,
        is_installed = false,
        is_masks = false,
        is_official = false,
        is_viewed = true,
        name = "CryptoHamster",
        size = 25,
        title = "Crypto Hamster"
      },
      {
        ["@type"] = "stickerSetInfo",
        covers = {
          [0] = {
            ["@type"] = "sticker",
            emoji = "😂",
            height = 512,
            is_mask = false,
            set_id = "1153520807163461636",
            sticker = {
              ["@type"] = "file",
              expected_size = 35478,
              id = 27,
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
                id = "CAADAgADogADECECEMa1U5u-VL84Ag",
                is_uploading_active = false,
                is_uploading_completed = true,
                uploaded_size = 35478
              },
              size = 35478
            },
            thumbnail = {
              ["@type"] = "photoSize",
              height = 128,
              photo = {
                ["@type"] = "file",
                expected_size = 5874,
                id = 28,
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
                  id = "AAQCABMjcZoOAAQtBwQI8DFb4mNtAAIC",
                  is_uploading_active = false,
                  is_uploading_completed = true,
                  uploaded_size = 5874
                },
                size = 5874
              },
              type = "s",
              width = 128
            },
            width = 512
          }
        },
        id = "1153520807163461636",
        is_archived = false,
        is_installed = false,
        is_masks = false,
        is_official = false,
        is_viewed = true,
        name = "PinkPussyCat",
        size = 40,
        title = "Pussy Cat"
      },
      {
        ["@type"] = "stickerSetInfo",
        covers = {
          [0] = {
            ["@type"] = "sticker",
            emoji = "🤣",
            height = 512,
            is_mask = false,
            set_id = "151353307481243660",
            sticker = {
              ["@type"] = "file",
              expected_size = 44150,
              id = 29,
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
                id = "CAADAgADEAgAAgi3GQL9YQyT_kBpQwI",
                is_uploading_active = false,
                is_uploading_completed = true,
                uploaded_size = 44150
              },
              size = 44150
            },
            thumbnail = {
              ["@type"] = "photoSize",
              height = 128,
              photo = {
                ["@type"] = "file",
                expected_size = 6284,
                id = 30,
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
                  id = "AAQCABOz8wYOAASRxxK9rws8gCYpAAIC",
                  is_uploading_active = false,
                  is_uploading_completed = true,
                  uploaded_size = 6284
                },
                size = 6284
              },
              type = "s",
              width = 112
            },
            width = 449
          }
        },
        id = "151353307481243660",
        is_archived = false,
        is_installed = false,
        is_masks = false,
        is_official = false,
        is_viewed = true,
        name = "DCHAV",
        size = 30,
        title = "DC"
      },
      {
        ["@type"] = "stickerSetInfo",
        covers = {
          [0] = {
            ["@type"] = "sticker",
            emoji = "😂",
            height = 512,
            is_mask = false,
            set_id = "336920350212227091",
            sticker = {
              ["@type"] = "file",
              expected_size = 55256,
              id = 31,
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
                id = "CAADAgADHQUAAkb7rATkVGb8GbagTwI",
                is_uploading_active = false,
                is_uploading_completed = true,
                uploaded_size = 55256
              },
              size = 55256
            },
            thumbnail = {
              ["@type"] = "photoSize",
              height = 128,
              photo = {
                ["@type"] = "file",
                expected_size = 7544,
                id = 32,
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
                  id = "AAQCABOKhJoOAATezOzSaAF8-yNQAAIC",
                  is_uploading_active = false,
                  is_uploading_completed = true,
                  uploaded_size = 7544
                },
                size = 7544
              },
              type = "s",
              width = 128
            },
            width = 512
          }
        },
        id = "336920350212227091",
        is_archived = false,
        is_installed = false,
        is_masks = false,
        is_official = false,
        is_viewed = true,
        name = "ElizabethSteampunk",
        size = 35,
        title = "Elizabeth"
      },
      {
        ["@type"] = "stickerSetInfo",
        covers = {
          [0] = {
            ["@type"] = "sticker",
            emoji = "😂",
            height = 512,
            is_mask = false,
            set_id = "365630041922469905",
            sticker = {
              ["@type"] = "file",
              expected_size = 56146,
              id = 33,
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
                id = "CAADAgADCgYAApb6EgW8CiYn7MhRWAI",
                is_uploading_active = false,
                is_uploading_completed = true,
                uploaded_size = 56146
              },
              size = 56146
            },
            thumbnail = {
              ["@type"] = "photoSize",
              height = 128,
              photo = {
                ["@type"] = "file",
                expected_size = 7760,
                id = 34,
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
                  id = "AAQCABMsi5oOAATXbQTUh4VVpLViAAIC",
                  is_uploading_active = false,
                  is_uploading_completed = true,
                  uploaded_size = 7760
                },
                size = 7760
              },
              type = "s",
              width = 128
            },
            width = 512
          }
        },
        id = "365630041922469905",
        is_archived = false,
        is_installed = false,
        is_masks = false,
        is_official = false,
        is_viewed = true,
        name = "Bestcoin",
        size = 35,
        title = "Above the Sky"
      },
      [0] = {
        ["@type"] = "stickerSetInfo",
        covers = {
          [0] = {
            ["@type"] = "sticker",
            emoji = "😂",
            height = 512,
            is_mask = false,
            set_id = "499916253176004624",
            sticker = {
              ["@type"] = "file",
              expected_size = 39822,
              id = 3,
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
                id = "CAADAgADUgkAAi8P8AbgnZX3kWrOkAI",
                is_uploading_active = false,
                is_uploading_completed = true,
                uploaded_size = 39822
              },
              size = 39822
            },
            thumbnail = {
              ["@type"] = "photoSize",
              height = 128,
              photo = {
                ["@type"] = "file",
                expected_size = 5736,
                id = 4,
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
                  id = "AAQCABNOjpoOAAQ5oH5cz7J2-u1kAAIC",
                  is_uploading_active = false,
                  is_uploading_completed = true,
                  uploaded_size = 5736
                },
                size = 5736
              },
              type = "s",
              width = 128
            },
            width = 512
          }
        },
        id = "499916253176004624",
        is_archived = false,
        is_installed = false,
        is_masks = false,
        is_official = false,
        is_viewed = true,
        name = "MathildaLando",
        size = 35,
        title = "Mathilda"
      }
    },
    total_count = 16
  }
  ```
