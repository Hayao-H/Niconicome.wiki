# 概要

このページでは、本ソフトの使い方を簡単に紹介します。  
**現在、ドキュメントが充実していませんのでこちらのページだけではカバーできていない仕様があります。ご了承ください。**

## 目次

- [概要](#概要)

  - [目次](#目次)
  - [はじめに](#はじめに)
  - [アドオンをダウンロードする](#ダウンロードしてファイルを配置する)
  - [ダウンロードしてファイルを配置する](#ダウンロードしてファイルを配置する)
  - [起動してログインする](#起動してログインする)
  - [アドオンをインストールする](#アドオンをインストールする)
  - [はじめてのプレイリスト](#はじめてのプレイリスト)
  - [動画を追加してみる](#動画を追加してみる)
  - [動画を削除する](#動画を削除する)
  - [チャンネル動画やマイリストなどを追加する](#チャンネル動画やマイリストなどを追加する)
  - [動画をダウンロードする](#動画をダウンロードする)

## はじめに

- **32bit版Windowsをお使いの方へ【重要】**  
同梱のffmpegは64bit版となっております。32bit版は公式が紹介しているリンク先のサイトではビルドされておらず海外のサイトでしか新しいバージョンを発見できないためリリース時に同梱しておりません。  
32bit版OSをご利用の方はご自分の責任の下で32bit版のffmpegのバイナリに差し替えてください。  
その際ファイル名はffmpeg.exeから変更しないでください。  
[Google検索](https://www.google.com/search?q=ffmpeg+windows+32bit)


## アドオンをダウンロードする

**:warning:v0.8.0から、別途[PageAnalyzePlugin](https://github.com/Hayao-H/PageAnalyzePlugin)のインストールが必要になりました。ページの解析に必要ですので、必ずインストールしてください。**
1. *PageAnalyzePlugin*の[リリースページ](https://github.com/Hayao-H/PageAnalyzePlugin/releases)から書庫ファイルをDLします。（**必ず最新版をDLしてください。**）

    [<img width="500" src="https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/014.jpg"/>](https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/014.jpg)
2. DLしたファイルは**解凍しないでください。**

## ダウンロードしてファイルを配置する

1. [リリースページ](https://github.com/Hayao-H/Niconicome/releases)で最新のファイルをダウンロードする  
    x64・x86の2通りのビルドがあります。お使いのマシンに合わせてDLしてください。([確認法方はこちら](https://support.microsoft.com/ja-jp/windows/32-%E3%83%93%E3%83%83%E3%83%88%E3%81%A8-64-%E3%83%93%E3%83%83%E3%83%88%E3%81%AE-windows-%E3%82%88%E3%81%8F%E5%AF%84%E3%81%9B%E3%82%89%E3%82%8C%E3%82%8B%E8%B3%AA%E5%95%8F-c6ca9541-8dce-4d48-0415-94a3faa2e13d))

    [<img width="500" src="https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/001.jpg"/>](https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/001.jpg)

2. zipファイルを展開する  

    [7zip](https://sevenzip.osdn.jp/)がおすすめですが、展開できれば何でも良いです。  
    Powershellの```Expand-Archive```コマンドは追加のインストールが要らないのでそちらも良いかもしれません。

## 起動してログインする

1. 起動する  
    Niconicome.exeファイルをダブルクリックして実行します。初回実行時は起動に時間が掛かる可能    性があります(20秒程度？)。  
    このようなウィンドウが開きます。  
    [<img width="500" src="https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/002.jpg"/>](https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/002.jpg)
2. ログインする  
    左上の[ハンバーガーメニュー](https://www.google.co.jp/search?q=%E3%83%8F%E3%83%B3%E3%83%90%E3%83%BC%E3%82%AC%E3%83%BC%E3%83%A1%E3%83%8B%E3%83%A5%E3%83%BC&tbm=isch)を押すと表示されるの「ログイン」ボタンを押して下さい。下のような画面 が開きます。  
    ユーザー名とパスワードを入力して、「ログイン」ボタンを押しましょう。  
    [<img width="400" src="https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/003.jpg"/>](https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/003.jpg)

    おめでとうございます。ログインに成功しました。:tada:

## アドオンをインストールする

1. アドオンマネージャーを開く
    左上の[ハンバーガーメニュー](https://www.google.co.jp/search?q=%E3%83%8F%E3%83%B3%E3%83%90%E3%83%BC%E3%82%AC%E3%83%BC%E3%83%A1%E3%83%8B%E3%83%A5%E3%83%BC&tbm=isch)を押すと表示されるの「ログイン」ボタンを押して下さい。下のような画面 が開きます。 
        [<img width="500" src="https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/015.jpg"/>](https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/015.jpg)
2. 「追加」ボタンを押して表示されたウィンドウで先程DLしたアドオンを選択してください。
    [<img width="500" src="https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/016.jpg"/>](https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/016.jpg)
    [<img width="500" src="https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/017.jpg"/>](https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/017.jpg)
3. 右下の矢印を押しながら、権限等の詳細をお読みください。
4. 「インストール」ボタンを押してください。
    [<img width="500" src="https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/018.jpg"/>](https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/018.jpg)
5. 表示された支持に従って再起動してください。再起動後、「出力」に初期化完了のメッセージが出ていればインストール成功です。
## はじめてのプレイリスト

1. プレイリストを作成する  
    左側の[プレイリストツリー](./画面の解説#1-プレイリストツリー)にある「プレイリスト一覧」は「[ルートプレイリスト](./用語解説#プレイリスト親プレイリストルートプレイリスト)」です。  
    このプレイリストには動画を追加することが出来ません。代わりに、**子プレリストを追加することが出来ます。**
    では、「ルートプレイリスト」を右クリックして、表示されるメニューの「プレイリストを追加する」を押して下さい。

    [<img width="500" src="https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/004.jpg" />](https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/004.jpg)

    「プレイリスト一覧」の左側に「>」が表示されています。「プレイリスト一覧」をダブルクリックするか、この「>」をクリックするとツリーが展開します。　　
    ここで、「新しいプレイリスト」をクリックして下さい。

    [<img width="500" src="https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/005.jpg"/>](https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/005.jpg)

    プレイリストが選択されて、各種のボタンが有効になりました。  

3. プレイリスト名を変更する  
    このままでは見栄えが悪いので、プレイリスト名を変更しましょう。[上部の鉛筆アイコン](./画面の解説#8-プレイリスト情報編集)をクリックします。

    [<img width="300" src="https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/006.jpg"/>](https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/006.jpg)

「プレイリスト名」のフォームを適当な名前に書き換えます。その後「適用」して下さい。(今回は「お気に入り」としました。)

## 動画を追加してみる

画面上部の「[ID・検索キーワード入力窓](./画面の解説#2-ID検索ワード入力欄)」にニコニコ動画の動画IDを入力して下さい。(今回はsm9)入力し終わったら、「登録」を押します。

[<img width="500" src="https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/007.jpg" />](https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/007.jpg)

[<img width="500" src="https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/008.jpg"/>](https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/008.jpg)

陰陽師が[登録](./用語解説#登録)されました。

## 動画を削除する

せっかく追加しましたが、動画を削除します。  
動画の上で右クリック⇒「動画を削除」でも大丈夫ですが、削除したい動画が複数ある場合はサムネイルの左のチェックボックスにチェックを入れてから右クリック⇒「動画を削除」でまとめて削除できます。

[<img width="500" src="https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/009.jpg"/>](https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/009.jpg)

## チャンネル動画やマイリストなどを追加する

1. 準備  
    適当なプレイリストを追加します。  
    **注意:プレイリストは動画を登録していないプレイリストの子またはルートプレイリ   ストの子とし   てしか追加出来ません。**  
        今回はルート>>アニメ>>ご注文はうさぎですか？としま  した。

    [<img width="500" src="https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/010.jpg"/>](https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/010.jpg)

2. チャンネル動画を追加する  

    上部の[クリップアイコン](./画面の解説#7-リモートプレイリスト設定)(右から4番目)をクリックします。

    [<img width="300" src="https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/011.jpg"/>](https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/011.jpg)

    開いた画面のドロップダウンメニューで「チャンネル」を選択し、チャンネルID(gochiusa)を入力します。その後「登録」を押してください。

    [<img width="500" src="https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/012.jpg"/>](https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/012.jpg) 

    「ご注文はうさぎですか？」が追加されました。サーバーから再取得するには、上部一番右の「同期」ボタンを押して下さい。

## 動画をダウンロードする

1. 準備
    ダウンロード先を指定することが出来ます。プレイリスト名を変更するときにクリックした[鉛筆ボタン](./画面の解説#8-プレイリスト情報編集)を押すと表示される[画面](./画面の解説#プレイリスト情報編集ウィンドウ)で、「参照」ボタンをクリックして設定して下さい。
2. ダウンロード
    ダウンロードしたい動画のチェックボックスにチェックを入れたら、[画面下部](./画面の解説#14-ダウンロード設定)でダウンロードオプションを設定して下さい。  
    今回は東方project系の動画をDLするのでかんたんコメントはDLしません。  
    設定したら、「[ダウンロード](./画面の解説#16-ダウンロード)」ボタンを押して下さい。

    [<img width="500" src="https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/013.jpg"/>](https://raw.githubusercontent.com/Hayao-H/Niconicome/img/src/wiki/getting-started/013.jpg) 

3. 確認する  
    [動画リスト](./画面の解説#13-動画リスト)で右クリックすると表示されるメニューの「[保存フォルダーを開く](./動画のコンテクストメニュー#保存フォルダーを開く)」をクリックして確認してみましょう。
