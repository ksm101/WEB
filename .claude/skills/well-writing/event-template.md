# 事件 JSON 範本

產出的 JSON 要能直接貼進遊戲編輯器「事件」分頁的「進階：直接編輯 JSON」。引擎原始碼在 `dungeon/index.html` 的「資料事件引擎」段落（`runData`、`applyEffects`、`condOk`）；不確定時以原始碼為準。

## 結構

```json
{
  "id": "英數ID，不可重複",
  "title": "安價標題（2–6 字）",
  "type": "loot | trap | omen | shrine | npc | fight",
  "layers": [0, 1, 2],
  "prio": false,
  "cond": {},
  "nodes": {
    "start": {
      "text": "井主發文。換行＝新段落。「」是對白，*星號* 是低語。",
      "effects": [],
      "prompt": "（選填）這個節點的安價標題",
      "choices": [
        {
          "text": "選項文字",
          "note": "小字說明",
          "grim": false,
          "lie": "（選填）目擊名稱或 all",
          "cond": {},
          "pre": [],
          "check": { "stat": "str | agi | wil | wit | cha | luck", "mod": 0, "label": "判定名稱" },
          "ok":   { "text": "成功的敘述", "effects": [], "goto": "下一個節點ID或空白" },
          "fail": { "text": "失敗的敘述", "effects": [], "goto": "" }
        },
        { "text": "不判定的選項", "then": { "text": "結果", "effects": [], "goto": "" } },
        { "text": "離開" }
      ]
    },
    "另一個節點": { "auto": { "check": { "stat": "wil", "mod": 0 }, "ok": {}, "fail": {} } }
  }
}
```

- `type` 決定門口的提示文字；`layers` 是出現在第幾層（0、1、2）。
- `luck` 判定的 `mod` 是成功機率（%）。
- 節點用 `auto` 時，不給玩家選項，直接判定。
- 選項沒有 `check` 時用 `then`；有 `check` 時用 `ok`／`fail`。

## 效果（effects 陣列的每一項）

每一項都可以加 `"chance": 數字`（觸發機率 %）和 `"cond": {...}`（條件成立才觸發）。

| t | 參數 | 說明 |
|---|---|---|
| `text` | `text` | 追加一則敘述 |
| `hp` | `n`, `cause` | 生命；負數是受傷，`cause` 是因此而死時的描述 |
| `san` | `n`, `cause` | 理智 |
| `hunger` | `n` | 飢餓；負數是吃飽 |
| `torch` | `n` | 火光（房間數） |
| `item` | `id`, `n` | 道具；負數是失去 |
| `loot` | `n` | 隨機戰利品 |
| `loseRandom` | | 隨機失去一件道具 |
| `buff` / `unbuff` | `id`, `dur` | 獲得或移除狀態 |
| `injury` / `cure` | `id` | 受傷或治癒（`cure` 可用 `all`） |
| `flag` | `id`, `v`, `msg` | 設定旗標 |
| `deed` | `id`, `text` | 記下因果：設旗標，並顯示在側欄 |
| `karma` | `sin`, `virtue` | 罪業與善行 |
| `rep` | `fac`, `n` | 名聲（`poor`、`cult`、`crim`） |
| `trust` | `who`, `n`, `except` | 同伴信任（`who` 可用 `all`） |
| `witness` | `deed` | 記下在場的同伴，給謊話選項用 |
| `fight` | `enemy`, `win`, `lose` | 戰鬥；`win`／`lose` 是之後要跳去的節點 |
| `squad` | `group`, `win`, `lose` | 小隊輪流上場，死掉的成員會一直死著 |
| `skill` / `unskill` | `id` | 學會或忘記技能 |
| `lore` | `text` | 禁忌知識（理智上限 −1） |
| `weapon` | `name`, `dn`, `ds`, `dp` | 更換武器 |
| `truehints` | | 這間房間的門口提示不再說謊 |
| `end` | `ending`, `cause` | 走到結局 |

## 條件（cond）

所有欄位都要同時成立；空的 `{}` 代表永遠成立。

| 欄位 | 說明 |
|---|---|
| `bg` | 出身陣列：`deserter`、`robber`、`nun`、`medic` |
| `item`, `count` / `noitem` | 有或沒有某道具 |
| `flag` / `noflag` | 有或沒有旗標，多個用逗號分隔 |
| `party` / `partyAny` | 某同伴在隊伍中／至少一名同伴 |
| `buff` | 有某狀態 |
| `skill` / `noskill` | 有或沒有某技能（也可以用旗標 `skill_ID`） |
| `lore` | 禁忌知識至少幾點 |
| `sinMin` / `virtueMin` | 罪業／善行至少 |
| `dead` / `alive` | 某敵人已死／還活著 |
| `anyDead` / `noneDead` | 小隊有人死了／沒人死 |

## 命名慣例

- 事件 ID：英文小寫，例如 `cannibals`、`husband_hunt`。
- 遇過旗標：`事件ID_met`。
- 因果旗標：`deed_事件_行為`，例如 `deed_family_killed`。
- 敵人死亡旗標（自動）：`dead_敵人ID`。
- 技能旗標（自動）：`skill_技能ID`。
- 只在事件裡登場的敵人，要在「敵人」分頁勾「不會隨機出現」。

## 現有 ID 速查

- 道具：`bread` `meat` `manflesh` `mushroom` `bandage` `herb` `tonic` `holy` `torch` `coin` `lockpick` `rope` `journal` `whistle`
- 傷勢：`armbreak` `legwound` `bleeding` `infection` `eye` `fingers` `sewn`
- 同伴：`ys` `mor` `lorna` `valen`
- 小隊：`scav`（成員 `scav_duke` `scav_nell` `scav_bart`）
- 常用旗標：`knowSign` `knowPass` `knowHem` `knowSated` `climbRoute` `ate`（吃人肉次數）`family_killed` `family_helped` `scav_friend` `scav_enemy`
