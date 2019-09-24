# 新しいプロジェクトをマニュアルで作成した際の選択肢について
## 1. 実行画面
```
Vue CLI v3.11.0
? Please pick a preset: (Use arrow keys)
  default (babel, eslint)
❯ Manually select features
```

```
Vue CLI v3.11.0
? Please pick a preset: Manually select features
? Check the features needed for your project: (Press <space> to select, <a> to toggle all, <i> to inv
ert selection)
 ◉ Babel
 ◯ TypeScript
 ◯ Progressive Web App (PWA) Support
 ◉ Router
 ◯ Vuex
❯◉ CSS Pre-processors
 ◉ Linter / Formatter
 ◯ Unit Testing
 ◯ E2E Testing
```
## 2. 選択方法
### [上下]キー
カーソル移動
### [space]キー
カーソルのある項目を選択・選択解除
### [a]キー
すべて選択・選択解除
### [i]キー
現在の状態を反転させる

## 3. 各種オプションについて
### Babel
- JavaScriptのコードを新しい書き方から古い書き方へと変換するツール [[#]](https://qiita.com/Shagamii/items/a87181c22ea777ee2acc)

### TypeScript
- クラススタイルでコンポネーントを書くかどうかを選択
- 自動検出されたポリフィル[[#]](https://developer.mozilla.org/ja/docs/Glossary/Polyfill)にBabelとTypeScriptを使用するかの確認

### Progressive Web App (PWA) Support

### Router
- Vue Routerのヒストリーモードを使用するかどうかの確認
```
Vue Routerのヒストリーモードを使用した場合は、history.pushState APIを使用して
シングルページアプリケーションの場合でも、ページのリロード無しにURL遷移を実現することができる。

簡単に説明すると、Vue Routerのデフォルトのhashモードの場合のURLは「http://a.com/#/user 」となり、
historyモードの場合は完全なURLを使用することが出来て「 http://a.com/user 」となります。
```
### Vuex

### CSS Pre-processors
- CSSプリプロセッサ[[#]](「SCSS/SASS」「LESS」「Stylus」の３つから選択可能です。
)に何を使うかの確認
- 「SCSS/SASS」「LESS」「Stylus」の３つから選択可能

### Linter / Formatter
- Linter/Formatter[[#]](https://hackmd.io/@chalkygames123/ryo9NvYSV?type=view)の設定を確認
- 「TSLint」「ESLint(4種類)」から選択可能
- Lintの実行タイミングを決める 「Lint on save(保存時のLint実行)」「Lint and fix on commit（コミット時のLint実行）」

### Unit Testing
- ユニットテストのツールを選択
- 「Mocha + Chai」[[#]](https://qiita.com/y_hokkey/items/f73ea6b3d5f6902396b6)と「Jest」から選択が可能
### E2E Testing
- エンドツーエンドテストのツールを選択
- 「Cypress」と「Nightwatch」から選択が可能

## 参考文献
- Vue CLI 3の変更点・使い方(vue-cliから@vue/cliにアップデート)，https://qiita.com/Junpei_Takagi/items/603d44f7885bd6519de2