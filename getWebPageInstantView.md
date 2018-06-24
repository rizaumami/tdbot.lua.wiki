Returns an instant view version of a web page if available.  
Returns a 404 error if the web page has no instant view page.

```lua
getWebPageInstantView(url, force_full, callback, data)
```

Field|Type|Description  
-----|----|-----------  
`url` | string | The web page URL.
`force_full` | Bool | If true, the full instant view for the web page will be returned. 

## Example
  
* Get an instant view version of `https://arstechnica.com/information-technology/2017/09/bluetooth-bugs-open-billions-of-devices-to-attacks-no-clicking-required/` if available. 
  
  ```lua
  getWebPageInstantView('https://arstechnica.com/information-technology/2017/09/bluetooth-bugs-open-billions-of-devices-to-attacks-no-clicking-required/')
  ```
  
  Response:
  
  ```js
  {
    ["@type"] = "webPageInstantView",
    is_full = true,
    page_blocks = {
      {
        ["@type"] = "pageBlockCover",
        cover = {
          ["@type"] = "pageBlockPhoto",
          caption = {
            ["@type"] = "richTextUrl",
            text = {
              ["@type"] = "richTextPlain",
              text = "Ford Asia Pacific"
            },
            url = "https://www.flickr.com/photos/fordapa/8118586180/"
          },
          photo = {
            ["@type"] = "photo",
            has_stickers = false,
            id = "532580703984515244",
            sizes = {
              {
                ["@type"] = "photoSize",
                height = 60,
                photo = {
                  ["@type"] = "file",
                  expected_size = 1367,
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
                    id = "AgADBAADrHg5G1QbZAfi49OcQC5IPatK-hkABFOY92BRC0SsIJsAAgI",
                    is_uploading_active = false,
                    is_uploading_completed = true,
                    uploaded_size = 1367
                  },
                  size = 1367
                },
                type = "s",
                width = 90
              },
              {
                ["@type"] = "photoSize",
                height = 214,
                photo = {
                  ["@type"] = "file",
                  expected_size = 13897,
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
                    id = "AgADBAADrHg5G1QbZAfi49OcQC5IPatK-hkABGQTHCBKMc7HIZsAAgI",
                    is_uploading_active = false,
                    is_uploading_completed = true,
                    uploaded_size = 13897
                  },
                  size = 13897
                },
                type = "m",
                width = 320
              },
              {
                ["@type"] = "photoSize",
                height = 534,
                photo = {
                  ["@type"] = "file",
                  expected_size = 50925,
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
                    id = "AgADBAADrHg5G1QbZAfi49OcQC5IPatK-hkABK1ZeySkJQy8I5sAAgI",
                    is_uploading_active = false,
                    is_uploading_completed = true,
                    uploaded_size = 50925
                  },
                  size = 50925
                },
                type = "x",
                width = 800
              },
              {
                ["@type"] = "photoSize",
                height = 683,
                photo = {
                  ["@type"] = "file",
                  expected_size = 71856,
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
                    id = "AgADBAADrHg5G1QbZAfi49OcQC5IPatK-hkABJajj8M_SfOvIpsAAgI",
                    is_uploading_active = false,
                    is_uploading_completed = true,
                    uploaded_size = 71856
                  },
                  size = 71856
                },
                type = "y",
                width = 1024
              }
            }
          }
        }
      },
      {
        ["@type"] = "pageBlockTitle",
        title = {
          ["@type"] = "richTextPlain",
          text = "Billions of devices imperiled by new clickless Bluetooth attack"
        }
      },
      {
        ["@type"] = "pageBlockSubtitle",
        subtitle = {
          ["@type"] = "richTextPlain",
          text = "BlueBorne exploit works against unpatched devices running Android, Linux, or Windows."
        }
      },
      {
        ["@type"] = "pageBlockAuthorDate",
        author = {
          ["@type"] = "richTextPlain",
          text = "Dan Goodin"
        },
        publish_date = 1505221230
      },
      {
        ["@type"] = "pageBlockParagraph",
        text = {
          ["@type"] = "richTextPlain",
          text = "Over the past decade, Bluetooth has become almost the default way for billions of devices to exchange data over short distances, allowing PCs and tablets to transfer audio to speakers and phones to zap pictures to nearby computers. Now, researchers have devised an attack that uses the wireless technology to hack a wide range of devices, including those running Android, Linux, and, until a patch became available in July, Windows."
        }
      },
      {
        ["@type"] = "pageBlockParagraph",
        text = {
          ["@type"] = "richTexts",
          texts = {
            {
              ["@type"] = "richTextPlain",
              text = "BlueBorne, as the "
            },
            {
              ["@type"] = "richTextUrl",
              text = {
                ["@type"] = "richTextPlain",
                text = "researchers have dubbed their attack"
              },
              url = "http://go.armis.com/hubfs/BlueBorne%20Technical%20White%20Paper.pdf"
            },
            {
              ["@type"] = "richTextPlain",
              text = ", is notable for its unusual reach and effectiveness. Virtually any Android, Linux, or Windows device that hasn't been recently patched and has Bluetooth turned on can be compromised by an attacking device within 32 feet. It doesn't require device users to click on any links, connect to a rogue Bluetooth device, or take any other action, short of leaving Bluetooth on. The exploit process is generally very fast, requiring no more than 10 seconds to complete, and it works even when the targeted device is already connected to another Bluetooth-enabled device."
            }
          }
        }
      },
      {
        ["@type"] = "pageBlockParagraph",
        text = {
          ["@type"] = "richTextPlain",
          text = "\"Just by having Bluetooth on, we can get malicious code on your device,\" Nadir Izrael, CTO and cofounder of security firm Armis, told Ars. \"BlueBorne abuses the fact that when Bluetooth is on, all of these devices are always listening for connections.\""
        }
      },
      {
        ["@type"] = "pageBlockHeader",
        header = {
          ["@type"] = "richTextPlain",
          text = "Patch now, if you haven't already"
        }
      },
      {
        ["@type"] = "pageBlockParagraph",
        text = {
          ["@type"] = "richTextPlain",
          text = "Microsoft patched the vulnerabilities in July during the company's regularly scheduled Patch Tuesday. Company officials, however, didn't disclose the patch or the underlying vulnerabilities at the time. A Microsoft representative said Windows Phone was never vulnerable. Google, meanwhile, provided device manufacturers with a patch last month. It plans to make the patch available starting today for users of the Pixel XL and other Google-branded phones, but if past security bulletins are any guide, it may take weeks before over-the-air fixes are available to all users. Izrael said he expects Linux maintainers to release a fix soon. Apple's iOS prior to version 10 was also vulnerable."
        }
      },
      {
        ["@type"] = "pageBlockParagraph",
        text = {
          ["@type"] = "richTextPlain",
          text = "The attack is most potent against Android and Linux devices, because the Bluetooth implementations in both operating systems are vulnerable to memory corruption exploits that execute virtually any code of the hacker's choosing. The Bluetooth functionality in both OSes also runs with high system privileges, allowing the resulting infection to access sensitive system resources and survive multiple reboots."
        }
      },
      {
        ["@type"] = "pageBlockParagraph",
        text = {
          ["@type"] = "richTexts",
          texts = {
            {
              ["@type"] = "richTextPlain",
              text = "Surprisingly, the majority of Linux devices on the market today don't use "
            },
            {
              ["@type"] = "richTextUrl",
              text = {
                ["@type"] = "richTextPlain",
                text = "address space layout randomization"
              },
              url = "https://en.wikipedia.org/wiki/Address_space_layout_randomization"
            },
            {
              ["@type"] = "richTextPlain",
              text = " or similar protections to lessen the damage of BlueBorne's underlying "
            },
            {
              ["@type"] = "richTextUrl",
              text = {
                ["@type"] = "richTextPlain",
                text = "buffer overflow"
              },
              url = "https://arstechnica.com/information-technology/2015/08/how-security-flaws-work-the-buffer-overflow/"
            },
            {
              ["@type"] = "richTextPlain",
              text = " exploit, Armis Head of Research Ben Seri said. That makes the code-execution attack on that OS \"highly reliable.\" Android, by contrast, does use ASLR, but Armis was able to bypass the protection by exploiting a separate vulnerability in the Android implementation of Bluetooth that leaks memory locations where key processes are running. BlueBorne also massages Android memory in a way that further lessens the protection offered by ASLR. The result: Blueborne can carry out remote code-execution attacks on both OSes that are both stealthy and reliable."
            }
          }
        }
      },
      {
        ["@type"] = "pageBlockParagraph",
        text = {
          ["@type"] = "richTextPlain",
          text = "Armis researchers haven't confirmed that code execution is possible against Windows' unpatched Bluetooth implementation, but they were able to carry out other attacks. The most significant one allows hackers to intercept all network traffic sent to and from the targeted Windows computer and to modify that data at will. That means attackers could use BlueBorne to bypass personal and corporate firewalls and exfiltrate sensitive data and possibly modify or otherwise tamper with it while it's in transit. The Android implementation is vulnerable to the same attack."
        }
      },
      {
        ["@type"] = "pageBlockParagraph",
        text = {
          ["@type"] = "richTextPlain",
          text = "The following three videos demonstrate the attacks against Android, Linux, and Windows respectively:"
        }
      },
      {
        ["@type"] = "pageBlockEmbedded",
        allow_scrolling = false,
        caption = {
          ["@type"] = "richTextPlain",
          text = "BlueBorne—Android Take Over Demo."
        },
        height = 450,
        html = "",
        is_full_width = true,
        poster_photo = {
          ["@type"] = "photo",
          has_stickers = false,
          id = "532581936640129387",
          sizes = {
            {
              ["@type"] = "photoSize",
              height = 51,
              photo = {
                ["@type"] = "file",
                expected_size = 790,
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
                  id = "AgADBAADa3k5G3McZAeTSK_hvyghpgwW4xkABKq6oaOnitskj50BAAEC",
                  is_uploading_active = false,
                  is_uploading_completed = true,
                  uploaded_size = 790
                },
                size = 790
              },
              type = "s",
              width = 90
            },
            {
              ["@type"] = "photoSize",
              height = 180,
              photo = {
                ["@type"] = "file",
                expected_size = 6893,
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
                  id = "AgADBAADa3k5G3McZAeTSK_hvyghpgwW4xkABE7NCZ2BaI40kJ0BAAEC",
                  is_uploading_active = false,
                  is_uploading_completed = true,
                  uploaded_size = 6893
                },
                size = 6893
              },
              type = "m",
              width = 320
            },
            {
              ["@type"] = "photoSize",
              height = 450,
              photo = {
                ["@type"] = "file",
                expected_size = 21452,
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
                  id = "AgADBAADa3k5G3McZAeTSK_hvyghpgwW4xkABDxwT2Sz4lDTkZ0BAAEC",
                  is_uploading_active = false,
                  is_uploading_completed = true,
                  uploaded_size = 21452
                },
                size = 21452
              },
              type = "x",
              width = 800
            },
            {
              ["@type"] = "photoSize",
              height = 720,
              photo = {
                ["@type"] = "file",
                expected_size = 38210,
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
                  id = "AgADBAADa3k5G3McZAeTSK_hvyghpgwW4xkABOnmK3jF2qBMkp0BAAEC",
                  is_uploading_active = false,
                  is_uploading_completed = true,
                  uploaded_size = 38210
                },
                size = 38210
              },
              type = "y",
              width = 1280
            }
          }
        },
        url = "https://www.youtube.com/embed/Az-l90RCns8",
        width = 640
      },
      {
        ["@type"] = "pageBlockEmbedded",
        allow_scrolling = false,
        caption = {
          ["@type"] = "richTextPlain",
          text = "Linux Take Over Demo."
        },
        height = 450,
        html = "",
        is_full_width = true,
        poster_photo = {
          ["@type"] = "photo",
          has_stickers = false,
          id = "532576786974341248",
          sizes = {
            {
              ["@type"] = "photoSize",
              height = 51,
              photo = {
                ["@type"] = "file",
                expected_size = 777,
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
                  id = "AgADBAADgHg5G8QXZAdiQ2zSM8bUJNnl-RkABIscpfZ6AALKIZwAAgI",
                  is_uploading_active = false,
                  is_uploading_completed = true,
                  uploaded_size = 777
                },
                size = 777
              },
              type = "s",
              width = 90
            },
            {
              ["@type"] = "photoSize",
              height = 180,
              photo = {
                ["@type"] = "file",
                expected_size = 6527,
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
                  id = "AgADBAADgHg5G8QXZAdiQ2zSM8bUJNnl-RkABL5ON3itUhihIJwAAgI",
                  is_uploading_active = false,
                  is_uploading_completed = true,
                  uploaded_size = 6527
                },
                size = 6527
              },
              type = "m",
              width = 320
            },
            {
              ["@type"] = "photoSize",
              height = 450,
              photo = {
                ["@type"] = "file",
                expected_size = 20465,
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
                  id = "AgADBAADgHg5G8QXZAdiQ2zSM8bUJNnl-RkABDRmIKRXb9UVIpwAAgI",
                  is_uploading_active = false,
                  is_uploading_completed = true,
                  uploaded_size = 20465
                },
                size = 20465
              },
              type = "x",
              width = 800
            },
            {
              ["@type"] = "photoSize",
              height = 720,
              photo = {
                ["@type"] = "file",
                expected_size = 36051,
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
                  id = "AgADBAADgHg5G8QXZAdiQ2zSM8bUJNnl-RkABFL8otDPJNoXI5wAAgI",
                  is_uploading_active = false,
                  is_uploading_completed = true,
                  uploaded_size = 36051
                },
                size = 36051
              },
              type = "y",
              width = 1280
            }
          }
        },
        url = "https://www.youtube.com/embed/U7mWeKhd_-A",
        width = 640
      },
      {
        ["@type"] = "pageBlockEmbedded",
        allow_scrolling = false,
        caption = {
          ["@type"] = "richTextPlain",
          text = "BlueBorne - Windows MiTM Demo."
        },
        height = 450,
        html = "",
        is_full_width = true,
        poster_photo = {
          ["@type"] = "photo",
          has_stickers = false,
          id = "532582860058097602",
          sizes = {
            {
              ["@type"] = "photoSize",
              height = 51,
              photo = {
                ["@type"] = "file",
                expected_size = 774,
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
                  id = "AgADBAADwnc5G0odZAdwsNcmP1jiMttY4xkABGRo5nbalpNpl4QBAAEC",
                  is_uploading_active = false,
                  is_uploading_completed = true,
                  uploaded_size = 774
                },
                size = 774
              },
              type = "s",
              width = 90
            },
            {
              ["@type"] = "photoSize",
              height = 180,
              photo = {
                ["@type"] = "file",
                expected_size = 6488,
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
                  id = "AgADBAADwnc5G0odZAdwsNcmP1jiMttY4xkABE9EIYLwhnqJmIQBAAEC",
                  is_uploading_active = false,
                  is_uploading_completed = true,
                  uploaded_size = 6488
                },
                size = 6488
              },
              type = "m",
              width = 320
            },
            {
              ["@type"] = "photoSize",
              height = 450,
              photo = {
                ["@type"] = "file",
                expected_size = 20723,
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
                  id = "AgADBAADwnc5G0odZAdwsNcmP1jiMttY4xkABOOfY2q-In5BmYQBAAEC",
                  is_uploading_active = false,
                  is_uploading_completed = true,
                  uploaded_size = 20723
                },
                size = 20723
              },
              type = "x",
              width = 800
            },
            {
              ["@type"] = "photoSize",
              height = 720,
              photo = {
                ["@type"] = "file",
                expected_size = 36567,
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
                  id = "AgADBAADwnc5G0odZAdwsNcmP1jiMttY4xkABPXn0rQj55QCmoQBAAEC",
                  is_uploading_active = false,
                  is_uploading_completed = true,
                  uploaded_size = 36567
                },
                size = 36567
              },
              type = "y",
              width = 1280
            }
          }
        },
        url = "https://www.youtube.com/embed/QrHbZPO9Rnc",
        width = 640
      },
      {
        ["@type"] = "pageBlockParagraph",
        text = {
          ["@type"] = "richTextPlain",
          text = "In all, Armis researchers uncovered eight Bluetooth-related vulnerabilities in Android, Linux, Windows, and iOS. The researchers consider three of the flaws to be critical. The researchers reported them to Google, Microsoft, and Apple in April and to Linux Maintainers in August. All parties agreed to keep the findings confidential until today's coordinated disclosure. The vulnerabilities for Android are indexed as CVE-2017-0781, CVE-2017-0782, CVE-2017-0783, and CVE-2017-0785; the vulnerabilities for Linux are CVE-2017-1000251 and CVE-2017-1000250; the vulnerability for Windows is CVE-2017-8628; the designation for iOS vulnerability wasn't immediately available."
        }
      },
      {
        ["@type"] = "pageBlockParagraph",
        text = {
          ["@type"] = "richTexts",
          texts = {
            {
              ["@type"] = "richTextPlain",
              text = "Up until now, Bluetooth has been notable for the dearth of critical vulnerabilities found in the specification or in its many implementations, with Armis being aware of only one code-execution flaw, in Windows, one that "
            },
            {
              ["@type"] = "richTextUrl",
              text = {
                ["@type"] = "richTextPlain",
                text = "Microsoft fixed in 2011"
              },
              url = "https://support.microsoft.com/en-us/help/2566220/ms11-053-vulnerability-in-bluetooth-stack-could-allow-remote-code-exec"
            },
            {
              ["@type"] = "richTextPlain",
              text = ". The Armis researchers, however, said they believe there are likely many more overlooked critical bugs that remain to be found."
            }
          }
        }
      },
      {
        ["@type"] = "pageBlockParagraph",
        text = {
          ["@type"] = "richTexts",
          texts = {
            {
              ["@type"] = "richTextPlain",
              text = "The vulnerabilities are coming to light a few months after two independent reports—one "
            },
            {
              ["@type"] = "richTextUrl",
              text = {
                ["@type"] = "richTextPlain",
                text = "in April from Google's Project Zero"
              },
              url = "https://arstechnica.com/information-technology/2017/04/wide-range-of-android-phones-vulnerable-to-device-hijacks-over-wi-fi/"
            },
            {
              ["@type"] = "richTextPlain",
              text = " and the other "
            },
            {
              ["@type"] = "richTextUrl",
              text = {
                ["@type"] = "richTextPlain",
                text = "in July from Exodus Intelligence"
              },
              url = "https://arstechnica.com/information-technology/2017/07/broadcom-chip-bug-opened-1-billion-phones-to-a-wi-fi-hopping-worm-attack/"
            },
            {
              ["@type"] = "richTextPlain",
              text = "—exposed similarly critical vulnerabilities in Wi-Fi chips manufactured by Broadcom. They, too, allowed attacks that were transmitted wirelessly from device to device with no user interaction."
            }
          }
        }
      },
      {
        ["@type"] = "pageBlockParagraph",
        text = {
          ["@type"] = "richTexts",
          texts = {
            {
              ["@type"] = "richTextPlain",
              text = "Typical of most proof-of-concept exploits, the BlueBorne attacks demonstrated in the videos are relatively simple. With more work, Armis researchers said they could probably develop a self-replicating worm that would spread from a single device to other nearby devices that had Bluetooth turned on, and from there those devices would infect other nearby devices in a chain reaction. Such self-replicating exploits could quickly take over huge numbers of devices at conferences, sporting events, or in work places. It has never been a bad idea to keep Bluetooth turned off by default and to turn it on only when needed—at least on Android phones, the "
            },
            {
              ["@type"] = "richTextUrl",
              text = {
                ["@type"] = "richTextPlain",
                text = "large percentage of which still broadcast privacy-compromising MAC addresses"
              },
              url = "https://arstechnica.com/information-technology/2017/03/shielding-mac-addresses-from-stalkers-is-hard-android-is-failing-miserably/"
            },
            {
              ["@type"] = "richTextPlain",
              text = " for anyone within radio range to view. The vulnerabilities reported by Armis now reinforce the wisdom of that advice."
            }
          }
        }
      },
      {
        ["@type"] = "pageBlockParagraph",
        text = {
          ["@type"] = "richTextPlain",
          text = "Dan Guido, a mobile security expert and the CEO of security firm Trail of Bits, told Ars such a worm might be hard to pull off because exploits would have to be customized for the hardware and operating system of each Bluetooth-enabled device. He also downplayed the likelihood of active BlueBorne attacks, noting that there's no indication either of the Broadcom chip vulnerabilities has ever been exploited in the wild."
        }
      },
      {
        ["@type"] = "pageBlockParagraph",
        text = {
          ["@type"] = "richTextPlain",
          text = "Izrael confirmed that BlueBorne exploits would have to be customized for each platform but said the amount of work required to do so would be manageable. The Android exploit Armis has developed, for instance, already works on both a Pixel and Nexus phones."
        }
      },
      {
        ["@type"] = "pageBlockParagraph",
        text = {
          ["@type"] = "richTextPlain",
          text = "\"Any further customization for Android-based devices would be a very simple task,\" he said. What's more: \"An attacker that would want to weaponize these exploits could achieve generic exploits with very little work.\""
        }
      }
    }
  }
  ```
  
