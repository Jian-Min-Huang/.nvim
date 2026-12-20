# iPad 用 Jump Desktop 連 Mac 一直卡在 Connecting

2026-12-04，Mac Studio，Jump Desktop Connect 10.15.53.0。iPad 已通過驗證，但 Mac 端一直等不到可擷取的畫面清單。當時 `CursorUIViewService` 持有 **6,137 個視窗**。結束這個程序後，查詢時間中位數從 2,254 ms 降到 47 ms，重連時的清單查詢逾時也消失了。

## 下次怎麼判斷

先從 iPad 重試一次並記下時間。用 [Rex 或 Termius 連到 Mac Studio](rex-ipad-remote.md)，在登入桌面的同一個帳號下執行。以下檢查只列出時間、事件和視窗數量。

```bash
LC_ALL=C awk '/Connection Established/ {print $1, $2, "Connected"}
     /Authentication Succeeded/ {print $1, $2, "Authenticated"}' \
  "/Library/Logs/Jump Desktop/access.log" | tail -6

agent="$HOME/Library/Logs/Jump Desktop/Agent_$(date +%Y_%m_%d).log"
LC_ALL=C awk '
  /Get share?able content timeout/ {t=$1 " " $2; n++}
  /Could not find any screens/ {s=$1 " " $2}
  /Stream stopped:.*Code=-3815/ {e=$1 " " $2}
  END {
    if (t) print t, "Content timeout", "(count=" n ")"
    if (s) print s, "No screens"
    if (e) print e, "Stream stopped (-3815)"
  }' "$agent"

osascript -l JavaScript -e '
ObjC.import("CoreGraphics")
const ws = ObjC.deepUnwrap(ObjC.castRefToObject($.CGWindowListCopyWindowInfo(0, 0)))
const owned = ws.filter(w => w.kCGWindowOwnerName === "CursorUIViewService")
"Total=" + ws.length + "  CursorUIViewService=" + owned.length + "  OnScreenByCursorUIViewService=" + owned.filter(w => w.kCGWindowIsOnscreen).length
'
```

- 先對時間。第一段列出最近的連線和驗證事件。第二段列出當天每種錯誤最後出現的時間，`count` 是當天清單逾時的總次數。重連時觀察它有沒有增加，避免誤判舊錯誤。跨日要把 `agent` 改成事發日的檔名。
- **符合這次故障**的線索是同一次嘗試已有 `Authenticated`，接著反覆出現 `Content timeout`，而 `CursorUIViewService` 的視窗數暴增到數千個。這是當時的量級，沒有固定的故障門檻。
- 只有 `No screens` 或 `Stream stopped (-3815)` 時，先查螢幕是否剛休眠或切換顯示器。可用 `pmset -g log | grep 'Display is turned' | tail -6` 對時間。如果連驗證成功的紀錄都沒有，先查連線和登入。

## 符合症狀時怎麼恢復

1. 結束 iPad 上卡住的連線。在 Mac 執行 `ps -axo pid,etime,comm | grep '/CursorUIViewService$'`，記下第一欄的程序編號（PID）。
2. 執行 `killall CursorUIViewService`，等幾秒後重查 PID 和視窗數。只有原本的 PID 仍在、視窗數仍高達數千個時，才執行 `killall -9 CursorUIViewService` 強制終止程序。
3. 視窗數降下來後，從 iPad 重新連線，確認看得到桌面，且這次的日誌沒有新增 `Get sharable content timeout`。

## 當時卡在哪一步

Jump 的 `access.log` 已記錄 `Connection Established` 和 `Authentication Succeeded`。接著 Mac 端要透過 ScreenCaptureKit 取得[可擷取的顯示器、應用程式和視窗](https://developer.apple.com/documentation/screencapturekit/scshareablecontent)，才能選擇來源並開始傳畫面。卡住時，Agent 日誌先反覆出現 `Get sharable content timeout`，再出現 `Could not find any screens` 和 `Could not start screen capture, retrying`。

記憶中的「數量」指的是 **macOS 登記的視窗物件數**，和 Mission Control 的桌面空間（Spaces）、[Jump 的虛擬顯示器](https://docs.jumpdesktop.com/viewer/virtual-displays/) 是不同概念。`CGWindowListCopyWindowInfo(0, 0)` 統計的是這個使用者工作階段的所有視窗，包含未顯示的視窗。它用來找出哪個程序持有大量視窗，數字不等於 Jump 最終收到的可分享項目數。

`CursorUIViewService` 屬於 macOS 的文字輸入介面（`com.apple.TextInputUI.xpc.CursorUIViewService`）。像文字游標旁的輸入法提示，也能以小視窗呈現。當天恢復後曾量到一個 64 × 64、`onscreen=false` 的視窗。這說明為何桌面上沒開幾個 App，系統仍可能有許多視窗物件。

## 12 月 4 日的前後對照

以下時間為台灣時間。數據取自當日排查時保存的 Jump 日誌、macOS 系統日誌和 Core Graphics 計數。

| 時間 | 觀察 |
| --- | --- |
| 15:24:24 | iPad 通過驗證後，畫面清單查詢逾時。六次完整的 `fetchShareableContent` 耗時 2,204～2,278 ms。 |
| 15:30:36 | 全部 7,064 個視窗中，`CursorUIViewService` 占 6,137 個，其他程序合計 927 個。 |
| 15:30:52～55 | 強制結束 `CursorUIViewService` 後只剩 927 個視窗，剛好少了 6,137 個。 |
| 15:35:06 | iPad 重連，三次查詢分別耗時 43、47、47 ms，原本的清單逾時消失。 |
| 15:35:39～15:39:14 | 顯示器關閉時串流停止，另有 `-3815` 和 `No screens`。喚醒後查詢耗時 73 ms，擷取恢復。 |

最能看出問題的一次，系統在 **15:24:25.291** 開始查詢，Jump 在 **15:24:27.307** 記錄逾時，系統到 **15:24:27.495** 才完成，晚了 188 ms。由同一版 Jump 多次重試的時間差推算，這一步約等 2 秒。這是本次觀察值，和 iPad 整體連線逾時是兩個不同的時間。

**能確定的範圍**是清單查詢超時，且清掉異常累積的視窗後查詢明顯加快。視窗為什麼會累積仍未知。當天恢復後連切 10 次輸入法，這個程序的視窗數仍是 1，沒有重現每切換一次就多留一個視窗的現象。
