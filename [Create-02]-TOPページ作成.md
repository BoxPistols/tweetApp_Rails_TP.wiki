[Ruby on Railsを使って新規アプリを作成し、TOPページを表示させる](https://qiita.com/Ryunosuke38/items/d907354e16d08825b24f#comments)

成功例：
https://qiita.com/Ryunosuke38/items/d907354e16d08825b24f

$ rails g controller top

## 生成ファイル：

```gem
app/assets/stylesheets/top.scss
app/controllers/top_controller.rb
app/helpers/top_helper.rb
test/controllers/top_controller_test.rb
```

## 新規作成:

app/views/top/index.html.erb <br>
`<h1>top#index</h1>`