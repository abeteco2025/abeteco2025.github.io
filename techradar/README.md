# テックレーダ（Web版）/ Tech Radar (web edition)

日本語は下に，English is below.

版番号 / Version: **v1.0**

試す / Try it: https://abeteco2025.github.io/techradar/

作者 / Author: [Abeteco](https://abeteco.com)

## 日本語

Excel または CSV を読み込んで，レーダ図（技術の棚卸し図）を表示するツールです。
**`tech_radar.html` をブラウザ（Edge / Chrome など）で開くだけ**で使えます。インストール不要。
読み込み・描画・保存はすべてブラウザの中で行い，データが外部に送信されることはありません（インターネット接続も不要）。
画面は日本語と英語を切り替えられます（初期値はブラウザの言語）。一式をまとめた `tech_radar.zip` もあります（展開して使います）。

### 使い方

1. `template/` の Excel を開きます。日本語版と英語版（`_en`）があります。
   - `tech_radar_template.xlsx` … 記入用の空のひな形（記入例の2行は「表示」が×なので図には出ません）
   - `tech_radar_sample.xlsx` … 架空データ20件の見本
   - `tech_radar_sample_previous.xlsx` … 「前回ファイルとの比較」を試すための見本
   - `tech_radar_template_en.xlsx` / `tech_radar_sample_en.xlsx` / `tech_radar_sample_previous_en.xlsx` … 上の英語版
2. 「技術一覧」シート（英語版は Technologies）に技術を入力し，「設定」シート（Settings）でリング名・分類名・基準日などを決めます（説明シートに書き方があります）。
3. `tech_radar.html` を開き，Excel（または CSV）をドラッグ＆ドロップするか，「ファイルを選ぶ」ボタンで選びます。
4. 図を確認し，必要に応じて SVG / PNG / 対応表 CSV で保存します。

前回の Excel を読み込むと，リングの移動（内向き／外向き）・新規・削除を自動で判定して図に重ねます。

### 注意

- 画面での変更（絞り込み・タイトルの変更など）は保存されません。元データは常に Excel／CSV です。保存されるのは，差し色・言語・書き出しの透かしの設定だけです。
- サンプルのデータはすべて架空です。
- 本ツールは無保証です。ご利用は自己責任でお願いします。

## English

A tool that reads an Excel or CSV file and draws a radar chart (a technology inventory chart).
**Just open `tech_radar.html` in your browser (Edge, Chrome, etc.).** No installation needed.
Loading, drawing and saving all happen inside your browser. Your data is never sent anywhere, and no internet connection is needed.
The screen can be switched between Japanese and English (the default follows your browser's language). `tech_radar.zip` bundles everything (unzip it before use).

### How to use

1. Open an Excel file in `template/`. There are Japanese files and English files (`_en`).
   - `tech_radar_template_en.xlsx` ... an empty template to fill in (the two example rows are marked "x" in the show column, so they do not appear in the chart)
   - `tech_radar_sample_en.xlsx` ... a sample with 20 fictional items
   - `tech_radar_sample_previous_en.xlsx` ... a sample for trying the comparison with a previous file
   - `tech_radar_template.xlsx` / `tech_radar_sample.xlsx` / `tech_radar_sample_previous.xlsx` ... the Japanese versions of the above
2. Enter technologies on the Technologies sheet and decide the ring names, category names and as-of date on the Settings sheet (see the Guide sheet).
3. Open `tech_radar.html`, then either drag and drop the Excel (or CSV) file onto it or click "Choose a file" and select it.
4. Check the chart and save it as SVG, PNG or a table CSV if needed.

If you load the previous Excel file, ring moves (inward / outward), new items and removed items are detected automatically and marked on the chart.

### Notes

- Changes you make on screen (filters, title edits, etc.) are not saved; your Excel or CSV file is always the source of truth. Only three settings are remembered: accent color, language and the export watermark.
- All sample data is fictional.
- This tool is provided without warranty. Use it at your own risk.

## ライセンス / License

MIT License（`LICENSE`）。Abeteco の名称とロゴは MIT ライセンスの対象外です。同梱ライブラリ SheetJS Community Edition（Apache-2.0）の表記は `tech_radar.html` 内に含まれています。
MIT License (`LICENSE`). The Abeteco name and logos are not covered by the MIT License. The notice for the bundled SheetJS Community Edition (Apache-2.0) is included in `tech_radar.html`.
