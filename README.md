# 基本情報技術者試験 (FE) Practice

基本情報技術者試験（FE）の合格を目指す学習アプリ。練習問題150問と教科書40トピックをブラウザで完結。オフライン動作対応（PWA）。

## 使い方

ブラウザで開くだけ。

**公開版:** https://foolish1023.github.io/fe-exam/

**ローカル実行:**

```bash
git clone https://github.com/foolish1023/fe-exam.git
cd fe-exam
python3 -m http.server 8766
```

その後 `http://localhost:8766/` を開く。

## 機能

- **練習問題 150問** — 6章構成（基礎理論 / アルゴリズム / コンピュータシステム / 技術要素 / 開発・マネジメント / ストラテジ）
- **教科書 40トピック** — 章ごとに重要テーマを解説。ハマりどころを明示
- **PWA** — スマホにインストール可能。完全オフライン動作
- **ダークモード** — 自動切替 + 手動トグル
- **進捗保存** — 正誤・復習フラグを localStorage に永続化
- **アクセシビリティ** — WCAG AA準拠、キーボードナビゲーション対応

## 構成

| ファイル | 役割 |
|---|---|
| `index.html` | SPA本体。UIと状態管理 |
| `questions.js` | 練習問題150問 |
| `lessons.js` | 教科書40トピック |
| `sw.js` | Service Worker（オフライン対応） |
| `manifest.webmanifest` | PWAマニフェスト |

## ライセンス

私的学習用。問題は学習目的で自作。
