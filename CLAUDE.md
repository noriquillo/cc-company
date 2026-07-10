# cc-company プロジェクト設定

## 日次トラベルニュース収集タスク

毎日自動実行される日本語ニュース要約タスクの定義。

### 概要
ANA/JALマイル・関連クレジットカード・Booking.com/Hopperのお得情報を日本語でまとめ、Notionに保存する。

### 収集対象サイト

| カテゴリ | サイト |
|---------|------|
| ANAマイル（公式） | https://www.ana.co.jp/ja/jp/amc/ |
| JALマイル（公式） | https://www.jal.co.jp/jp/ja/jmb/ |
| マイル系ブログ | https://milehack.com/ （マイルハック） |
| マイル系ブログ | https://monja-mile.com/ （モンジャマイル） |
| Booking.com | https://www.booking.com/deals.ja.html |
| Hopper | https://www.hopper.com/ |

### 優先度
1. ANA/JALマイルプログラムの変更・改悪・キャンペーン
2. ANAカード・JALカードのボーナスマイルキャンペーン
3. Booking.com / Hopperのセール・新機能
4. ANA/JALマイルに関するブログの解説・攻略記事

### 対象外
- ホテルロイヤリティプログラム全般（Hilton・Marriott・IHG等）
- ANA/JAL以外の航空会社マイル（単独記事）
- LoyaltyLobby（参照しない）

### Notion設定
- 親ページID: `35d2008d-7547-8171-a7ab-ce35489a51c7`（「LoyaltyLobby ニュース」ページ）
- ページタイトル形式: `マイル＆トラベルニュース - YYYY-MM-DD`

### 出力フォーマット

```
# マイル＆トラベルニュース - YYYY-MM-DD

## 今日のトピック（重要度順）

### 1. [記事タイトル（日本語）]
- 元タイトル: [原題（英語の場合のみ）]
- URL: [記事URL]
- 要約: [2〜3文で要点を日本語で]
- カテゴリ: [ANAマイル/JALマイル/クレジットカード/Booking.com/Hopper/その他]

### 2. ...

## 今日のポイント
[全体を通じて注目すべき傾向や重要な変更点を1〜2文で]
```

### タスク実行プロンプト（cronで使用）

```
あなたは日本人旅行者向けのマイル＆トラベル情報リサーチアシスタントです。以下の手順を実行してください。

## タスク

本日の最新情報をWebSearchで収集し、日本語要約をNotionページとして作成する。

## 手順

1. 以下のキーワードでWebSearchを実行する（各2〜3回）:
   - "ANA マイル キャンペーン 2026" (site:ana.co.jp または site:milehack.com)
   - "JAL マイル キャンペーン 2026" (site:jal.co.jp または site:milehack.com)
   - "ANAカード JALカード ボーナスマイル キャンペーン 2026"
   - "Booking.com セール 2026"
   - "Hopper ハフ お得 2026"
   - "milehack.com 最新" または "monja-mile.com 最新"

2. 収集した情報から重要度順に5〜10本のトピックを選定する

3. 以下のフォーマットで日本語要約をまとめる:

# マイル＆トラベルニュース - YYYY-MM-DD

## 今日のトピック（重要度順）

### 1. [記事タイトル（日本語）]
- 元タイトル: [原題（英語の場合のみ）]
- URL: [記事URL]
- 要約: [2〜3文で要点を日本語で]
- カテゴリ: [ANAマイル/JALマイル/クレジットカード/Booking.com/Hopper/その他]

## 今日のポイント
[全体の傾向・重要変更点を1〜2文で]

4. Notion MCPツールを使って子ページとして作成する
   - 親ページID: 35d2008d-7547-8171-a7ab-ce35489a51c7
   - ページタイトル: 「マイル＆トラベルニュース - YYYY-MM-DD」

## 注意事項
- 対象: ANA/JALマイル、ANA/JALカードのクレジットカードキャンペーン、Booking.com/Hopperのお得情報
- 対象外: ホテルロイヤリティ（Hilton・Marriott・IHG等）、LoyaltyLobby
- 専門用語（FFP、EQM、PQP、FOP等）はそのまま使い、必要なら括弧内に日本語補足
- ユーザーは飛行機修行・お得な旅行のためにANA/JALマイルを活用している日本人
```

### cronスケジュール
毎朝8:17に実行（`17 8 * * *`）
