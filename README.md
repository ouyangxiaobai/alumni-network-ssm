# 校友录门户与管理系统

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/2119) · [GitHub](https://github.com/ouyangxiaobai/alumni-network-ssm) · [Gitee](https://gitee.com/asdfasdasdfe/alumni-network-ssm)

这是 Maven 多模块工程。ar-common 提供共享逻辑，ar-portal 负责校友门户，ar-manage 负责后台内容维护。门户涵盖校园资讯、班级、论坛与相册。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 校友门户首页

![校友门户首页](docs/1.png)

### 校园资讯详情

![校园资讯详情](docs/2.png)

### 班级相册

![班级相册](docs/3.png)

### 相册内容管理

![相册内容管理](docs/4.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 31 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE ar CHARACTER SET utf8mb4;
USE ar;
SOURCE schema.sql;
~~~

## 部署应用

分别编辑 [管理端连接配置](ar-manage/src/main/resources/config.properties) 和 [门户连接配置](ar-portal/src/main/resources/config.properties)，指向同一测试库。父工程使用 Java 7 源码级别，建议在隔离的 JDK 8 环境从根目录执行 `mvn clean package`。将两个 Web 模块 target 目录生成的 WAR 部署到 Tomcat 8.5。若按模块名部署，可分别访问 `/ar-portal/` 与 `/ar-manage/`。

请勿将本机数据库口令提交到仓库。

## 功能检查

先配置测试组织与校友账号，在后台创建一条资讯，再从门户检查列表和详情。为虚构班级创建相册，仅使用有权公开的测试图片。

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
