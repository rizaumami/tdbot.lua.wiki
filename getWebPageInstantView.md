Returns web page instant view if available.  
Returns error 404 if web page has no instant view.  

```lua
getWebPageInstantView(uri, force_full)
```

Field|Type|Description  
-----|----|-----------  
`url` | string | Web page URL  
`force_full` | Bool | If true, full web page instant view will be returned    

## Example
  
  * Get web page instant view for `https://arstechnica.com/information-technology/2017/09/bluetooth-bugs-open-billions-of-devices-to-attacks-no-clicking-required/` if available. 
  
  ```lua
  getWebPageInstantView(https://arstechnica.com/information-technology/2017/09/bluetooth-bugs-open-billions-of-devices-to-attacks-no-clicking-required/)
  ```
  
  Response:
  
  ```js
  {
    _ = "webPageInstantView",
    is_full = true,
    page_blocks = {
      {
        _ = "pageBlockTitle",
        title = {
          _ = "richTextPlain",
          text = "Billions of devices imperiled by new clickless Bluetooth attack"
        }
      },
      {
        _ = "pageBlockSubtitle",
        subtitle = {
          _ = "richTextPlain",
          text = "BlueBorne exploit works against unpatched devices running Android, Linux, or Windows."
        }
      },
      {
        _ = "pageBlockAuthorDate",
        author = {
          _ = "richTextPlain",
          text = "Dan Goodin"
        },
        publish_date = 1505221230
      },
      {
        _ = "pageBlockParagraph",
        text = {
          _ = "richTextPlain",
          text = "Over the past decade, Bluetooth has become almost the default way for billions of devices to exchange data over short distances, allowing PCs and tablets to transfer audio to speakers and phones to zap pictures to nearby computers. Now, researchers have devised an attack that uses the wireless technology to hack a wide range of devices, including those running Android, Linux, and, until a patch became available in July, Windows."
        }
      },
      {
        _ = "pageBlockParagraph",
        text = {
          _ = "richTextConcatenation",
          texts = {
            {
              _ = "richTextUrl",
              text = {
                _ = "richTextPlain",
                text = "researchers have dubbed their attack"
              },
              url = "http://go.armis.com/hubfs/BlueBorne%20Technical%20White%20Paper.pdf"
            },
            {
              _ = "richTextPlain",
              text = ", is notable for its unusual reach and effectiveness. Virtually any Android, Linux, or Windows device that hasn't been recently patched and has Bluetooth turned on can be compromised by an attacking device within 32 feet. It doesn't require device users to click on any links, connect to a rogue Bluetooth device, or take any other action, short of leaving Bluetooth on. The exploit process is generally very fast, requiring no more than 10 seconds to complete, and it works even when the targeted device is already connected to another Bluetooth-enabled device."
            },
            [0] = {
              _ = "richTextPlain",
              text = "BlueBorne, as the "
            }
          }
        }
      },
      {
        _ = "pageBlockParagraph",
        text = {
          _ = "richTextPlain",
          text = "\"Just by having Bluetooth on, we can get malicious code on your device,\" Nadir Izrael, CTO and cofounder of security firm Armis, told Ars. \"BlueBorne abuses the fact that when Bluetooth is on, all of these devices are always listening for connections.\""
        }
      },
      {
        _ = "pageBlockHeader",
        header = {
          _ = "richTextPlain",
          text = "Patch now, if you haven't already"
        }
      },
      {
        _ = "pageBlockParagraph",
        text = {
          _ = "richTextPlain",
          text = "Microsoft patched the vulnerabilities in July during the company's regularly scheduled Patch Tuesday. Company officials, however, didn't disclose the patch or the underlying vulnerabilities at the time. A Microsoft representative said Windows Phone was never vulnerable. Google, meanwhile, provided device manufacturers with a patch last month. It plans to make the patch available starting today for users of the Pixel XL and other Google-branded phones, but if past security bulletins are any guide, it may take weeks before over-the-air fixes are available to all users. Izrael said he expects Linux maintainers to release a fix soon. Apple's iOS prior to version 10 was also vulnerable."
        }
      },
      {
        _ = "pageBlockParagraph",
        text = {
          _ = "richTextPlain",
          text = "The attack is most potent against Android and Linux devices, because the Bluetooth implementations in both operating systems are vulnerable to memory corruption exploits that execute virtually any code of the hacker's choosing. The Bluetooth functionality in both OSes also runs with high system privileges, allowing the resulting infection to access sensitive system resources and survive multiple reboots."
        }
      },
      {
        _ = "pageBlockParagraph",
        text = {
          _ = "richTextConcatenation",
          texts = {
            {
              _ = "richTextUrl",
              text = {
                _ = "richTextPlain",
                text = "address space layout randomization"
              },
              url = "https://en.wikipedia.org/wiki/Address_space_layout_randomization"
            },
            {
              _ = "richTextPlain",
              text = " or similar protections to lessen the damage of BlueBorne's underlying "
            },
            {
              _ = "richTextUrl",
              text = {
                _ = "richTextPlain",
                text = "buffer overflow"
              },
              url = "https://arstechnica.com/information-technology/2015/08/how-security-flaws-work-the-buffer-overflow/"
            },
            {
              _ = "richTextPlain",
              text = " exploit, Armis Head of Research Ben Seri said. That makes the code-execution attack on that OS \"highly reliable.\" Android, by contrast, does use ASLR, but Armis was able to bypass the protection by exploiting a separate vulnerability in the Android implementation of Bluetooth that leaks memory locations where key processes are running. BlueBorne also massages Android memory in a way that further lessens the protection offered by ASLR. The result: Blueborne can carry out remote code-execution attacks on both OSes that are both stealthy and reliable."
            },
            [0] = {
              _ = "richTextPlain",
              text = "Surprisingly, the majority of Linux devices on the market today don't use "
            }
          }
        }
      },
      {
        _ = "pageBlockParagraph",
        text = {
          _ = "richTextPlain",
          text = "Armis researchers haven't confirmed that code execution is possible against Windows' unpatched Bluetooth implementation, but they were able to carry out other attacks. The most significant one allows hackers to intercept all network traffic sent to and from the targeted Windows computer and to modify that data at will. That means attackers could use BlueBorne to bypass personal and corporate firewalls and exfiltrate sensitive data and possibly modify or otherwise tamper with it while it's in transit. The Android implementation is vulnerable to the same attack."
        }
      },
      {
        _ = "pageBlockParagraph",
        text = {
          _ = "richTextPlain",
          text = "The following three videos demonstrate the attacks against Android, Linux, and Windows respectively:"
        }
      },
      {
        _ = "pageBlockEmbedded",
        allow_scrolling = false,
        caption = {
          _ = "richTextPlain",
          text = "BlueBorne—Android Take Over Demo."
        },
        height = 450,
        html = "",
        is_full_width = true,
        poster_photo = {
          _ = "photo",
          has_stickers = false,
          id = "532581936640129387",
          sizes = {
            {
              _ = "photoSize",
              height = 180,
              photo = {
                _ = "file",
                id = 172,
                is_being_downloaded = false,
                is_being_uploaded = false,
                local_size = 0,
                path = "",
                persistent_id = "AgADBAADa3k5G3McZAfOOms0y_wkxwwW4xkABE7NCZ2BaI40kJ0BAAEC",
                remote_size = 6893,
                size = 6893
              },
              type = "m",
              width = 320
            },
            {
              _ = "photoSize",
              height = 450,
              photo = {
                _ = "file",
                id = 173,
                is_being_downloaded = false,
                is_being_uploaded = false,
                local_size = 0,
                path = "",
                persistent_id = "AgADBAADa3k5G3McZAfOOms0y_wkxwwW4xkABDxwT2Sz4lDTkZ0BAAEC",
                remote_size = 21452,
                size = 21452
              },
              type = "x",
              width = 800
            },
            {
              _ = "photoSize",
              height = 720,
              photo = {
                _ = "file",
                id = 174,
                is_being_downloaded = false,
                is_being_uploaded = false,
                local_size = 0,
                path = "",
                persistent_id = "AgADBAADa3k5G3McZAfOOms0y_wkxwwW4xkABOnmK3jF2qBMkp0BAAEC",
                remote_size = 38210,
                size = 38210
              },
              type = "y",
              width = 1280
            },
            [0] = {
              _ = "photoSize",
              height = 51,
              photo = {
                _ = "file",
                id = 171,
                is_being_downloaded = false,
                is_being_uploaded = false,
                local_size = 0,
                path = "",
                persistent_id = "AgADBAADa3k5G3McZAfOOms0y_wkxwwW4xkABKq6oaOnitskj50BAAEC",
                remote_size = 790,
                size = 790
              },
              type = "s",
              width = 90
            }
          }
        },
        url = "https://www.youtube.com/embed/Az-l90RCns8",
        width = 640
      },
      {
        _ = "pageBlockEmbedded",
        allow_scrolling = false,
        caption = {
          _ = "richTextPlain",
          text = "Linux Take Over Demo."
        },
        height = 450,
        html = "",
        is_full_width = true,
        poster_photo = {
          _ = "photo",
          has_stickers = false,
          id = "532576786974341248",
          sizes = {
            {
              _ = "photoSize",
              height = 180,
              photo = {
                _ = "file",
                id = 176,
                is_being_downloaded = false,
                is_being_uploaded = false,
                local_size = 0,
                path = "",
                persistent_id = "AgADBAADgHg5G8QXZAd8y4EAAZI-9JbZ5fkZAAS-Tjd4rVIYoSCcAAIC",
                remote_size = 6527,
                size = 6527
              },
              type = "m",
              width = 320
            },
            {
              _ = "photoSize",
              height = 450,
              photo = {
                _ = "file",
                id = 177,
                is_being_downloaded = false,
                is_being_uploaded = false,
                local_size = 0,
                path = "",
                persistent_id = "AgADBAADgHg5G8QXZAd8y4EAAZI-9JbZ5fkZAAQ0ZiCkV2_VFSKcAAIC",
                remote_size = 20465,
                size = 20465
              },
              type = "x",
              width = 800
            },
            {
              _ = "photoSize",
              height = 720,
              photo = {
                _ = "file",
                id = 178,
                is_being_downloaded = false,
                is_being_uploaded = false,
                local_size = 0,
                path = "",
                persistent_id = "AgADBAADgHg5G8QXZAd8y4EAAZI-9JbZ5fkZAARS_KLQzyTaFyOcAAIC",
                remote_size = 36051,
                size = 36051
              },
              type = "y",
              width = 1280
            },
            [0] = {
              _ = "photoSize",
              height = 51,
              photo = {
                _ = "file",
                id = 175,
                is_being_downloaded = false,
                is_being_uploaded = false,
                local_size = 0,
                path = "",
                persistent_id = "AgADBAADgHg5G8QXZAd8y4EAAZI-9JbZ5fkZAASLHKX2egACyiGcAAIC",
                remote_size = 777,
                size = 777
              },
              type = "s",
              width = 90
            }
          }
        },
        url = "https://www.youtube.com/embed/U7mWeKhd_-A",
        width = 640
      },
      {
        _ = "pageBlockEmbedded",
        allow_scrolling = false,
        caption = {
          _ = "richTextPlain",
          text = "BlueBorne - Windows MiTM Demo."
        },
        height = 450,
        html = "",
        is_full_width = true,
        poster_photo = {
          _ = "photo",
          has_stickers = false,
          id = "532582860058097602",
          sizes = {
            {
              _ = "photoSize",
              height = 180,
              photo = {
                _ = "file",
                id = 180,
                is_being_downloaded = false,
                is_being_uploaded = false,
                local_size = 0,
                path = "",
                persistent_id = "AgADBAADwnc5G0odZAcRxo8_zmreqNtY4xkABE9EIYLwhnqJmIQBAAEC",
                remote_size = 6488,
                size = 6488
              },
              type = "m",
              width = 320
            },
            {
              _ = "photoSize",
              height = 450,
              photo = {
                _ = "file",
                id = 181,
                is_being_downloaded = false,
                is_being_uploaded = false,
                local_size = 0,
                path = "",
                persistent_id = "AgADBAADwnc5G0odZAcRxo8_zmreqNtY4xkABOOfY2q-In5BmYQBAAEC",
                remote_size = 20723,
                size = 20723
              },
              type = "x",
              width = 800
            },
            {
              _ = "photoSize",
              height = 720,
              photo = {
                _ = "file",
                id = 182,
                is_being_downloaded = false,
                is_being_uploaded = false,
                local_size = 0,
                path = "",
                persistent_id = "AgADBAADwnc5G0odZAcRxo8_zmreqNtY4xkABPXn0rQj55QCmoQBAAEC",
                remote_size = 36567,
                size = 36567
              },
              type = "y",
              width = 1280
            },
            [0] = {
              _ = "photoSize",
              height = 51,
              photo = {
                _ = "file",
                id = 179,
                is_being_downloaded = false,
                is_being_uploaded = false,
                local_size = 0,
                path = "",
                persistent_id = "AgADBAADwnc5G0odZAcRxo8_zmreqNtY4xkABGRo5nbalpNpl4QBAAEC",
                remote_size = 774,
                size = 774
              },
              type = "s",
              width = 90
            }
          }
        },
        url = "https://www.youtube.com/embed/QrHbZPO9Rnc",
        width = 640
      },
      {
        _ = "pageBlockParagraph",
        text = {
          _ = "richTextPlain",
          text = "In all, Armis researchers uncovered eight Bluetooth-related vulnerabilities in Android, Linux, Windows, and iOS. The researchers consider three of the flaws to be critical. The researchers reported them to Google, Microsoft, and Apple in April and to Linux Maintainers in August. All parties agreed to keep the findings confidential until today's coordinated disclosure. The vulnerabilities for Android are indexed as CVE-2017-0781, CVE-2017-0782, CVE-2017-0783, and CVE-2017-0785; the vulnerabilities for Linux are CVE-2017-1000251 and CVE-2017-1000250; the vulnerability for Windows is CVE-2017-8628; the designation for iOS vulnerability wasn't immediately available."
        }
      },
      {
        _ = "pageBlockParagraph",
        text = {
          _ = "richTextConcatenation",
          texts = {
            {
              _ = "richTextUrl",
              text = {
                _ = "richTextPlain",
                text = "Microsoft fixed in 2011"
              },
              url = "https://support.microsoft.com/en-us/help/2566220/ms11-053-vulnerability-in-bluetooth-stack-could-allow-remote-code-exec"
            },
            {
              _ = "richTextPlain",
              text = ". The Armis researchers, however, said they believe there are likely many more overlooked critical bugs that remain to be found."
            },
            [0] = {
              _ = "richTextPlain",
              text = "Up until now, Bluetooth has been notable for the dearth of critical vulnerabilities found in the specification or in its many implementations, with Armis being aware of only one code-execution flaw, in Windows, one that "
            }
          }
        }
      },
      {
        _ = "pageBlockParagraph",
        text = {
          _ = "richTextConcatenation",
          texts = {
            {
              _ = "richTextUrl",
              text = {
                _ = "richTextPlain",
                text = "in April from Google's Project Zero"
              },
              url = "https://arstechnica.com/information-technology/2017/04/wide-range-of-android-phones-vulnerable-to-device-hijacks-over-wi-fi/"
            },
            {
              _ = "richTextPlain",
              text = " and the other "
            },
            {
              _ = "richTextUrl",
              text = {
                _ = "richTextPlain",
                text = "in July from Exodus Intelligence"
              },
              url = "https://arstechnica.com/information-technology/2017/07/broadcom-chip-bug-opened-1-billion-phones-to-a-wi-fi-hopping-worm-attack/"
            },
            {
              _ = "richTextPlain",
              text = "—exposed similarly critical vulnerabilities in Wi-Fi chips manufactured by Broadcom. They, too, allowed attacks that were transmitted wirelessly from device to device with no user interaction."
            },
            [0] = {
              _ = "richTextPlain",
              text = "The vulnerabilities are coming to light a few months after two independent reports—one "
            }
          }
        }
      },
      {
        _ = "pageBlockParagraph",
        text = {
          _ = "richTextConcatenation",
          texts = {
            {
              _ = "richTextUrl",
              text = {
                _ = "richTextPlain",
                text = "large percentage of which still broadcast privacy-compromising MAC addresses"
              },
              url = "https://arstechnica.com/information-technology/2017/03/shielding-mac-addresses-from-stalkers-is-hard-android-is-failing-miserably/"
            },
            {
              _ = "richTextPlain",
              text = " for anyone within radio range to view. The vulnerabilities reported by Armis now reinforce the wisdom of that advice."
            },
            [0] = {
              _ = "richTextPlain",
              text = "Typical of most proof-of-concept exploits, the BlueBorne attacks demonstrated in the videos are relatively simple. With more work, Armis researchers said they could probably develop a self-replicating worm that would spread from a single device to other nearby devices that had Bluetooth turned on, and from there those devices would infect other nearby devices in a chain reaction. Such self-replicating exploits could quickly take over huge numbers of devices at conferences, sporting events, or in work places. It has never been a bad idea to keep Bluetooth turned off by default and to turn it on only when needed—at least on Android phones, the "
            }
          }
        }
      },
      {
        _ = "pageBlockParagraph",
        text = {
          _ = "richTextPlain",
          text = "Dan Guido, a mobile security expert and the CEO of security firm Trail of Bits, told Ars such a worm might be hard to pull off because exploits would have to be customized for the hardware and operating system of each Bluetooth-enabled device. He also downplayed the likelihood of active BlueBorne attacks, noting that there's no indication either of the Broadcom chip vulnerabilities has ever been exploited in the wild."
        }
      },
      {
        _ = "pageBlockParagraph",
        text = {
          _ = "richTextPlain",
          text = "Izrael confirmed that BlueBorne exploits would have to be customized for each platform but said the amount of work required to do so would be manageable. The Android exploit Armis has developed, for instance, already works on both a Pixel and Nexus phones."
        }
      },
      {
        _ = "pageBlockParagraph",
        text = {
          _ = "richTextPlain",
          text = "\"Any further customization for Android-based devices would be a very simple task,\" he said. What's more: \"An attacker that would want to weaponize these exploits could achieve generic exploits with very little work.\""
        }
      },
      [0] = {
        _ = "pageBlockCover",
        cover = {
          _ = "pageBlockPhoto",
          caption = {
            _ = "richTextUrl",
            text = {
              _ = "richTextPlain",
              text = "Ford Asia Pacific"
            },
            url = "https://www.flickr.com/photos/fordapa/8118586180/"
          },
          photo = {
            _ = "photo",
            has_stickers = false,
            id = "532580703984515244",
            sizes = {
              {
                _ = "photoSize",
                height = 214,
                photo = {
                  _ = "file",
                  id = 168,
                  is_being_downloaded = false,
                  is_being_uploaded = false,
                  local_size = 0,
                  path = "",
                  persistent_id = "AgADBAADrHg5G1QbZAdVofufAnl0vqtK-hkABGQTHCBKMc7HIZsAAgI",
                  remote_size = 13897,
                  size = 13897
                },
                type = "m",
                width = 320
              },
              {
                _ = "photoSize",
                height = 534,
                photo = {
                  _ = "file",
                  id = 169,
                  is_being_downloaded = false,
                  is_being_uploaded = false,
                  local_size = 0,
                  path = "",
                  persistent_id = "AgADBAADrHg5G1QbZAdVofufAnl0vqtK-hkABK1ZeySkJQy8I5sAAgI",
                  remote_size = 50925,
                  size = 50925
                },
                type = "x",
                width = 800
              },
              {
                _ = "photoSize",
                height = 683,
                photo = {
                  _ = "file",
                  id = 170,
                  is_being_downloaded = false,
                  is_being_uploaded = false,
                  local_size = 0,
                  path = "",
                  persistent_id = "AgADBAADrHg5G1QbZAdVofufAnl0vqtK-hkABJajj8M_SfOvIpsAAgI",
                  remote_size = 71856,
                  size = 71856
                },
                type = "y",
                width = 1024
              },
              [0] = {
                _ = "photoSize",
                height = 60,
                photo = {
                  _ = "file",
                  id = 167,
                  is_being_downloaded = true,
                  is_being_uploaded = false,
                  local_size = 0,
                  path = "",
                  persistent_id = "AgADBAADrHg5G1QbZAdVofufAnl0vqtK-hkABFOY92BRC0SsIJsAAgI",
                  remote_size = 1367,
                  size = 1367
                },
                type = "s",
                width = 90
              }
            }
          }
        }
      }
    }
  }
  ```
  
