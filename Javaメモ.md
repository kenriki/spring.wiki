# +++ 参考URL +++


> 静的リソース反映

[spring-boot-devtoolsで開発効率上げよう](https://qiita.com/IsaoTakahashi/items/f99d5f761d1d4190860d)

> DB連携

[SpringBoot + Spring JPAでデータベースに接続する](https://qiita.com/t-iguchi/items/685c0a1bb9b0e8ec68d2)

[MySQL Workbench 連携](https://celtislab.net/archives/20130828/mysql-workbench-%E3%81%A7%E3%83%87%E3%83%BC%E3%82%BF%E3%83%99%E3%83%BC%E3%82%B9%E3%81%AB%E6%8E%A5%E7%B6%9A%E3%81%97%E3%81%A6%E3%81%BF%E3%82%8B/)

[SpringBoot+MySQL: dbに接続し、レコードを追加・表示する](https://morelia.tokyo/java/springboot-mysql-insert-select-data/)

> Spring 公式ページ

[https://spring.io/guides/gs/accessing-data-mysql/#initial](https://spring.io/guides/gs/accessing-data-mysql/#initial)

> Mybatisを使ってDB接続

[Spring Boot でログイン画面 + 一覧画面 + 登録画面の Webアプリケーションを作る ( その７ )( 検索/一覧画面 ( MyBatis-Spring版 ) 作成２ )](https://ksby.hatenablog.com/entry/2015/01/24/174819)

[MyBatis スタートガイド](https://mybatis.org/mybatis-3/ja/getting-started.html)

[Logback Classic Module](https://mvnrepository.com/artifact/ch.qos.logback/logback-classic/1.2.3)

# +++ エラー対処メモ +++

## ライブラリ追加時に発生率高め

[SEVERE: SLF4J: Class path contains multiple SLF4J bindings.](https://kikutaro777.hatenablog.com/entry/2013/05/29/211405)

pom.xml で依存性確認、バージョンが合っているかどうか等、、

```vim
<dependency>
    <groupId>net.sf.dozer</groupId>
    <artifactId>dozer</artifactId>
    <version>5.4.0</version>
    <exclusions>
        <exclusion>
            <groupId>org.slf4j</groupId>
            <artifactId>slf4j-log4j12</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```
> クリーンビルドして実行したら、最初のエラー解消

# 問い合わせ
[メール](mailto:riki.kenmochi@gmail.com)
