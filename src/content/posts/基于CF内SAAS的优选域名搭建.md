---
published: 2026-11-30
title: 基于CF的优选域名搭建(其二：使用SAAS)
pinned: false
description: 基于CF的优选域名搭建！
tags: [Markdown, Cloudflare]
category: 教程
slug: cf4saas
image: https://vps789.com/public/view/144176
---
### 本栏的其他文章
[[cf-huawei-cloud]]

[[cf4saas]]

[[cf4simple]]

### 提前准备

> [!WARNING] WARNING
> 以下这种方式可能会违反 CF 的 TOS，导致封号，请谨慎使用
> 此方法优选目标域名，不可用于其子域如 `*.cf.example.com`

1. Cloudflare账号 x1

2. 域名 x1，需托管至CF内，注意此方法仅适合于**子域名**而非**主域名**
### 理清域名

| 域名 | 参考值 |
| :---: | :---: |
| 源站域名（源站） | saas.example.com |
| 终访域名（目标） | cf.example.com |
| 优选域名（任意） | cf.107211.xyz |

## 步骤
1. 在服务器内先创建好源站，包括内容和 SSL，先确保源站可被访问，不想写内容就反代 nginx

> [!WARNING] WARNING
> 注意：若使用类似 nginx 、OpenResty 等，需在其域名设置处添加好域名（源站+回源），否则报404

2. 在CF内参考以下填写 DNS 记录

| 名称 | 类型 | 内容 | 代理状态 |
| :---: | :---: | :---: | :---: |
| saas.example.com | A | 实际源站ipv4 | 已代理（橙） |
| cf.example.com | CNAME | cf.107211.xyz | 仅DNS（灰） |

3. 点击 SSL/TLS —— 概述改为 `完全` ，再点击 `自定义主机名` ，填写回退源为 `saas.example.com`，点击刷新使其有效

4. 点击 `添加自定义主机名`，项目填写：

| 项目 | 参考值 / 选项（-参考值） |
| :---: | :---: |
| 自定义主机名 | saas.107211.xyz |
| 最低TLS版本 | TLS 1.2（也可保持默认） |
| 证书类型 | 默认（由 Cloudflare 提供） |
| 证书验证方法 | TXT/HTTP |
| 自定义源服务器 | 自定义源服务器 - saas.107211.xyz |

选 TXT 需在 DNS 内配置必要内容，HTTP 则等CF自行完成验证即可

5. 测试 `cf.example.com`的 Ping测速、HTTP测速、DNS测速，此步也可直接丢给 AI 测，满足预期即可