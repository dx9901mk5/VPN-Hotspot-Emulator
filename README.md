# VPN模擬熱點｜VPN Hotspot Emulator

[中文](#中文)｜[English](#english)　　**[下載 / Download](https://github.com/dx9901mk5/VPN-Hotspot-Emulator/releases/latest)**

![中文畫面](images/zh.png)

（截圖是舊版介面，0.5 已改成四個分頁。）

## 中文

用 Wi-Fi 直連（Wi-Fi Direct）把一台 Android 裝置的網路分給其他裝置，不必開手機熱點，也不需要 root。接收的那台用本機 VPN 收下所有 App 的連線，再交給分享的那台送出去。

> **約九成的 App 可以用，不是 100%**（實際使用的估計，不是逐一測試的統計）。
>
> | 已確認正常 | 說明 |
> |---|---|
> | 瀏覽器 | 正常 |
> | Speedtest 測速 App | 正常 |
> | Google 相簿備份 | 正常，要在接收端打開「當成不計量網路」 |
>
> **不吃熱點**：不用開手機的熱點功能，走的是分享手機本身的行動數據。用量仍算在你的電信方案裡，實際計算方式以電信業者為準。
>
> 以上由使用者在 iQOO 平板（接收）與 vivo 摺疊手機（分享）上確認，版本 0.9。其他廠牌與多台同時連線還沒測。遇到問題請在 Issues 回報機型與 Android 版本。

### 功能
- 選「分享網路」或「接收網路」，掃描 QR code 或輸入一次 12 碼配對碼，之後自動連上。
- 一台可以同時分享給多台，每台第一次都要你按同意；可以各自暫停、改名、移除。
- 支援 TCP 與 UDP（語音通話、遊戲）。
- 分享的那台可以同時開其他 VPN（例如擋廣告、Tailscale），連上的裝置也會經過它；不想經過可以在設定略過。
- 接收的那台自己有 Wi-Fi 網路時，先用自己的，沒有時自動切換。
- 可選「當成不計量網路」（接收端，0.8 起，預設關閉）：所有 App 都看到不計量的網路，相簿備份和更新才會執行，可能用掉分享端很多流量。第一次要在通知裡允許這個 App 建議的 Wi-Fi。vivo、iQOO 會自動打開 Wi-Fi 設定頁，停在那裡等提示就好；Wi-Fi 圖示可能有驚嘆號，實測不影響上網。
- 可選「讓 App 認得為 Wi-Fi」（接收端，0.6 起，預設關閉）：給只在 Wi-Fi 下才運作的 App 用，例如相簿備份。目前在測試的平板上還沒有效果。備份和更新也會用掉分享端的流量。
- 內建測速：兩台之間的速度與延遲、經過分享端上網的速度；分享的那台會顯示發送量。
- 顯示目前的 Wi-Fi 頻段、MHz、頻道與理論最高速率。Android 17 以前系統不提供頻寬，畫面會註明是估算值。
- 手機、平板、摺疊機都能用，寬螢幕自動分成左右兩欄。
- 「回報問題」會打開 Gmail，寄出前可以先看內容。
- 自動檢查更新；有 Shizuku 授權時，更新可以靜默安裝。
- 介面：繁體中文、英文、簡體中文。

### 怎麼用
1. 兩台都安裝，都打開 Wi-Fi 開關。分享的那台不必連上任何 Wi-Fi。
2. 有網路的那台選「分享網路」→「開始分享」，畫面會出現配對碼和 QR code。
3. 另一台選「接收網路」，按「掃描 QR code」或輸入配對碼，再到分享的那台按「同意」。
4. 也可以反過來：接收的那台按「顯示 QR code」，用分享的那台掃描。兩台都要 0.4 以上。

### Windows 電腦版（測試版，還沒和手機實測）
> **還沒有和手機實際連線測過。** 0.9.1 在一台 Windows 11 電腦上測過虛擬網路卡、查網址、開網頁、下載、結束後恢復網路，以及找不到手機時接回原本的 Wi-Fi。連上手機的 Wi-Fi、讓整台電腦經手機上網還沒驗證。請先存好手上的工作再試；連不上請按「回報問題」，紀錄會附上失敗原因。

![Windows 畫面](images/windows-zh.png)

讓 Windows 電腦用手機分享的網路，手機端用同一個 Android App。
1. 下載 `VPN-Hotspot-Emulator-Windows-v0.9.1.exe`，不必安裝，直接開啟。需要 64 位元的 Windows 10 或 11，以及可用的 Wi-Fi。
2. 手機選「分享網路」→「開始分享」，在電腦輸入配對碼，再到手機按「同意」。

- 建立虛擬網路卡需要系統管理員權限。程式沒有數位簽章，Windows 可能會跳出警告。
- 連線時，電腦的 Wi-Fi 會改連手機，所有程式都經由手機上網；中斷連線後會接回原本的 Wi-Fi。
- 會自動檢查更新，按一下就更新並重新開啟（更新檔要通過簽章檢查）。0.1 沒有這個功能，要自己下載新版。
- 可以測速，也會顯示 Wi-Fi 頻道、頻寬、理論最高速率與目前連線速率。
- 內含 WireGuard 的 [Wintun](https://www.wintun.net/) 驅動程式（`wintun.dll`，原廠簽章版）。

### 限制
- Android 10 以上，兩台都要支援 Wi-Fi 直連。
- vivo／iQOO 關螢幕或切換 App 後會斷線時：設定 → 應用程式 → VPN模擬熱點 → 電量 → 背景耗電管理，選「允許背景高耗電」。
- Android 一次只能開一個 VPN：接收的那台不能同時開擋廣告或 Tailscale 的 VPN。
- 只支援 IPv4；ping 不會有回應；網頁的 QUIC（UDP 443）會改走 TCP。
- 分享的那台若開了 VPN 的「封鎖未使用 VPN 的連線」，其他裝置可能連不上。
- 螢幕投放或無線 Android Auto 也會用到 Wi-Fi 直連，可能無法同時使用。
- 流量算在分享的那台的電信方案，請遵守電信業者的規定。

### 隱私
App 沒有自己的伺服器，不收集資料。配對紀錄只存在兩台裝置裡並加密。會主動連的網站只有 GitHub，用來檢查更新。按「測上網速度」時會連到 speed.cloudflare.com，最多約用 200 MB。問題紀錄只存在裝置裡，你自己寄出才會離開；紀錄不含配對碼、金鑰，也不含連過哪些網站。相機只在掃描 QR code 時使用，畫面不存檔、不外傳。

這裡只提供說明與程式檔，沒有公開原始碼。

---

## English

![English screens](images/en.png)

(Screenshots show the old look. Version 0.5 has four tabs.)

Shares one Android device's internet with others over Wi-Fi Direct, without turning on the phone's hotspot and without root. The receiving device uses a local VPN to collect the connections of all its apps and hands them to the sharing device.

> **About 90% of apps work, not 100%** (an estimate from real use, not a count of tested apps).
>
> | Confirmed working | Notes |
> |---|---|
> | Web browsers | OK |
> | Speedtest app | OK |
> | Google Photos backup | OK, with "Treat as unmetered" on at the receiving device |
>
> **No hotspot needed**: the phone's hotspot feature stays off and traffic uses the sharing phone's own mobile data. It still counts towards your plan; how it is counted is up to your carrier.
>
> Confirmed by a user with an iQOO tablet (receiving) and a vivo foldable (sharing), version 0.9. Other brands and several devices at once are untested. Please report your model and Android version in Issues.

### Features
- Choose "Share internet" or "Receive internet" and scan a QR code or enter a 12-character pairing code once. Devices then connect by themselves.
- One device can share with several. Each needs your approval the first time, and can be paused, renamed or removed on its own.
- TCP and UDP (voice calls, games).
- The sharing device can keep another VPN on, such as an ad blocker or Tailscale. Connected devices go through it too, or bypass it if you choose so.
- When the receiving device has its own working Wi-Fi, that is used first. It switches over when that is gone.
- Optional "Treat as unmetered" (receiving device, from 0.8, off by default): all apps see an unmetered network, so photo backup and updates can run. This can use a lot of the sharing device's data. The first time, allow the suggested Wi-Fi in the notification. On vivo and iQOO the Wi-Fi settings page opens; just wait there for the message. The Wi-Fi icon may show an exclamation mark, which did not affect internet use in our test.
- Optional "Let apps see it as Wi-Fi" (receiving device, from 0.6, off by default): for apps that only work on Wi-Fi, such as photo backup. It does not work yet on the tablet we tested. Backups and updates then use the sharing device's data too.
- Built-in speed test: speed and delay between the two devices, and the internet speed through the sharing device. The sharing device shows how much it sends.
- Shows the current Wi-Fi band, MHz, channel and the highest speed in theory. Before Android 17 the system does not tell the channel width, so the app marks the figure as an estimate.
- Works on phones, tablets and foldables. Wide screens get two columns.
- "Report a problem" opens Gmail. You can read everything before sending.
- Checks for updates. With Shizuku allowed, updates install silently.
- Languages: Traditional Chinese, English, Simplified Chinese.

### How to use
1. Install the app on both devices and turn Wi-Fi on. The sharing device does not have to join any network.
2. On the device with internet, choose "Share internet", then "Start sharing". A pairing code and a QR code appear.
3. On the other device, choose "Receive internet", tap "Scan QR code" or enter the code, then tap "Allow" on the sharing device.
4. It also works the other way round: tap "Show QR code" on the receiving device and scan it with the sharing one. Both need 0.4 or newer.

### Windows version (test version, not yet tried with a phone)
> **Not yet tested with a real phone.** On one Windows 11 computer, 0.9.1 passed checks of the virtual network adapter, name lookup, web pages, downloads, restoring the network afterwards, and returning to the previous Wi-Fi when no phone is found. Joining the phone's Wi-Fi and running the whole computer through the phone are unverified. Please save your work before trying it. If it does not connect, use "Report a problem"; the log includes the reason.

![Windows screen](images/windows-en.png)

Lets a Windows computer use the internet of a phone that is sharing with the same Android app.
1. Download `VPN-Hotspot-Emulator-Windows-v0.9.1.exe` and open it. There is nothing to install. It needs 64-bit Windows 10 or 11 and working Wi-Fi.
2. On the phone, choose "Share internet", then "Start sharing". Enter the pairing code on the computer, then tap "Allow" on the phone.

- Creating the virtual network adapter needs administrator rights. The program is not code-signed, so Windows may show a warning.
- While connected, the computer's Wi-Fi switches to the phone and all programs go through it. After disconnecting, it returns to the previous Wi-Fi.
- It checks for updates. One click updates and reopens it, after the file passes a signature check. Version 0.1 cannot do this, so please download the new version yourself.
- It has the speed test too, and shows the Wi-Fi channel, width, highest speed in theory and current link speed.
- Includes the [Wintun](https://www.wintun.net/) driver by WireGuard (`wintun.dll`, signed by its maker).

### Limits
- Android 10 or newer. Both devices need Wi-Fi Direct.
- On vivo / iQOO, if it disconnects with the screen off or in another app: Settings → Apps → VPN Hotspot Emulator → Battery → background power management, then allow high background power use.
- Android allows one VPN at a time, so the receiving device cannot run an ad-blocking VPN or Tailscale at the same time.
- IPv4 only. Ping gets no answer. QUIC for web pages (UDP 443) falls back to TCP.
- If "Block connections without VPN" is on at the sharing device, others may be unable to connect.
- Screen casting and wireless Android Auto also use Wi-Fi Direct and may not work at the same time.
- Traffic counts towards the sharing device's mobile plan. Please follow your carrier's terms.

### Privacy
The app has no server of its own and collects nothing. Pairings are stored only on the two devices, encrypted. The only site it contacts by itself is GitHub, to check for updates. "Test the internet" connects to speed.cloudflare.com and uses up to about 200 MB. The problem log stays on the device unless you send it yourself. It has no pairing codes, keys or visited sites. The camera is used only to scan QR codes; pictures are not saved or sent.

This repository holds the description and the program files only. The source code is not published.
