# SwiftUI Calendar App

SwiftUIで制作した予定管理アプリです。

カレンダーから日付を選択し、予定の追加や確認ができるようにしています。

## URL

- Portfolio：https://web-portfolio-h-fukumoto.vercel.app/

## Screenshots

<p align="center">
    <img src="./docs/images/Schedules-calendar.png" width="220" alt="カレンダー画面">
    <img src="./docs/images/Schedules-list.png" width="220" alt="予定一覧画面">
    <img src="./docs/images/Schedules-notifi.png" width="220" alt="予定通知画面">
<p>

## Demo

https://github.com/user-attachments/assets/4bd8e1a2-2d19-4ece-b356-940da3cccc9d

## 主な機能

- 月別カレンダー表示
- 前月・翌月への移動
- 日付ごとの予定登録
- 予定一覧の表示
- 開始時刻順での並び替え
- 当日の予定確認
- サーバーへの予定保存・取得

## サーバー通信について

公開用リポジトリでは、セキュリティ上の理由から実際のAPIエンドポイントを
ダミーURLに置き換えています。

## 使用技術

- Swift
- SwiftUI
- URLSession
- Codable
- PHP
- MySQL

## 開発した理由

SwiftUIの画面構成やデータ管理、サーバー通信について学ぶために制作しました。

カレンダー表示だけでなく、予定の登録やサーバーへの保存まで実装しています。

## 工夫した点

- カレンダーの日付を7列で表示した
- 年月日から予定を絞り込めるようにした
- 予定を開始時刻順に表示した
- 通信処理と画面表示を分けて管理した
- iPhoneの画面幅に合わせてレイアウトを調整した

## 今後追加したい機能

- 予定の編集・削除
- 通知・リマインダー
- 週表示・日表示
- ログイン機能
- ユーザー間での予定共有

## Author

福本陽翔

- GitHub：https://github.com/k24rs110h-fukumoto
- Portfolio：https://web-portfolio-h-fukumoto.vercel.app/
