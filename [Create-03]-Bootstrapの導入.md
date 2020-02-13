RailsでBootstrapとFont-AwesomeはWebpackerで今時っぽく使おう
https://qiita.com/rhistoba/items/f724dae231d7e28bf477#bootstrap%E3%81%AE%E5%B0%8E%E5%85%A5

Rails 6+Webpacker開発環境をJS強者ががっつりセットアップしてみた（翻訳）
https://techracho.bpsinc.jp/hachi8833/2019_11_28/83678

Rails6のWebpackにjQueryとBootstrapを導入する手順
https://qiita.com/whitia/items/34de15b72946f7f3b773

- yarn add bootstrap jquery popper.js

- app/javascript/packs/application.js

```js
//import 'bootstrap'
require("jquery");
require("bootstrap");

import '../src/application.scss'

```


### Reload
./bin/webpack-dev-server