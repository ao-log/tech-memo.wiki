[[Rails]]

# layout

コントローラに対応するレイアウトファイルがない場合は ```app/views/layouts/application.html.erb``` を使用。

```html
<!DOCTYPE html>
<html>
  <head>
    <title><%= yield(:title) %> | Ruby on Rails Tutorial Sample App</title>
    <%= csrf_meta_tags %>
    <%= stylesheet_link_tag    'application', media: 'all',
                               'data-turbolinks-track': 'reload' %>
    <%= javascript_include_tag 'application',
                               'data-turbolinks-track': 'reload' %>
  </head>

  <body>
    <%= yield %>
  </body>
</html>
```

<%= yield(:title) %> に値を渡すには、view 側のファイルで provide を用いる。``` app/views/static_pages/home.html.erb ```

```
<% provide(:title, "Home") %>
```

# パーシャル

```
<%= render 'layouts/shim' %>
```

```app/views/layouts/_shim.html.erb``` というファイルを探してその内容を評価し、結果をビューに挿入
パーシャルはファイル名の先頭に「_」をつける。

# リンク

```
<%= link_to "About", about_path %>
```

# config/routes.rb

```
get  '/help', to: 'static_pages#help'
```

GETリクエストが /help に送信されたとき、StaticPages コントローラーの help アクションを呼び出す動作となる。


# ファイル置き場

|パス|説明|
|---|---|
|app/assets/stylesheets/|スタイルシート|
|app/assets/javascripts|JavaScript|
|app/assets/images/|イメージファイル|

# asset pipeline とは？

スタイルシートを1つのCSSファイル (application.css) にまとめ、
JavaScriptファイルを1つのJSファイル (javascripts.js) にまとめる。
実際にアセットをまとめる処理を行うのはSprocketsというgem。

# Bootstrap

##### Gemfile

```
gem 'bootstrap-sass'
gem 'sass-rails'
```

上記を記述し、bundle install

##### app/assets/stylesheets/custom.scss

```
@import "bootstrap-sprockets";
@import "bootstrap";
```

# 参考

[Rails:レイアウトとレンダリング](https://railsguides.jp/layouts_and_rendering.html)