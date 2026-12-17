# ComfyUI-Kling-4-5 — Kling 4.5（Kling 4.5 Preview）VRAM 0GB カスタムノード：最長45秒音声付き動画・2Dアニメ4拍殺陣作画・480p→1080p昇格

[English](./README.md) · [简体中文](./README.zh-CN.md) · [한국어](./README.ko.md) · [ComfyUI 導入ガイド](https://apimodels.app/ja/kling-4-5-comfyui) · [2Dアニメ作画スタジオ](https://apimodels.app/ja/kling-4-5-anime) · [API ドキュメント](https://apimodels.app/docs/kling-4-5)

追加パッケージ不要・**ローカル VRAM 0GB** で動作する **Kling 4.5（英語公式名 Kling 4.5 Preview）専用 ComfyUI カスタムノード**です。ComfyUI 上の `IMAGE` テンソルをそのまま開始・終了フレームに接続し、**最長45秒の日本語セリフ・効果音同期動画**、**3D崩れを防ぐ2Dアニメ4拍殺陣プロンプト生成**、さらに **$0.065/秒の480p下書きから同じ動きのまま1080p本番（$0.25/秒）へ昇格する `draft_task_id` ワークフロー**を実行できます。

> **Kling 4.5 はオープンソース（ローカル `.safetensors` 重み）ですか？**
> いいえ。Kling 4.5 は商用クローズドモデルであり、ローカルGPU単体で動く重みファイルは公開されていません。本ノードはローカルの ComfyUI グラフから [APIMODELS (`apimodels.app`)](https://apimodels.app/ja/models/kling-4.5) の従量課金 API を呼び出します（月額サブスク不要・新規登録で **$0.20 無料クレジット付与＝3秒480p試作 $0.195 が1本無料**・失敗タスクは **$0.00**）。

## 収録ノード一覧

- **`Kling 4.5 45s Text-to-Video (Preview)`**：3〜45秒（または `"auto"`）・44.1kHz ステレオ音声付き動画生成（最大52,000文字のマルチカット脚本対応）。
- **`Kling 4.5 First / Last Frame I2V`**：`LoadImage` や [Nano Banana 3](https://github.com/apimodels/comfyui-nano-banana-3) の `IMAGE` 出力を開始フレーム／終了フレームへ直結可能。
- **`Kling 4.5 2D Anime & 4-Beat Sakuga Studio`**：日本のアニメ制作で実証された **4拍殺陣フォーミュラ（予備動作 → 急加速＆2Dスミア → 白黒インパクトフレーム → 残心＆カギ括弧セリフ口パク＋180度左右立ち位置固定）** を自動構築。
- **`Kling 4.5 480p Draft -> 1080p Upgrade (draft_task_id)`**：480p下書きの `task_id` を接続し、採用テイクだけを14日以内に1080pへフレームロック昇格（10テイク厳選時の制作コストを **64.0% 削減**）。

## インストール（追加 `pip` 依存ゼロ）

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/apimodels/ComfyUI-Kling-4-5.git
# ComfyUI を再起動
```

## 関連リンク

- **Kling 4.5 AIアニメ・2D作画スタジオ（ブラウザ版・OC立ち絵4種内蔵）**：[apimodels.app/ja/kling-4-5-anime](https://apimodels.app/ja/kling-4-5-anime)
- **Kling 4.5 ComfyUI ローカル導入ガイド**：[apimodels.app/ja/kling-4-5-comfyui](https://apimodels.app/ja/kling-4-5-comfyui)
- **Higgsfield 月額サブスク不要・従量課金比較**：[apimodels.app/ja/compare/higgsfield-kling-4-5-alternative](https://apimodels.app/ja/compare/higgsfield-kling-4-5-alternative)
- **日本人クリエイター178事例を含む X 実測553プロンプト集**：[apimodels.app/kling-4-5-prompts](https://apimodels.app/kling-4-5-prompts)


## 2-Stage Manga-to-Anime & 10-Term Sakuga Playbook (v1.1.0)
- **Interactive 2D Anime & 52K JSON Director Studio**: https://apimodels.app/kling-4-5-anime (JA: https://apimodels.app/ja/kling-4-5-anime)
- **2-Stage B&W Manga to Color Voiced Anime Studio ($0.167 Free Trial)**: https://apimodels.app/manga-to-anime (JA: https://apimodels.app/ja/manga-to-anime)
- **Komiko vs DomoAI vs Vidu vs APIMODELS Cost Benchmark**: https://apimodels.app/compare/komiko-domoai-vidu-anime-alternative
