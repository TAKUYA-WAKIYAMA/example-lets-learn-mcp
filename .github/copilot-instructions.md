このプロジェクトは.NET 9を使用し、C# 13を使用しています。

生成されるすべてのコードは、メインフォルダーのサブフォルダーである可能性があるMyMonkeyAppプロジェクト内に確実に配置してください。

これは https://github.com/TAKUYA-WAKIYAMA/example-lets-learn-mcp のGitHubにあります

## プロジェクトコンテキスト
これはサルの種データを管理し、MCPサーバー経由でGitHubと統合するコンソールアプリケーションです。

## C#コーディング標準
- クラス名、メソッド名、プロパティにはPascalCaseを使用
- ローカル変数とパラメーターにはcamelCaseを使用
- 目的を明確に示す説明的な名前を使用
- パブリックメソッドとクラスにはXMLドキュメントコメントを追加
- 型が明らかな場合はローカル変数に`var`を使用
- 可読性が向上する場合は明示的な型を使用
- 非同期操作にはasync/awaitを使用
- データアクセスにはリポジトリパターンに従う
- try-catchブロックで適切な例外処理を使用
- リソース管理時にはIDisposableを実装
- null参照例外を避けるためにnull許容参照型を使用
- よりクリーンなコード構成のためにファイルスコープの名前空間を使用

## 命名規則
- クラス: `MonkeyHelper`、`Monkey`、`Program`
- メソッド: `GetMonkeys()`、`GetRandomMonkey()`、`GetMonkeyByName()`
- プロパティ: `Name`、`Location`、`Population`
- 変数: `selectedMonkey`、`monkeyCount`、`userInput`
- 定数: `MAX_MONKEYS`、`DEFAULT_POPULATION`

## アーキテクチャ
- インタラクティブメニュー付きコンソールアプリケーション
- データ管理用静的ヘルパークラス
- データ表現用モデルクラス
- UIとビジネスロジックの関心の分離s