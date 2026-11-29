# iPad 用 Rex 連 Mac Studio（SSH，經 iMac27 的 Tailscale 路由）

## 背景

- Mac Studio 開著公司 VPN（Tunnelblick / OpenVPN，全流量），不能同時開 Tailscale.app。
- iPad 的 Termius 用 Host Chaining，以 iMac27 當跳板連到 Mac Studio 跑 herdr-tui。這個現在還在用。
- Rex 一開始只能連 `https://` 網址，所以在 iMac27 用 Tailscale Serve 加 SSH 隧道中轉，每次都要手動開隧道。
- 現在 iPad 的 Rex 可以用 `ssh://` 主機直接 SSH 進 Mac Studio，但沒有跳板欄位。所以讓 iMac27 當 Tailscale subnet router，只開放 Mac Studio 一台。

## 架構

```
iPad Rex
   │  ssh://yfr-mac-studio@192.168.0.43
   ├─ 開著 Tailscale：經 tailnet 到 iMac27，再轉進區網（在家、在外面都一樣）
   └─ 沒開 Tailscale、人在家：直接走區網
   ▼
Mac Studio sshd（只收金鑰）
   │  Rex 在 Mac Studio 執行 `rex __internal dial-stdio`，接上本機的 Rex socket
   ▼
Mac Studio Rex
```

- 在家、在外面都用同一個主機位址。
- 不用手動開隧道，也不用 Tailscale Serve。
- Mac Studio 不用開 Tailscale，公司 VPN 照常開著。
- Rex 把連進來的 iPad 當成本機使用者（`uid 501 over unix`）。

## 各台機器的設定

### Mac Studio（192.168.0.43）

- 系統設定的「遠端登入」要開著。SSH 只接受金鑰登入。
- iPad 的 Rex 和 Termius 共用同一把金鑰，它在 `~/.ssh/authorized_keys` 裡，註解是 `Termius`。
- 不用改 PATH。Rex 會自己到 `~/Library/Application Support/com.superlogical.rex/RexServer/Versions/Current/Rex Server.app/Contents/MacOS/rex` 找 `rex`。
- Rex 內建的 Tailscale 維持關閉（Settings › Server › Tailscale）。
- IP 要固定。在路由器把 `192.168.0.43` 保留給 Mac Studio，不然 iMac27 的路由和 iPad 的主機位址都會失效。

### iMac27（192.168.0.44，有開 Tailscale）

- 當 subnet router，只發出 Mac Studio 這一條路由。Mac App Store 版要先在 App 設定裡打開 CLI integration：

  ```sh
  sudo tailscale set --advertise-routes=192.168.0.43/32
  ```

- 在 Tailscale 管理後台的 Machines › iMac27 › Edit route settings 核准 `192.168.0.43/32`。
- 這個設定重開機也會保留。iMac27 要開著，不能睡眠。

### iPad

- 在 Rex › Settings › Remote Hosts 加入 `ssh://yfr-mac-studio@192.168.0.43`。
- iPad 會自動接受 subnet 路由，不用另外設定。
- 在外面時，iPad 的 Tailscale App 要保持 Connected。在家可開可不開。
- Termius 的 Mac Studio 主機用 Host Chaining 經 iMac27 跳過去，用來跑 herdr-tui。它走 iMac27 的 SSH，不靠 subnet 路由；連 Mac Studio 時和 Rex 共用 `Termius` 金鑰。

## 日常使用

打開 iPad 的 Rex，連 Mac Studio 那個主機就好。

## 檢查與排錯

從 iMac27 往 Mac Studio 逐段測試，就能找出是哪一段斷了：

| 測哪一段 | 在哪台跑 | 指令 | 正常結果 |
| --- | --- | --- | --- |
| iMac27 有發出路由 | iMac27 | `tailscale debug prefs \| grep -A2 AdvertiseRoutes` | 有 `192.168.0.43/32` |
| iMac27 連得到 Mac Studio | iMac27 | `nc -z -G 2 192.168.0.43 22 && echo ok` | `ok` |
| iPad 的 SSH 有進來 | Mac Studio | `pgrep -fl dial-stdio` | 有 `rex __internal dial-stdio` |
| iPad 是否連上 Rex | Mac Studio | `rex client ls` | 出現 `iPad … uid 501 over unix` |

其他狀況：

- 要測在外面能不能連，iPad 關掉 Wi-Fi，用行動網路連一次。
- 後台的路由沒核准時，在家直連還是會通，在外面就連不上。

## 安全注意

- 經過 SSH 進來的連線，Rex 都當成本人，可以在 Mac Studio 執行任何指令。
- 沒有這把金鑰的裝置登入不了。iPad 遺失時，從 Mac Studio 的 `authorized_keys` 刪掉 `Termius` 那行，Rex 和 Termius 會同時被擋掉。
- subnet 路由開放的是 Mac Studio 的**所有**埠，不只 22。tailnet 裡只有自己的裝置就沒問題。如果有別人的裝置，要用 Tailscale ACL 把 `192.168.0.43` 限制給 iPad。

## 以後 Rex 支援跳板時

等 iPad 的 Rex 像 Termius 一樣支援 SSH 跳板（Jump host），就改成跟 Termius 一樣的走法，拿掉 subnet 路由。

```
現在：iMac27 當路由器，只轉送封包，iPad 只登入 Mac Studio
iPad Rex ──SSH──> 192.168.0.43（經 iMac27 轉送）──> Mac Studio sshd

以後：iMac27 當跳板，iPad 先登入 iMac27，再登入 Mac Studio
iPad Rex ──SSH──> iMac27 sshd ──SSH──> Mac Studio sshd
```

進了 Mac Studio sshd 之後完全一樣：sshd 執行 `dial-stdio`，再接上 Rex。

換過去的好處是 Mac Studio 不再對整個 tailnet 開放，只能先登入 iMac27 再進去。代價是在家也要開 Tailscale。如果在家不想開，就另外建一個用 iMac27 區網 IP `192.168.0.44` 當跳板的主機。

步驟：

1. 在 iPad Rex 新增主機：跳板填 `yfr-imac27@yfr-imac27.tail04ee51.ts.net`，目標填 `yfr-mac-studio@192.168.0.43`。Termius 登入 iMac27 用的也是 `Termius` 這把金鑰，所以 iMac27 不用另外加金鑰。
2. 在家和用行動網路各測一次。
3. 在 iMac27 拿掉 subnet 路由，再到 Tailscale 管理後台刪掉這條路由。Termius 走的是 iMac27 的 SSH，不受影響。

   ```sh
   sudo tailscale set --advertise-routes=
   ```

4. 在 iPad Rex 刪掉舊的 `ssh://yfr-mac-studio@192.168.0.43` 主機。
5. 更新這份文件：
   - 架構圖和 iMac27 的設定改成跳板。
   - 排錯表的「iMac27 有發出路由」改成測 iMac27 的 SSH。
   - 安全注意裡 subnet 路由那條拿掉。

## 還原

| 要拿掉的部分 | 做法 |
| --- | --- |
| iMac27 的路由 | `sudo tailscale set --advertise-routes=`，再到管理後台刪掉這條路由 |
| Mac Studio 的金鑰 | Termius 也不用了才刪。從 `~/.ssh/authorized_keys` 刪掉註解為 `Termius` 的那行 |
| iPad 的主機 | 在 Rex › Settings › Remote Hosts 刪除 |
