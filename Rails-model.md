[[Rails]]

### generate

```
$ rails generate model User name:string email:string
```

### スキーマ

rails db:migrate 実行時に、```src/db/schema.rb``` に記録される。

### rails db

```
# DB 作成
$ rails db:create

# マイグレート
$ rails db:migrate

# ロールバック
$ rails db:rollback

# マイグレート状況の確認
$ rake db:migrate:status
```

### source

##### validates

```ruby
  validates :content, length: { maximum: 140 },
            presence: true
```

##### 1:N

```ruby
class User < ApplicationRecord
  has_many :microposts
end
```

##### reference

```ruby
class Micropost < ApplicationRecord
  belongs_to :user
end
```

### rails console

```ruby
$ rails console

# User から 1 件抽出
> first_user = User.first

# 抽出したユーザの micropost を出力
> first_user.microposts
```

# 参考

[Active Record バリデーション](https://railsguides.jp/active_record_validations.html)

[Active Record の関連付け](https://railsguides.jp/association_basics.html#belongs-to%E9%96%A2%E9%80%A3%E4%BB%98%E3%81%91)

[Qiita:rails generate migrationコマンドまとめ](https://qiita.com/zaru/items/cde2c46b6126867a1a64)
