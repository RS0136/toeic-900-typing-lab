# TOEIC 900 Typing Lab

GitHub Pages にそのまま置ける、静的な英語学習ページです。  
英文をタイピングしながら、TOEIC 900 レベル相当の語彙・英文法を練習できます。

## 搭載モード

- **英単語モード**
  - 上級ビジネス語彙
  - 会計・監査・法務・研究開発系の文
  - コロケーションごと覚えやすい英文

- **英文法モード**
  - 倒置
  - 仮定法
  - 分詞構文
  - 未来完了
  - 強調構文
  - 関係節
  - 譲歩表現 など

## 主な機能

- 英文のリアルタイム文字ハイライト
- WPM / 正確率 / 経過時間の表示
- 和訳と解説の表示
- ミスした文・スキップした文の自動復習ラウンド
- ローカル保存される簡易設定（最後に選んだモード、和訳先表示のON/OFF）

## ファイル構成

- `index.html`
- `styles.css`
- `script.js`
- `index-standalone.html`
- `.nojekyll`

## GitHub Pages への公開手順

1. 新しい GitHub リポジトリを作成する
2. このフォルダ内のファイルをリポジトリのルートにアップロードする
   - ひとまず最短で公開したい場合は `index-standalone.html` を `index.html` にリネームして 1 ファイルだけ置いても動きます
3. GitHub の **Settings > Pages** を開く
4. **Source** で **Deploy from a branch** を選ぶ
5. Branch を **main**、Folder を **/(root)** にする
6. 数分待って公開URLを開く

## カスタマイズしやすい点

- 出題文を増やしたい場合は `script.js` の `DATA` を増やす
- 色やレイアウトを変えたい場合は `styles.css` を編集する
- モードを追加したい場合は `DATA` と `MODE_INFO` を増やす

## メモ

- GitHub Pages の branch 公開では `.nojekyll` を入れておくと、Jekyll を意識せず静的ファイルをそのまま配信しやすいです。
- 句読点やスペースも判定対象です。
