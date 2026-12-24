# Cloud Mail _(cloud-mail)_

<p align="center">
    <img src="../doc/demo/logo.png" width="80px" alt="Cloud Mail" />
</p>

[![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?labelColor=F38020&color=F38020&logo=cloudflare&logoColor=white)](https://www.cloudflare.com/)
[![releases](https://img.shields.io/github/v/release/maillab/cloud-mail?logo=github&logoColor=white)](https://github.com/maillab/cloud-mail/releases)
[![license](https://img.shields.io/badge/license-MIT-green)](https://github.com/maillab/cloud-mail/tree/main?tab=MIT-1-ov-file)
[![trendshift](https://trendshift.io/api/badge/repositories/20459)](https://trendshift.io/repositories/20459)
[![HelloGitHub](https://api.hellogithub.com/v1/widgets/recommend.svg?rid=1b1da1f9ae4c4175baa3d762b4e0ba41)](https://hellogithub.com/repository/1b1da1f9ae4c4175baa3d762b4e0ba41)
[![standard-readme compliant](https://img.shields.io/badge/readme%20style-standard-brightgreen.svg)](https://github.com/RichardLitt/standard-readme)

Cloudflare を利用したオールインワンのメールサービスプラットフォーム

[English](README.md) | [简体中文](README.zh.md) | 日本語

このリポジトリは [maillab/cloud-mail](https://github.com/maillab/cloud-mail) のフォークです。

ドメインが 1 つあれば、大手メールサービスのように複数の異なるメールアドレスを作成できます。このプロジェクトは Cloudflare Workers にデプロイできるため、サーバー費用を抑えながら自分専用のメールサービスを構築できます。

[デモサイト](https://skymail.ink) · [デプロイガイド](https://docs.skymail.ink/en/)

## 目次

- [背景](#背景)
- [インストール](#インストール)
- [使い方](#使い方)
- [プロジェクトのスクリーンショット](#プロジェクトのスクリーンショット)
- [プロジェクト構成](#プロジェクト構成)
- [おすすめのプロジェクト](#おすすめのプロジェクト)
- [メンテナー](#メンテナー)
- [コントリビュート](#コントリビュート)
- [ライセンス](#ライセンス)

## 背景

### 機能

- **💰 低コスト**: サーバー不要で、Cloudflare Workers にデプロイしてコストを抑えられます。

- **💻 レスポンシブデザイン**: デスクトップとほとんどのモバイルブラウザに自動で対応します。

- **📧 メール送信**: Cloudflare Email と Resend を統合し、メールを送信できます。

- **🛡️ 管理者機能**: RBAC ベースのアクセス制御により、ユーザーとメールを管理できます。

- **📦 添付ファイル対応**: 添付ファイルを送受信でき、R2 オブジェクトストレージで保存・ダウンロードします。

- **🔔 メールプッシュ**: 受信したメールを Telegram ボットやほかのメールプロバイダーに転送できます。

- **📡 オープン API**: API によるユーザーの一括作成と、複数条件でのメール検索に対応しています

- **🔢 認証コードの認識**: Workers AI で認証コードを自動検出します

- **📈 データの可視化**: ECharts を使い、ユーザーやメールの増加などのシステムデータを可視化します。

- **🎨 パーソナライズ**: サイトのタイトル、ログイン画面の背景、透明度をカスタマイズできます。

- **🤖 CAPTCHA**: Turnstile CAPTCHA を統合し、自動登録を防止します。

- **📜 その他の機能**: 開発中です...

### 技術スタック

- **プラットフォーム**: [Cloudflare Workers](https://developers.cloudflare.com/workers/)

- **Web フレームワーク**: [Hono](https://hono.dev/)

- **ORM**: [Drizzle](https://orm.drizzle.team/)

- **フロントエンドフレームワーク**: [Vue3](https://vuejs.org/)

- **UI フレームワーク**: [Element Plus](https://element-plus.org/)

- **メール送信**: [Cloudflare Email](https://developers.cloudflare.com/email-service/) / [Resend](https://resend.com/)

- **キャッシュ**: [Cloudflare KV](https://developers.cloudflare.com/kv/)

- **データベース**: [Cloudflare D1](https://developers.cloudflare.com/d1/)

- **ファイルストレージ**: [Cloudflare R2](https://developers.cloudflare.com/r2/)

## インストール

```bash
git clone https://github.com/laplacesc/cloud-mail.git
cd cloud-mail
pnpm -C mail-worker install
pnpm -C mail-vue install
```

### 依存関係

- [Node.js](https://nodejs.org/) 24 と [pnpm](https://pnpm.io/) 11（デプロイ用ワークフローで使用しているバージョン）
- デプロイには [Cloudflare](https://www.cloudflare.com/) アカウントが必要です

## 使い方

ローカル開発：最初にフロントエンドを一度ビルドしてから、Worker を起動します。

```bash
cd mail-worker
pnpm -C ../mail-vue run build
pnpm run dev
```

フロントエンドの開発サーバーを起動するには、別のターミナルを開き、リポジトリのルートで実行します。

```bash
pnpm -C mail-vue run dev
```

デプロイする前に、`mail-worker/wrangler.toml` で D1・KV・R2 のバインディングと変数を設定し（[デプロイガイド](https://docs.skymail.ink/en/)を参照）、リポジトリのルートで実行します。

```bash
pnpm -C mail-worker run deploy
```

## プロジェクトのスクリーンショット

| ![](/doc/demo/en/demo.jpg)  | ![](/doc/demo/en/demo1.jpg) |
|-----------------------------|-----------------------------|
| ![](/doc/demo/en/demo2.jpg) | ![](/doc/demo/en/demo3.jpg) |

## プロジェクト構成

```
cloud-mail
├── mail-worker                    # Backend worker project
│   ├── src
│   │   ├── api                    # API layer
│   │   ├── const                  # Project constants
│   │   ├── dao                    # Data access layer
│   │   ├── email                  # Email processing and handling
│   │   ├── entity                 # Database entities
│   │   ├── error                  # Custom exceptions
│   │   ├── hono                   # Web framework, middleware, error handling
│   │   ├── i18n                   # Internationalization
│   │   ├── init                   # Database and cache initialization
│   │   ├── model                  # Response data models
│   │   ├── security               # Authentication and authorization
│   │   ├── service                # Business logic layer
│   │   ├── template               # Message templates
│   │   ├── utils                  # Utility functions
│   │   └── index.js               # Entry point
│   ├── package.json               # Project dependencies
│   └── wrangler.toml              # Project configuration
│
├── mail-vue                       # Frontend Vue project
│   ├── src
│   │   ├── axios                  # Axios configuration
│   │   ├── components             # Custom components
│   │   ├── echarts                # ECharts integration
│   │   ├── i18n                   # Internationalization
│   │   ├── init                   # Startup initialization
│   │   ├── layout                 # Main layout components
│   │   ├── perm                   # Permissions and access control
│   │   ├── request                # API request layer
│   │   ├── router                 # Router configuration
│   │   ├── store                  # Global state management
│   │   ├── utils                  # Utility functions
│   │   ├── views                  # Page components
│   │   ├── app.vue                # Root component
│   │   ├── main.js                # Entry JS file
│   │   └── style.css              # Global styles
│   ├── package.json               # Project dependencies
└── └── env.release                # Environment configuration

```

## おすすめのプロジェクト

<table>
  <tr>
    <td valign="middle">
      <a href="https://github.com/pixtalelab/pixtale">
        <img width="30" src="https://img.022335.xyz/logo.png" alt="Pixtale" align="middle">
      </a>
    </td>
    <td valign="middle">
      <a href="https://github.com/pixtalelab/pixtale">Pixtale</a>
    </td>
    <td valign="middle">
      セルフホスト型のクラウドストレージ写真アルバムアプリ
    </td>
  </tr>
</table>

## メンテナー

[@laplacesc](https://github.com/laplacesc)

## コントリビュート

このフォークでは Issues を無効にしています。上流の製品に関する質問は [maillab/cloud-mail](https://github.com/maillab/cloud-mail/issues) または [Telegram](https://t.me/cloud_mail_tg) へ、このフォークに関する質問は [@laplacesc](https://github.com/laplacesc) へお願いします。このフォーク固有の変更に対するプルリクエストは受け付けています。

## ライセンス

このプロジェクトは [MIT](../LICENSE) ライセンスの下で公開されています。

MIT © aslost
