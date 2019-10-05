# CentOS7にpostgresを設定


## ## ■ postgresqlインストール

```vim
sudo yum install postgresql postgresql-server postgresql-devel postgresql-contrib

```


## ■ postgresユーザーのパスワード設定

```vim
sudo passwd postgres
```

※インストールすると、postgresというログイン可能なユーザーが勝手に生成される。
ここのパスワードがいい加減だと、SSHからこのユーザーに侵入されてしまう。


## ■ postgresユーザーに蓋をしておく
```vim
sudo usermod -s /sbin/nologin postgres
```

> ※外からここに直接ログインしても仕方がないのでnologinにしておく。


## ■ 蓋をしたpostgresユーザーにスイッチする
```vim
su - postgres --shell=/bin/bash
```

## ■ postgresの初期化
```vim
su - postgres --shell=/bin/bash
postgresql-setup initdb
```

## ■ postgresの開始
```vim
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

## ■ 他からdumpで抜いたヤツがあるならそれでセットアップ
```vim
su - postgres --shell=/bin/bash
psql postgres -U postgres -w -f 'dumpファイル' -E UTF8
```

## ■ 設定ファイルのバックアップ
```vim
sudo cp /var/lib/pgsql/data/pg_hba.conf /var/lib/pgsql/data/pg_hba.conf.org
sudo cp /var/lib/pgsql/data/postgresql.conf /var/lib/pgsql/data/postgresql.conf.org
```

## ■ 設定ファイルの書換
```vim
sudo vi /var/lib/pgsql/data/pg_hba.conf

local all all trust
host all all 0.0.0.0/0 md5


sudo vi /var/lib/pgsql/data/postgresql.conf

listen_addresses = '*'
port = 5432
```

## ■ ロールのパスワード変更
```vim
su - postgres --shell=/bin/bash
psql
alter role postgres with password 'ロールのパスワード';
```

## ■ ファイヤーウォールのサービスの一覧を表示する
```vim
sudo firewall-cmd --get-services
```

## ■ ファイヤーウォールに通り道を作る
```vim
sudo firewall-cmd --permanent --add-service=postgresql
sudo firewall-cmd --permanent --add-port=5432/tcp
sudo firewall-cmd --reload
sudo firewall-cmd --list-all

sudo systemctl restart firewalld
```

## ■ ファイヤーウォールの通り道を元に戻す場合
```vim
sudo firewall-cmd --permanent --remove-service=postgresql
sudo firewall-cmd --permanent --remove-port=5432/tcp
```

## ■ pgadminIII設定
```vim
%userprofile%\AppData\Roaming\postgresql
pgpass.conf
```

> ドメイン:5432:*:postgres:ロールのパスワード


## ■ psqlのコマンド
ロール一覧
\du

ＤＢ一覧
\l

コネクト
\c ＤＢ名

テーブル一覧
\dt

テーブルの情報
\d テーブル名