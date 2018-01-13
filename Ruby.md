
### 式展開

```ruby
> f_name = "Michael"
> "#{f_name} Hartl"

> a.each { |s| puts "a #{s}" }
a bar
a baz
a foo
```

### 配列

```ruby
> a[1..3]
=> ["baz", "foo", "neko"]

> %w[a b c].map { |char| char.upcase }
```

### 連想配列

```ruby
> user = { name: "user", email: "user@example.com" }
=> {:name=>"user", :email=>"user@example.com"}
> user[:name]
=> "user"

> user.each do |key, value|
    "Key = #{key}, Value = #{value}"
  end
```
