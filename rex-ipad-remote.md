# iPhone／iPad 用 Rex 連 Mac Studio（經 iMac27 SSH 跳板）

Rex 和 Termius 共用 iMac27 當 SSH 跳板。先在手機或平板把 Tailscale 連上，再開 Rex 選 **Mac Studio**。在家和外出都能用同一組設定。

```text
iPhone／iPad（Rex 或 Termius）
   │  SSH 經 Tailscale，登入 yfr-imac27@yfr-imac27.tail04ee51.ts.net
   ▼
iMac27（SSH 跳板）
   │  轉送到區網，第二段 SSH 登入 yfr-mac-studio@192.168.0.43
   ▼
Mac Studio
   └─ Rex 透過 rex __internal dial-stdio 接上本機的 Rex Server
```

Mac Studio 可以照常使用公司的全流量 VPN（Tunnelblick／OpenVPN）。這條連線不需要 Mac Studio 開 Tailscale，也不需要 Tailscale Serve、手動 SSH 隧道或子網路由。

## iPhone／iPad 設定

在 **Rex › Settings › Remote Hosts** 編輯 **Mac Studio**，展開 **Advanced**。

| 欄位 | 設定 |
| --- | --- |
| Server Address | `ssh://yfr-mac-studio@192.168.0.43` |
| Advanced › Jump Host | `yfr-imac27@yfr-imac27.tail04ee51.ts.net` |
| Advanced › Proxy | `None` |
| Startup Command | 留空，使用預設的登入 shell |
| Forwards | 留空 |

- **Jump Host** 只填一筆，格式是 `帳號@主機`，不用加 `ssh://`。如果已經看到 iMac27 那一列，就不用再按 **Add**。
- 兩段 SSH 都用連接埠 `22`。跳板帳號是 `yfr-imac27`，目標帳號是 `yfr-mac-studio`。需要選金鑰時，使用已獲兩台 Mac 授權的 `Termius` 金鑰。
- **Termius** 沿用 Mac Studio 主機的 **Host Chaining**，跳板選 iMac27。
- 這組跳板位址在家也要開 Tailscale。若只在家中區網使用，可另建一個主機，Server Address 相同，Jump Host 留空，直接連 Mac Studio。

## 兩台 Mac 的設定

兩台 Mac 都要保持喚醒，並在「系統設定 › 一般 › 共享」開啟「遠端登入」。

### iMac27（192.168.0.44）

- Tailscale 保持 **Connected**，讓手機和平板能透過 `yfr-imac27.tail04ee51.ts.net` 連進來。
- `yfr-imac27` 要能用金鑰登入，並允許 SSH 轉送到 Mac Studio 的 `192.168.0.43:22`。
- 2026-12-13 已停止宣告 `192.168.0.43/32`，也已在 Tailscale 管理後台清除這條路由的核准設定。

### Mac Studio（192.168.0.43）

- 在路由器保留 `192.168.0.43` 給 Mac Studio，避免 Rex 和 Termius 的目標位址失效。
- SSH 只接受金鑰登入。`yfr-mac-studio` 的 `~/.ssh/authorized_keys` 裡，Rex 和 Termius 共用的公鑰註解是 `Termius`。
- Rex 內建的 Tailscale 維持關閉（Settings › Server › Tailscale）。
- 不用修改 `PATH`。Rex 會自行找到 `~/Library/Application Support/com.superlogical.rex/RexServer/Versions/Current/Rex Server.app/Contents/MacOS/rex`。

## 檢查與排錯

改完 Jump Host 後若一直顯示 **Reconnecting**，先儲存設定，從 App 切換器完全關閉 Rex，再重開並連線。2026-12-13 在 iPhone 上改用跳板時，重開 Rex 後就連上了。

要驗證外出連線，可在 iPhone 關掉 Wi-Fi，保留行動網路和 Tailscale，再重新連線。若仍失敗，依序檢查下列各段。

| 檢查項目 | 在哪裡測 | 操作與預期結果 |
| --- | --- | --- |
| 手機／平板 → iMac27 | iPhone／iPad | 確認 Tailscale 顯示 Connected。用 Termius 單獨登入 iMac27，應能開啟 shell。 |
| iMac27 → Mac Studio | iMac27 | 執行 `nc -z -G 2 192.168.0.43 22 && echo ok`，應顯示 `ok`。 |
| 兩段 SSH 登入 | iPhone／iPad | 用 Termius 的 Host Chaining 連 Mac Studio，執行 `whoami`，應顯示 `yfr-mac-studio`。 |
| Rex 的 SSH 連線 | Mac Studio | 手機或平板連線時執行 `pgrep -fl dial-stdio`，應看到 `rex __internal dial-stdio`。 |
| Rex 用戶端 | Mac Studio | 執行 `rex client ls`，確認清單中有剛連線的 iPhone 或 iPad。 |

若 Termius 能連、Rex 仍失敗，重試後匯出 Rex Network Log。先核對時間，避免把修改設定前的錯誤當成這次的結果。再確認連到 iMac27 時使用的帳號是 `yfr-imac27`，連到 Mac Studio 時才使用 `yfr-mac-studio`。

## 停用與金鑰管理

- 只停用 Rex 時，在 Rex › Settings › Remote Hosts 刪除該主機。Termius 仍使用同一把金鑰，保留兩台 Mac 上的公鑰。
- 經 SSH 接上 Rex 後，可以用 Mac Studio 使用者的權限執行指令。裝置遺失時，在兩台 Mac 各自的 `~/.ssh/authorized_keys` 撤銷遺失裝置對應的公鑰。其他共用該金鑰的裝置和 App 也會受影響。
