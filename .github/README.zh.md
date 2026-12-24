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

基于 Cloudflare 的一站式邮箱服务平台

[English](README.md) | 简体中文 | [日本語](README.ja.md)

本仓库是 [maillab/cloud-mail](https://github.com/maillab/cloud-mail) 的 fork。

只需要一个域名，就可以创建多个不同的邮箱，类似各大邮箱平台，本项目支持部署到 Cloudflare Workers ，降低服务器成本，搭建自己的邮箱服务

[在线演示](https://skymail.ink) · [部署文档](https://docs.skymail.ink)

## 目录

- [背景](#背景)
- [安装](#安装)
- [使用](#使用)
- [项目展示](#项目展示)
- [目录结构](#目录结构)
- [推荐项目](#推荐项目)
- [维护者](#维护者)
- [贡献](#贡献)
- [许可证](#许可证)

## 背景

### 功能介绍

- **💰 低成本使用**： 可部署到 Cloudflare Workers 降低服务器成本

- **💻 响应式设计**：响应式布局自动适配PC和大部分手机端浏览器

- **📧 邮件发送**：集成 Cloudflare Email 和 Resend 发送邮件，支持群发

- **🛡️ 管理员功能**：可以对用户，邮件进行管理，RABC权限控制对功能及使用资源限制

- **📦 附件收发**：支持收发附件，使用R2对象存储保存和下载文件

- **🔔 邮件推送**：接收邮件后可以转发到TG机器人或其他服务商邮箱

- **📡 开放API**：支持使用API批量生成用户，多条件查询邮件 

- **🔢 验证码识别**：使用Workers AI，自动识别邮件验证码 

- **📈 数据可视化**：使用ECharts对系统数据详情，用户邮件增长可视化显示

- **🎨 个性化设置**：可以自定义网站标题，登录背景，透明度

- **🤖 人机验证**：集成Turnstile人机验证，防止人机批量注册

- **📜 更多功能**：正在开发中...

### 技术栈

- **平台**：[Cloudflare Workers](https://developers.cloudflare.com/workers/)

- **Web框架**：[Hono](https://hono.dev/)

- **ORM：**[Drizzle](https://orm.drizzle.team/)

- **前端框架**：[Vue3](https://vuejs.org/) 

- **UI框架**：[Element Plus](https://element-plus.org/) 

- **邮件发送：** [Cloudflare Email](https://developers.cloudflare.com/email-service/) / [Resend](https://resend.com/)

- **缓存**：[Cloudflare KV](https://developers.cloudflare.com/kv/)

- **数据库**：[Cloudflare D1](https://developers.cloudflare.com/d1/)

- **文件存储**：[Cloudflare R2](https://developers.cloudflare.com/r2/)

## 安装

```bash
git clone https://github.com/laplacesc/cloud-mail.git
cd cloud-mail
pnpm -C mail-worker install
pnpm -C mail-vue install
```

### 依赖

- [Node.js](https://nodejs.org/) 24 和 [pnpm](https://pnpm.io/) 11（部署工作流使用的版本）
- 部署需要 [Cloudflare](https://www.cloudflare.com/) 账户

## 使用

本地开发：先构建一次前端，再启动 Worker：

```bash
cd mail-worker
pnpm -C ../mail-vue run build
pnpm run dev
```

如需运行前端开发服务器，另开一个终端，在仓库根目录执行：

```bash
pnpm -C mail-vue run dev
```

部署前先在 `mail-worker/wrangler.toml` 中配置 D1、KV、R2 绑定和变量（见[部署文档](https://docs.skymail.ink)），然后在仓库根目录执行：

```bash
pnpm -C mail-worker run deploy
```

## 项目展示

| ![](/doc/demo/demo.jpg)  | ![](/doc/demo/demo1.jpg) |
|--------------------------|--------------------------|
| ![](/doc/demo/demo2.jpg) | ![](/doc/demo/demo3.jpg) |

## 目录结构

```
cloud-mail
├── mail-worker                    # worker后端项目
│   ├── src
│   │   ├── api                    # api接口层
│   │   ├── const                  # 项目常量
│   │   ├── dao                    # 数据访问层
│   │   ├── email                  # 邮件处理接收
│   │   ├── entity                 # 数据库实体
│   │   ├── error                  # 自定义异常
│   │   ├── hono                   # web框架配置、拦截器、全局异常等
│   │   ├── i18n                   # 语言国际化
│   │   ├── init                   # 数据库缓存初始化
│   │   ├── model                  # 响应体数据封装
│   │   ├── security               # 身份权限认证
│   │   ├── service                # 业务服务层
│   │   ├── template               # 消息模板
│   │   ├── utils                  # 工具类
│   │   └── index.js               # 入口文件
│   ├── pageckge.json              # 项目依赖
│   └── wrangler.toml              # 项目配置
│
├── mail-vue                       # vue前端项目
│   ├── src
│   │   ├── axios                  # axios配置
│   │   ├── components             # 自定义组件
│   │   ├── echarts                # echarts组件导入
│   │   ├── i18n                   # 语言国际化
│   │   ├── init                   # 入站初始化
│   │   ├── layout                 # 主体布局组件
│   │   ├── perm                   # 权限认证
│   │   ├── request                # api接口
│   │   ├── router                 # 路由配置
│   │   ├── store                  # 全局状态管理
│   │   ├── utils                  # 工具类
│   │   ├── views                  # 页面组件
│   │   ├── app.vue                # 入口组件
│   │   ├── main.js                # 入口js
│   │   └── style.css              # 全局css
│   ├── package.json               # 项目依赖
└── └── env.release                # 项目配置
```

## 推荐项目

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
      一个自托管云存储相册应用
    </td>
  </tr>
</table>

## 维护者

[@laplacesc](https://github.com/laplacesc)

## 贡献

本 fork 未开启 Issues。上游产品问题请到 [maillab/cloud-mail](https://github.com/maillab/cloud-mail/issues) 或 [Telegram](https://t.me/cloud_mail_tg) 提问；本 fork 相关问题请联系 [@laplacesc](https://github.com/laplacesc)。接受针对本 fork 特有改动的 PR。

## 许可证

本项目采用 [MIT](../LICENSE) 许可证

MIT © aslost
