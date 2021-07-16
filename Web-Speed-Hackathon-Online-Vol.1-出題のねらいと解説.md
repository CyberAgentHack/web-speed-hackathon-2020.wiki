この記事は，2020年に行われたパフォーマンスチューニングハッカソン [Web Speed Hackathon Online Vol.1](https://github.com/CyberAgentHack/web-speed-hackathon-2020) の解説記事です．

アプリケーション「あみぶろ」のチューニングポイントを題材として，パフォーマンスチューニングテクニックについて概観する内容となっています．

---

皆さま競技お疲れ様でした！

今回のお題アプリケーション「Amida Blog: あみぶろ」は徹底的なデチューニングを施した結果 Lighthouse で安定して 0 点を叩き出す代物でした．
あみぶろにはどこにどのような改善ポイントがあったのかについて解説します．

また「どうすれば改善ポイントに気がつくことができたのか」についても，適宜各項目で触れるほか一般的なテクニックを[記事の最後](#%e3%83%91%e3%83%95%e3%82%a9%e3%83%bc%e3%83%9e%e3%83%b3%e3%82%b9%e3%83%9c%e3%83%88%e3%83%ab%e3%83%8d%e3%83%83%e3%82%af%e3%82%92%e6%8e%a2%e3%81%99%e3%81%ab%e3%81%af)で説明します．

※ 各項目は主にジャンル別に配列されており，必ずしも有効な施策順に並んでいるわけではないことにご注意ください

---

- [はじめに: パフォーマンスメトリクスについて](#%e3%81%af%e3%81%98%e3%82%81%e3%81%ab-%e3%83%91%e3%83%95%e3%82%a9%e3%83%bc%e3%83%9e%e3%83%b3%e3%82%b9%e3%83%a1%e3%83%88%e3%83%aa%e3%82%af%e3%82%b9%e3%81%ab%e3%81%a4%e3%81%84%e3%81%a6)
- [ビルド](#%e3%83%93%e3%83%ab%e3%83%89)
  - [NODE_ENV](#nodeenv)
  - [webpack](#webpack)
    - [Source Maps](#source-maps)
    - [Mode](#mode)
    - [Chunk Splitting (ビルド編)](#chunk-splitting-%e3%83%93%e3%83%ab%e3%83%89%e7%b7%a8)
    - [babel-loader](#babel-loader)
    - [url-loader](#url-loader)
  - [Babel](#babel)
    - [@babel/preset-env](#babelpreset-env)
    - [@babel/plugin-transform-modules-commonjs](#babelplugin-transform-modules-commonjs)
  - [PostCSS](#postcss)
    - [Source Maps](#source-maps-1)
    - [postcss-custom-properties](#postcss-custom-properties)
    - [postcss-calc](#postcss-calc)
    - [Minify](#minify)
- [フロントエンド](#%e3%83%95%e3%83%ad%e3%83%b3%e3%83%88%e3%82%a8%e3%83%b3%e3%83%89)
  - [Render-Blocking Resources の削減](#render-blocking-resources-%e3%81%ae%e5%89%8a%e6%b8%9b)
  - [Resource Prioritisation](#resource-prioritisation)
  - [Web Fonts](#web-fonts)
  - [不必要な CSS の削除](#%e4%b8%8d%e5%bf%85%e8%a6%81%e3%81%aa-css-%e3%81%ae%e5%89%8a%e9%99%a4)
  - [Chunk Splitting (フロントエンド編)](#chunk-splitting-%e3%83%95%e3%83%ad%e3%83%b3%e3%83%88%e3%82%a8%e3%83%b3%e3%83%89%e7%b7%a8)
  - [依存パッケージの最適化](#%e4%be%9d%e5%ad%98%e3%83%91%e3%83%83%e3%82%b1%e3%83%bc%e3%82%b8%e3%81%ae%e6%9c%80%e9%81%a9%e5%8c%96)
    - [Polyfills](#polyfills)
    - [jQuery](#jquery)
    - [ImmutableJS](#immutablejs)
    - [lodash](#lodash)
    - [moment-timezone](#moment-timezone)
    - [bluebird & race-timeout](#bluebird--race-timeout)
    - [Axios](#axios)
    - [react-helmet](#react-helmet)
    - [React & React DOM](#react--react-dom)
  - [処理の並列化](#%e5%87%a6%e7%90%86%e3%81%ae%e4%b8%a6%e5%88%97%e5%8c%96)
  - [処理のメモ化](#%e5%87%a6%e7%90%86%e3%81%ae%e3%83%a1%e3%83%a2%e5%8c%96)
  - [処理の遅延実行](#%e5%87%a6%e7%90%86%e3%81%ae%e9%81%85%e5%bb%b6%e5%ae%9f%e8%a1%8c)
  - [ロジックの簡略化](#%e3%83%ad%e3%82%b8%e3%83%83%e3%82%af%e3%81%ae%e7%b0%a1%e7%95%a5%e5%8c%96)
  - [画像の最適化](#%e7%94%bb%e5%83%8f%e3%81%ae%e6%9c%80%e9%81%a9%e5%8c%96)
    - [Lazy Loading](#lazy-loading)
    - [適切なファイルフォーマットの選択](#%e9%81%a9%e5%88%87%e3%81%aa%e3%83%95%e3%82%a1%e3%82%a4%e3%83%ab%e3%83%95%e3%82%a9%e3%83%bc%e3%83%9e%e3%83%83%e3%83%88%e3%81%ae%e9%81%b8%e6%8a%9e)
    - [ファイルサイズ・画質・解像度の最適化](#%e3%83%95%e3%82%a1%e3%82%a4%e3%83%ab%e3%82%b5%e3%82%a4%e3%82%ba%e3%83%bb%e7%94%bb%e8%b3%aa%e3%83%bb%e8%a7%a3%e5%83%8f%e5%ba%a6%e3%81%ae%e6%9c%80%e9%81%a9%e5%8c%96)
  - [余談: ランタイムのパフォーマンス向上](#%e4%bd%99%e8%ab%87-%e3%83%a9%e3%83%b3%e3%82%bf%e3%82%a4%e3%83%a0%e3%81%ae%e3%83%91%e3%83%95%e3%82%a9%e3%83%bc%e3%83%9e%e3%83%b3%e3%82%b9%e5%90%91%e4%b8%8a)
    - [Service Worker](#service-worker)
    - [React の Reconciliation 抑制](#react-%e3%81%ae-reconciliation-%e6%8a%91%e5%88%b6)
- [バックエンド](#%e3%83%90%e3%83%83%e3%82%af%e3%82%a8%e3%83%b3%e3%83%89)
  - [babel-node を使用しない](#babel-node-%e3%82%92%e4%bd%bf%e7%94%a8%e3%81%97%e3%81%aa%e3%81%84)
  - [不要な処理の削除](#%e4%b8%8d%e8%a6%81%e3%81%aa%e5%87%a6%e7%90%86%e3%81%ae%e5%89%8a%e9%99%a4)
  - [Compression](#compression)
  - [静的ファイルの配信を最適化](#%e9%9d%99%e7%9a%84%e3%83%95%e3%82%a1%e3%82%a4%e3%83%ab%e3%81%ae%e9%85%8d%e4%bf%a1%e3%82%92%e6%9c%80%e9%81%a9%e5%8c%96)
  - [キャッシュの設定](#%e3%82%ad%e3%83%a3%e3%83%83%e3%82%b7%e3%83%a5%e3%81%ae%e8%a8%ad%e5%ae%9a)
  - [サーバーロケーション・サーバースペックの選定](#%e3%82%b5%e3%83%bc%e3%83%90%e3%83%bc%e3%83%ad%e3%82%b1%e3%83%bc%e3%82%b7%e3%83%a7%e3%83%b3%e3%83%bb%e3%82%b5%e3%83%bc%e3%83%90%e3%83%bc%e3%82%b9%e3%83%9a%e3%83%83%e3%82%af%e3%81%ae%e9%81%b8%e5%ae%9a)
  - [HTTP/2 による配信](#http2-%e3%81%ab%e3%82%88%e3%82%8b%e9%85%8d%e4%bf%a1)
  - [Server-Side Rendering (SSR)](#server-side-rendering-ssr)
- [余談: サポートブラウザを広げる必要がある場合には](#%e4%bd%99%e8%ab%87-%e3%82%b5%e3%83%9d%e3%83%bc%e3%83%88%e3%83%96%e3%83%a9%e3%82%a6%e3%82%b6%e3%82%92%e5%ba%83%e3%81%92%e3%82%8b%e5%bf%85%e8%a6%81%e3%81%8c%e3%81%82%e3%82%8b%e5%a0%b4%e5%90%88%e3%81%ab%e3%81%af)
  - [Differential Serving](#differential-serving)
  - [WebP と picture 要素](#webp-%e3%81%a8-picture-%e8%a6%81%e7%b4%a0)
  - [gzip と Brotli](#gzip-%e3%81%a8-brotli)
- [パフォーマンスボトルネックを探すには](#%e3%83%91%e3%83%95%e3%82%a9%e3%83%bc%e3%83%9e%e3%83%b3%e3%82%b9%e3%83%9c%e3%83%88%e3%83%ab%e3%83%8d%e3%83%83%e3%82%af%e3%82%92%e6%8e%a2%e3%81%99%e3%81%ab%e3%81%af)
- [さらに学びたい方へ](#%e3%81%95%e3%82%89%e3%81%ab%e5%ad%a6%e3%81%b3%e3%81%9f%e3%81%84%e6%96%b9%e3%81%b8)

---

## はじめに: パフォーマンスメトリクスについて

具体的な改善方法の紹介に入る前に，まずは採点に使用していたパフォーマンスメトリクスについて簡単に説明します．

「ページの読み込みが速い」というのは，具体的にいつからいつまでにかかる時間が短いことをいうのでしょうか？ Web ページで JS が占める割合が大きくなる中で，従来の `onLoad` や `onDOMContentLoaded` ではユーザーの感じる「読み込み速度」との乖離が大きくなってしまい，2016 年ごろから様々なメトリクス（指標）が考案されてきました．

採点に使用した Lighthouse v6 では[以下の指標をもとに得点を計算しています](https://web.dev/performance-scoring/#lighthouse-6)．

- [First Contentful Paint](https://web.dev/first-contentful-paint/)
- [Speed Index](https://web.dev/speed-index/)
- [Largest Contentful Paint](https://web.dev/lcp/)
- [Time to Interactive](https://web.dev/interactive/)
- [Total Blocking Time](https://web.dev/lighthouse-total-blocking-time/)
- [Cumulative Layout Shift](https://web.dev/cls/)

それぞれのメトリクスの詳しい定義についてはリンク先を参照してください．

これらメトリクスは不変のものではなく，今でもよりユーザーの体感に合致した指標は何か？と試行錯誤が続けられています．例えば，[Largest Contentful Paint](https://web.dev/lcp/), [Total Blocking Time](https://web.dev/lighthouse-total-blocking-time/) などは 2020 年になって提案された新しい指標です．

指標の種類や測定の方法，ここに挙げたもの以外の指標については [User-centric performance metrics](https://web.dev/user-centric-performance-metrics/) に詳しくまとまっていますのでぜひ一読をおすすめします．

また，数多くある指標の中から特に Web サイトのユーザー体験に影響があり重要なものとして [Web Vitals](https://web.dev/vitals/) を Google が提案しています．2020年時点では以下の3つの指標が挙げられており，すべての Web サイトが計測するべきだと位置付け，[目標値も公開しています](https://web.dev/vitals/#core-web-vitals)．

- [Largest Contentful Paint](https://web.dev/lcp/)
- [First Input Delay](https://web.dev/fid/)
- [Cumulative Layout Shift](https://web.dev/cls/)

それでは，チューニングで改善させるべき数値がわかったところで，さっそく具体的なチューニングポイントを見ていきましょう．

## ビルド
### NODE_ENV
NPM scripts の build コマンドは

```js
"build:webpack": "cross-env NODE_ENV=development webpack --config webpack.config.js",
```

となっており， `NODE_ENV=development` が常に適用されるようになっていました． [React などライブラリによっては `NODE_ENV` の値をもとに開発モード・プロダクションモードを切り替えるものがあります](https://reactjs.org/docs/optimizing-performance.html#use-the-production-build) ので， `NODE_ENV=production` となるよう変更することで改善できます．

```diff
- "build:webpack": "cross-env NODE_ENV=development webpack --config webpack.config.js",
+ "build:webpack": "cross-env NODE_ENV=production webpack --config webpack.config.js",
```

### webpack

最近では [Parcel](https://parceljs.org/) などの zero-configuration なバンドラーや [Next.js](https://nextjs.org/), [Gatsby](https://www.gatsbyjs.org/) といった最適化を裏で自動的に行ってくれる統合フレームワークが登場してきていますが，生の webpack も webpack.config.js によって bundle の分け方などを細かく設定できることから根強い人気があります．

今回の競技では，ややもするとツールによって隠されてしまいがちな webpack の最適な設定についてどこまで把握できているかを題材にしました．

#### Source Maps

DevTools でトランスパイル前のコードを参照できるようにする技術として source map がありますが，あみぶろでは

```js
devtool: 'inline-source-map',
```

という設定になっています．

これは最も詳細な情報が得られるサイズの大きい source map をトランスパイル後のファイルに inline で埋め込むというもので， [Devtool | webpack](https://webpack.js.org/configuration/devtool/) に書かれているとおりファイルサイズが巨大化するため不適切です．

プロダクションモードでは off になるよう変更するか，inline に埋め込まない別の形式に変更することで改善できます．

```diff
- devtool: 'inline-source-map',
+ devtool: NODE_ENV === 'production' ? false : 'inline-source-map',
```

#### Mode

webpack は v4 から [Mode](https://webpack.js.org/configuration/mode/) という機能が導入され， `mode` を切り替えるだけで development/production 用に最適化された設定に変えてくれるようになりました． これは `NODE_ENV` に連動しているわけではないので，明示的に有効にする必要があります．

あみぶろでは `mode` による自動設定を無効化する `none` に設定されていました． `production` に設定することで，変数名を短くしたり不要なコードを削除したりする [TerserPlugin](https://webpack.js.org/configuration/optimization/), モジュールの結合を最適化する [ModuleConcatenationPlugin](https://webpack.js.org/plugins/module-concatenation-plugin/#root) などが有効になります．なお，各モードで変更される設定の詳細については上記公式ドキュメントを参照してください．

```diff
- mode: 'none',
+ mode: 'production', // or mode: process.env.NODE_ENV,
```

#### Chunk Splitting (ビルド編)

Chunk Splitting とは，通常全て一つにまとめられてしまう JS のコードを適宜分割することで各ページごとに読み込まれる JS を最適化することです．これにより，たとえばトップページでは必要ない JS を遅延読み込みするなどの改善が可能になります．

あみぶろでは Chunk Splitting は無効化されているため全てのコードが一つの巨大な main.bundle.js にまとめられるようになっていました． `mode: 'production'` を有効にすることで [webpack がある程度の最適化](https://webpack.js.org/plugins/split-chunks-plugin/#defaults) を行ってくれるようになります．

より最適化したい場合には個別に [`optimization.splitChunks`](https://webpack.js.org/plugins/split-chunks-plugin/#configuration) の設定を変更することになります．その際にはたとえば以下の Next.js の最適化方法などが参考になります．

- [Blog - Next.js 9.2 > Improved Code-Splitting Strategy | Next.js](https://nextjs.org/blog/next-9-2#improved-code-splitting-strategy)
- [Improved Next.js and Gatsby page load performance with granular chunking](https://web.dev/granular-chunking-nextjs/)

フロントエンドのコードを変更することでさらに chunk splitting を進める方法は[後述します](#chunk-splitting-%e3%83%95%e3%83%ad%e3%83%b3%e3%83%88%e3%82%a8%e3%83%b3%e3%83%89%e7%b7%a8)．

#### babel-loader

あみぶろの

```js
{
  test: /\.m?jsx?$/,
  use: {
    loader: 'babel-loader',
  },
},
```

という設定には `exclude` が設定されていません．

[`exclude` は loader の除外設定を行うオプション](https://webpack.js.org/loaders/babel-loader/)ですので，これがないと `node_modules` の中にあるパッケージも全てこの loader の対象になって全て再トランスパイルされることになってしまいます．そのため，以下のように変更して改善します．

```diff
  {
    test: /\.m?jsx?$/,
+   exclude: /node_modules/,
    use: {
      loader: 'babel-loader',
    },
  },
```

#### url-loader

[url-loader](https://webpack.js.org/loaders/url-loader/#root) は import されたファイルを Base64 に変換してファイル内に埋め込む loader です．今回は画像の読み込みに使用していますが，画像の最適化が行われない点や [Base64 は平均してサイズが元の 130% へ増加する点](https://developer.mozilla.org/en-US/docs/Glossary/Base64)を考慮すると不適切と言えます．

ひとまず [file-loader](https://webpack.js.org/loaders/file-loader/) を使用することで JS ファイルへの画像の埋め込みは避けられますが，より最適化するためには [Imagemin](https://web.dev/use-imagemin-to-compress-images/) など自動的にファイルを圧縮するツールを使用するとよいでしょう (Webpack 経由であるいは CLI で直接使うことができます）．

画像の最適化については[フロントエンドの章でより詳しく解説します](#%e7%94%bb%e5%83%8f%e3%81%ae%e6%9c%80%e9%81%a9%e5%8c%96)．

### Babel

あみぶろの .babelrc は以下のようなシンプルなものですが，ここにも問題点があります．

```js
{
  "presets": ["@babel/preset-env", "@babel/preset-react"],
  "plugins": ["@babel/plugin-transform-modules-commonjs"]
}
```

#### @babel/preset-env

[@babel/preset-env](https://babeljs.io/docs/en/babel-preset-env) は `targets` を設定せず，プロジェクトのどこにも [browserslist](https://babeljs.io/docs/en/babel-preset-env#browserslist-integration) の設定が書かれていない場合には，以下の説明のとおり ES2015+ のコードを全てトランスパイルします．

> if no targets are specified, @babel/preset-env will transform all ECMAScript 2015+ code by default.

今回のターゲットブラウザは Chrome 最新版だけですので， `last 1 Chrome major version` と .browserslistrc などに指定すれば Chrome 最新版に必要な分だけのトランスパイルが行われるようになり，出力コードが小さくなります．

#### @babel/plugin-transform-modules-commonjs

webpack は [tree shaking](https://webpack.js.org/guides/tree-shaking/#root) という，モジュールから実際に import されたコードだけを残してそれ以外を削除することのできる機能を搭載しています．しかし，この機能を動作させるためには webpack がコードの最適化を行う段階で ESModules 形式 (import/export 文を使った形) になっていなければいけません．言い換えると，Babel で ESModules が変換されてしまっていると tree shaking がうまく動きません．

[@babel/preset-env の `modules` はデフォルトで `auto`](https://babeljs.io/docs/en/babel-preset-env#modules) なので問題ないのですが，この [@babel/plugin-transform-modules-commonjs](https://babeljs.io/docs/en/babel-plugin-transform-modules-commonjs) があることによって全て CommonJs 形式に置き換わってしまう設定になっています．

そのため，このプラグインは削除する必要があります．

```diff
  {
    "presets": ["@babel/preset-env", "@babel/preset-react"],
-   "plugins": ["@babel/plugin-transform-modules-commonjs"]
  }
```

### PostCSS

#### Source Maps

PostCSS の source map を有効にすると， [デフォルトで `inline` オプションが有効になってしまいます](https://github.com/postcss/postcss/blob/master/docs/source-maps.md)．そのため， `inline` を明示的に `false` にするか，source map そのものを無効化することで改善できます．

```diff
-  map: true,
+  map: false, // or map: { inline: false },
```

#### postcss-custom-properties

[postcss-custom-properties](https://github.com/postcss/postcss-custom-properties) は [CSS Custom Properties](https://www.w3.org/TR/css-variables-1/) (いわゆる CSS Variables のような機能) をトランスパイルするためのプラグインです．

[Chrome 最新版は Custom Properties をネイティブでサポートしている](https://caniuse.com/#feat=css-variables)ため，ターゲットブラウザを考えるとこのプラグインは削除することも可能ですが，変数が使われている箇所を値に置き換えるためコードの最小化という観点から考えると実は有用なプラグインです．

しかし，デフォルトの設定では `preserve`(https://github.com/postcss/postcss-custom-properties#preserve) というオプションが有効になっています．これは，以下のように置換前と置換後の両方を残しておくという設定で，コード量がむしろ倍に増えてしまいます．

```css
:root {
  --color: red;
}

h1 {
  color: var(--color);
}

/* becomes */

:root {
  --color: red;
}

h1 {
  color: red;
  color: var(--color);
}
```

そこで `preserve: false` を設定することで置換後のプロパティだけが残るようにします．

```diff
-  customProperties(),
+  customProperties({ preserve: false }),
```

```css
:root {
  --color: red;
}

h1 {
  color: var(--color);
}

/* becomes */

h1 {
  color: red;
}
```

#### postcss-calc

[postcss-calc](https://github.com/postcss/postcss-calc) は `calc()` が使われている部分をコンパイル時に事前計算して置き換えることによりコード量を削減するプラグインです．今回のアプリケーションでも随所で `calc()` が使われているため有効です．

```diff
+  const calc = require('postcss-calc');
...
+    calc(),
```

#### Minify

例に漏れず CSS も minify されていません． [cssnano](https://cssnano.co/) が PostCSS 用の minifier として有名です．

```diff
+  const cssnano = require('cssnano');
...
+    cssnano(),
```

## フロントエンド

### Render-Blocking Resources の削減

webpack の html-webpack-plugin によって生成される HTML は，script を同期的に読み込むようになっていました．

```html
<script
  type="text/javascript"
  src="main.bundle.js"
></script>
```

この場合，ブラウザは `<script>` に遭遇した段階で HTML のパースを停止し，JS の取得・実行を行ってから残りの HTML を処理します．こうしたレンダリングを阻害するリソースは [Render-Blocking Resources](https://developers.google.com/web/tools/lighthouse/audits/blocking-resources) と呼ばれ，それらを可能な限り減らすことでレンダリングの高速化につながります．

`<script>` の場合には `defer` 属性と `async` 属性という似たような指定が存在しますが， この二つは挙動が少し異なります． [HTML の仕様書に書かれている図がわかりやすい](https://html.spec.whatwg.org/multipage/scripting.html#attr-script-async)のですが， `async` を指定した場合は HTML のパースと JS の取得を並行で行うものの，取得が完了した段階で HTML のパースを止めて即座に JS を実行します． `defer` では並行に JS の取得を行ったのち，HTML のパースが終了した段階(つまり `DOMContentLoaded` が発火する段階)になってから JS を実行します．

HTML のパースが中断する可能性のある `async` より `defer` の方が描画が早く始まり，かつ実行されるタイミングも安定しているため好まれます．

```diff
  <script
    type="text/javascript"
    src="main.bundle.js"
+   defer
  ></script>
```

この指定により app.js で `onload` を待っている箇所も削除することができます．

```diff
-  window.onload = () => {
     init();
-  };
```

一方で CSS はやや複雑です．ブラウザは HTML のツリーと CSS のスタイル情報がないと描画を始められないため，できる限り初回に読み込まれる CSS のサイズは小さい方がよいのですが，全て遅延させてしまうとページ読み込み直後に全く CSS が適用されていないページが表示されてしまうことになります．

必要最小限の CSS のみを読み込むようにする技術として，above-the-fold (ページ全体のうち，読み込み直後に画面内に入っている部分) の表示に必要な CSS だけを抜き出し，それ以外の CSS を遅延読み込みさせる方法があります．以下の記事ではそうした技術が紹介されています．

- https://developers.google.com/web/fundamentals/performance/critical-rendering-path/render-blocking-css
- https://web.dev/defer-non-critical-css/
- https://web.dev/extract-critical-css/

### Resource Prioritisation

HTML にはもう一つ改善点が存在します．それは resource prioritisation (リソースの優先度付け) の設定です．

ブラウザがページを読み込む際には，リソースの種類や読み込みの方法などで自動的に読み込みの優先度を決定して処理をしています．たとえば，Chrome の 2016 年時点での優先度付けの方法は [Preload, Prefetch And Priorities in Chrome - reloading - Medium](https://medium.com/reloading/preload-prefetch-and-priorities-in-chrome-776165961bbf) にて解説されているほか，DevTools では個々のリソースについて優先度の判断の結果を見ることができます:

![Priorities in Chrome Developer Tools](https://developers.google.com/web/fundamentals/performance/images/res-prio-priorities.png)

なお，上記はあくまで Chrome の処理内容であって，標準化されたものではないため，Firefox や Safari など異なるブラウザでは異なる優先度付けをすることに注意が必要です．

これらブラウザによるデフォルトの優先度付けに対して，開発者側からカスタムで優先度付けのヒントを提供することができます．その仕組みが [Resource Hints](https://w3c.github.io/resource-hints/) です．これは `<link>` タグを通じて特定のリソースの優先度をブラウザに示唆するものです． `<script>` や `<img>`，JS によって事前読み込みを行う仕組みとは異なり，直接ブラウザのリソース読み込み優先順に働きかけることができますが，あくまで "Hints" なので実際に指定されたとおりに処理されることが保証されているわけではありません．

ブラウザへ示唆する内容によっていくつか種類があります:

- `dns-prefetch`: 指定したドメインに配置してあるリソースを読み込み中のページ内で使用するので，DNS ルックアップを事前に行っておくとよい旨をブラウザに示唆します．
- `preconnect`: 指定したドメインに配置してあるリソースを読み込み中のページ内で使用するので，コネクションを事前に確立しておくとよい旨をブラウザに示唆します．これには DNS ルックアップ, TCP ハンドシェイク，TLS ネゴシエーションが含まれます．
- `prefetch`: 指定したリソースを読み込み中のページから遷移した先で使用するので，事前に読み込んでおくとよい旨をブラウザに示唆します． `prefetch` が指定されたリソースは読み込み中のページでは使われないはずなので，一般にブラウザは優先度をデフォルトよりも低く設定します．
- `prerender`: 指定したページへ読み込み中のページから遷移する可能性が高いので，事前に読み込んでレンダリングしておくとよい旨をブラウザに示唆します．ただし，レンダリングに必要な帯域消費やメモリ消費量と比べて実際に得られるパフォーマンス改善度合いが高くないので，[Chrome では実際にレンダリングする代わりにページに使われているリソースを全て prefetch する NoState Prefetch という挙動をします](https://developers.google.com/web/updates/2018/07/nostate-prefetch)．

ブラウザによってサポート状況に違いがあることから [`dns-prefetch` と `preconnect` は同時に指定するとよい](https://developer.mozilla.org/en-US/docs/Web/Performance/dns-prefetch#Best_practices)と言われています．

また，Resource Hints とは独立した仕様ながら類似の用途に使われるものとして [Preload](https://w3c.github.io/preload/) があります． `preload` が指定されたリソースは，ブラウザに対して読み込み中のページで使用されるので優先的に読み込みを開始するべきであることを指示します．これは Resource Hints と異なり[示唆ではなく指示であるため，ブラウザは必ず優先順を変更し，最優先で読み込みを開始します](https://w3c.github.io/preload/#x2.link-type-preload)．

これらの指定に関するユースケースについてさらに詳しく知りたい場合には

- [Preloading content with rel="preload" - HTML: Hypertext Markup Language | MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Preloading_content)
- [Resource Prioritization – Getting the Browser to Help You](https://developers.google.com/web/fundamentals/performance/resource-prioritization#preconnect)
- [Preload, Prefetch And Priorities in Chrome - reloading - Medium](https://medium.com/reloading/preload-prefetch-and-priorities-in-chrome-776165961bbf)

などを参照してください．

あみぶろでは画像，SNS シェアボタン，Web Fonts などが外部ドメインから読み込まれているので，それらに適切に `dns-prefetch` や `preconnect`, `preload` を設定することで高速化が見込めます．ただし， [闇雲に設定するだけでは却って逆効果になることもあります](https://developer.mozilla.org/en-US/docs/Web/Performance/dns-prefetch#Best_practices)ので，設定にあたっては DevTools をみてリソースの読み込みがどう変化するかを観察しながら行うことをおすすめします．

一方 [Priotiry Hints](https://wicg.github.io/priority-hints/) や [103 Early Hints](https://tools.ietf.org/html/rfc8297) も Resource Hints と似た名前をしているパフォーマンス関連の仕様ですが，内容は異なります．

[Priority Hints](https://wicg.github.io/priority-hints/) は [Resource Hints を補完する目的で Google により提案されている仕様](https://developers.google.com/web/updates/2019/02/priority-hints)で， `<script>`, `<img>`, `<link>`, `fetch()` などに `importance` というパラメータを付与して priority を制御できるようにするものです． [Chrome 70 以降で実装されています](https://www.chromestatus.com/feature/5273474901737472)が，Web Platform Incubator Community Group (WICG) によって提出されているにすぎず [W3C の標準化トラックに乗っているわけではありません](https://bugzilla.mozilla.org/show_bug.cgi?id=1584663#c2)．Chrome 以外のブラウザでの実装や，実装の計画も現状ありません (例えば [Mozilla の反応](https://github.com/mozilla/standards-positions/issues/25))．[Chrome による初期段階の調査では特に効果が見られなかったという報告もあります](https://github.com/whatwg/html/issues/3670)．しかしながら，もし設定しようとする場合には Resource Hints や Preload の場合と同じく DevTools の resource waterfall を見ながら調整した方がよいでしょう．

[103 Early Hints](https://tools.ietf.org/html/rfc8297) は HTTP の Status Code として新しく提案されているもので，[HTTP/2 の Server Push が使えない HTTP/1.1 において，body をサーバーサイドで生成し終わるより前にクライアントに対して事前に読み込みを開始してほしいサブリソースを返すための status です](https://blog.jxck.io/entries/2016-12-16/103-early-hints.html)．現在のところ残念ながらサポートしているブラウザはありません ([Chrome](https://bugs.chromium.org/p/chromium/issues/detail?id=671310), [Firefox](https://bugzilla.mozilla.org/show_bug.cgi?id=1407355))．

### Web Fonts

あみぶろでは以下の `@import` 文によって Google Fonts 経由で Web Fonts を使用しています．

```css
@import 'https://fonts.googleapis.com/css?family=Baloo+Thambi+2:400,500,600,700,800&display=swap';
@import 'https://fonts.googleapis.com/css?family=M+PLUS+Rounded+1c:400,500,600,700,800&display=swap';
```

ここには2つの問題があります．

まず一つ目は不要な weight のフォントも読み込んでいるという点です．アプリケーションをよく精査すると，実はこの Web Fonts は `font-weight: bold;` でしか使われていないことがわかります． [`bold` は `700` に等しい](https://developer.mozilla.org/en-US/docs/Web/CSS/font-weight#Values)ので， `700` だけ読み込めば充分です．

また，この指定はアプリケーションで使われていない文字のグリフも読み込んでしまうという点でも非効率です．[Google Fonts では `&text=` を指定することで特定の文字だけを読み込むようにできる機能](https://developers.google.com/fonts/docs/getting_started#optimizing_your_font_requests)があるので，それを使えば最適化できます．

```diff
-  @import 'https://fonts.googleapis.com/css?family=Baloo+Thambi+2:400,500,600,700,800&display=swap';
-  @import 'https://fonts.googleapis.com/css?family=M+PLUS+Rounded+1c:400,500,600,700,800&display=swap';
+  @import 'https://fonts.googleapis.com/css?family=Baloo+Thambi+2:700&display=swap&text=Amida%20Blog:';
+  @import 'https://fonts.googleapis.com/css?family=M+PLUS+Rounded+1c:700&display=swap&text=あみぶろアミブロ阿弥';
```

これらの設定は最終的に読み込まれるフォントファイルだけでなく，フォントを読み込むために Google Fonts から配信される CSS の量も削減することができます．

### 不必要な CSS の削除

CSS コード量の削減は，コードのダウンロード・パース・実行の全てにかかる時間を短くすることができるため非常に重要です．あみぶろには二つの方法で不要な CSS が紛れ込んでいました．

一つ目は使われていない大量の utility class です． [DevTools の Coverage 機能](https://developers.google.com/web/tools/chrome-devtools/coverage)を使用したり，バンドル後の CSS ファイルに書かれているクラス名を検索したりするとわかるのですが，実は utils.css にて import されていた

```css
@import 'suitcss-utils';
@import '@zendeskgarden/css-utilities';
@import '@zendeskgarden/css-buttons';
@import '@zendeskgarden/css-forms';
```

は全て未使用のものでした．そのため，これはファイルごと削除できます．

```diff
  @import './foundation/styles/vars.css';
  @import './foundation/styles/global.css';
  @import './foundation/styles/web_fonts.css';
- @import './foundation/styles/utils.css';
  @import './foundation/components/foundation_components.css';
  @import './domains/domains.css';
  @import './pages/pages.css';
```

また，個別のコンポーネントにも以下のような水増しされた不要な CSS が数多く書かれていました:

```css
/* EntryView.css */

.entry-EntryView__figcaption {
  font-size: var(--font-size-s);
  margin-top: calc(var(--space) * 2);
  text-align: center;
}

/* こちらは使われていない */
.entry-EntryView__caption {
  font-size: var(--font-size-s);
  margin-top: calc(var(--space) * 2);
  text-align: center;
}
```

個々のファイルに書かれているセレクターのうち未使用のものを見つけ出す方法はいくつかあります．いくつか例を挙げると

- 手動: [DevTools の Coverage 機能](https://developers.google.com/web/tools/chrome-devtools/coverage)
- 静的な HTML/CSS の場合: [UnCSS や DropCSS などのツール](https://github.com/nodaguti/stylelint-no-unused-selectors#existing-tools)
- CSS-in-JS の場合: minifier や tree shaking により自動的に未使用 CSS を削除できることが多い

などです．

今回のようなコンポーネントごとに JSX と CSS があるような場合には，拙作の [stylelint-no-unused-selectors](https://github.com/nodaguti/stylelint-no-unused-selectors) が使えます．これは [stylelint](https://github.com/stylelint/stylelint) のプラグインとして動作し，未使用の CSS を警告してくれます．

### Chunk Splitting (フロントエンド編)

Webpack の設定による自動的な Code Splitting に加え，コード上で開発者が明示的に chunk を分割するよう指定することもできます．それが [Dynamic Imports を使ったコードの分割](https://webpack.js.org/guides/code-splitting/#dynamic-imports)です．

SPA では[ページの route 単位で分割する](https://reactjs.org/docs/code-splitting.html#route-based-code-splitting)ことがよく行われます． https://example.com/a にアクセスした際に https://example.com/b に必要な JS まで取得するのを止めるイメージです．

Dynamic Imports は Promise を返すため，react-router を使っているあみぶろの場合には React 上でどうにかして Promise をハンドリングする必要があります．よく使われるのは [loadable-components](https://github.com/gregberge/loadable-components) というライブラリです．最近 React に入った [`React.lazy` と `React.Suspence` を使う方法](https://reactjs.org/docs/code-splitting.html#reactlazy) もありますが，これらは記事執筆時点ではまだ experimental であるため，プロダクション環境で用いるのは避けるのが賢明です．

ちなみにパフォーマンス改善からは外れますが，loadable-components や `React.Suspence` を使う場合には `fallback` として読み込みしている間に表示する内容を指定する必要があり，ページ遷移時に一瞬白い画面が出てしまう可能性があります．UX の観点から読み込み中は遷移前の画面を表示するなど routing 挙動をより細かく制御したい場合には [universal-router](https://github.com/kriasoft/universal-router) のようなライブラリの使用を検討するとよいでしょう．

### 依存パッケージの最適化

外部パッケージは便利なものですが，盲目的にあれもこれもと使っているとバンドルサイズが肥大化してしまいます．サイズ，メンテナンス性などを含めて総合的に使用するパッケージを選定することが重要です．

既存のプロジェクトにどのようなパッケージが含まれているのかを知るには [webpack-bundle-analyzer](https://github.com/webpack-contrib/webpack-bundle-analyzer) や [`npm ls`](https://docs.npmjs.com/cli/ls) が有用です．前者は各バンドルにどのパッケージ・ファイルが含まれているのかをタイル形式でグラフィカルに表示してくれます．サイズの大きいファイルほどタイルのサイズが大きくなるため，削減の効果が高いファイルが何なのかを判断できます．後者はパッケージの依存関係を判断するのに使えます．webpack-bundle-analyzer ではしばしば package.json に直接記載されていないパッケージを目にすることがあります．そうしたパッケージがなぜ含まれているのかを `npm ls` を使うことで効率よく調べられます．

一方で新しいパッケージを追加しようとしている時やサイズの大きいパッケージの代替物を探している時には [Bundlephobia](https://bundlephobia.com) が便利です．パッケージ名を入力するとそのパッケージの minifed および minified & gzipped のサイズを表示してくれます．

「サイズだけ表示されてもそれが果たして大きいのか適切なのか分からない」という場合には，Google の提唱する [JS のコードサイズは 170KB に納めるべき](https://web.dev/performance-budgets-101/#establish-a-baseline)という指針が目安になるでしょう．

あみぶろでは意図的にサイズが大きかったり本来不要であったりするパッケージを含んでいます．あみぶろで使われているパッケージのうち，削除・置き換えが可能なものの例を以下に挙げます．サイズは執筆時点での最新版の minified & gzipped の値を表します．

#### Polyfills

core-js のフルバージョンと regenerator-runtime が入っており，それぞれ [45.5 KB](https://bundlephobia.com/result?p=core-js@3.6.5) と [2.3 KB](https://bundlephobia.com/result?p=regenerator-runtime@0.13.5) を占めます．

モダンなブラウザでは大半の polyfill は不要なので，一律で全てを読み込むようにするのはかなり非効率です．

今回のようにターゲットブラウザがいわゆるモダンブラウザだけに限定されている場合には， @babel/preset-env の [useBuiltIns](https://babeljs.io/docs/en/babel-preset-env#usebuiltins) と [corejs](https://babeljs.io/docs/en/babel-preset-env#corejs) オプションで必要なものだけをバンドルするように設定するのが簡単でしょう．

一方 IE や古い iOS Safari などを含む場合には，ブラウザごとに自動的に必要な polyfill だけを配信してくれる https://polyfill.io が便利です．ただし [polyfill.io は SLA を提供していない](https://polyfill.io/v3/terms/#polyfillio-are-provided-as-is-and-without-any-sla)ため，アプリケーションの起動に必須な polyfill が配信されなくなる可能性があることでサイト全体の SLA の定義や SLO の達成が困難になることも考えられます．また，単純に third-party への通信が発生することによるオーバーヘッドを厭忌することもあるでしょう．そうした場合には，polyfill.io が裏で使っている [polyfill-library](https://github.com/Financial-Times/polyfill-library) を使うことで比較的簡単にバックエンド (BFF) にて自前で同様の仕組みを構築できます．

#### jQuery

[30.4KB](https://bundlephobia.com/result?p=jquery@3.5.0) を占めます．React DOM のマウントポイントを取得する部分と，SNS シェアボタンのスクリプトをページに inject する部分であえて jQuery を使用していました．

```js
const root = $('#root').get()[0];
```

```js
const script$ = $(
  `<script crossorigin="anonymous" src=${FACEBOOK_SDK}></script>`,
).appendTo('body');

return () => {
  script$.remove();
};
```

これらはもちろん通常の DOM 操作に置き換えることが可能です．

#### ImmutableJS

[17.2KB](https://bundlephobia.com/result?p=immutable@4.0.0-rc.12) を占めます．あみぶろでは API から取ってきた JSON を単に Map や List でラップして store に保存し，コンポーネントで `toJS()` するだけというほとんど意味のない使い方をしています．

そのため，単純に [object や array を spread syntax などを使って immutable に更新するだけで充分](https://reactjs.org/docs/optimizing-performance.html#the-power-of-not-mutating-data)で，ImmutableJS は削除できます．

#### lodash

[24.3KB](https://bundlephobia.com/result?p=lodash@4.17.15) を占めます．

まず，lodash をそのまま使用するのはパフォーマンス観点からは悪手です．ESModules 形式で export されていないため，tree shaking が動作せず一つのメソッドを使用するだけで全ての関数がバンドルされてしまうからです．Tree shaking に対応した [lodash-es](https://www.npmjs.com/package/lodash-es) を使うようにするか，[babel-plugin-lodash](https://github.com/lodash/babel-plugin-lodash), [lodash-webpack-plugin](https://github.com/lodash/lodash-webpack-plugin), [babel-plugin-import](https://github.com/ant-design/babel-plugin-import), [babel-transform-imports](https://github.com/ant-design/babel-plugin-import) などを使って tree shaking ができる形に変換するのがよいでしょう．

しかし実はあみぶろで使っている lodash は `map`, `filter`, `chunk`, `take`, `shuffle` くらいしかないためそもそも自前で書いてもさほど大変ではなく，lodash を完全に消し去ることも可能です．

#### moment-timezone

[94.9KB](https://bundlephobia.com/result?p=moment-timezone@0.5.28) を占めます．

まず timezone のデータが巨大なことに気がつくと思います．これは [Huge file size when using webpack · Issue #356 · moment/moment-timezone](https://github.com/moment/moment-timezone/issues/356) に書かれた手法を使って JP 以外のデータを削除することでかなり削減可能です．

しかし，実はあみぶろのコードを調べると timezone の機能を使っている箇所は全くないことがわかります．そのため，素の moment ([20.4KB](https://bundlephobia.com/result?p=moment@2.25.0)) に置き換え可能です．

さらに突き詰めるとそもそも moment である必要もないので，[dayjs](https://github.com/iamkun/dayjs.git)([2.8KB](https://bundlephobia.com/result?p=dayjs@1.8.26))のような軽量ライブラリに置き換えることもできます（相対時刻表示を行う箇所があるので，全て自前に置き換えるのは少し難しいと思われます）．

#### bluebird & race-timeout

bundle analyzer の結果を見ると bluebird ([21.7KB](https://bundlephobia.com/result?p=bluebird@3.7.2)) も目につきます．これは Promise の polyfill と関連するユーティリティ関数を集めたようなライブラリですが，polyfill は別途設定している上 Chrome ではそもそも必要ありません．

このパッケージの削除はやや難しく，あみぶろのコードや package.json を探しても bluebird を直接触っている箇所は見つかりません．つまり，何らかのパッケージがさらに依存している先で使用していることが考えられます．

そのような場合に使えるのが前述した `npm ls` です．これを実行すると以下が得られます:

```
$ npm ls bluebird --depth=10
web-speed-hackathon-online@0.0.1 /path/to/web-speed-hackathon-online
└─┬ webpack@4.42.0
  └─┬ terser-webpack-plugin@1.4.3
    └─┬ cacache@12.0.3
      └── bluebird@3.7.2
```

webpack の依存から入っていることが分かりましたが，クライアントで使っているパッケージで直接依存しているものはないようです．そこで yarn.lock の中を `bluebird` で検索してみると

```
race-timeout@^1.0.0:
  version "1.0.0"
  resolved "https://registry.yarnpkg.com/race-timeout/-/race-timeout-1.0.0.tgz#2c20c246662b9748aec1d7b4af4b90406e8f857e"
  integrity sha1-LCDCRmYrl0iuwde0r0uQQG6PhX4=
  dependencies:
    native-or-bluebird "1"
```

という項目が見つかります．この [native-or-bluebird](https://github.com/normalize/native-or-bluebird) は依存ツリーの中に bluebird が存在するとそれを自動的に使うようにしてしまう厄介な存在です．

そこで race-timeout をどこで使っているのかを調べると，gateway.js にて timeout 処理を実現するために用いていることがわかります．

```js
const requestWithTimeout = timeout(axios.get(path), TIMEOUT);
```

timeout は [axios の設定でも実現できます](https://github.com/axios/axios#request-config)し， `Promise.race()` と `setTimeout` を組み合わせて自前で実装することも簡単です．

これで race-timeout ([651B](https://bundlephobia.com/result?p=race-timeout@1.0.0)) もろとも bluebird を消し去ることができました．

#### Axios

Axios はその利便性から広く使われているライブラリですが，[4.4KB](https://bundlephobia.com/result?p=axios@0.19.2) を消費します．アプリケーションによっては単純な native の `fetch()` で充分なことも多く，あみぶろでも `fetch()` に置き換えて Axios は完全に削除できそうです．

もし Axios を完全に捨て去ることが難しいという場合でも，同じインターフェースを提供している軽量な代替である [redaxios](https://github.com/developit/redaxios.git) ([884B](https://bundlephobia.com/result?p=redaxios@0.2.0)) への置き換えが可能か検討してみる価値はあります．

#### react-helmet

サイズは [5.9KB](https://bundlephobia.com/result?p=react-helmet@6.0.0) です．JSX を使って宣言的に `<head>` 内の各要素を書き換えることのできる便利なライブラリですが，あみぶろでは `<title>` を書き換える用途にしか使っていません．Hooks を使って `document.title` 経由で操作すれば充分でしょう．

```js
React.useEffect(() => {
  document.title = `${entry.title} - ${blog.nickname} - Amida Blog: あみぶろ`;
}, [entry, blog]);
```

#### React & React DOM

あみぶろの根幹をなしている React ですが，React で [2.6KB](https://bundlephobia.com/result?p=react@16.13.1)，React DOM で [35.9KB](https://bundlephobia.com/result?p=react-dom@16.13.1) と軽量とは言い難い大きさをしています．

軽量な代替としては [Preact](https://preactjs.com/) ([3.8KB](https://bundlephobia.com/result?p=preact@10.4.1)) が有名です．軽量版 React を目指したプロジェクトは数多くありましたが，Preact は今でも活発にメンテナンスが続けられ，React の最新 API に追従しています．

React との差異は [Differences to React | Preact](https://preactjs.com/guide/v10/differences-to-react) にまとめられています．あみぶろのユースケースであれば充分に置き換え可能です．

### 処理の並列化

あみぶろの各ページを表示するためにデータを取得する部分がありますが，それは全てシーケンシャルな挙動になっています．例えばブログのエントリーを表示する Entry.jsx は以下のとおりです．

```js
await fetchBlog({ dispatch, blogId });
await fetchEntry({ dispatch, blogId, entryId });
await fetchCommentList({ dispatch, blogId, entryId });
```

これらのデータには特に依存関係がないため， `Promise.all()` を使って並列に取得することが可能です．

```js
await Promise.all([
  fetchBlog({ dispatch, blogId }),
  fetchEntry({ dispatch, blogId, entryId }),
  fetchCommentList({ dispatch, blogId, entryId }),
]);
```

### 処理のメモ化

[jQuery の時代から言われていること](https://github.com/AllThingsSmitty/jquery-tips-everyone-should-know#cache-jquery-selectors)ではありますが，処理のメモ化 (memoise, 処理の結果を保存しておいて再利用すること) はパフォーマンス改善において重要です．

あみぶろでは例えば，時刻表示の部分が挙げられます:

```jsx
<time
  dateTime={moment(comment.posted_at).toISOString(true)}
  title={moment(comment.posted_at).toISOString(true)}
>
  {moment(comment.posted_at).fromNow()}
</time>
```

`moment(comment.posted_at)` という部分を変数に入れておけば使い回すことができますし，そもそも `dateTime` と `title` 属性で同じ値を二回計算しています．

なお，本筋からは外れますが `dateTime` 自体を削除することはこの例ではできません． [`<time>` の `dateTime` 属性を省略できるのは子要素が特定の形式で書かれているときに限られ](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/time#Usage_notes)， `8 days ago` のような表記の場合には `dateTime` が必須となります．同様に `<time>10:23</time>` のようなフォーマットで動画の長さ (duration) をマークアップしている例も巷で散見されますが，duration は[仕様で定義されている `PT10M23S` か `10m 23s` というフォーマットで書かれる必要があり](https://html.spec.whatwg.org/multipage/common-microsyntaxes.html#valid-duration-string)， `10:23` では時刻と解釈されてしまいます．基本的には `<time>` には `dateTime` を指定するものだと認識しておいた方がよさそうです．

React に特有のメモ化テクニックとしては [`React.useMemo`](https://reactjs.org/docs/hooks-reference.html#usememo) が挙げられます．これは[第二引数に指定した `deps` が変更された時のみ指定した関数を実行する](https://reactjs.org/docs/hooks-faq.html#how-to-memoize-calculations)というメモ化のための Hooks です．あみぶろではそこまで処理に多大な時間のかかる処理をしていないため効果は限られますが，原理的には上の `moment` の例でも `moment(comment.posted_at)` を毎回実行するコストより `comment.posted_at` の文字列比較をするコストの方が低いため， `useMemo` による恩恵を受けられるはずです．

### 処理の遅延実行

全てのデータを取得し終わるまで何も表示せず白い画面が続いてしまうと，ユーザーの体感的な表示速度は低下してしまいます．そうした「[ユーザー体験に基づいた表示速度 (Perceived load speed)](https://web.dev/user-centric-performance-metrics/#types-of-metrics)」を計測しようとするメトリクスである [First Meaningful Paint](https://web.dev/first-meaningful-paint/) や [Largest Contentful Paint](https://web.dev/lcp/) もその状態では向上が見込めないでしょう．

あみぶろでは以下のコードに示す `hasFetchFinished` という state の存在により，データが取得されるまでヘッダーを除いて画面は白いままになってしまいます．

```jsx
const [hasFetchFinished, setHasFetchFinished] = useState(false);

useEffect(() => {
  setHasFetchFinished(false);

  (async () => {
    try {
      await fetchBlog({ dispatch, blogId });
      await fetchEntry({ dispatch, blogId, entryId });
      await fetchCommentList({ dispatch, blogId, entryId });
    } catch {
      await renderNotFound({ dispatch });
    }

    setHasFetchFinished(true);
  })();
}, [dispatch, blogId, entryId]);

if (!hasFetchFinished) {
  return (
    <Helmet>
      <title>Amida Blog: あみぶろ</title>
    </Helmet>
  );
}
```

こうした挙動を緩和する一つの手段は，重要ではない要素を遅延取得・遅延表示することです．大半のスクリーンサイズで First View に入らないと考えられるものは [Intersection Observer API](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API) を利用して要素が実際に画面内に入ろうとしたときに取得するようにできます．仮に First View に入っていたとしても，例えば YouTube が動画プレイヤーを最優先で表示してその他の要素は遅延させているように，ユーザーにとって重要度の低い要素は遅延させることを検討できます．あみぶろであればコメント欄や SNS シェアボタンなどは遅延させてもさほど大きな体験上の劣化を招かないでしょう（レギュレーションでは遅延読み込みを許容するため `ページをスクロールしたときに得られる情報に差異がない` という表現をしていました）．エントランスのブログ一覧やブログトップの記事一覧など縦に長くなりがちなページでは，[Virtual Scroller](https://wicg.github.io/virtual-scroller/) という類似した考え方も参考になります．

遅延させない場合であっても， `hasFetchFinished` のような仕組みでページを全て隠すのではなく，取得できたデータから随時表示すればユーザーにとっての体感速度は上がります．その際，データが読み込み中の間は [Content Placeholder](https://medium.com/@praveencnaik/content-placeholder-the-new-design-trend-for-audience-involvement-e2ab533d7304) と呼ばれる代わりの要素を表示しておくと親切です．Placeholder により「ここに表示されるデータは読み込み中で，取得後はこういう UI が出る予定です」ということを予告しておくと，いわゆる「[ガタン問題](https://developers.cyberagent.co.jp/blog/archives/636/)」を防ぐことにもつながり，ユーザーを不安にさせたり驚かせたりすることがなくなります．ちなみにパフォーマンスからは逸れますが，最近では要素の位置が急に変化しないことを測るメトリクスとして [Cumulative Layout Shift](https://web.dev/cls/) が Google から提案されるなど，「ガタン問題」は UX の観点からも重要視されています．

その他，[App Shell](https://developers.google.com/web/fundamentals/architecture/app-shell) というアーキテクチャも参考になるでしょう．

### ロジックの簡略化

簡潔なロジックで要件を実装できればコード量の削減につながり，パフォーマンスとともにリーダビリティも向上します．過剰なコードゴルフはリーダビリティを損なう上に minify や gzip 化によって差がほとんどなくなることも多いのであまり褒められたものではありませんが，通常のコーディングの範囲でより簡単な実装方法があるならば採用しない理由はありません．

あみぶろではエントランス画面にあるブログ一覧をグリッド状で表示する部分に改善の余地があります．このリストは `_.chunk()` と flexbox を使って以下のように実装されています．

```jsx
export function BlogCardList({ list, columnCount }) {
  const rows = _.chunk(list, columnCount);

  return (
    <div className="blog-list-BlogCardList">
      {_.map(rows, (rowItems, i) => (
        <div key={i} className="blog-list-BlogCardList__row">
          {_.map(rowItems, (item, j) => (
            <div
              key={j}
              className="blog-list-BlogCardList__column"
              style={{ width: `calc(100% / ${columnCount})` }}
            >
              <BlogCard blog={item} />
            </div>
          ))}
        </div>
      ))}
    </div>
  );
}
```

しかし，これは CSS Grid を使えば JSX/CSS どちらのコードもずっと削減できます．

```jsx
export function BlogCardList({ list }) {
  return (
    <div className="blog-list-BlogCardList">
      {
        list.map((item, i) => (
          <BlogCard key={i} blog={item} />
        ))
      }
    </div>
  );
}
```

```css
.blog-list-BlogCardList {
  display: grid;
  grid-gap: calc(var(--space) * 2);
  grid-template-columns: repeat(4, 1fr);
}
```

(本筋とは関係ないですが， `columnCount` も常に `4` なので消すことができます．もしカスタマイズ性を残しておきたい場合には [`style` 属性で Custom Properties を指定し，CSS 側で参照するテクニック](https://twitter.com/devongovett/status/1244679626162450432)が使えます．)

### 画像の最適化

画像はしばしば KB 単位でファイルサイズが増減するため，コードの最適化よりも影響が大きいことがあります．

#### Lazy Loading

First View の外にある画像の読み込みを遅延させることにより，そもそもページ読み込み時の画像の数を減らす改善です．

最も手っ取り早い方法としては `<img>` 要素の `loading` 属性が挙げられます． `loading="lazy"` を指定するだけで Lazy Loading が実現でき，[ブラウザのサポートも広がってきています](https://caniuse.com/#feat=loading-lazy-attr)．しかし，lazyload のストラテジ（どのタイミングで読み込むか）は仕様に書かれていないため，ブラウザの実装依存となっています．実際，[Chrome は回線状況などによって変化するものの viewport からかなり離れたところにある画像も読み込みの対象となります](https://source.chromium.org/chromium/chromium/src/+/master:third_party/blink/renderer/core/frame/settings.json5;drc=e8f3cf0bbe085fee0d1b468e84395aad3ebb2cad;l=971-1003?originalUrl=https:%2F%2Fcs.chromium.org%2Fchromium%2Fsrc%2Fthird_party%2Fblink%2Frenderer%2Fcore%2Fframe%2Fsettings.json5)が，[Firefox は viewport 内に入ってから読み込む実装となっています](https://hg.mozilla.org/mozilla-central/file/5006a4d63a02786249c639730722b5e46ddfa6b0/dom/base/DOMIntersectionObserver.cpp#l139) (https://mathiasbynens.be/demo/img-loading-lazy で挙動を確認できます)．本来こうした挙動はブラウザに任せることでブラウザベンダが随時更新する最適なものを享受するのが望ましくはあるのですが，今回の競技に限っていうと Lighthouse が計測に Chromium を使っていること，縦幅が短いページが多いことなどからより繊細な lazyload の制御を行った方がよい結果が得られます．

そのように lazyload のストラテジの制御を開発者側で行いたい場合には前述の [Intersection Observer API](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API) が便利です． `scroll` イベントの監視を行うような昔ながらのやり方に対してハイパフォーマンスに動作します．

ところで画像の lazyload は広く知られた技術であるためそれを簡便に実現する React コンポーネントライブラリも[多く](https://github.com/twobin/react-lazyload) [存在](https://github.com/loktar00/react-lazy-load) [します](https://github.com/tjoskar/react-lazyload-img)が，中には [react-lazy-load-component](https://github.com/Aljullu/react-lazy-load-image-component) のように[独自の CSS を自動的に追加してしまう](https://github.com/Aljullu/react-lazy-load-image-component/blob/ae5d9ab8bac5fbbcea42856db3b2811d6e8dba35/src/components/LazyLoadImage.jsx#L105-L116)コンポーネントもあるのでサイトの既存の CSS とコンフリクトを起こさないか注意が必要です．あみぶろでは画像のほとんどが `ProportionalImage` というアスペクト比を維持した状態で指定サイズに納めて表示するコンポーネント経由で表示されていましたが，そうした CSS と干渉を起こしてしまう可能性もあります．


#### 適切なファイルフォーマットの選択

ファイルフォーマットを適切に選択することで，同じ画質でもファイルサイズを削減することができます．例えば [WebP は JPEG/PNG の同じ画質の画像と比べて 25-35% もファイルサイズが小さい](https://web.dev/serve-images-webp/)と言われています．また，[アニメーション GIF は MPEG や WebM に変換することで 1/10 程度までサイズを減らすことができます](https://web.dev/replace-gifs-with-videos/)．

あみぶろではエントランスの Hero 画像に最適化されていない PNG 画像が，404 ページにはアニメーション GIF が存在したので，それらを WebP や WebM に変換することで改善可能でした．

[WebP への変換は Imagemin](https://web.dev/use-imagemin-to-compress-images/)，[WebM への変換は ffmpeg](https://web.dev/replace-gifs-with-videos/) などを使って実行できます．

#### ファイルサイズ・画質・解像度の最適化

[ファイルサイズ，画質](https://web.dev/use-imagemin-to-compress-images/)，[解像度](https://web.dev/serve-images-with-correct-dimensions/)もそれぞれ最適化が可能です．

JPEG や PNG など既存の画像フォーマットであっても，エンコーダーの改良や不要な領域の削除などでファイルサイズを削減できることがあります．まずは [Imagemin を実行してみる](https://web.dev/use-imagemin-to-compress-images)のがよいでしょう．

画質や解像度についても，実際に表示される画像の大きさによって最適なものを選択することで大幅なファイルサイズ削減につなげられます．あみぶろではブログの Hero 画像，記事中の画像，コメント欄に表示されるユーザーのアバターなどがことごとく数千px x 数千 pxの巨大な画像になっており，1MB を超える画像も少なくありませんでした．目で見て違いがはっきり分かるほど画質や解像度を落としてしまってはもちろんいけませんが，適切な範囲で調整することで軽量化が図れます．

レポジトリ内に含まれる画像はコンパイル時に Imagemin を実行することで最適化できますが，API から返却される画像の最適化はどうすればよいでしょうか．API の結果は時間とともに変わる可能性があるため，事前に最適化処理を走らせることは困難です．

そのような場合には[画像用の CDN を利用すると動的な変換が可能になります](https://web.dev/image-cdns/)．[Thumbor](https://github.com/thumbor/thumbor) という OSS の画像 CDN 実装を用いて自前で CDN サーバを構築することもできますし，[imgix](https://www.imgix.com/) や [Cloudiary](https://cloudinary.com/) のような SaaS を使うこともできます（ちなみに CyberAgent では [Hayabusa](http://hayabusa.io/) という内製の CDN が使われることが多いです）．

### 余談: ランタイムのパフォーマンス向上

今回の競技では残念ながらスコアに反映されないものの，実際にユーザーがサイト内を回遊する時の体験をパフォーマンス観点から向上させたい場合に行うとよい施策を紹介します．

#### Service Worker

幅広い用途に用いることのできる [Service Worker](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API) はクライアントサイドのキャッシュ機構も構築できます．Service Worker スクリプトは初訪時にブラウザへ登録されて再訪時から動作を行うため Lighthouse の計測には反映されませんが，静的なファイルをキャッシュすることも動的な通信 (i.e., `fetch()` の結果) をキャッシュすることもできます (その究極の形がオフライン対応です)．

素の Service Worker はやや扱いにくいのですが，[workbox](https://developers.google.com/web/tools/workbox) というライブラリを使うとよくあるユースケースを簡単に実現できるようになります．

#### React の Reconciliation 抑制

React の VirtualDOM が更新されると内部では [Reconciliation](https://reactjs.org/docs/reconciliation.html) という処理が走って前回との diff を計算し，変更があれば実際の DOM に反映させます．実 DOM の操作に比べると軽い処理ではあるものの，ブラウザのメインスレッドで実行されることから UI-blocking な処理であり，高頻度に発生するとアプリケーションの操作性 (responsiveness) へ無視できない影響が発生してしまいます．

[React DevTools の Profiler](https://reactjs.org/blog/2018/09/10/introducing-the-react-profiler.html) で `Highlight updates when components render.` という設定を有効にすると reconciliation が発生したコンポーネントをハイライトしてくれるため調査に役立ちます．あみぶろでも，例えばエントランスページでは Hero 画像の上にある「あみぶろ・アミブロ・阿弥ブロ」のアニメーションが動くたびに下にあるブログ一覧の一つ一つのカードが全て更新されているということがわかります．

このように React のデフォルトのコンポーネントの挙動では，どこか一箇所で re-render が発生するとその子孫コンポーネントはたとえ props/state が全く変わっていなかったとしても全て reconciliation が走ってしまいます．この reconciliation を抑制するための仕組みが [`shouldComponentUpdate`](https://reactjs.org/docs/react-component.html#shouldcomponentupdate)，[`React.PureComponent`](https://reactjs.org/docs/react-api.html#reactpurecomponent)，[`React.memo`](https://reactjs.org/docs/react-api.html#reactmemo) です．

これらは props や state が変更されたかどうかを判断し，変更されていないときには reconciliation を発生させないように制御できます．実装の際には意図せずして props/state の参照が更新されないよう注意が必要です．例えば `() => {}` でコールバック関数を作成したり object や array を `render()` 内で作成したりしていると，毎回新しい参照が作られることになって「変更があった」と判断され，reconciliation の抑制が行われなくなってしまいます．[`React.useMemo`](https://reactjs.org/docs/hooks-reference.html#usememo)，[`React.useCallback`](https://reactjs.org/docs/hooks-reference.html#usecallback)，[クラスメソッドを `constructor` で `bind()` するイディオム](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-no-bind.md)などを用いて適切に参照を維持しなくてはいけません．

また， `shouldComponentUpdate` などの設定により re-render ごとに毎回比較処理が走ることになるため，高頻度に props/state が更新される場合や比較処理のコストが大きい場合には却ってパフォーマンスが悪化する可能性もあります．導入の際には Profiler を見ながらの慎重な調整が不可欠です．より詳細な情報は

- [Optimizing Performance > Avoid Reconciliation – React](https://reactjs.org/docs/optimizing-performance.html#avoid-reconciliation)
- [Use React.memo() wisely](https://dmitripavlutin.com/use-react-memo-wisely/)
- [React製のSPAのパフォーマンスチューニング実例 | リクルートテクノロジーズ　メンバーズブログ](https://recruit-tech.co.jp/blog/2018/09/19/react_spa_performance_tuning/)

などを参照ください．

## バックエンド

あみぶろでは `lib` ディレクトリの中に実装されていた Backend for Frontend (BFF) 層の実装にも改善点がありました．

ちなみにバックエンドで行われた処理の時間計測はしばしばフロントエンドと切り離されてしまうことも多いですが，[Server Timing API](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceServerTiming) を実装することで DevTools にてサーバーサイドの情報も同時にみることができるようになります．[Fastly のような CDN でも実装するところが出てきています](https://www.fastly.com/blog/supercharging-server-timing-http-trailers)．

### babel-node を使用しない

BFF は静的なトランスパイルを行わず，実行時に動的に変換して動作する [babel-node](https://babeljs.io/docs/en/next/babel-node.html) を使って動いていました．

```js
"serve": "nodemon --exec babel-node lib/server.js"
```

```yaml
web: babel-node lib/server.js
```

[公式ドキュメント](https://babeljs.io/docs/en/next/babel-node.html)に

> You should not be using babel-node in production. It is unnecessarily heavy, with high memory usage due to the cache being stored in memory.

とあるとおりこれは避けるべき操作です． `build:server` を NPM scripts に追加するなどして事前にサーバーサイドもトランスパイルしておき，実行は通常の Node を用いるのがよいでしょう．

### 不要な処理の削除

実は BFF にはクライアントで使われない `id` というフィールドを計算する処理が存在しており，これを削除することで応答速度の向上が見込めました．

```js
function createId(n) {
  const c = [];
  const len = n * 1000;
  for (let i = 0; i < len; i++) {
    c.push[i];
  }
  const result = c.sort((a, b) => a - b).join(',');
  return result;
}

const id = createId(Math.floor(Math.random() * this.data.length));
```

コードのとおりこの計算処理に必要な時間は一定ではなかったため，謎のゆらぎに苦しめられた方もいたかもしれません．

### Compression

あみぶろの BFF はリソースを何も圧縮せずに配信していました．Express であれば [compression](https://github.com/expressjs/compression) という middleware で簡単に gzip/deflate 圧縮を追加できます．

また，モダンなブラウザでは [Brotli](https://github.com/google/brotli) というより効率のよい圧縮形式を[サポートしています](https://caniuse.com/#feat=brotli)．Brotli は圧縮にやや時間がかかるものの，[Akamai の調査では gzip と比べてサイズの点で 15-25% 圧縮効率がよいと報告されています](https://blogs.akamai.com/2016/02/understanding-brotlis-potential.html)．こちらは compression の fork である [shrink-ray](https://github.com/aickin/shrink-ray) という middleware で実現できます．

一方でこうした middleware はアクセスのたびに動的に圧縮を行うのでやや非効率な点も否めません．さらにパフォーマンスを向上させるには事前に静的に圧縮しておくのがよいでしょう．[compression-webpack-plugin](https://www.npmjs.com/package/compression-webpack-plugin) や [brotli-webpack-plugin](https://www.npmjs.com/package/brotli-webpack-plugin) を使うことでコンパイル時に圧縮されたファイルを生成することができます．

なお，Brotli と gzip はアルゴリズムが異なることからファイルサイズ以外にも違いが存在し，単純に Brotli に置き換えれば必ず速くなるというわけではありません．そうした詳細については [Real-World Effectiveness of Brotli – CSS Wizardry – Web Performance Optimisation](https://csswizardry.com/2020/04/real-world-effectiveness-of-brotli/) が詳しいです．

### 静的ファイルの配信を最適化

[静的ファイルを配信する場合には Express よりも Nginx などのリバースプロキシを使った方がパフォーマンスがよくなります](https://expressjs.com/en/advanced/best-practice-performance.html#use-a-reverse-proxy)．Express は routing や動的に内容が変化しうる HTML の配信には便利ですが，JS, CSS, 画像といった静的ファイルはリバースプロキシへ移動するとよいです．

もし Nginx の導入が大変という場合でも，[Fastify](https://github.com/fastify/fastify) のようなより速いフレームワークに変更することで速度の向上が見込めます．

なお，次項で紹介する CDN を間に挟む場合には Express による影響が抑えられる可能性があります．

### キャッシュの設定

開発者が設定できるキャッシュには3段階あります: サーバーサイドキャッシュ，エッジキャッシュ，クライアントサイドキャッシュです．キャッシュは負荷対策の側面とパフォーマンス改善の側面がありますが，ここではパフォーマンスに注目します．

サーバーサイドキャッシュは [Redis](https://redis.io/) や [lru-cache](https://www.npmjs.com/package/lru-cache) などの in-memory なキャッシュです．あみぶろでも `API が返却した内容とページで表示される内容に差異がない` というレギュレーションに抵触しないよう注意が必要ではあるものの，API のリクエスト結果などをキャッシュすることでその分の通信時間を削減できます．

エッジキャッシュは [Fastly](https://www.fastly.com/)，[CloudCDN](https://cloud.google.com/cdn)，[CloudFront](https://aws.amazon.com/cloudfront/) などの CDN (Contents Delivery Network) サーバーにおけるキャッシュです．サーバーサイドで用意しているマシンのスペックに依存せず高速に動作すること，ユーザーの地理的位置に応じて最も近いサーバー（エッジノードと呼ばれます）から配信することなどからパフォーマンスの向上が見込めます．

クライアントサイドキャッシュは前述の [Service Worker](#service-worker) のほか，静的ファイルについては昔から存在する [Cache-Control](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cache-Control) ヘッダーを通じても制御することができます．

なお，どのキャッシュにも言えることですがいわゆる「コールドスタート」問題には注意する必要があります．初回動作時にはキャッシュが存在しないため，速度向上には寄与しません．キャッシュの設定をしたら，計測の前に可能な限りキャッシュをためておく必要があります．同じ理由で，本競技では「再来訪」が発生しないことからクライアントサイドキャッシュは残念ながら効果のない施策となります．

### サーバーロケーション・サーバースペックの選定

競技の際デフォルトで提供していたサーバー (Heroku Review Apps) は US のものでした．この場合，地理的に遠い場所（例えば日本）からアクセスするとその分通信に時間がかかることになり，応答時間 (より厳密には，[Time to First Byte (TTFB)](https://web.dev/time-to-first-byte/) = リクエストを開始してから始めの 1byte がクライアントへ到着するまでの時間) が遅くなります．

もしアクセスの大半が特定の場所から行われるのであれば，サーバーをその近くに配置することで TTFB を改善できます．何らかの要因でサーバーのリロケーションが難しい場合や，世界中からアクセスがある場合などにはキャッシュの項でも説明した CDN の利用を検討するとよいでしょう．

また，TTFB はサーバー内の処理にかかる時間にも影響を受けるため，単純にサーバーのスペックを上げることでも改善されることがあります．

### HTTP/2 による配信

あみぶろの BFF は HTTP/1.1 を使っています．BFF から配信しているリソースの数が多くないためさほど効果が得られない可能性もありますが，HTTP/2 へ移行することは一般にパフォーマンスを向上させます．

歴史を含めた包括的な資料は [Introduction to HTTP/2  |  Web Fundamentals  |  Google Developers](https://developers.google.com/web/fundamentals/performance/http2) が参考になります．Express へ導入する場合には [node-spdy](https://github.com/spdy-http2/node-spdy) を使用します．

### Server-Side Rendering (SSR)

あみぶろは Cliend-Side Rendering (CSR) をする Single Page Application (SPA) として実装されていますが，CSR は実装によっては First Paint や Time to Interactive が遅くなることがあります．

SSR はこのうち First Paint を向上させます．あみぶろはページ内にユーザー認証情報を含まないため，一般的な Web アプリケーションと比べると比較的容易に SSR が実現できるはずです．生成した HTML をサーバーサイドやエッジノードでキャッシュすることでさらに高速な応答が可能になります．

CSR と SSR 以外の手法も含めると，レンダリングをどこで実行するのかによって Web サイトは大まかに 5 種類に分けられます．[Rendering on the Web  |  Google Developers](https://developers.google.com/web/updates/2019/02/rendering-on-the-web) にて各手法の利点と欠点が網羅的に比較されており，特に最後の表は大変参考になります．

実際に SSR を実装する場合には以下のリソースが参考になります:

- [ReactDOMServer – React](https://reactjs.org/docs/react-dom-server.html)
- [Server Rendering | Redux](https://redux.js.org/recipes/server-rendering)
- [react-router/server-rendering.md at master · ReactTraining/react-router](https://github.com/ReactTraining/react-router/blob/master/packages/react-router-dom/docs/guides/server-rendering.md)

## 余談: サポートブラウザを広げる必要がある場合には

競技では Chrome の最新版で動作することのみがレギュレーションであったため，パフォーマンス改善も思い切った対応ができる部分がありました．実際のサービスではサポート範囲をより広く取るため，最新技術に対応していないブラウザのことを考慮に入れる必要が出てくることもあります．この項ではこれまで解説してきた技術の中から，未対応ブラウザに配慮した実装を行う場合をいくつか紹介します．

### Differential Serving

トランスパイルや polyfill の使用は一般にバンドルサイズを増加させますが，必要なのは一部の未対応ブラウザだけで，モダンブラウザでは余計なサイズ増加になってしまっているというケースがあります．

そうしたケースに対して，対応しているブラウザに対しては変換しないスリムなコードを配信し，未対応ブラウザに対してのみ必要なトランスパイルや polyfill を施したコードを提供するという技術が考案されており differential serving と呼ばれます．[Polyfills](#polyfills) の項で紹介した polyfill.io もその一つです．

Differential Serving については筆者の個人ブログに実装方法などをまとめた記事があるため，そちらを参照いただけると嬉しいです:

- https://nodaguti.hatenablog.com/entry/2020/04/18/184251

### WebP と picture 要素

WebP は確かに画像サイズを小さくすることのできるフォーマットですが，執筆時点では [Safari と IE が対応していません](https://caniuse.com/#feat=webp)．そのため，未対応ブラウザに対しては JPEG や PNG へフォールバックする必要があります．

ブラウザが WebP に対応しているかどうかを調べる一つの方法として `Accept` ヘッダーをみて `image/webp` が存在しているかどうかを確かめるというものがありますが，[画像ではないリクエストに `image/webp` を含めるのは本来仕様違反であって](https://bugzilla.mozilla.org/show_bug.cgi?id=1544231#c24)，この挙動に依存するのは望ましくありません．

より確実な方法としては [`<picture>` 要素を使う方法](https://web.dev/serve-images-webp/#serve-webp-images)があります．これは，以下のように `<source>` を複数用意することで，ブラウザ自身が読み込み可能なフォーマットを判断して読み込むという挙動に基づくものです．

```html
<picture>
  <source type="image/webp" srcset="foo.webp">
  <source type="image/jpeg" srcset="foo.jpg">
  <img src="foo.jpg" alt="">
</picture>
```

### gzip と Brotli

同じようなフォーマット問題は Brotli にも存在します．[こちらは比較的幅広いブラウザでサポートされています](https://caniuse.com/#feat=brotli)が，古い iOS/Android や IE をサポート対象とする場合には対応が必要です．

Brotli サポートの判別方法は， `Accept-Encoding` に `br` という文字列が含まれるかどうかです．[実はこのヘッダーの値はブラウザーによってかなり異なる](https://www.fastly.com/blog/best-practices-using-vary-header#normalization)のですが，[RFC 7231 に書かれているとおり指定の順序は優先順を表すわけではない](https://tools.ietf.org/html/rfc7231#section-5.3.4)ので，自前で実装する場合には念頭に入れておきましょう．

## パフォーマンスボトルネックを探すには

ここまであみぶろの改善ポイントについて説明してきましたが，あくまで出題者視点からの説明に過ぎませんでした．参加者視点，すなわち実際に未知の Web サイトのパフォーマンスを改善しなければならなくなった場合には，どのようなアプローチがあるのでしょうか．この節では調査に役立つ様々なツールを紹介します．なお，各ツールの使い方についてはそれぞれのリンク先を参照してください．

まずページ全体のパフォーマンスを概観するにはやはり [Lighthouse](https://developers.google.com/web/tools/lighthouse) が便利です．[Chrome の DevTools](https://developers.google.com/web/tools/lighthouse#devtools) や [PageSpeed Insights](https://developers.google.com/speed/pagespeed/insights/)，[web.dev](https://web.dev/measure/) から手軽に実行でき，[Audits の Opportunities](https://web.dev/lighthouse-performance/) で改善のヒントも得ることができます．

リソースのサイズや読み込みの状況を調査したい場合には DevTools の Network Monitor が便利です ([Chrome](https://developers.google.com/web/tools/chrome-devtools/network), [Firefox](https://developer.mozilla.org/en-US/docs/Tools/Network_Monitor)，[Safari](https://support.apple.com/guide/safari-developer/network-tab-dev1f3525e58/11.0/mac/10.13))．Waterfall 形式で通信内容の詳細や読み込みのタイミングなどを調査することができます．Chrome の DevTools には Code Coverage を調査する機能が搭載されており，[未使用の JS/CSS がどれくらいあるのかを数値で示すとともに，行ごとに使用状況を色分けして表示してくれます](https://developers.google.com/web/tools/chrome-devtools/coverage)．

また，JS のバンドルがどのようなモジュールから構成されているのかを調べるには各 bundler のプラグイン ([webpack-bundle-analyzer](https://github.com/webpack-contrib/webpack-bundle-analyzer)，[parcel-plugin-bundle-visualiser](https://github.com/gregtillbrook/parcel-plugin-bundle-visualiser)，[rollup-plugin-visualizer](https://github.com/btd/rollup-plugin-visualizer) など) が使えるほか，[`npm ls`](https://docs.npmjs.com/cli/ls), [Bundlephobia](https://bundlephobia.com) などもバンドルサイズ削減に役立ちます．

ランタイムのパフォーマンス調査には DevTools の Performance Tool が使えます ([Chrome](https://developers.google.com/web/tools/chrome-devtools/evaluate-performance)，[Firefox](https://developer.mozilla.org/en-US/docs/Tools/Performance)，[Safari](https://support.apple.com/guide/safari-developer/performance-overview-devf7aaca927/mac))．また，代表的なフレームワークについては個別に特化した DevTools が提供されており，そこでより詳細な処理の様子を観察することもできます ([React DevTools](https://reactjs.org/blog/2018/09/10/introducing-the-react-profiler.html)，[Vue DevTools](https://github.com/vuejs/vue-devtools)，[Angular Augury](https://augury.rangle.io/) など)．


## さらに学びたい方へ

[First Contentful Paint などの各メトリクスの詳細](https://web.dev/user-centric-performance-metrics/)，[RAIL モデル](https://developers.google.com/web/fundamentals/performance/rail)，[Performance Budget](https://web.dev/performance-budgets-101/) など Web のパフォーマンス関連で書ききれなかったことはまだまだたくさんあります．また，本稿では主に「どれだけ早くページを表示できるか？」という時間挙動（応答速度）に絞って書いてきましたが，「パフォーマンス」という用語はメモリ使用量などのリソース使用率やスループットなどのキャパシティも含むより広い概念でもあります．もっと詳しく知りたい！と思った方は，以下のリソースにあたってみてください．

- オンラインリソース
  - W3C: [Performance and Tuning - Roadmap of Web Applications on Mobile](https://w3c.github.io/web-roadmaps/mobile/performance.html)
  - MDN: [Web Performance | MDN](https://developer.mozilla.org/en-US/docs/Web/Performance)
  - Google: [web.dev: Fast load times](https://web.dev/fast/)
  - Google: [Performance  |  Web Fundamentals  |  Google Developers](https://developers.google.com/web/fundamentals/performance/why-performance-matters)
- 書籍
  - [超速！ Webページ速度改善ガイド ─ 使いやすさは「速さ」から始まる](https://www.amazon.co.jp/dp/B07JJ344WK)
  - [The Art of Application Performance Testing: From Strategy to Tools](https://www.amazon.co.jp/dp/1491900547)

また，パフォーマンス界隈で有名な方のブログも参考になります．例えば:

- [Addy Osmani](https://addyosmani.com/)
- [Jason Miller](https://jasonformat.com/)
- [Ilya Grigorik](https://www.igvita.com/)
