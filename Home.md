iOSの機能を、Rustで書いたアプリから呼び出したときの動作を調べるためのリポジトリです。アプリの利用方法を知りたい場合は、[利用制限アプリ](https://github.com/AutoDevJapan/phone-friction-control)を開いてください。

## 調査結果を見る

1. [Actions](https://github.com/AutoDevJapan/phone-friction-control-ios-sdk-audit/actions)を開いてください。Actionsには、GitHubで実行したテストやビルドの記録が並びます。
2. 調べたい版の実行を選び、ページ上部のコミットIDが対象と一致するか確認してください。コミットIDは、どの時点のコードを使ったかを示します。
3. ジョブを開き、どの手順が成功したかを確認してください。結果ファイルがある場合は、実行ページの［Artifacts］から確認できます。

## 結果が示すこと

コンパイルの成功は、コードを実行用の形式に変換できたことを示します。iPhone上でアプリの選択や制限が動いたことを確かめるには、その操作の記録が必要です。

画面の表示を確認するテストと、実際に項目を選んで保存するテストも、結果を分けて読みます。結果を引用する場合は、対象の版、シミュレーターか実機か、行った操作を付記してください。

調査項目やテストの詳しい説明は[開発ガイド](https://github.com/AutoDevJapan/phone-friction-control-ios-sdk-audit/blob/main/AGENTS.md)を確認してください。調査コードの利用条件は[ライセンス](https://github.com/AutoDevJapan/phone-friction-control-ios-sdk-audit/blob/main/LICENSE)に記載しています。