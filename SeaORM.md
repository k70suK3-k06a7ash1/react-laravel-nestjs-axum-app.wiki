# Command
## SeaORM
### Migration
#### seaORMのインストール.  
```
cargo install sea-orm-cli
```
#### Migrationの初期化.  
```
sea-orm-cli migrate init
```

#### Migrationファイルの作成
```
sea-orm-cli migrate generate NAME_OF_MIGRATION
```
* NAME_OF_MIGRATIONはアンダースコアで文字接続すること

#### Migration の実行
```
sea-orm-cli migrate up
```

#### Migration のDrop
```
sea-orm-cli migrate down
```

### Entity
#### Entity ディレクトリの作成.  
* DB Schemaからテーブルを作成する場合は不要  
```
cargo new entity --lib
```

#### dbから動的にEntityを抽出
* 前提として、root/.envにDATABASE＿URLを定義すること
```
cd src/entity
sea-orm-cli generate entity -o .
```



[Ref](https://www.sea-ql.org/SeaORM/docs/migration/running-migration/)

# Knowledge
## DB Connection
* Rootディレクトリの環境変数にDBへのアクセスURIを定義すると、SeaORMがそれを読み込んで、DBにアクセスしてくれる様子.  
.env
```
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/postgres
```