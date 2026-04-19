# 数据库增删查改（CRUD）软件/网站设计方案

## 1. 项目目标
构建一个中小型团队可快速落地的通用 CRUD 平台，支持：
- 用户登录与权限控制
- 任意业务表的数据新增、查询、修改、删除
- 分页、筛选、排序、导入导出
- 操作审计与基础监控

该方案既可做成 **内部管理网站（推荐）**，也可扩展为 **桌面客户端 + API 服务**。

## 2. 推荐技术栈（Web 方案）

### 前端
- React + TypeScript
- UI 框架：Ant Design（快速搭建后台）
- 状态管理：TanStack Query + Zustand（或 Redux Toolkit）

### 后端
- Node.js + NestJS（结构清晰，适合中大型）
- ORM：Prisma（类型安全）
- API：RESTful（后续可演进 GraphQL）

### 数据库
- PostgreSQL（功能完备，事务能力强）
- Redis（缓存、会话、限流）

### 部署与运维
- Docker + Docker Compose（单机）
- Nginx（反向代理）
- 日志：Loki/ELK（可选）
- 监控：Prometheus + Grafana（可选）

## 3. 系统架构

```text
[Browser]
   |
   v
[Frontend SPA]
   |
   v
[API Gateway / NestJS]
   |            \
   |             -> [Redis]
   v
[PostgreSQL]
```

核心分层：
1. **Controller 层**：接收请求、参数校验。
2. **Service 层**：业务逻辑、事务控制、权限判定。
3. **Repository/ORM 层**：数据库读写。
4. **Common 层**：日志、异常处理、审计、鉴权。

## 4. 核心功能设计

### 4.1 用户与权限
- 登录/退出（JWT + Refresh Token）
- RBAC（角色权限控制）：
  - Admin：全量权限
  - Editor：增删改查
  - Viewer：只读

### 4.2 通用 CRUD
以“客户管理”模块为例：
- Create：新增客户资料
- Read：列表查询 + 关键字搜索 + 条件筛选（状态、日期区间）
- Update：编辑客户资料
- Delete：单条删除 + 批量删除（建议软删除）

### 4.3 列表体验增强
- 服务端分页（page, pageSize）
- 多字段排序（sortBy, order）
- 高级筛选（枚举、时间、模糊匹配）
- 列配置保存（显示/隐藏字段）

### 4.4 数据安全与审计
- 关键操作写入 `audit_log` 表
- 敏感字段脱敏展示（如手机号）
- 数据库备份策略（每日全量 + 每小时增量）

## 5. 数据库表示例

### users
- id (PK)
- username
- password_hash
- role
- created_at
- updated_at

### customers
- id (PK)
- name
- phone
- email
- status
- is_deleted
- created_by
- created_at
- updated_at

### audit_logs
- id (PK)
- user_id
- module
- action (CREATE/UPDATE/DELETE)
- target_id
- detail_json
- created_at

## 6. API 设计示例（REST）

### 客户模块
- `POST /api/customers`：新增客户
- `GET /api/customers`：分页查询客户
- `GET /api/customers/{id}`：查询客户详情
- `PUT /api/customers/{id}`：更新客户
- `DELETE /api/customers/{id}`：删除客户（软删除）

### 查询参数示例
`GET /api/customers?page=1&pageSize=20&keyword=tom&status=active&sortBy=created_at&order=desc`

## 7. 开发里程碑（4 周）

### 第 1 周：基础搭建
- 项目脚手架、登录鉴权、数据库初始化

### 第 2 周：核心 CRUD
- 完成 1~2 个业务模块的完整增删查改

### 第 3 周：体验与安全
- 分页筛选、审计日志、错误处理、权限细分

### 第 4 周：上线准备
- 压测、监控、备份、部署文档、用户培训

## 8. 非功能性要求（建议）
- 可用性：99.9%
- 性能：常规列表接口 p95 < 300ms
- 安全：密码加盐哈希（bcrypt/argon2）、防 SQL 注入、XSS/CSRF 防护
- 可维护性：统一代码规范 + 单元测试覆盖核心服务

## 9. 最小可行版本（MVP）清单
1. 用户登录 + 角色权限
2. 一个核心业务实体的完整 CRUD
3. 列表分页/搜索
4. 操作日志
5. Docker 一键部署

---

如果你愿意，我下一步可以继续给你：
1) 一份可直接开发的目录结构模板；
2) Prisma 数据模型（schema.prisma）样例；
3) 前后端关键代码骨架（Controller / Service / Table 页面）。
