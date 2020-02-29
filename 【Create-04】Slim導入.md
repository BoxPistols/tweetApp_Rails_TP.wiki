Gemfile:
Add:
`gem "slim-rails"`

- `bundle install`
- `erb2slim`
- `for file in app/views/**/*.erb; do erb2slim $file ${file%erb}slim && rm $file; done`

参考：
https://qiita.com/moriyaman/items/c0d60406422677bcb398