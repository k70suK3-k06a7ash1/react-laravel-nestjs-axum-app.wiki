seaORMのインストール.  
```
cargo install sea-orm-cli
```
Migrationの初期化.  
```
sea-orm-cli migrate init
```

Migrationの作成
```
sea-orm-cli migrate generate NAME_OF_MIGRATION
```
* NAME_OF_MIGRATIONはアンダースコアで文字接続すること

Entityの作成.  
```
cargo new entity --lib
```

[Ref](https://www.sea-ql.org/SeaORM/docs/migration/running-migration/)