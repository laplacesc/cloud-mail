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

All-in-one email service platform powered by Cloudflare

English | [简体中文](README.zh.md) | [日本語](README.ja.md)

This repository is a fork of [maillab/cloud-mail](https://github.com/maillab/cloud-mail).

With only one domain, you can create multiple different email addresses, similar to major email platforms. This project can be deployed on Cloudflare Workers to reduce server costs and build your own email service.

[Live Demo](https://skymail.ink) · [Deployment Guide](https://docs.skymail.ink/en/)

## Table of Contents

- [Background](#background)
- [Install](#install)
- [Usage](#usage)
- [Project Showcase](#project-showcase)
- [Project Structure](#project-structure)
- [Recommended Project](#recommended-project)
- [Maintainers](#maintainers)
- [Contributing](#contributing)
- [License](#license)

## Background

### Features

- **💰 Low-Cost Usage**: No server required — deploy to Cloudflare Workers to reduce costs.

- **💻 Responsive Design**: Automatically adapts to both desktop and most mobile browsers.

- **📧 Email Sending**: Integrated with Cloudflare Email and Resend for sending email, including bulk sending.

- **🛡️ Admin Features**: Admin controls for user and email management with RBAC-based access control.

- **📦 Attachment Support**: Send and receive attachments, stored and downloaded via R2 object storage.

- **🔔 Email Push**: Forward received emails to Telegram bots or other email providers.

- **📡 Open API**: Supports batch user creation via API and multi-condition email queries

- **🔢 Verification Code Recognition**: Auto-detect codes via Workers AI

- **📈 Data Visualization**: Use ECharts to visualize system data, including user email growth.

- **🎨 Personalization**: Customize website title, login background, and transparency.

- **🤖 CAPTCHA**: Integrated with Turnstile CAPTCHA to prevent automated registration.

- **📜 More Features**: Under development...

### Tech Stack

- **Platform**: [Cloudflare Workers](https://developers.cloudflare.com/workers/)

- **Web Framework**: [Hono](https://hono.dev/)

- **ORM**: [Drizzle](https://orm.drizzle.team/)

- **Frontend Framework**: [Vue3](https://vuejs.org/)

- **UI Framework**: [Element Plus](https://element-plus.org/)

- **Email Sending**: [Cloudflare Email](https://developers.cloudflare.com/email-service/) / [Resend](https://resend.com/)

- **Cache**: [Cloudflare KV](https://developers.cloudflare.com/kv/)

- **Database**: [Cloudflare D1](https://developers.cloudflare.com/d1/)

- **File Storage**: [Cloudflare R2](https://developers.cloudflare.com/r2/)

## Install

```bash
git clone https://github.com/laplacesc/cloud-mail.git
cd cloud-mail
pnpm -C mail-worker install
pnpm -C mail-vue install
```

### Dependencies

- [Node.js](https://nodejs.org/) 24 and [pnpm](https://pnpm.io/) 11 (the versions used by the deployment workflow)
- A [Cloudflare](https://www.cloudflare.com/) account for deployment

## Usage

Local development: build the frontend once, then start the Worker:

```bash
cd mail-worker
pnpm -C ../mail-vue run build
pnpm run dev
```

To run the frontend dev server, in a second terminal at the repository root:

```bash
pnpm -C mail-vue run dev
```

To deploy, first configure the D1, KV and R2 bindings and the variables in `mail-worker/wrangler.toml` (see the [Deployment Guide](https://docs.skymail.ink/en/)), then run at the repository root:

```bash
pnpm -C mail-worker run deploy
```

## Project Showcase

| ![](/doc/demo/en/demo.jpg)  | ![](/doc/demo/en/demo1.jpg) |
|-----------------------------|-----------------------------|
| ![](/doc/demo/en/demo2.jpg) | ![](/doc/demo/en/demo3.jpg) |

## Project Structure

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

## Recommended Project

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
      A self-hosted cloud storage photo album app
    </td>
  </tr>
</table>

## Maintainers

[@laplacesc](https://github.com/laplacesc)

## Contributing

Issues are disabled on this fork. Ask questions about the upstream product at [maillab/cloud-mail](https://github.com/maillab/cloud-mail/issues) or on [Telegram](https://t.me/cloud_mail_tg); ask questions about this fork via [@laplacesc](https://github.com/laplacesc). Pull requests for fork-specific changes are accepted.

## License

This project is licensed under the [MIT](../LICENSE) license.

MIT © aslost
