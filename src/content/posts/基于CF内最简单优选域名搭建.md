---
published: 2026-11-30
title: 基于CF的优选域名搭建(其三：直接设置)
pinned: false
description: 基于CF的优选域名搭建！
tags: [Markdown, Cloudflare]
category: 教程
slug: cf4simple
image: ./images/3.jpg
---
### 本栏的其他文章
[[cf-huawei-cloud]]

[[cf4saas]]

[[cf4simple]]

### 提前准备

> [!WARNING] WARNING
> 此方法优选目标域名，不可用于其子域如 `*.cf.example.com`

1. Cloudflare账号 x1

2. 域名 x1，需托管至CF内，注意此方法仅适合于**子域名**而非**主域名**
### 理清域名

| 域名 | 参考值 |
| :---: | :---: |
| 中间域名（源站） | cdn.example.com |
| 终访域名（目标） | cf.example.com |
| 优选域名（任意） | cf.107211.xyz |

## 步骤
1. 创建 Worker，在 Worker 内先配置好内容，确保源站可被访问，不想写内容就保持默认

> [!WARNING] WARNING
> 此处应为路由 `cf.example.com/*`，而非域名 `cf.example.com`

2. 在CF内参考以下填写 DNS 记录

| 名称 | 类型 | 内容 | 代理状态 |
| :---: | :---: | :---: | :---: |
| cdn.example.com | CNAME | cf.107211.xyz | 仅DNS（灰） |
| cf.example.com | CNAME | cdn.107211.xyz | 仅DNS（灰） |

3. 测试 `cf.example.com`的 Ping 测速、HTTP 测速、DNS 测速，此步也可直接丢给 AI 测，满足预期即可，此时已完成搭建