

### ハッシュ

特定のキー、バリューのみ取り出すとき
```
hash.select! { |k, v| k == "target_key" }
```