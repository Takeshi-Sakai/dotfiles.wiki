Welcome to the dotfiles wiki!

# Vim

## Vim doc の日本語化
1. 日本語のhelpドキュメントをダウンロードする

   http://www.kaoriya.net/vimdoc_j/  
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

        ```Vim:
        :helptags $HOME/.vim/doc
        ```
