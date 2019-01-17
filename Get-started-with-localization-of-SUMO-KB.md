# Mozilla サポート記事翻訳の始め方
これは、Firefox をはじめとする Mozilla 製品やサービスについてのサポートサイトである [Mozilla サポート](https://support.mozilla.org/) (以下、SUMO: SUpport MOzilla) の記事を翻訳する作業ステップを簡単にまとめたものです。[Mozilla サポートのローカライズ](https://support.mozilla.org/ja/kb/localize-mozilla-support) に詳しい内容が記述されています。

サポート記事ではなく、SUMO のサイト UI の翻訳に興味がある方は、[こちら](https://support.mozilla.org/ja/kb/localize-sumo-interface) をご覧ください。

## 翻訳対象
Mozilla サポートの日本語版では、Mozilla サポート記事の日本語訳を作成しています。

* [Mozilla サポート (日本語)](https://support.mozilla.org/ja/)
* [Mozilla サポート (英語) ](https://support.mozilla.org/en-US/)

### 原文ページと翻訳ページのURL対応

各ドキュメントは、英語ページは `en-US`、日本語ページは `ja` の階層に配置されています。

    (例)
    原文　: https://support.mozilla.org/en-US/kb/get-started-firefox-overview-main-features
    日本語: https://support.mozilla.org/ja/kb/get-started-firefox-overview-main-features

各記事の左メニューにある **他の言語** のリンクから、翻訳済みの言語が確認できます。

### 記事の翻訳ステータス

翻訳の進捗や、未翻訳のドキュメントや更新が必要なドキュメントは、以下で確認できます。

* [L10N ダッシュボード | Mozilla サポート](https://support.mozilla.org/ja/localization)

## 作業ステップ

SUMO は、一種の Wiki になっています。
翻訳するには、ウェブブラウザーでログインして、翻訳を進めます。

### Step1. SUMO のアカウントを取得してログインする

SUMO のアカウントが必要ですので、持ってない方は取得してください。

アカウント登録は、[こちら](https://support.mozilla.org/ja/users/authcontributor) から行えます。

アカウントを既にお持ちの場合は SUMO サイト上部の **ログイン** のリンクからログインしてください。

### Step2. 翻訳するページを選び、翻訳作業をする

上記の「L10N ダッシュボード」を参考に、作業するページを選びます。

SUMO 上の [この記事](https://support.mozilla.org/ja/kb/translating-an-article#w_eojoaclkehaoao) や、[この記事](https://support.mozilla.org/ja/kb/how-do-i-update-articles-after-their-first-translation) で詳しく説明されています。

### Step3. 翻訳の提出とレビュー依頼

翻訳した内容を公開するには、レビュアーによるレビューおよび承認が必要です。

翻訳作業が終わったら、ページ下部にある青色の「レビュー待ちにする」ボタンから翻訳を提出します。

翻訳が提出されると、レビュアーにメールで通知されます。レビュアーによる承認が終わるまでお待ちください。

もし、翻訳が却下された場合は、レビュアーの指摘事項に従い、翻訳を修正して、再提出を行ってください。

## 作業上のヒント

### テンプレート

[テンプレート | Mozilla サポート](https://support.mozilla.org/ja/kb/category/60) にあるように、よく使用される内容はテンプレート化されています。

このうち、`[[Template:window]]` や `[[Template:default]]` など英語版 (原文) では使用されていない日本語版独自のテンプレートもいくつか存在します。
これは、OS 間 (Windows や macOS など) で異なる訳語が使用されている語句に対応するため存在しています。
すべてを覚える必要はありませんが、よく使用される日本語版独自テンプレートには以下のようなものがあります。

* `[[Template:window]]` ウィンドウ/ウインドウ
* `[[Template:default]]` 既定/デフォルト
* `[[Template:New-CMD]]` 新しい/新規

### ページ内アンカー

サポート記事内では、見出しごとにアンカーが自動的に生成されますが、アンカーは原文と日本語で異なる場合がほとんどです。

記事中にアンカーがある場合は注意してください。

以下の例では、日本語と英語で互いに対応する箇所のアンカー (日本語「新しいタブページ: 指先一つでよく見るページへ」 <-> 英語「New Tab page: great content at your fingertips」) ですが、それぞれアンカー名が異なっています (太字部分)。

例:<br>
[https://support.mozilla.org/ja/kb/get-started-firefox-overview-main-features **#w_iuauaealcicockai-uieniaacadanaadoaocockaiai**](https://support.mozilla.org/ja/kb/get-started-firefox-overview-main-features#w_iuauaealcicockai-uieniaacadanaadoaocockaiai)
[https://support.mozilla.org/en-US/kb/get-started-firefox-overview-main-features **#w_new-tab-page-great-content-at-your-fingertips**](https://support.mozilla.org/en-US/kb/get-started-firefox-overview-main-features#w_new-tab-page-great-content-at-your-fingertips)


## 関連情報
### 作業用コミュニティ

* [SUMO 貢献者フォーラム](https://support.mozilla.org/forums)
* [SUMO 貢献者フォーラム ja ロケール向けスレッド](https://support.mozilla.org/ja/forums/l10n-forum/711082)
* [Mozilla 翻訳グループ – Google グループ](https://groups.google.com/forum/#!forum/mozilla-translations-ja)
* [Mozilla 翻訳フォーラム](http://forums.firehacks.org/trans/)

### 資料集

* [Mozilla用語集](https://github.com/mozilla-japan/translation/wiki/Mozilla-L10N-Glossary)
* [Transvision](https://transvision.mozfr.org/): 製品 UI の訳語確認
* [Pontoon](https://pontoon.mozilla.org/ja/): 製品 UI の訳語確認