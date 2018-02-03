[[Docker]]

Rails の開発をするとき、Rails の動作環境はコンテナ側に閉じ込めたいという思いがありました。なお、Rails の開発環境を Docker で行う利点として思いつくのは以下の通りです。

* コンテナ側にアプリ実行環境を閉じることができる。PC のローカルファイルシステムを汚さずに済む。バージョン切り替えは起動するコンテナを変えるだけで良い
* コンテナなので起動が速い
* Docker Compose で Web + DB 構成を手軽に扱うことができる

この記事では macOS 上に Rails 開発環境を構築する方法を紹介します。ほぼ、下記公式ページの対応をなぞったものになります。
[Quickstart: Compose and Rails](https://docs.docker.com/compose/rails/)

# 前提条件

Docker Compose をあらかじめインストールしておく必要があります。

# 準備

Web(rails) と DB(postgres) の二つのコンテナイメージを作成します。

そのための、4 つのファイルを用意します。カレントには、Dockerfile, docker-compose.yml を配置し、Rails 関連のファイル類は src ディレクトリ下としています。

こちらの投稿を参考にさせて頂いています。
[DockerでRailsのプロジェクトを立ち上げるまで](https://qiita.com/usatie/items/48cdb52d1422545ca413)

```dockerfile:Dockerfile
FROM ruby
RUN apt-get update -qq && apt-get install -y build-essential libpq-dev nodejs
RUN mkdir /myapp
WORKDIR /myapp
COPY src/Gemfile /myapp/Gemfile
COPY src/Gemfile.lock /myapp/Gemfile.lock
RUN bundle install
COPY src /myapp
```

```src/Gemfile
source 'https://rubygems.org'
gem 'rails', '5.1.4'
```

```src/Gemfile.lock
空にする。
```


```yaml:docker-compose.yml
version: '3'
services:
  db:
    image: postgres
  web:
    build: .
    command: bundle exec rails s -p 3000 -b '0.0.0.0'
    volumes:
      - ./src:/myapp
    ports:
      - "3000:3000"
    depends_on:
      - db
```

# イメージの作成

次のコマンドを実行します。

```shell
$ docker-compose build
```

このコマンドによって、以下の処理が実行されます。

* 初回なので、イメージのプル、ビルドが実行される。
* まずは、依存関係の都合上 postgres イメージの pull から。イメージ名のエイリアスは db。
* 次に web。Dockerfile に従ってビルド。イメージ名のエイリアスは web。
* db, web コンテナを起動。
* web コンテナ内部で rails new コマンドを実行

```
$ docker-compose run --rm web rails new . --force --database=postgresql
```

処理が終わると rails new で作られたファイル群が src ディレクトリの下に出来ています。

```shell-session
$ ls src/
Gemfile      README.md    app          config       db           log          public       tmp
Gemfile.lock Rakefile     bin          config.ru    lib          package.json test         vendor
```

Gemfile が新しくなっているので、イメージをビルドし直します。

```shell
$ docker-compose build
```

作成されたイメージを確認します。

```shell-session
$ docker-compose images
 Container    Repository    Tag       Image Id      Size 
---------------------------------------------------------
rails_db_1    postgres     latest   ec61d13c8566   274 MB
rails_web_1   rails_web    latest   a07cb2f4ad84   978 MB
```

DB との連携のため、rails の設定ファイルを編集します。

```yaml:src/config/database.yml
default: &default
  adapter: postgresql
  encoding: unicode
  host: postgres
  username: postgres
  password:
  pool: 5

development:
  <<: *default
  database: myapp_development

test:
  <<: *default
  database: myapp_test
```

DB を作成しておきます。

```
$ docker-compose exec web rails db:create
```

コンテナを起動します。

```
$ docker-compose up

# バックグラウンドで起動する場合は、-d をつけます。
$ docker-compose up -d
```

この状態で、localhost の 3000 番ポートにアクセスすると、Rails のページを表示できます。私の場合は、Docker Toolox を使用していたので、http://192.168.99.100:3000/ でした。

![スクリーンショット 2017-12-30 22.34.46.png](https://qiita-image-store.s3.amazonaws.com/0/48133/f0c6d919-85e0-3eaf-131f-e068c74f1816.png)


# 開発を進める

```ruby:src/app/controllers/application_controller.rb 
class ApplicationController < ActionController::Base
  protect_from_forgery with: :exception

  def hello
    render html: "hello, world!"
  end
end
```

```ruby:src/config/routes.rb 
Rails.application.routes.draw do
  # For details on the DSL available within this file, see http://guides.rubyonrails.org/routing.html
  root 'application#hello'
end
```

##### Gemfile を更新した場合

```
// コンテナ停止
$ docker-compose stop

// コンテナ削除
$ docker-compose rm


$ docker-compose build
```

##### 終了時

```
$ docker-compose stop
```

##### rails test

コンテナが停止したまま削除されず残るので、--rm をつける。

```
$ docker-compose exec web rails test
```

# 永続化

docker-compose を中断した場合、コンテナは停止したまま残る。
よって、起動すればデータは残った状態になっている。

コンテナを rm する場合は、残るようにする必要がある。


# 参考

[Docker Compose](https://docs.docker.com/compose/overview/)

[Compose ファイル・リファレンス](https://docs.docker.com/compose/compose-file/#dockerfile)

[Github:Cloud9 Core](https://github.com/c9/core)
