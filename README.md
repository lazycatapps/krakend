# KrakenD for Lazycat Platform

这是 KrakenD API Gateway 在 Lazycat 平台上的移植版本,让您能够通过 Lazycat 平台一键部署这个高性能的 API 网关。

## 项目简介

KrakenD 是一个高性能、无状态的 API 网关,专为微服务架构设计。通过 Lazycat 平台,您可以轻松部署和管理 KrakenD,无需复杂的环境配置。

本项目基于 KrakenD Community Edition 2.12 版本,提供了开箱即用的配置和部署方案。

## 主要功能

- **高性能路由**: 基于 Go 语言构建,提供毫秒级的响应速度
- **API 聚合**: 将多个后端服务聚合为单一端点,减少客户端请求次数
- **速率限制**: 内置限流功能,保护后端服务免受过载影响
- **身份验证**: 支持 JWT、OAuth2 等多种认证方式
- **数据转换**: 灵活的请求/响应数据转换和过滤
- **负载均衡**: 自动在多个后端服务之间分配流量
- **健康检查**: 实时监控后端服务的可用性
- **声明式配置**: 通过 JSON 配置文件管理所有网关行为

## 快速开始

### 通过 Lazycat 平台部署

通过 Lazycat 平台,您可以一键部署 KrakenD,无需手动配置 Docker 或其他依赖。

### 本地开发

如果需要在本地开发和测试:

#### 前置要求

- Make
- Git
- Docker 和 Docker Compose
- lzc-cli (安装命令: `npm install -g @lazycatcloud/lzc-cli`)

#### 常用命令

```bash
make help        # 查看所有可用命令
make info        # 查看项目信息
make lpk         # 构建部署包
make deploy      # 部署到 Lazycat 平台
make uninstall   # 卸载应用
```
### 配置说明

KrakenD 的主要配置文件位于 `content/config/krakend.json`,您可以根据需要修改:

- 端点路由配置
- 后端服务地址
- 速率限制规则
- 认证和授权设置
- 中间件和插件配置

## 项目文件

- `content/config/krakend.json`: KrakenD 网关配置文件
- `Makefile`: 项目构建和部署脚本

## 致谢

- 感谢 [KrakenD](https://www.krakend.io/) 团队开发和维护这个优秀的 API 网关
- 感谢开源社区的贡献者们
- 感谢 Lazycat 平台提供的便捷部署能力

## 版权说明

- 本仓库的配置和打包部分: Apache License 2.0
- KrakenD 软件本身: Apache License 2.0 (详见 KrakenD 社区版仓库)

## 相关链接

- [KrakenD 官方网站](https://www.krakend.io/)
- [KrakenD GitHub 仓库](https://github.com/krakend/krakend-ce)
- [KrakenD 官方文档](https://www.krakend.io/docs/)
- [Lazycat 平台](https://lazycat.cloud/)
