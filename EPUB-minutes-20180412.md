# 議事録
[オリジナル](https://www.w3.org/2018/04/12-epub3cg-minutes.html)

日時: 2018-04-26

出席: dauwhe, Rachel, Garth, mattg, tzviya, toshiakikoike, wolfgang, duga, Avneesh, George

欠席: 

議長: dauwhe

書記: Garth, Rachel

## 日本語要約

### 議題

#### rendition:spread=both の扱いについて

課題: https://github.com/w3c/publ-epub-revision/issues/1030

結論: EPUB 3.2では `portrait` は廃止予定となる。RSは `portrait` を `both` として扱うべきある（should）。

#### 外部にホストされたリソースについて

課題: https://github.com/w3c/publ-epub-revision/issues/1012

ドラフト: http://w3c.github.io/publ-epub-revision/epub32/spec/epub-spec.html#sec-resource-locations

結論: EPUB 3.2では、RSは外部にホストされたリソースを拒否できるが、拒否しないことを推奨する。

#### 未知の foreign resources があった場合にRSの処理失敗を許すか

課題: https://github.com/w3c/publ-epub-revision/issues/1011

結論: 仕様の文言に変更は行わない

#### メタデータと`refines` 属性

課題: EPUB 3.2ではメタデータの `refines` 属性は非推奨とされている。一方で代替となる新しい opf:alt-rep, opf:authority, opf:file-as, opf:role, opf:scheme and opf:term 属性が追加されている。

1つの出版物に新旧の属性が混在するのは望ましくない。

結論: 新しい属性を取り除く方向について検討し、レビューを求める。

#### 廃止事項と優先事項

一覧: https://docs.google.com/document/d/1pT_Osug3yPnLTfaMEUcW4N9-Mk8lUupdG6yb36x4tWc/edit

結論: 一覧をドラフトの一部として公開し、一般からのフィードバックを求める。

以上
