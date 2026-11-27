# aria-svs-update

ARIA SVS のアップデート通知用。アプリは起動時に `version.json` を読むだけ (利用者の情報は何も送らない)。

- 新しい版を BOOTH に上げた **後で** `version.json` の version と message を書き換える
- アプリ: `app.version` (例 "0.06")、音源: `models.<識別名>.version` (例 "0.2")
- モデル本体 (.yvs3) はここに置かない
