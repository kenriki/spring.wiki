# Gitメモ

<!-- TOC -->

```diff
+ git 図解追加
+ git commit, git pushの説明を追加
+ git cloneのメモを追加
- .vimrcの内容
+ .vimrcの内容を文面修正
```

## gitとは  
> gitの図解  
![Git とは](https://slonoed.net/static/a61ce80cfa75d275018367bd6ac58d08/0710b/1.png)

```vim

# ブランチを指定してリモートリポジトリをクローン
git clone -b  feature/develop   xxxx.gitのURL

# ブランチ指定なしでmasterブランチをクローン
git clone  xxxx.gitのURL

# ステージング
git add /src/xx/xxx.js
# ローカル管理しているソースの状態（新規、変更、ステージングなのかわかる）
git status
# コミットメッセージ
git commit -m "コメント（追加｜削除｜変更など）"
# リモートリポジトリのブランチにプッシュ
git push (-fつけると強制プッシュ)
または、
git push origin master 
# ログ確認
git log
git log --oneline

```
## git clone
> オプション一覧あり  

[https://www.atmarkit.co.jp/ait/spv/2003/05/news006.html](https://www.atmarkit.co.jp/ait/spv/2003/05/news006.html)

## git fetch 
> マージ処理をしないで最新取得  

1. ブランチをmasterブランチに切替  
```bash
git checkout master

```
2. fetch で最新状況を取得  
```bash
git fetch

```

3. ブランチを開発用のdevelopブランチに切替  
```bash
git checkout develop 

```

> この3については、masterのローカルブランチのみでやってる人は、不要です。

4. fetch内容を適用

> git branch で今のブランチの場所がチェックアウトされたところになっているか確認しておくと分かりやすい

```bash
git merge origin/master 
```
---

## チェックアウト時の新規ファイルが残ってしまう場合の対処
```bash
git clean -df
```

## チェックアウト状態を元に戻す
```bash
git checkout .
```

## リモートリポジトリ追加
```bash
git remote add upstream_1 git@../..git
```
## 現状リポジトリの確認
```bash
git remote -vv
```


## 今のブランチの場所

```bash
git branch
```

## 全ブランチ
```bash
git branch --all
```

## チェックアウト先のブランチにマージをするとき
```bash
git checkout  develop
git merge feature/branch_tarou

```

![git push](./img/1.png)

## git push
> ローカルリポジトリからリモートリポジトリに転送すること

## git pull
> fetchとは違って、最新取得後にマージ処理を行う

## ローカルブランチ作成
```vim
git branch hoge

# チェックアウトしてからブランチ切るとそのときのブランチのコピーが作れる

```


## ローカルブランチ削除
> コマンドの後ろにブランチ名を指定する
```vim
# 強制削除
git branch --delete --force
git branch -D
git branch -df
# 使わなくなったブランチだが、スタッシュ等をしないと消せないとき有効（別にスタッシュしなくていいときに便利）

# 通常
git branch --delete 

```

## tig 
または、tig --all
> SourceTree のコマンド版のやつ
> ⇒詳細（軽量でグラフィカルな ncurses ベースのテキストユーザインタフェース Git クライアントです。ターミナル上で Git GUI クライアントのような表示・操作を行うことができる便利なツール)

> ~/.tigrcの設定ファイルを作ることで取り扱いしやすくなる
> git fetch後にtigして[r]打つと、最新の取得が確認できる。status確認やcommit等もできる

> tig使わない場合は、fetch後に、git checkout origin/master でdetached HEAD(どこのブランチにも属さない状態)切り替えてから、git log などのコマンドを打つことで最新取得のみが可能になる。⇒必要があればローカルブランチを新たに作るかする。

### 使い方
> tig を起動して h を押せばキーバインド一覧が表示されますが、デフォルトのキーバインドは最低限度のものしか設定されていません。

> ユーザは ~/.tigrc に設定を書くことで Tig の表示やキーバインド設定をカスタマイズすることができます。

### 外観設定
```vim
# main view の左端にコミットIDを表示する
set main-view = id date author:email-user commit-title:graph=yes,refs=yes

# blame view の行数表示をON、intervalを1に
set blame-view  = date:default author:email-user id:yes,color line-number:yes,interval=1 text

# Pager系の行数表示をON、intervalを1に (default: line-number:no,interval=5)
set pager-view  = line-number:yes,interval=1 text
set stage-view  = line-number:yes,interval=1 text
set log-view    = line-number:yes,interval=1 text
set blob-view   = line-number:yes,interval=1 text
set diff-view   = line-number:yes,interval=1 text:yes,commit-title-overflow=no

# 行数表示をON
set blob-view-line-number = yes
set blame-view-line-number = yes

# 画面を垂直方向に分割する
# set vertical-split = yes
#
# 横分割に強制する
set vertical-split = no
#
# デフォルト値
# set vertical-split = auto

# utf-8 文字で画面描画する (~でトグル)
set line-graphics = utf-8

# タブサイズ
set tab-size = 4

# 空白無視
# set ignore-space = all

# 空白無視 (status-view では表示するが diff-view では無視する) (W でトグル)
set ignore-space = at-eol

# 検索時に大文字小文字を無視する (default: false)
set ignore-case = true

# 水平分割したウィンドウの下画面サイズを % で指定（行数指定も可）
set split-view-height = 70%

# マージ diff を表示する
set diff-options = -m --first-parent

# マウスを有効にする
set mouse = true

# '+行数' の形で Editor に行番号を引数として渡すか
set editor-line-number = yes

# リフレッシュするタイミング
set refresh-mode = auto
#set refresh-mode = after-command
#set refresh-mode = periodic
#set refresh-interval = 1

# カラー設定
# diff-view で境界が見やすくなるように変更
color  diff-header       default magenta
color  diff-chunk        black   white

# 差分表示に diff-highlight を使う (要 tig 2.2.1 以降. diff-highlight が $PATH にあること)
#set diff-highlight = true

```
![tig画面](https://qiita-user-contents.imgix.net/https%3A%2F%2Fqiita-image-store.s3.amazonaws.com%2F0%2F35965%2Ffa27f199-41ff-2be9-4b90-b2628b210ec6.png?ixlib=rb-1.2.2&auto=format&gif-q=60&q=75&s=d670456f4df6fc5b65540a0e7b11e425)  

> ↑ tigのイメージ図

### 参考
[http://jonas.nitro.dk/tig/tigrc.5.html](http://jonas.nitro.dk/tig/tigrc.5.html)

[https://github.com/jonas/tig/blob/master/tigrc](https://github.com/jonas/tig/blob/master/tigrc)

## .gitのconfigでalias設定してコマンドを省略できる

①　Git設定ファイルをオープン
```vim
cd .git
vim config 
```
②　alias記述
```vim
# ・
# ・
# ・
[alias]
        # いい感じのグラフでログを表示
    graph = log --graph --date=short --decorate=short --pretty=format:'%Cgreen%h %Creset%cd %Cblue%cn %Cred%d %Creset%s'
        # 上の省略形
    gr = log --graph --date=short --decorate=short --pretty=format:'%Cgreen%h %Creset%cd %Cblue%cn %Cred%d %Creset%s'
    st = status
    cm = commit
        # Untracked filesを表示せず，not stagedと，stagedだけの状態を出力する
    stt = status -uno
        # 行ごとの差分じゃなくて，単語レベルでの差分を色付きで表示する
    difff = diff --word-diff

```



