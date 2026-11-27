# YuichaMart-Info

YuichaMart の Unity ツール（BOOTH 配布）が「新しい版があります」と知らせるための版情報です。
各ツールは Unity で窓を開いたときに `versions.json` を 1 日 1 回まで読み、手元より新しい版があれば窓に小さく表示します。自動で更新はしません。

## 版を上げたとき

`versions.json` の該当ツールの `version` を新しい版に書き換えてコミットします。`url` は BOOTH の商品ページです。

| id | ツール |
|---|---|
| KamiPita | Kami-Pita |
| AFKPoseChanger | AFK Pose Changer |
| ExMenuOrganizer2 | ExMenu Organizer 2 |

BOOTH に新しい版を上げてから書き換えてください。先に書き換えると、まだ買えない版のお知らせが出ます。
