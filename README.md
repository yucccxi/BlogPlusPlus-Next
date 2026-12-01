# BlogPlusPlus-Next

> 一个终端风格的个人博客系统 · 前后端分离

![status](https://img.shields.io/badge/status-WIP-orange)
![license](https://img.shields.io/badge/license-MIT-blue)

![java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![spring-boot](https://img.shields.io/badge/Spring_Boot-4.0.10-6DB33F?logo=springboot&logoColor=white)
![mybatis](https://img.shields.io/badge/MyBatis-4.0.1-DC382D?logo=mybatis&logoColor=white)
![mysql](https://img.shields.io/badge/MySQL-8.x-4479A1?logo=mysql&logoColor=white)
![maven](https://img.shields.io/badge/Maven-3.9+-C71A36?logo=apachemaven&logoColor=white)

![vue](https://img.shields.io/badge/Vue-3-4FC08D?logo=vuedotjs&logoColor=white)
![typescript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)

## 简介

BlogPlusPlus-Next 是一个自用的个人博客系统，采用前后端分离架构：

- **后端**：Spring Boot 单体应用，提供 REST API，负责文章、评论、用户等服务端能力。
- **前端**：Vue 3 + TypeScript 单页应用，采用终端风格设计语言，追求开发者友好的阅读与写作体验。

项目目前处于开发早期，功能正在逐步实现中。

## 技术栈

### 后端

| 技术 | 版本 | 用途 |
| --- | --- | --- |
| Java | 21 | 运行时 |
| Spring Boot | 4.0.10 | 应用框架 |
| Spring Web MVC | — | REST API |
| Spring Security | — | 认证与授权 |
| Bean Validation | — | 请求参数校验 |
| MyBatis | 4.0.1 | 持久层 |
| MySQL | 8.x | 数据库 |
| Lombok | — | 样板代码简化 |
| Maven | 3.9+ | 构建工具 |

### 前端

| 技术 | 版本 | 用途 |
| --- | --- | --- |
| Vue | 3 | 视图框架 |
| TypeScript | 5 | 类型系统 |

### 设计风格

前端遵循 `skills/terminal-ui-design-system` 中定义的终端风格设计系统：macOS 窗口装饰、等宽字体、暖色调主色（`#cc7a60`），营造命令行般的技术感与亲切感。

## 本地运行

### 后端

启动前需要先在 `backend/src/main/resources/application.yaml` 中配置 MySQL 数据源。

```bash
cd backend
./mvnw spring-boot:run
```

运行测试：

```bash
cd backend
./mvnw test
```

### 前端

前端工程尚未初始化。

## TODO

### 后端

**基础**

- [x] 搭建 Spring Boot + MyBatis 基础框架
- [ ] 完善数据库配置与建表脚本
- [ ] 统一响应体与全局异常处理
- [ ] 单元测试与集成测试

**后台 API**

- [ ] 管理员认证与授权（Spring Security）
- [ ] 文章管理（CRUD、草稿/发布）
- [ ] 分类与标签管理
- [ ] 评论管理（审核、删除）

**前台 API**

- [ ] 文章列表与详情
- [ ] 分类与标签查询
- [ ] 评论提交与展示
- [ ] 站内搜索
- [ ] 文章归档

### 前端

- [ ] 初始化 Vue 3 + TypeScript 工程
- [ ] 接入终端风格设计系统
- [ ] 文章列表与详情页
- [ ] 后台管理界面
- [ ] 分页、搜索与评论交互
- [ ] 适配移动端

### 其他

- [ ] 编写 API 文档（`docs/api`）
- [ ] 部署脚本与 CI

## License

[MIT](LICENSE) © 2026 Chenxi Yu
