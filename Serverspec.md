

# 前提

rake が必要

# インストール

```$ gem install serverspec```

# 初期設定

```
$ serverspec-init 
Select OS type:

  1) UN*X
  2) Windows

Select number: 1

Select a backend type:

  1) SSH
  2) Exec (local)

Select number: 1

Vagrant instance y/n: n
Input target host name: localhost
 + spec/
 + spec/localhost/
 + spec/localhost/sample_spec.rb
 + spec/spec_helper.rb
 + Rakefile
 + .rspec
```

# sudo

### spec ファイルを通して無効

ファイルの先頭に下記の行を記述。

```
set :disable_sudo, true
```

### テストケースごと。

```ruby
describe command('whoami') do
  let(:disable_sudo) { true }
  its(:stdout) { should match 'username' }
end

describe command('gem list') do
  let(:sudo_options) { '-u username -i' }
  its(:stdout) { should contain('bundler') }
end
```

# ロールごとの実行

### 1 台ずつ

```
$ rake serverspec:instance-1
```

# TODO

* ロールごと
* CPU数のカウント
* sudo, ssh のコントロール


