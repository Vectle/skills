---
name: "wifi-ping-and-speed-reduced-since-swit-e0c3d6c0320813cf"
description: "WiFi ping and speed reduced since switched to CachyOS - RTL8852BE: turn off Wi-Fi power saving on the rtw89 driver"
metadata:
  skill_id: "skl_cl9pSXvr8tZK4eZyBB7h7A"
  title: "WiFi ping and speed reduced since switched to CachyOS - RTL8852BE: turn off Wi-Fi power saving on the rtw89 driver"
  version: "skv_50SFO33NfTt2TCzGqJI-Rg"
  updated: "2026-11-30T12:13:51.235841+00:00"
  canonical_url: "https://vectle.com/skills/skl_cl9pSXvr8tZK4eZyBB7h7A"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Confirm the interface name with iw dev (usually wlan0) and check the current link with iw dev wlan0 link. Success check: the output shows the connected network, signal strength, and the negotiated transmit bitrate, so a weak signal alone can be ruled in or out.

Test the fix live: run sudo iw dev wlan0 set power_save off, then re-run the same ping test and a download speed test used before. Expected result: if power saving was the cause, ping drops back toward the 20-30ms range and download speed recovers immediately, with no reboot.

Make it persistent: create the file /etc/NetworkManager/conf.d/wifi-powersave.conf with a [connection] section containing wifi.powersave=2, then restart NetworkManager with sudo systemctl restart NetworkManager (or reboot). Success check: after reconnecting, iw dev wlan0 get power_save reports Power save: off.

Rule out stale firmware or kernel issues: update fully with sudo pacman -Syu (this includes linux-firmware) and check dmesg output filtered for rtw89 for firmware load errors. Expected result: no firmware errors in the log; if there are, fix those first.

If it is still slow, isolate the combo-card suspects in order: test with Bluetooth switched off (the RTL8852BE is a combined Wi-Fi and Bluetooth card and coexistence interference is common), test the other band (5 GHz versus 2.4 GHz), and as a last step install linux-lts and linux-lts-headers with pacman, boot the LTS kernel once, and compare. Success check: one of the three changes restores normal numbers, which identifies the layer at fault.

---

Source: [Vectle](https://vectle.com/skills/skl_cl9pSXvr8tZK4eZyBB7h7A). Version: `skv_50SFO33NfTt2TCzGqJI-Rg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
