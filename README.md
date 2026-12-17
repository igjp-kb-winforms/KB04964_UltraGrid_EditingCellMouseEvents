# UltraGrid 編集中のセルでマウスクリックイベントを実装する方法

UltraGrid の編集中のセルで、マウスのクリックなどのイベントを受け取るサンプルです。
UltraGrid は、セルが編集モードのとき、セルの上に編集用のコントロールを重ねて表示するため、グリッド自身はセルに対する MouseDown や Click などのイベントを受け取れません。
このサンプルでは、`ControlAdded` と `ControlRemoved` イベントで、編集用のコントロールにマウスのイベントハンドラーを追加・削除しています。

## ポイント

- [Form1.cs](KB4964-SampleApp1/Form1.cs): `ultraGrid1_ControlAdded` で、編集用のコントロールの `MouseDown`、`MouseUp`、`Click`、`DoubleClick` にハンドラーを追加し、`ultraGrid1_ControlRemoved` で削除しています。各ハンドラーは、デバッグ出力にイベント名を書きます。

詳しい解説は、KB 記事「[UltraGrid 編集中のセルでマウスクリックイベントを実装する方法](https://kb.jp.infragistics.com/?p=4964)」を参照してください。

## 実行方法

Visual Studio でソリューション `KB4964-SampleApp1.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.8 で、Infragistics Windows Forms の 20.2 (`Infragistics4.*.v20.2`) を参照します。Infragistics 製品のライセンスと、該当バージョンのアセンブリが必要です。
このサンプルは、作成時点の版のまま保存しています。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
