## 準備

* ngrokが利用できるようにしておいてください
  <https://dashboard.ngrok.com/>
* Google Analyticsのアカウント
  <analytics.google.com/analytics/web/>
* Google Optimizeのアカウント
  <https://optimize.google.com/optimize/home/>

## 手順

```bash
git clone https://github.com/Himenon/google-optimize-react-ssr-sample.git
cd google-optimize-react-ssr-sample
yarn
yarn build
```

### サーバーの起動

```bash
node ./lib/server.js
```

PORT 3000で起動します

### ngrokと接続

```bash
ngrok http 3000
```

すると、`localhost:3000`に対するForwardingが貼られます。

```
https://[hash].ngrok.io
```

この値をGoogle Analyticsなどで利用します。






