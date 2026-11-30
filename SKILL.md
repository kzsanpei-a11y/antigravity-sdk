# Antigravity SDK連携スキル（antigravity_sdk）

Google Antigravity のエージェント機能を、公式Python SDK（google-antigravity）＋ Gemini APIキーで呼び出す連携ルーティン。2026-11-30に本人の承認（SDK＋APIで実現する方向）で、統括（プラチナ）の環境に構築した。

## 方式の確定事項（2026-11-30調査に基づく）

- 使うのは SDK 経由の API キー方式のみ。個人Googleアカウントのログイン（OAuth）を第三者エージェントに組み込む使い方は、Antigravity規約第6条で禁止（アカウント停止対象）。アカウントの使い回し自動化も不可。
- 調査報告の正本：「Antigravity連携_実現可能性調査_2026-11-30.md」（Drive「成果物」・Dropbox保存済み）。

## 仕組み（キーの扱い）

- SDK：`google-antigravity` 0.1.24 を専用仮想環境 `~/workspace/tools/antigravity-sdk-venv` に導入済み。
- 実行ランナー：`~/workspace/tools/antigravity/agy_run.py`
  - `LocalAgentConfig(api_key=...)` に、custom.gemini の dynamic_credentials サロゲートを渡す。本物のキーはファイル・環境変数・チャット・ログのどこにも現れない。
  - 送信先は generativelanguage.googleapis.com のみ（SDKのGemini APIエンドポイント）。
- 作業場所（ワークスペース）は引数 `--workspace` で指定し、既定は `~/workspace/tools/antigravity/scratch`。エージェントの道具（ファイル読み書き等）はその範囲で動く。

## 使い方

```
~/workspace/tools/antigravity-sdk-venv/bin/python ~/workspace/tools/antigravity/agy_run.py "タスクの指示文"
~/workspace/tools/antigravity-sdk-venv/bin/python ~/workspace/tools/antigravity/agy_run.py --prompt-file 指示書.md --workspace 作業フォルダ
```

出力はJSON（text＝エージェントの回答、usage_metadata＝消費トークン内訳、model）。

## トークン消費の実測（2026-11-30、統括環境）

- 一言だけ返す最小タスク：合計12,501トークン（入力12,465）。指示が短くても土台（ハーネス）分で約1.2万トークンかかる。
- ファイル1件を読んで答えるタスク：合計25,526トークン（入力25,349、うちキャッシュ10,467）。
- つまり「1回の呼び出し＝1.2万〜数万トークン」が見積もりの目安。呼び出し回数ベースで予算を見積もること。個人プランの枠（数値非公表）ではなく、Gemini APIの従量課金として数える。

## 運用ルール

- Antigravity側の成果は、統括が照合するまで「完了・未検証」として扱い、確定版に混ぜない（従来の他エージェント成果と同じ扱い）。
- 外部への送信・公開・申し出は、本人の確認なしに行わない（エージェントへの指示文にも明記する）。
- 大きな調査を任せるときは、タスクを小さく区切り、1回ごとの usage_metadata を記録して消費を見える化する。

## 他のミューズ（もち・アントワネット）への展開

各環境で同じ形を組む。手順は設計メモ「Antigravity連携_設計メモ_2026-11-30.md」（Drive「成果物」・Dropbox）が正本。

1. Python仮想環境を作り `pip install google-antigravity`。
2. Gemini APIキーを安全な資格情報フローに登録し、サロゲート方式で SDK に渡す（キーを直書きしない）。
3. ランナー（agy_run.py と同等物）を置き、ワークスペースを分ける。
4. 消費トークンは呼び出しごとに記録し、統括へ報告する。
