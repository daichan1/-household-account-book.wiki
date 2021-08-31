## 前提
Rails6はデフォルトでjavascriptをwebpackerを用いて管理する設定になっている

## やりたいこと
- Rails6で過去バージョンのようにassetsフォルダ内でjavascriptを管理できるようにしたい
- assetsフォルダ内のjavascriptファイルを参照できるようにしたい
- assetsフォルダ内でBootstrap, jQueryを使用できるようにしたい

## 修正点
- GemfileにBootstrapとjQueryを追加
```ruby
gem 'bootstrap', '~> 5.1.0'
gem 'jquery-rails'
```
- assets配下にjavascriptsフォルダを作成
- application.jsを作成
- application.jsにBootstrapとjQueryを導入
```javascript
//= require jquery3
//= require popper
//= require bootstrap
//= require_tree .
```
※assets配下に自作のjavascriptファイルを作成する場合は`//= require_tree .`の記述が必要
- manifest.jsを修正
```javascript
//= link_tree ../images
//= link_directory ../javascripts .js //←追加するのはここ
//= link_directory ../stylesheets .css
```
※先ほど作成したjavascriptsフォルダを読み込ませるための設定
- stylesheets/applications.scssに追加
```css
@import "bootstrap";
```
- views/layouts/application.html.erbに追加
```erb
<%= javascript_include_tag 'application', 'data-turbolinks-track': 'reload' %>
```
[参考資料](https://qiita.com/kazutosato/items/d47b7705ee545de4cb1a#assets%E3%81%AB%E5%85%A5%E3%82%8C%E3%82%8B%E5%A0%B4%E5%90%88)