# 本メモを残そうと思った原因
link_toでjsを使用している（クリックイベントを使用している）ページに遷移した時にクリックイベントが発火しない現象が発生した
そこで、ググった所Railsの初期にインストールされていいる「turbolinks」が影響していることが判明した

# turbolinksは何をするものか？
aタグなどのページ遷移をajax化して、cssとjavascriptの読み込みを省略することで読み込みの高速化をしてくれるgem
Rails4からデフォルトで入っている見たい
今回は特定のページ遷移の時だけturbolinksを無効にした

# 無効化する方法
```ruby
<%= link_to "カテゴリー追加", categories_path, data: {"turbolinks" => false}, class: "btn btn-secondary" %>
```

# 参考記事
[Railsでページ読み込みしないとjsが効かないのを解決する方法](https://qiita.com/ryichk/items/157b0f4288ce605de2a2)