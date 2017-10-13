# 仕様書の目次構成
2017年6月22, 23日に開催されたPublishing WGのキックオフ会議の最後にこの資料がまとめられました。WP, PWP, EPUB4の関係をどのように取ろうとしているかが見えてきます。

ただし、基盤となるWPへの規定を多くし、PWP, EPUB4対応をしやすくさせるか、その逆でWPではほとんど規定せず、PWP, EPUB4の仕様で規定を多くするか、といった仕様の設計方法について議論もされましたが、まずはWPを大きくする形で取りかかる形でやってみようということになっています。


- [オリジナル](https://docs.google.com/document/d/1sXM51YzrfahFmkJBL-rt69Jvo0LGbOesleuEgwRWvP0)

- WP (Web Publication)
ニュース記事など、通常のWebページへの適用を想定。この仕様に沿っていれば、PWPに比較的簡単に対応できますよ、という意味が含まれている。
    - Introduction
    - Terminology
    - Conformance
    - Identifier
    - Locators
    - Content model
    - Document level annotations?
    - Metadata
    - Manifest
    - Navigation
    - Synchronized media
    - Implementation issues
    - Scripting
    - Page transition
    - Personalization
    - Security
    - Privacy
    - Archival (Long term preservation)


- PWP (Portable Web Publication)
上で規定されたWPのサブセット。データを持ち運びするための規定を加える予定。この仕様に沿っていれば、EPUB4対応も比較的簡単ですよ、という意味が含まれている。
    - Introduction
    - Terminology
    - Conformance
    - Identifiers
    - Security
    - Well known location for root/manifest
    - Package/compression/bunding

- EPUB4
上で規定されたPWPのサブセット。EPUBリーダーが実装しやすくなるよう、例えば、数ある圧縮方式の中でzipを使ったPWPをEPUB4とする、などといったことを記述する予定。

