# CLAUDE.md

## プロジェクト概要

Teams会議の英語音声をリアルタイムで日本語音声・字幕に変換するサイドカーアプリ。
`gpt-realtime-translate` を WebRTC 経由で使い、ブラウザで動作する同時通訳ツール。

## ディレクトリ構成

```
teams_translate/
├── server/          # Node.js + Express。/session エンドポイントで client secret を発行
├── client/          # Vite + React。WebRTC 接続・字幕表示・音声再生
├── README.md
└── CLAUDE.md
```

## 開発コマンド

```bash
# バックエンド起動（ポート 3001）
cd server && npm run dev

# フロントエンド起動（ポート 5173）
cd client && npm run dev

# 両方同時起動（ルートで設定する場合）
npm run dev
```

## 重要な設計方針

### API キー管理
- OpenAI API キーは **必ずサーバー側のみ** で保持する
- フロントエンドは `/session` エンドポイントから短命の client secret を取得し、それを使って OpenAI に直接 WebRTC 接続する
- `.env` は `.gitignore` に含めること

### WebRTC 接続フロー
1. フロント → `POST /session` → サーバーが OpenAI `/v1/realtime/translations/client_secrets` を叩いて client secret を返す
2. フロント → `getDisplayMedia()` でタブ音声取得
3. フロント → `RTCPeerConnection` を作成し、`oai-events` DataChannel を開く
4. フロント → `POST https://api.openai.com/v1/realtime/translations/calls` に SDP offer を送信（Authorization に client secret を使用）
5. 翻訳音声はリモートトラックとして返る
6. 字幕は DataChannel のイベントで受け取る

### OpenAI API の使い方

```js
// client secret 発行（サーバー側）
POST https://api.openai.com/v1/realtime/translations/client_secrets
Authorization: Bearer ${OPENAI_API_KEY}
body: {
  session: {
    model: "gpt-realtime-translate",
    audio: {
      input: {
        transcription: { model: "gpt-realtime-whisper" },
        noise_reduction: { type: "near_field" }
      },
      output: { language: "ja" }
    }
  }
}

// WebRTC SDP 交換（フロント側、client secret を使用）
POST https://api.openai.com/v1/realtime/translations/calls
Authorization: Bearer ${clientSecret}
Content-Type: application/sdp
body: <SDP offer>
```

### DataChannel イベント

| イベントタイプ | 内容 |
|--------------|------|
| `session.output_transcript.delta` | 日本語字幕のデルタ |
| `session.input_transcript.delta` | 原文英語字幕のデルタ |
| `error` | エラー情報 |

### タブ音声取得

```js
// 重要: echoCancellation / noiseSuppression / autoGainControl をすべて false に
const stream = await navigator.mediaDevices.getDisplayMedia({
  video: true,  // video: true が必須（audio onlyだと動かない場合がある）
  audio: {
    echoCancellation: false,
    noiseSuppression: false,
    autoGainControl: false,
  }
});
// audio track がなければエラー
```

## 制約・注意点

- **Teams デスクトップアプリ** の音声はブラウザから取得不可。Teams Web版 (Chrome タブ) が前提
- `gpt-realtime-translate` は通常の Realtime API (`response.create` など) とは**異なる専用エンドポイント**を使う
- 現時点でカスタムプロンプト・用語集・発音ガイドは**非対応**
- `suppressLocalAudioPlayback` 制約はブラウザが対応している場合のみ使う（feature detect 必須）

## フェーズ管理

- **Phase 1（MVP）**: タブ音声取得 → 日本語音声・字幕表示 → 字幕ログ保存
- **Phase 2**: ブックマーク、会議後要約
- **Phase 3**: 自分の日本語発話 → 英語字幕（チャット貼り付け用）
- **Phase 4（後回し）**: 仮想マイク経由の双方向通訳（遅延・誤訳・相手側同意の問題あり）

Phase 4 は実装コストと UX リスクが高いため、Phase 1-3 が安定してから検討する。
