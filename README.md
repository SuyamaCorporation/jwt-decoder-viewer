# jwt-decoder-viewer (JWT 構造ビューア)

## 概要
JWT 文字列を Header / Payload / Signature の 3 セクションに分割表示する教育用ビューア。署名検証は行わない。

## 機能
- JWT 文字列入力 → Base64URL デコード後 JSON 整形（インデント 2）
- Header / Payload / Signature を色分けカードで表示
- 標準クレーム（exp / iat / nbf / iss / sub / aud）を JST 日時とともに併記
- exp 経過判定（残時間表示）
- invalid JWT 時にエラーメッセージ表示
- サンプル JWT 挿入ボタン
- 直近入力を localStorage 復元

## 技術
- 静的SPA / Tailwind CDN / localStorage 永続化 (key: app-factory-jwt-decoder-viewer-v1)
- 依存ゼロ・ローカル動作・外部 API 不要

## 使い方
1. index.html をブラウザで開く
2. JWT 文字列を貼付け（または「サンプル挿入」）
3. 3 セクションのデコード結果と標準クレーム解釈を確認

## 制約・倫理
- 入力データはローカル処理のみ、外部送信なし
- 商標非依存・著作権侵害なし
- 注記: 署名検証は行わず教育用・本番ではライブラリ利用必須

## 通番
rank 323 / アプリ工場 2026-06-06 サイクル
