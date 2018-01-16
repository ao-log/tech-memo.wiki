[[Rails]]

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

##### link_to

```
<li><%= link_to "Home",   '#' %></li>
```

##### ファイル置き場

|パス|説明|
|---|---|
|app/assets/images/|イメージファイル|
|app/assets/stylesheets/|スタイルシート|

### Bootstrap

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