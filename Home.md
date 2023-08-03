# ログイン機能付きメモアプリケーション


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

1. [ルーティング](https://github.com/code-polaris044/mavs-task/blob/main/backend/src/routes/auth/auth.router.js#L12)

1. [vuexとログインとログアウトの判別](https://github.com/code-polaris044/mavs-task/blob/main/frontend/src/store/auth.js#L6)

1. [axios](https://github.com/code-polaris044/mavs-task/blob/main/frontend/src/plugins/axios.js#L9)