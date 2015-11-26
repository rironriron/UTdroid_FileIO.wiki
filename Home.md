# ファイルI/O
* このサンプルコードでは、アプリ内でデータを保存する方法を3つ紹介する
* ファイルに書き出す場合と、SharedPreferences（Key-Valueストア）を使う場合で、コード量がどれだけ異なるかに注目

#### 確認すべきファイル
* manifests/AndroidManifest.xml
 * アプリの属性情報
* java/jp.ac.u_tokyo.t.utdroid_fileio/MainActivity.java
 * ロジック
* res/layout/activity_main.xml
 * 画面レイアウト


## ファイルI/Oの基本
文字列・ストリームの基本的なIO、高速化（buffering）


## 本体メモリとSDカード

#### 利用可能なディレクトリ
* 本体メモリ（アプリ別の領域）
 * /data/data/{PackageName}/
 * Context.getFilesDir() で取得可能
 * 他のアプリからはアクセスできない
 * アプリをアンインストールすると自動的に消去される

* SDカード（アプリ別の領域）
 * /sdcard/Android/data/{PackageName}/files/
 * Context.getExternalFilesDirs() で取得可能
 * READ_EXTERNAL_STORAGE権限を持つ全てのアプリからアクセス可能
 * アプリをアンインストールすると自動的に消去される

* SDカード（共有の領域）
 * /sdcard/
 * Environment.getExternalStorageDirectory() で取得可能
 * READ_EXTERNAL_STORAGE権限を持つ全てのアプリからアクセス可能
 * アプリをアンインストールしてもデータは残る

#### SDカードを利用する際の注意
* 利用する直前に、SDカードにアクセス可能かどうか確かめること
 * SDカードが抜き取られているかもしれない
 * USBケーブルを接続すると、SDカードがPC側にマウントされる機種もある

#### SDカードの実態
* 最近はSDカードスロットがない端末も多い
 * 下位互換性を保つため、本体メモリの一部を「SDカード」としてマウントしてある
 * SDカードに保存したのにファイルが見つからない、という


## 隠しファイル
* Unix系・Linux系のOSでは、ファイル名の先頭を.（ドット）にすると隠しファイルになる
 * フォルダーについても同様
 * ギャラリーアプリに表示して欲しくない画像（キャッシュなど）をSDカードに保存する時に便利
 * 隠しファイルが見えるファイルエクスプローラーアプリもある（AndExplorerなど）


## Key-Valueストア
* 保存したいデータ（value）に対し、対応する一意な識別子（key）を設定し、これらをペアで保存する方式
 * データを書き込む時は、keyとvalueをセットで渡す
 * データを読み出す時は、keyを指定する
* 番号札と引き換えに荷物を預けるクロークに似ている
* Androidでは、SharedPreferencesクラスを通して提供される
 * value：boolean（真偽値）, float（浮動小数点数）, int（整数）, long（整数）, String（文字列）
 * key：String（文字列）

***

[トップに戻る](https://github.com/rironriron/UTdroid_Lecture/wiki)