# ログイン機能付きメモアプリケーション

## 各画面の仕様


[signup.vue](https://github.com/code-polaris044/mavs-task/blob/main/frontend/src/pages/signup.vue)

ユーザー登録画面です。
ユーザー名・メールアドレス・パスワード・確認用パスワードをご入力いただいて、新規登録ボタンを押下すると、ユーザー登録されログインページに遷移します。


[signin.vue](https://github.com/code-polaris044/mavs-task/blob/main/frontend/src/pages/signin.vue)

ログイン画面です。
ユーザー登録画面で登録したメールアドレスとパスワードをご入力いただくと、メモ一覧ページに遷移します。


[gallery.vue](https://github.com/code-polaris044/mavs-task/blob/main/frontend/src/pages/gallery.vue)

メモ一覧の画面です。(未実装)

メモ追加ボタンから、メモ新規登録画面に遷移できます。メモが新規登録されると、一覧表示され、編集ボタンと削除ボタンから各メモに対して操作できます。


[newSingle.vue](https://github.com/code-polaris044/mavs-task/blob/main/frontend/src/pages/newSingle.vue)

メモ新規登録画面です。
メモタイトルからタイトルをご入力できます。「ご入力ください。」欄にはメモの詳細をご入力できます。両方誤入力していただかないと保存ボタンが押下できない設計になっております。

保存ボタンを押下すると、メモタイトルと内容が保存され、メモ一覧画面に遷移します。一覧へボタンを押下するとメモ一覧画面に遷移します。


[single.vue](https://github.com/code-polaris044/mavs-task/blob/main/frontend/src/pages/single.vue)

メモ新規登録画面と同様の仕様です。(未実装)


## はじめに

選考課題として、ログイン機能を持つメモ帳アプリケーションを構築する。　

アプリケーション名: Save Inspiration(s.i)

### 使用技術

* フロントエンド:[nuxt.js](https://nuxt.com/)
* バックエンド: [Express](https://expressjs.com/ja/)
* DB: [PostgreSQL](https://www.postgresql.org/)

### 開発スケジュール
7月25日~8月3日(20日) - (私用日数:4日) = 16日程度

### 発表資料
各画面仕様書をgithubのwikiを使用し記載

実際に動かしながら説明して難しかったところを発表

## フロントエンド開発(こだわった箇所・難しかった箇所)

1. デザインカンプはfigmaで制作: https://www.figma.com/file/NkbnHii7kfg5urEcL4E77L/%E7%94%BB%E9%9D%A2%E3%81%AE%E3%83%87%E3%82%B6%E3%82%A4%E3%83%B3%E5%88%B6%E4%BD%9C?type=design&node-id=6%3A4&mode=design&t=atSh1070izeg2p7P-1

1. 配色はスプリットコンプリメンタリー(分裂補色)

1. TOPページは、背景色をグラデーションにして、アニメーションで動かしています。(sass)

1. 新規登録・ログインページは、一般的なデザイン

1. メモ一覧ページは、メモ追加されたらスクロール

1. メモ新規登録(編集)ページは、保存ボタンを押下すると一覧ページに遷移されます。

1. [vueのscoped(margin:8px)](https://github.com/code-polaris044/mavs-task/blob/main/frontend/src/components/newForm.vue#L83)

## ログイン機能 (難しかった箇所)

1. [ルーティング](https://github.com/code-polaris044/mavs-task/blob/main/backend/src/routes/auth/auth.router.js#L12)

1. [vuexとログインとログアウトの判別](https://github.com/code-polaris044/mavs-task/blob/main/frontend/src/store/auth.js#L6)

1. [axios](https://github.com/code-polaris044/mavs-task/blob/main/frontend/src/plugins/axios.js#L9)


##  ユーザー登録機能(難しかった箇所)

1. [modelsへのデータの受け渡し](https://github.com/code-polaris044/mavs-task/blob/main/backend/src/routes/users/users.router.js#L22)

1. [dbへの登録](https://github.com/code-polaris044/mavs-task/blob/main/backend/src/services/users/UserService.js#L22-L37)

![スクリーンショット 2023-08-04 4 07 34](https://github.com/code-polaris044/mavs-task/assets/118881278/c09ec519-8c2f-4d12-9e8d-a909968fdc90)



##  メモ追加機能(難しかった箇所)/一覧表示機能・編集機能について 

1. [vue内でのaxios](https://github.com/code-polaris044/mavs-task/blob/main/frontend/src/components/newForm.vue#L55-L65)

1. [トークン分解](https://github.com/code-polaris044/mavs-task/blob/main/backend/src/routes/articles/articles.router.js#L12-L33)

1. [author_idのid](https://github.com/code-polaris044/mavs-task/blob/main/backend/src/services/articles/ArticleService.js#L10-L21)

1. 一覧表示機能・編集機能は未着手

![スクリーンショット 2023-08-04 4 06 49](https://github.com/code-polaris044/mavs-task/assets/118881278/b0aa7ebc-ea55-46bc-a40c-fdb8a8e2888b)

## 良い点・反省点・改善点

1. 大野さんにご相談してリスケジューリングした点について(反省点)

1. コミュニケーションの改善点(チャットワーク・meet・来社)   

1. 得られたスキルの中で良かった点  




