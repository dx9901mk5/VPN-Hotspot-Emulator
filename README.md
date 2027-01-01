# VPN模擬熱點｜VPN Hotspot Emulator

[中文](#中文)｜[English](#english)　　**[下載 APK / Download](https://github.com/dx9901mk5/VPN-Hotspot-Emulator/releases/latest)**

![中文畫面](images/zh.png)

## 中文

用 Wi-Fi 直連（Wi-Fi Direct）把一台 Android 裝置的網路分給其他裝置，不必開手機熱點，也不需要 root。接收的那台用本機 VPN 收下所有 App 的連線，再交給分享的那台送出去。

> **目前狀態**：0.1 是第一個測試版。配對、上網與通話類連線已在模擬器上測過；**兩台實體裝置之間的 Wi-Fi 直連還沒有測完**，不同廠牌可能有差異。遇到問題請在 Issues 回報機型與 Android 版本。

### 功能
- 選「分享網路」或「接收網路」，輸入一次 12 碼配對碼，之後自動連上。
- 一台可以同時分享給多台，每台第一次都要你按同意；可以各自暫停、改名、移除。
- 支援 TCP 與 UDP（語音通話、遊戲）。
- 分享的那台可以同時開其他 VPN（例如擋廣告、Tailscale），連上的裝置也會經過它；不想經過可以在設定略過。
- 接收的那台自己有 Wi-Fi 網路時，先用自己的，沒有時自動切換。
- 自動檢查更新；有 Shizuku 授權時，更新可以靜默安裝。
- 介面：繁體中文、英文、簡體中文。

### 怎麼用
1. 兩台都安裝，都打開 Wi-Fi。
2. 有網路的那台選「分享網路」→「開始分享」，畫面會出現配對碼。
3. 另一台選「接收網路」，輸入配對碼，再到分享的那台按「同意」。

### 限制
- Android 10 以上，兩台都要支援 Wi-Fi 直連。
- Android 一次只能開一個 VPN：接收的那台不能同時開擋廣告或 Tailscale 的 VPN。
- 只支援 IPv4；ping 不會有回應；網頁的 QUIC（UDP 443）會改走 TCP。
- 分享的那台若開了 VPN 的「封鎖未使用 VPN 的連線」，其他裝置可能連不上。
- 螢幕投放或無線 Android Auto 也會用到 Wi-Fi 直連，可能無法同時使用。
- 流量算在分享的那台的電信方案，請遵守電信業者的規定。

### 隱私
App 沒有自己的伺服器，不收集資料。配對紀錄只存在兩台裝置裡並加密。唯一會主動連的網站是 GitHub，用來檢查更新。

這裡只提供說明與安裝檔，沒有公開原始碼。

---

## English

![English screens](images/en.png)

Shares one Android device's internet with others over Wi-Fi Direct, without turning on the phone's hotspot and without root. The receiving device uses a local VPN to collect the connections of all its apps and hands them to the sharing device.

> **Status**: 0.1 is the first test version. Pairing, browsing and call-type traffic were tested on emulators. **Wi-Fi Direct between two physical devices has not been fully tested yet** and may differ between brands. Please report your model and Android version in Issues.

### Features
- Choose "Share internet" or "Receive internet" and enter a 12-character pairing code once. Devices then connect by themselves.
- One device can share with several. Each needs your approval the first time, and can be paused, renamed or removed on its own.
- TCP and UDP (voice calls, games).
- The sharing device can keep another VPN on, such as an ad blocker or Tailscale. Connected devices go through it too, or bypass it if you choose so.
- When the receiving device has its own working Wi-Fi, that is used first. It switches over when that is gone.
- Checks for updates. With Shizuku allowed, updates install silently.
- Languages: Traditional Chinese, English, Simplified Chinese.

### How to use
1. Install the app on both devices and turn Wi-Fi on.
2. On the device with internet, choose "Share internet", then "Start sharing". A pairing code appears.
3. On the other device, choose "Receive internet", enter the code, then tap "Allow" on the sharing device.

### Limits
- Android 10 or newer. Both devices need Wi-Fi Direct.
- Android allows one VPN at a time, so the receiving device cannot run an ad-blocking VPN or Tailscale at the same time.
- IPv4 only. Ping gets no answer. QUIC for web pages (UDP 443) falls back to TCP.
- If "Block connections without VPN" is on at the sharing device, others may be unable to connect.
- Screen casting and wireless Android Auto also use Wi-Fi Direct and may not work at the same time.
- Traffic counts towards the sharing device's mobile plan. Please follow your carrier's terms.

### Privacy
The app has no server of its own and collects nothing. Pairings are stored only on the two devices, encrypted. The only site it contacts by itself is GitHub, to check for updates.

This repository holds the description and the APK only. The source code is not published.
