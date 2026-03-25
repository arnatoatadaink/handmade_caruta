# plan_caruta.md — 自作カルタWebアプリ 設計計画

## 概要

自分で描いた絵を使い、50音すべてを自作できるブラウザ動作のカルタゲームアプリ。
インストール不要・ローカルファイル or Webホスティングで動作。

---

## ゴール

- 50音（あ〜ん）の札を**すべて自作**できる
- 絵札に**自分のイラスト画像をアップロード**して使える
- ブラウザ上で**実際にカルタとして遊べる**
- シンプルな1人用 or 複数人（同一画面）プレイ

---

## 技術スタック（案）

| 用途 | 技術 |
|------|------|
| UI / ロジック | React (Vite) または Vanilla JS |
| スタイル | Tailwind CSS |
| 画像保持 | ブラウザの IndexedDB or localStorage (base64) |
| 音声読み上げ | Web Speech API (SpeechSynthesis) |
| データ形式 | JSON（札データ） |
| ホスティング | GitHub Pages / ローカルHTML |

---

## データモデル

```json
{
  "cards": [
    {
      "id": "a",
      "yomi": "あ",
      "text": "あめがふる　あしたはどこへ",
      "imageBase64": "data:image/png;base64,..."
    },
    ...
  ]
}
```

- `yomi`: 読み札の頭文字（あ〜ん）
- `text`: 読み上げるテキスト（読み句）
- `imageBase64`: 絵札の画像（ユーザーがアップロード）

---

## 画面構成

```
/ (ルート)
├── 編集モード（カルタ作成）
│   ├── 50音一覧テーブル
│   ├── 各行: 文字 / 読み句入力 / 画像アップロード
│   └── JSON エクスポート / インポート
│
└── プレイモード（ゲーム）
    ├── 絵札グリッド（全札表示）
    ├── 読み上げボタン（ランダム or 順番）
    ├── タップで札を取る
    └── 残り枚数カウンタ / 結果表示
```

---

## フェーズ計画

### Phase 1 — 編集機能
- [ ] 50音テーブルUI
- [ ] 読み句テキスト入力
- [ ] 画像アップロード（PNG/JPG → base64）
- [ ] IndexedDB への保存
- [ ] JSON エクスポート / インポート

### Phase 2 — プレイ機能
- [ ] 絵札グリッド表示
- [ ] Web Speech API で読み句を読み上げ
- [ ] 絵札タップで「取る」アクション
- [ ] 取った枚数カウント / ゲーム終了判定

### Phase 3 — UX改善（任意）
- [ ] 複数プレイヤー対応（取った枚数を人別に記録）
- [ ] カルタセットの複数管理
- [ ] 読み上げ速度・音量調整
- [ ] スマホ対応（レスポンシブ）

---

## ファイル構成（予定）

```
caruta/
├── index.html
├── src/
│   ├── main.jsx (or main.js)
│   ├── components/
│   │   ├── EditMode.jsx      # 編集画面
│   │   ├── CardRow.jsx       # 各50音の行
│   │   ├── PlayMode.jsx      # プレイ画面
│   │   └── CardGrid.jsx      # 絵札グリッド
│   ├── hooks/
│   │   └── useCardStore.js   # IndexedDB I/O
│   └── utils/
│       ├── speech.js         # Web Speech API
│       └── storage.js        # export/import JSON
├── package.json
└── vite.config.js
```

---

## 懸念事項 / メモ

- 画像をbase64でIndexedDBに保存すると**1セット数MB**になる可能性あり → 許容範囲か確認
- Web Speech API の日本語音声は**ブラウザ依存**（Chrome/Edge推奨）
- 50音は「ん」含む46文字を基本とし、濁音・半濁音は任意拡張とする

---

## 参考

- [Web Speech API (MDN)](https://developer.mozilla.org/ja/docs/Web/API/Web_Speech_API)
- [IndexedDB (MDN)](https://developer.mozilla.org/ja/docs/Web/API/IndexedDB_API)
