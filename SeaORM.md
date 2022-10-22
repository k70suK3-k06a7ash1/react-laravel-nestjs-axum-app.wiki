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

Entityの作成.  
```
cargo new entity --lib
```