# AGENTS.md — 見積書作成

**このファイルは Codex と Claude Code の両方が読みます。**
コードに触る前に、下を最後まで読んでください。

---

## 作業を始める前に（必ず）

```bash
git pull --rebase origin main
```

**Codex と Claude Code が同じリポジトリを同じ日に触ります。** 実際に 2026-12-25 に衝突しました。
`git pull --rebase` を省くと、相手の仕事を上書きするか、やり直しになります。

そのうえで、**ハブ側の引き継ぎメモを読んでください。** 全体の流れはそちらにあります。

```bash
curl -s https://raw.githubusercontent.com/osaka-daisen/daisen-tools/gh-pages/PROGRESS.md   # いまどこまで進んだか
curl -s https://raw.githubusercontent.com/osaka-daisen/daisen-tools/gh-pages/TODO.md       # 次に何をやるか
curl -s https://raw.githubusercontent.com/osaka-daisen/daisen-tools/gh-pages/DESIGN.md     # なぜその作り方にしたか
curl -s https://raw.githubusercontent.com/osaka-daisen/daisen-tools/gh-pages/AGENTS.md     # 共通の作業ルール
```

ブラウザで見るなら https://github.com/osaka-daisen/daisen-tools

---

## このリポジトリ

- **何のツールか**: 御見積書を作って印刷・PDF保存するツール。React（Babelをブラウザで実行）で書かれています。
- **公開先**: https://osaka-daisen.github.io/estimate/
- **公開ブランチ**: `main`
- 構成: `index.html` 1枚。ビルドなし。**これは意図的です**（環境構築なしで誰でも触れるように）

---

## 落とし穴

- `buildHTML()` が生成するHTMLの `<title>` が、そのままPDFのファイル名になります。ここを直接書き換えないこと（`docFileName(d)` を通してください）
- `d.date` は `2026年12月25日` 形式を正規表現で拾っています。和暦を入れられると今日の日付にフォールバックします

## 書類作成履歴（doclog.js）を壊さないこと

このツールは共通スクリプトを読み込んでいます。

```html
<script src="https://osaka-daisen.github.io/daisen-tools/doclog.js" data-tool="見積書作成"></script>
```

- PDFのファイル名を「書類名_顧客名_日付」にし、同時に共有シートへ履歴を1行足します
- **この `<script>` 行を消さないでください。** 履歴が止まり、ファイル名もツール名に戻ります
- 印刷の入口は `doPDF() / docFileName()` です。ここを素の `window.print()` に戻さないこと
- 共通スクリプト側の仕様は `daisen-tools` の `DESIGN.md` に書いてあります

---

## 作業の区切りごとに（必ず）

1. commit して **`git push origin HEAD:main`**
2. ハブの `PROGRESS.md` に**やったことと確認結果**を追記する
   （`daisen-tools` を clone して追記 → push）
3. 気づいた課題は ハブの `TODO.md` に足す

**全部終わってから書くのでは間に合いません。** 途中で中断されても次の担当が続けられるようにしてください。

---

## 人間に確認すること

- 顧客名・電話番号・金額を新しく画面に出すとき
- 公開されるファイルを増やすとき（社内向けでも、URLを知っていれば誰でも読めます）
- 契約書・届出の**文面**を変えるとき（法的な意味が変わります）
