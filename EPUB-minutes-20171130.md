# 議事録
[オリジナル](https://github.com/w3c/publ-cg/wiki/Minutes-30-November-2017)

## 日本語要約

### IEEE Learning Technology Standards Committee について

- （Robby）「IEEE Learning Tech Standards Committee」の「Chairing study group」が教育分野のための電子書籍の利用とEPUB3.1のための標準化を進めようとしている。

- （Robby Robson）「xAPI」によるトラッキングや体験学習分析のための「Learning Record Store（LRS）」など、IEEE内の標準についての質問はオープンだ。また、電子書籍に対するコンテンツの抜き差しを含むコンテンツ仲介、チャットやモバイルを含むコミュニケーションをベースにした「EPUB3.x」の適応性も。モバイルアフォーダンスや地理情報、AVなども。

- （Rachel）分析における標準はかぶってない？

- （Robby）「xAPI」と「Caliper」は違う。他にも、有益な学習データをトラッキングするため「HLA」に、「HPM」や「DIS」がある。

- （Avneesh）「epubtest.org」はIEEEのスタディグループに適合する？

- （John Costa）次世代の「epubtest.org」のために「BISG」と協力している。

- （Rachel）学習プラットフォームとしてのEPUBは仕様ではなくむしろベストプラクティスのような気がする。

- （Robby）IEEEは標準や推奨、ガイドを創ることが出来る。産業界や行政分野はこの件に高い関心を寄せている。我々は出版業界にもこの件をサポートさせたい。

- （tzviya）IEEEの標準化はIDPFやW3Cのものと違う。標準とベストプラクティスを整理しよう。

- （Robby）IEEEはオープンソース標準であり、標準と関連したオープンソースリファレンスである。この議題は別のミーティングで議論しよう。


### epubcheck について

- （Tzviya）Tobias Fischer がもうすぐ「epubcheck」のメンテナンスリリースを公開する予定だ。次のステップはソースコードとテストセットを整理すること。より良い貢献ができるように資金集めのアイデアを探している。

- （Bill Kasdorf）外野がうるさい。

- （Rachel）非Java言語による貢献を可能にするための方策を探すのはどうか。

- （Tobias Fischer）「epubcheck 4.1」はほぼ出来ている。少しバグが残っており、その修正に手助けが必要。EPUB3.1には現在未対応だが、SwedenのDanielが新たな変更を加えている。テストセットの改善にも取り組んでいる。

- （Tzviya）Dave と Benjamin が協力を表明している。

- （Benjamin Young）EPUB3.1に効率よく対応するために、まず小さな修正箇所にフォーカスするところから始めよう。

- （資料） https://github.com/BigBlueHat/web-annotation-protocol-tester#screenshot
- （資料） https://github.com/BigBlueHat/web-annotation-protocol-tester/blob/master/test/musts.js#L100-L106

- （bigbluehat）「Group Musts」や「Shoulds」などの用語を探せるようにこの結果を仕様に紐付けよう。そうすれば、修正箇所が小さくなるはず。

- （Tzviya）この問題を議論するために別途、Benjamin、Romain、Tobiasと電話会議をしよう。


### 拡張書式（extended descriptions）のためのベストプラクティスについて

- （Avneesh）現在のところ拡張書式（extended descriptions）を提供するすべがない。データの属性情報（described_by）は画像に限定されている。出版社はより長文の記述が出来ることを求めているが、長文だと画面表示が難しいという問題もある。

- （資料） http://kb.daisy.org/publishing/docs/html/images.html#ex-02
- （資料） https://benetech.app.box.com/s/5zt5jbz4fydu8hlqulb649l2vdo736mq

- （Avneesh）多くのビューワー（Reading Systems）で動くシンプルな代替手段が必要。上に挙げたリンクのように、Mattはシンプルなリンク機構を推奨したが、「described_by」はなくならない。これも幾つかの選択肢のうちの一つだが、「diagramcenter.org（訳者修正）」や「BISG」はすでにこの問題に気付いており、クイックスタートガイドについて議論している。ただ、一つ懸念があるのは、出版社に時代遅れな情報を提供することになるのではないかということ。

- （Tzviya）どうして「ARIA」が必要？HTMLで十分だと思う。これ（https://github.com/w3c/html/issues/561）を見て。

- （Clapierre）イメージマップ（クリッカブルマップ）は一部のビューワー（Reading Systems）で問題があるから、出版社はテキストのようなURLリンクを画像に貼ることを好まない。

- （Rachel）拡張書式（extended descriptions）は科学や心理学などの分野でも必要とされている。視覚的なUXも教育上の体験も犠牲に出来ない。

- （Avneesh）「Edge」の最新バージョンは対応しているが、「IE」もまだまだ使われるだろう。


### EPUB 3.0.2 について

- EPUB 3.0.2 プロポーザル: https://docs.google.com/document/d/1r2RbLipc5VY3vUp_iuPak3oaNxI5BF9gJ5s-98qsmEY

- （Garth）EPUB3.1はEPUB3.0.1と互換性がなく普及に問題がある。また、epubcheckもEPUB3.1に対応していない。そこで、EPUB3.0.1をベースにした上位互換のEPUB3.0.2を提案しようと思う。これはIDPFとW3Cが統合した後の現実的な仕様策定となるだろう。設計基準としては、EPUB3.0.1データはEPUB3.0.2にも準拠し、EPUB3.0.1に対応したビューワー（Reading Systems）は適切なフォールバックのもとEPUB3.0.2データが読めること。上に挙げたプロポーザルをレビューして欲しい。これは、EPUB3.1までの間を埋めるための理にかなった措置である。


### ベストプラクティスについて

- ベストプラクティス向けドキュメント: https://github.com/w3c/publ-cg/commit/37c07428e607fdaefcbaa0be3126dd845d47aed2

- （Rachel）ベストプラクティスを記載するための基本的なフレームワークを用意したので書き込んで欲しい。「BISG」との調査結果は限られている。項目を追加する場合は新たなプルリクエストを発行して欲しい。
