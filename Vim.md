#### 設定の確認

- 変数の確認
```
:let
```
- Vimエディタオプションの定義
```
:set
```
- レジスタの状態
```
:register
```
- バッファの状態
```
:buffers
```
- 関数の定義
```
:functions
```
- マッピングの定義
```
:map
:nmap
:imap
:noremap
:nnoremap
```
- autocmd の定義
```
:autocmd  "autocmd の定義の一覧を表示
:augroup  "autocmd のグループの定義の一覧を表示
```
- コマンドの定義
```
:command
```
  

#### help の使い方

- help の目次を確認する
```
:help
```
- ユーザーマニュアルの目次を確認する
```
:help usr_toc
```
- how to を確認する
```
:help how-to
```
- コマンド一覧を確認する
```
:help index
```
- help を日本語ドキュメント・英語ドキュメントを指定して表示する
  ※Vim doc の日本語化が必要
```
:help {検索文字}@ja
:helpgrep {検索文字}@en
```

#### Vim doc の日本語化
1. 日本語のhelpドキュメントをダウンロードする

   [vimdoc-ja](http://www.kaoriya.net/vimdoc_j/)  
   このページから圧縮ファイルをダウンロード  

2. ダウンロードしたファイルを解凍する

        vimdoc-ja/
          |
          +-- doc/
          |     +-- ada.jax
          |     +-- autocmd.jax
          |     +-- change.jax
          |     +-- cmdline.jax
          |     +-- debug.jax
          |     +-- ....
          |
          +-- syntax/
                +-- help_ja.vim

3. 解凍したhelpドキュメントを所定のディレクトリに移動する

    Mac OSXの場合のコピー先ディレクトリ

        $HOME
          |
          +-- .vim/
                |
                +-- doc/     （このディレクトリに拡張子「jax」のファイルをコピー）
                |
                +-- syntax/  （このディレクトリに「help_ja.vim」をコピー）

    Windowsの場合のコピー先ディレクトリ

        $HOME
          |
          +-- vimfiles/
                |
                +-- doc/     （このディレクトリに拡張子「jax」のファイルをコピー）
                |
                +-- syntax/  （このディレクトリに「help_ja.vim」をコピー）

4. helptagsコマンドで追加したhelpドキュメントを適応させる

    vimエディタを起動し設定ファイルディレクトリに配置した「jax」ファイルに、helptagsコマンドを実行する

    ```vim:
    :helptags $HOME/.vim/doc
    ```

5. helpドキュメントの検索順番を 英語 → 日本語 とする

    vimエディタ設定ファイルを書き換える

    ```vim:
    set helplang=en,ja
    ```

