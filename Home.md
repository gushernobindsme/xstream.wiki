XStreamMarshallerの動作検証用プロジェクトです。<br/>
試行錯誤が必要そうなので、クライアント上で簡単に実行できるようにしてみました。

## 使用方法
1. Client.javaをIDE上で開く
2. Run As>1 Java Apllicationで実行する
3. プロジェクト直下にxmlファイルが作成される

上記の操作で以下のファイルが出力されます。<br/>
`<employee><id>101</id><name><name/><salary>100000.0</salary></employee>`
## 宿題
* 値がブランクの場合に、開始＆終了タグ、閉じタグのみを選択できるようにする<br/>
->現在は空文字の場合は、開始＆終了タグのセット、nullの場合は該当タグが消えるようになっている<br/>
->`CompactWriter`(`PrettyPrintWriter`?)のデフォルト動作のようだ<br/>
->`XStreamMarshaller#streamDriver`を差し替えることで、任意のWriter部品に差し替えられそう
* タグに属性を付与する(`<id attribute="abc">`のような感じ)
* タグのヘッダにXMLの定義情報を追加する(`<?xml version="1.0"?>`のような感じ)
* アノテーションからタグ名を設定できるようにする<br/>
->原則、Dtoのフィールド名がそのままXMLのタグ名になっているが、このままだとJava上コンパイルエラーになる文字列が設定できない