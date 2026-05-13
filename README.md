# Teams Realtime Interpreter

Teams会議の英語音声をリアルタイムで日本語音声・字幕に変換するサイドカーアプリ。

OpenAI `gpt-realtime-translate` と WebRTC を使い、ブラウザタブの音声を取得して同時通訳を実現します。Teams の標準翻訳機能が使えない社外参加者でも、自分側だけで AI 同時通訳環境を構築できます。

## アーキテクチャ

```
Teams会議 (Chrome タブ)
        ↓ getDisplayMedia() でタブ音声キャプチャ
自作Webアプリ (フロントエンド)
        ↓ WebRTC
OpenAI gpt-realtime-translate
        ↓
日本語音声再生 + 日本語/英語字幕表示
```

API キーはブラウザに置かず、バックエンドで短命の client secret を発行します。

## 技術スタック

| レイヤー | 技術 |
|----------|------|
| フロントエンド | Vite + React, WebRTC, getDisplayMedia() |
| バックエンド | Node.js + Express |
| AI | OpenAI gpt-realtime-translate, gpt-realtime-whisper |

## 前提条件

- Node.js 20 以上
- OpenAI API キー（`gpt-realtime-translate` へのアクセス権）
- Chrome ブラウザ（タブ音声キャプチャに必要）
- Teams 会議は Chrome の Web 版で参加

## セットアップ

### 1. リポジトリのクローンと依存インストール

```bash
git clone <repo-url>
cd teams_translate

# バックエンド
cd server
npm install

# フロントエンド
cd ../client
npm install
```

### 2. 環境変数の設定

```bash
cd server
cp .env.example .env
```

`.env` を編集して OpenAI API キーを設定します。

```env
OPENAI_API_KEY=sk-...
PORT=3001
```

### 3. 起動

```bash
# バックエンド（別ターミナル）
cd server
npm run dev

# フロントエンド（別ターミナル）
cd client
npm run dev
```

フロントエンドは `http://localhost:5173` で起動します。

## 使い方

1. Chrome で Teams Web 会議に参加する
2. 別タブで `http://localhost:5173` を開く
3. 「翻訳開始」ボタンを押す
4. 画面共有の選択ダイアログで **Teams 会議の Chrome タブ** を選ぶ
5. **「タブの音声を共有」にチェック**を入れて共有
6. アプリ画面で日本語音声・字幕を確認する
7. Teams 側の原音は小さめにするかミュートにする

> **注意**: デスクトップ版 Teams アプリの音声はブラウザから直接取得できません。必ず Teams **Web版** を Chrome タブで開いてください。

## 機能

### MVP（Phase 1）
- [x] Chrome タブ音声の取得（getDisplayMedia）
- [x] 英語 → 日本語音声のリアルタイム翻訳
- [x] 日本語字幕のリアルタイム表示
- [x] 原文英語字幕の表示
- [x] 字幕ログのテキスト保存

### 今後の予定（Phase 2）
- [ ] 字幕の重要発言ブックマーク
- [ ] 会議後の要約生成

### 今後の予定（Phase 3）
- [ ] 自分の日本語発話 → 英語字幕変換（チャット貼り付け用）

## コスト

`gpt-realtime-translate` は音声入出力時間あたり課金されます。

| 会議時間 | 概算コスト（USD） | 概算コスト（円・155円/ドル） |
|----------|-----------------|------------------------|
| 30 分 | $1.02 | 約 158 円 |
| 60 分 | $2.04 | 約 316 円 |

※ OpenAI 公式価格: $0.034 / 分。為替レートにより変動します。

## ディレクトリ構成

```
teams_translate/
├── server/            # Node.js + Express バックエンド
│   ├── index.js       # エントリポイント（/session エンドポイント）
│   ├── package.json
│   └── .env.example
├── client/            # Vite + React フロントエンド
│   ├── src/
│   │   ├── App.jsx
│   │   ├── hooks/
│   │   │   ├── useTabAudio.js   # getDisplayMedia ラッパー
│   │   │   └── useTranslation.js # WebRTC + OpenAI 接続
│   │   └── components/
│   │       ├── CaptionDisplay.jsx
│   │       └── Controls.jsx
│   ├── index.html
│   └── package.json
├── README.md
└── CLAUDE.md
```

## 注意事項

- **セキュリティ**: API キーは必ずサーバー側で管理し、ブラウザに露出させないこと
- **会議規約**: 相手企業・組織の音声を AI 処理するため、必要に応じて事前許可を取ること
- **専門用語**: 現時点で Realtime Translation はカスタム用語集・発音ガイドに非対応。重要な専門用語・人名・数字は実音声で事前検証を推奨
- **遅延**: リアルタイム翻訳には数百ミリ秒〜1秒程度の遅延が発生する場合があります
