# leaf agent setup 安裝紀錄與反安裝

2026-12-16 在 Mac Studio 執行 `leaf agent setup --yes`，leaf 版本 0.20.5（`brew install deepanshumishraa/tap/leaf`）。

這個指令讓本機的 coding agent 把計畫和改動交給 leaf 審。它只設定本機有裝的 agent，這次設定了 Claude Code、Codex、Pi。Cursor、OpenCode、Antigravity、Grok Build 沒裝，所以沒動。之後如果裝了這些 agent 再跑一次 setup，會多寫它們的檔案，要先用 `leaf agent setup --dry-run` 看清楚再補記到這份筆記。

## 安裝了什麼

總共寫了 13 個檔案：改 2 個設定檔，新增 11 個檔案。

### 修改的設定檔

| 檔案 | 加了什麼 | 作用 |
| --- | --- | --- |
| `~/.claude/settings.json` | `hooks.PermissionRequest` 一筆，`matcher: "ExitPlanMode"`，指令 `'/opt/homebrew/bin/leaf' hook claude # leaf-margin`，timeout 86400 | Claude Code 要離開 plan mode 時，先把計畫開在 leaf 給你審 |
| `~/.codex/hooks.json` | `hooks.Stop` 一筆，指令 `'/opt/homebrew/bin/leaf' hook codex # leaf-margin`，timeout 86400 | Codex 的計畫開在 leaf 給你審。要先在 Codex 的 `/hooks` 信任一次才會生效 |

leaf 加的 hook，指令結尾都有 `# leaf-margin` 標記，反安裝就靠這個標記找。

順帶的格式變動：`settings.json` 的 `permissions.allow` 從單行陣列改成多行，內容不變。

### 新增的檔案

- `~/.pi/agent/extensions/leaf-margin.ts`：Pi 擴充，註冊 `leaf_review_plan` 和 `leaf_review_changes` 兩個工具
- `~/.claude/skills/{leaf,leaf-plan,leaf-review,leaf-config,leaf-sim}/SKILL.md`：給 Claude Code 的 5 個 skill
- `~/.agents/skills/{leaf,leaf-plan,leaf-review,leaf-config,leaf-sim}/SKILL.md`：同樣 5 個 skill，給 Codex、Pi 這類讀 `~/.agents/skills` 的 agent

### 之後可能出現的檔案（setup 沒寫，但跟 leaf 有關）

- `~/.codex/config.toml` 裡的 `[hooks.state."/Users/yfr-mac-studio/.codex/hooks.json:stop:0:0"]`：在 Codex `/hooks` 信任 leaf hook 之後才會出現
- `~/.config/leaf/config.toml`：leaf 自己的設定，改按鍵或設定時才會產生，安裝當下不存在

## 反安裝

要先移除 hook，再 `brew uninstall leaf`。順序反過來的話，Claude Code 的 ExitPlanMode hook 會去呼叫已經不存在的 leaf。

### 1. 移除 Claude Code 和 Codex 的 hook

只刪掉指令含有 `# leaf-margin` 的 hook，其他 hook 不動。刪完變空的 hook 群組和事件也會一起清掉。

```bash
FILTER='.hooks |= (with_entries(.value |= (map(.hooks |= map(select((.command // "") | contains("leaf-margin") | not))) | map(select(.hooks | length > 0)))) | with_entries(select(.value | length > 0)))'
for f in ~/.claude/settings.json ~/.codex/hooks.json; do
  tmp=$(mktemp) && jq "$FILTER" "$f" >| "$tmp" && cat "$tmp" >| "$f" && rm "$tmp"
done
```

- 用 `cat … >|` 寫回去，原檔權限不會變（`settings.json` 是 600）
- 用 `>|` 是因為 zsh 開了 noclobber，`>` 不能覆寫已經存在的檔案
- 這個 filter 安裝當天用兩個設定檔的複本測過，清完跟安裝前的內容一致

### 2. 移除 Codex 的信任紀錄

```bash
grep -n 'hooks.json:stop' ~/.codex/config.toml
```

有結果的話，用 nvim 刪掉 `[hooks.state."/Users/yfr-mac-studio/.codex/hooks.json:stop:0:0"]` 那一行，連同下一行的 `trusted_hash = …`。`config.toml:stop:0:0` 那段不要刪，它是原本就有的 hook，不是 leaf 加的。這筆紀錄就算留著也沒影響，只是殘留。

### 3. 移除 Pi 擴充

```bash
rm ~/.pi/agent/extensions/leaf-margin.ts
```

### 4. 移除 skill

```bash
for s in leaf leaf-plan leaf-review leaf-config leaf-sim; do
  rm -r ~/.claude/skills/$s ~/.agents/skills/$s
done
```

名稱逐一列出，不用 `leaf*` 萬用字元，免得刪到其他剛好也是 leaf 開頭的 skill。

### 5. 確認清乾淨

```bash
grep -n leaf-margin ~/.claude/settings.json ~/.codex/hooks.json
ls ~/.claude/skills ~/.agents/skills ~/.pi/agent/extensions | grep leaf
```

兩個指令都沒有輸出，就代表清乾淨了。正在跑的 Claude Code、Codex、Pi 要重開才會生效。

### 6. （選擇性）移除 leaf 本體

```bash
leaf rex uninstall            # 只有跑過 leaf rex install 才需要
brew uninstall leaf
brew untap deepanshumishraa/tap
rm -rf ~/.config/leaf
```

記得把 README 安裝段落的 `brew install deepanshumishraa/tap/leaf` 也拿掉。
