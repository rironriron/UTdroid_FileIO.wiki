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

#### 文字データ（読み込み）
* 1文字ずつ読み込む：InputStreamReader
    * 1文字毎にOSにシステムコールを発行するため、オーバーヘッドが大きく、読み込み速度は速くない
```
    StringBuffer sb = new StringBuffer(); // ここに読み込んだ文字列を格納していく
    FileInputStream fis = new FileInputStream(filePath);
    InputStreamReader isr = new InputStreamReader(fis, "UTF-8"); // 第2引数（文字コード）は省略可
    // 1文字ずつwhileループ
    int ch;
    while ((ch = isr.read()) != -1) {
        sb.append(ch);
    }
    isr.close();
```
* 1行ずつ読み込む：BufferedReader
    * OSにシステムコールを発行する回数が減るので、読み込み速度が向上する
```
    StringBuffer sb = new StringBuffer(); // ここに読み込んだ文字列を格納していく
    FileInputStream fis = new FileInputStream(filePath);
    InputStreamReader isr = new InputStreamReader(fis, "UTF-8"); // 第2引数（文字コード）は省略可
    BufferedReader br = new BufferedReader(isr);
    // 1行ずつwhileループ
    String line;
    while ((line = br.readLine()) != null) {
        sb.append(line);
        sb.append(System.getProperty("line.separator")); // 改行は自分で書き足す必要あり
    }
    br.close();
    String text = sb.toString();
```

#### 文字データ（書き込み）
```
    String text; // このテキストを書き込む
    FileOutputStream fos = new FileOutputStream(filePath);
    OutputStreamWriter osw = new OutputStreamWriter(fos);
    BufferedWriter bw = new BufferedWriter(osw);
    bw.write(text);
    bw.flush();
    bw.close();
```

#### バイナリデータ（読み込み）
```
    ByteArrayOutputStream bout = new ByteArrayOutputStream(); // ここに読み込んだデータを格納していく
    FileInputStream fis = new FileInputStream(filePath);
    BufferedInputStream bis = new BufferedInputStream(fis);
    int len;
    byte [] buffer = new byte[1024];
    while((len = bis.read(buffer)) > 0) {
        bout.write(buffer, 0, len);
    }
    byte[] data = bout.toByteArray(); // こうしてデータを取り出す
```

#### バイナリデータ（書き込み）
```
    byte[] data; // このデータを書き込む
    FileOutputStream fos = new FileOutputStream(filePath);
    BufferedOutputStream bos = new BufferedOutputStream(fos);
    bos.write(data);
    bos.flush();
    bos.close();
```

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
    * Android 6.0以降では、Dangerous Permissionsに指定されているため、アプリ実行時にユーザに許可を取る必要がある

#### SDカードの実態
* 最近はSDカードスロットがない端末も多い
    * 下位互換性を保つため、本体メモリの一部を「SDカード」としてマウントしてある
    * SDカードに保存したのにファイルが見つからない、という

## アクセス権限
* 本体メモリのRead/Write
    * 特別なアクセス権限を必要としない
* SDカードのRead
    * Android 4.3以前 : （特別なアクセス権限を必要としない）
    * Android 4.4以降 : AndroidManifest.xmlにREAD_EXTERNAL_STORAGE権限が必要
    * Android 6.0以降 : AndroidManifest.xmlにREAD_EXTERNAL_STORAGE権限が必要 + アプリ実行時のユーザ許可が必要
* SDカードのWrite
    * Android 5.1以前 : WRITE_EXTERNAL_STORAGE権限が必要
    * Android 6.0以降 : AndroidManifest.xmlにWRITE_EXTERNAL_STORAGE権限が必要 + アプリ実行時のユーザ許可が必要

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