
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

# 参考

[Active Record バリデーション](https://railsguides.jp/active_record_validations.html)

[Active Record の関連付け](https://railsguides.jp/association_basics.html#belongs-to%E9%96%A2%E9%80%A3%E4%BB%98%E3%81%91)
