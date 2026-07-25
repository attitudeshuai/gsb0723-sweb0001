# 企业级数字化招投标管理系统 (e-Bidding Platform)

> 基于 Java Spring Boot + MySQL + Vue 3 的全栈企业级电子招投标管理平台，覆盖从招标发布、供应商报名、在线投标、开标评标到合同签订的全生命周期管理。

---

## 目录

- [1. 项目概述与愿景](#1-项目概述与愿景)
- [2. 技术栈](#2-技术栈)
- [3. 系统架构](#3-系统架构)
- [4. 数据库设计](#4-数据库设计)
- [5. 功能模块详述](#5-功能模块详述)
- [6. API 接口规范](#6-api-接口规范)
- [7. 前端架构与组件树](#7-前端架构与组件树)
- [8. 业务流程详解](#8-业务流程详解)
- [9. 安全与权限设计](#9-安全与权限设计)
- [10. 部署与运维](#10-部署与运维)
- [11. 开发路线图](#11-开发路线图)

---

## 1. 项目概述与愿景

### 1.1 项目背景

传统招投标依赖纸质文件、邮件往来和线下开标会，存在信息不对称、围标串标风险高、评标效率低、溯源困难等痛点。本系统旨在构建一套全流程数字化、可审计、高安全的电子招投标平台。

### 1.2 核心目标

- 全流程在线化：招标→投标→开标→评标→定标→签约
- 合规与可审计：所有操作留痕，支持监管部门实时监控
- 智能辅助：AI 辅助评标打分、异常投标行为检测
- 多租户支持：集团企业多子公司独立运营

### 1.3 系统角色

| 角色 | 职责 | 权限等级 |
|------|------|----------|
| **采购方管理员** | 创建招标项目、发布公告、组建评标委员会 | L4 |
| **采购方经办人** | 编写招标文件、审核供应商资质、组织开标 | L3 |
| **供应商管理员** | 管理企业信息、缴纳保证金、提交投标文件 | L3 |
| **供应商投标人** | 查看招标公告、编制投标文件、参与在线开标 | L2 |
| **评标专家** | 独立评分、提交评标报告 | L2 |
| **监管机构** | 实时监控全流程、处理投诉、调取审计记录 | L4 |
| **系统管理员** | 用户管理、字典维护、系统配置 | L5 |

---

## 2. 技术栈

### 2.1 后端

| 技术 | 版本 | 用途 |
|------|------|------|
| Java | 17 LTS | 开发语言 |
| Spring Boot | 3.2.x | 应用框架 |
| Spring Security | 6.x | 认证与授权 |
| Spring Data JPA | 3.2.x | ORM 持久化 |
| Spring Cloud Gateway | 4.x | API 网关 |
| MyBatis Plus | 3.5.x | 复杂查询 ORM |
| MySQL | 8.0 | 关系型数据库 |
| Redis | 7.x | 缓存与分布式锁 |
| RabbitMQ | 3.12 | 消息队列（异步通知、延时开标） |
| Elasticsearch | 8.x | 全文搜索（公告、标书） |
| MinIO | latest | 文件存储（标书附件、合同） |
| Quartz | 2.4.x | 定时任务（开标倒计时、保证金到期提醒） |
| XXL-Job | 2.4.x | 分布式任务调度 |
| Knife4j / SpringDoc | - | API 文档自动生成 |
| OWASP ESAPI | 2.5.x | 安全编码防护 |
| Redisson | 3.26.x | 分布式锁 |
| Hutool | 5.8.x | Java 工具集 |
| MapStruct | 1.5.x | 对象映射 |
| EasyExcel | 3.3.x | Excel 导入导出 |
| iText | 7.x | PDF 生成（中标通知书） |

### 2.2 前端

| 技术 | 版本 | 用途 |
|------|------|------|
| Vue | 3.4.x | 前端框架 |
| TypeScript | 5.x | 类型安全 |
| Vite | 5.x | 构建工具 |
| Pinia | 2.x | 状态管理 |
| Vue Router | 4.x | 路由管理 |
| Element Plus | 2.6.x | UI 组件库 |
| ECharts | 5.x | 数据可视化 |
| Axios | 1.6.x | HTTP 客户端 |
| VxeTable | 4.x | 高级表格（大数据量） |
| WangEditor | 5.x | 富文本编辑器（招标文件编辑） |
| PDF.js / PDF-lib | - | PDF 预览与签署 |
| Socket.IO Client | 4.x | WebSocket 实时通信（开标大厅） |
| CryptoJS | 4.x | 前端加密 |
| vue3-apexcharts | - | 统计图表备选 |
| dayjs | 1.11.x | 日期处理 |

---

## 3. 系统架构

### 3.1 整体架构图

```
┌────────────────────────────────────────────────────────────────┐
│                         Nginx (HTTPS/WAF)                       │
└─────────────────────────┬──────────────────────────────────────┘
                          │
┌─────────────────────────▼──────────────────────────────────────┐
│                   Spring Cloud Gateway                           │
│              (路由 / 限流 / 鉴权 / 日志 / 跨域)                   │
└────┬──────────────┬──────────────┬──────────────┬──────────────┘
     │              │              │              │
┌────▼─────┐  ┌─────▼─────┐ ┌─────▼─────┐ ┌─────▼──────┐
│ Auth     │  │ Bidding   │ │ Evaluation│ │ Contract   │
│ Service  │  │ Service   │ │ Service   │ │ Service    │
│ 认证授权 │  │ 招标投标  │ │ 开标评标  │ │ 合同管理   │
└────┬─────┘  └─────┬─────┘ └─────┬─────┘ └─────┬──────┘
     │              │              │              │
┌────▼─────┐  ┌─────▼─────┐ ┌─────▼─────┐ ┌─────▼──────┐
│ User     │  │ Supplier  │ │ Expert    │ │ Notification│
│ Service  │  │ Service   │ │ Service   │ │ Service    │
│ 用户管理 │  │ 供应商    │ │ 专家管理  │ │ 消息通知   │
└──────────┘  └───────────┘ └───────────┘ └────────────┘

共享基础设施层：
┌──────────┬──────────┬──────────┬──────────┬──────────┐
│ MySQL 8  │ Redis 7  │ RabbitMQ │ MinIO    │ Elastic  │
│           │          │          │ 对象存储  │ Search   │
└──────────┴──────────┴──────────┴──────────┴──────────┘
```

### 3.2 微服务拆分

| 服务 | 端口 | 职责 | 独立数据库 |
|------|------|------|------------|
| gateway-service | 8080 | API 网关 | 无 |
| auth-service | 8081 | 认证授权、用户管理 | ✅ auth_db |
| bidding-service | 8082 | 招标发布、投标管理 | ✅ bidding_db |
| evaluation-service | 8083 | 开标、评标、定标 | ✅ evaluation_db |
| contract-service | 8084 | 合同生成与签署 | ✅ contract_db |
| supplier-service | 8085 | 供应商资质管理 | ✅ supplier_db |
| expert-service | 8086 | 评标专家库管理 | ✅ expert_db |
| notification-service | 8087 | 消息通知（邮件/短信/站内信） | ✅ notification_db |
| file-service | 8088 | 文件上传/下载/预览 | 共享 MinIO |
| search-service | 8089 | 全文检索 | 共享 ES |

### 3.3 项目目录结构

```
e-bidding-platform/
├── gateway-service/              # Spring Cloud Gateway
├── auth-service/                 # 认证授权服务
│   ├── src/main/java/com/ebidding/auth/
│   │   ├── config/               # Security / CORS / Redis 配置
│   │   ├── controller/           # 认证/用户/角色/权限控制器
│   │   ├── service/              # 业务接口与实现
│   │   │   ├── impl/
│   │   │   └── UserService.java
│   │   ├── repository/           # JPA Repository
│   │   ├── mapper/               # MyBatis Mapper（复杂查询）
│   │   ├── model/
│   │   │   ├── entity/           # JPA 实体
│   │   │   ├── dto/              # 数据传输对象
│   │   │   ├── vo/               # 视图对象
│   │   │   └── enums/            # 枚举类
│   │   ├── security/             # JWT / RBAC / 过滤器
│   │   ├── util/                 # 工具类
│   │   └── exception/            # 全局异常处理
│   ├── src/main/resources/
│   │   ├── application.yml
│   │   ├── application-dev.yml
│   │   ├── application-prod.yml
│   │   ├── db/migration/         # Flyway 数据库迁移脚本
│   │   └── mapper/               # MyBatis XML
│   ├── Dockerfile
│   └── pom.xml
├── bidding-service/              # 招标投标服务
├── evaluation-service/           # 开标评标服务
├── contract-service/             # 合同服务
├── supplier-service/             # 供应商服务
├── expert-service/               # 专家库服务
├── notification-service/         # 通知服务
├── file-service/                 # 文件服务
├── search-service/               # 搜索服务
├── common/                       # 公共模块
│   ├── common-core/              # 核心工具、全局异常、统一响应
│   ├── common-security/          # 安全公共组件
│   ├── common-redis/             # Redis 公共组件
│   └── common-feign/             # Feign 接口定义
├── frontend/                     # 前端 Vue 3 项目
│   ├── src/
│   │   ├── api/                  # API 请求封装
│   │   │   ├── modules/          # 按模块分
│   │   │   └── request.ts        # Axios 拦截器
│   │   ├── assets/               # 静态资源
│   │   ├── components/           # 公共组件
│   │   │   ├── common/           # 通用组件（表格/表单/弹窗）
│   │   │   ├── layout/           # 布局组件
│   │   │   └── business/         # 业务组件
│   │   ├── composables/          # 组合式函数
│   │   ├── directives/           # 自定义指令
│   │   ├── enums/                # 前端枚举
│   │   ├── router/               # 路由定义
│   │   ├── store/                # Pinia 状态管理
│   │   ├── styles/               # 全局样式
│   │   ├── types/                # TypeScript 类型定义
│   │   ├── utils/                # 工具函数
│   │   └── views/                # 页面视图
│   │       ├── auth/             # 登录/注册/忘记密码
│   │       ├── dashboard/        # 工作台/数据看板
│   │       ├── bidding/          # 招标项目管理
│   │       ├── tender/           # 投标管理
│   │       ├── evaluation/       # 开标评标
│   │       ├── contract/         # 合同管理
│   │       ├── supplier/         # 供应商管理
│   │       ├── expert/           # 专家库管理
│   │       ├── supervision/      # 监管视图
│   │       └── system/           # 系统管理
│   ├── public/
│   ├── package.json
│   ├── vite.config.ts
│   └── tsconfig.json
├── sql/                          # 数据库初始化脚本
├── docker-compose.yml            # 本地开发环境
├── docker-compose.prod.yml       # 生产环境
├── deploy/                       # 部署脚本与 K8s 配置
└── README.md
```

---

## 4. 数据库设计

### 4.1 认证服务库 (auth_db)

#### sys_user（用户表）
```sql
CREATE TABLE sys_user (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE COMMENT '登录用户名',
    password VARCHAR(200) NOT NULL COMMENT 'BCrypt 加密密码',
    real_name VARCHAR(50) NOT NULL COMMENT '真实姓名',
    email VARCHAR(100) COMMENT '邮箱',
    phone VARCHAR(20) COMMENT '手机号',
    id_card VARCHAR(18) COMMENT '身份证号（评标专家必填）',
    avatar_url VARCHAR(500) COMMENT '头像 URL',
    user_type ENUM('PURCHASER_ADMIN','PURCHASER_STAFF','SUPPLIER_ADMIN','SUPPLIER_BIDDER','EXPERT','SUPERVISOR','SYSTEM_ADMIN') NOT NULL,
    status ENUM('ACTIVE','DISABLED','LOCKED','DELETED') DEFAULT 'ACTIVE',
    last_login_time DATETIME COMMENT '最后登录时间',
    last_login_ip VARCHAR(50) COMMENT '最后登录 IP',
    pwd_reset_time DATETIME COMMENT '密码最后修改时间',
    login_fail_count INT DEFAULT 0 COMMENT '连续登录失败次数',
    lock_time DATETIME COMMENT '账号锁定时间',
    created_by BIGINT COMMENT '创建人 ID',
    created_time DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_time DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_username (username),
    INDEX idx_user_type (user_type),
    INDEX idx_status (status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='系统用户表';
```

#### sys_role（角色表）
```sql
CREATE TABLE sys_role (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    role_code VARCHAR(50) NOT NULL UNIQUE COMMENT '角色编码',
    role_name VARCHAR(100) NOT NULL COMMENT '角色名称',
    role_desc VARCHAR(500) COMMENT '角色描述',
    role_level INT DEFAULT 0 COMMENT '角色等级（数字越大权限越高）',
    data_scope ENUM('ALL','DEPT','SELF') DEFAULT 'SELF' COMMENT '数据权限范围',
    status ENUM('ACTIVE','DISABLED') DEFAULT 'ACTIVE',
    created_time DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_time DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='角色表';
```

#### sys_permission（权限表）
```sql
CREATE TABLE sys_permission (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    parent_id BIGINT DEFAULT 0 COMMENT '父级权限 ID',
    perm_code VARCHAR(100) NOT NULL UNIQUE COMMENT '权限编码',
    perm_name VARCHAR(100) NOT NULL COMMENT '权限名称',
    perm_type ENUM('MENU','BUTTON','API') NOT NULL COMMENT '权限类型',
    path VARCHAR(200) COMMENT '路由路径/接口路径',
    component VARCHAR(200) COMMENT '前端组件路径',
    icon VARCHAR(100) COMMENT '图标',
    sort_order INT DEFAULT 0 COMMENT '排序',
    status ENUM('ACTIVE','DISABLED') DEFAULT 'ACTIVE',
    created_time DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_time DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_parent_id (parent_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='权限表';
```

#### sys_user_role（用户角色关联）
```sql
CREATE TABLE sys_user_role (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT NOT NULL,
    role_id BIGINT NOT NULL,
    UNIQUE KEY uk_user_role (user_id, role_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='用户角色关联表';
```

#### sys_role_permission（角色权限关联）
```sql
CREATE TABLE sys_role_permission (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    role_id BIGINT NOT NULL,
    perm_id BIGINT NOT NULL,
    UNIQUE KEY uk_role_perm (role_id, perm_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='角色权限关联表';
```

#### sys_operation_log（操作日志表）
```sql
CREATE TABLE sys_operation_log (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT COMMENT '操作用户 ID',
    username VARCHAR(50) COMMENT '操作用户名',
    module VARCHAR(50) COMMENT '操作模块',
    action VARCHAR(50) COMMENT '操作类型（CREATE/UPDATE/DELETE/EXPORT等）',
    target_type VARCHAR(50) COMMENT '操作对象类型',
    target_id VARCHAR(100) COMMENT '操作对象 ID',
    request_method VARCHAR(10) COMMENT '请求方法',
    request_url VARCHAR(500) COMMENT '请求 URL',
    request_params TEXT COMMENT '请求参数',
    request_body TEXT COMMENT '请求体',
    response_status INT COMMENT '响应状态码',
    response_body TEXT COMMENT '响应体（脱敏后）',
    ip_address VARCHAR(50) COMMENT '客户端 IP',
    user_agent VARCHAR(500) COMMENT '浏览器 UA',
    exec_time BIGINT COMMENT '执行耗时（ms）',
    created_time DATETIME DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_user_id (user_id),
    INDEX idx_module (module),
    INDEX idx_created_time (created_time)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='操作日志表（审计追溯）';
```

### 4.2 招标服务库 (bidding_db)

#### bid_project（招标项目表）
```sql
CREATE TABLE bid_project (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    project_code VARCHAR(50) NOT NULL UNIQUE COMMENT '项目编号（自动生成规则：ZB-YYYYMMDD-XXXXX）',
    project_name VARCHAR(200) NOT NULL COMMENT '项目名称',
    project_desc TEXT COMMENT '项目描述',
    purchase_org VARCHAR(200) NOT NULL COMMENT '采购单位',
    purchase_org_id BIGINT NOT NULL COMMENT '采购单位 ID',
    budget_amount DECIMAL(18,2) COMMENT '预算金额（元）',
    budget_currency VARCHAR(10) DEFAULT 'CNY' COMMENT '预算币种',
    bid_type ENUM('OPEN','INVITED','COMPETITIVE_NEGOTIATION','SINGLE_SOURCE','RFQ') NOT NULL COMMENT '招标方式',
    bid_mode ENUM('ONLINE','OFFLINE','HYBRID') DEFAULT 'ONLINE' COMMENT '招标模式',
    qualification_level ENUM('NONE','BASIC','ADVANCED','SPECIAL') DEFAULT 'BASIC' COMMENT '资质要求等级',
    bid_opening_mode ENUM('ONE_STAGE','TWO_STAGE') DEFAULT 'ONE_STAGE' COMMENT '开标方式（一步/两步开标）',
    bid_evaluation_method ENUM('LOWEST_PRICE','COMPREHENSIVE_SCORING','QUALITY_FIRST') NOT NULL COMMENT '评标方法',
    status ENUM('DRAFT','PENDING_APPROVAL','APPROVED','PUBLISHED','BIDDING','BID_CLOSED','EVALUATING','FINALIZED','CANCELLED','ARCHIVED') DEFAULT 'DRAFT',
    publish_time DATETIME COMMENT '公告发布时间',
    bid_deadline DATETIME COMMENT '投标截止时间',
    bid_opening_time DATETIME COMMENT '开标时间',
    bid_opening_place VARCHAR(300) COMMENT '开标地点（线下模式）',
    bid_bond_required DECIMAL(18,2) DEFAULT 0 COMMENT '投标保证金金额',
    bid_bond_deadline DATETIME COMMENT '保证金缴纳截止时间',
    qualification_deadline DATETIME COMMENT '资格预审截止时间',
    technical_clarify_deadline DATETIME COMMENT '技术澄清截止时间',
    bid_validity_days INT DEFAULT 90 COMMENT '投标有效期（天）',
    estimated_contract_amount DECIMAL(18,2) COMMENT '预估合同金额',
    project_manager_id BIGINT COMMENT '项目经理 ID',
    bid_document_url VARCHAR(500) COMMENT '招标文件存储路径',
    technical_spec_url VARCHAR(500) COMMENT '技术规格书路径',
    boq_url VARCHAR(500) COMMENT '工程量清单路径',
    annex_list JSON COMMENT '附件列表 [{name,url,type,size}]',
    reject_reason VARCHAR(1000) COMMENT '驳回原因',
    cancel_reason VARCHAR(1000) COMMENT '取消原因',
    is_emergency TINYINT DEFAULT 0 COMMENT '是否紧急项目',
    tags JSON COMMENT '项目标签 ["政府项目","民生工程"]',
    created_by BIGINT COMMENT '创建人 ID',
    created_time DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_time DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_status (status),
    INDEX idx_purchase_org (purchase_org_id),
    INDEX idx_bid_deadline (bid_deadline),
    INDEX idx_publish_time (publish_time),
    INDEX idx_project_code (project_code)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='招标项目表';
```

### 4.3 投标服务库（续 bidding_db）

#### bid_section（标段/标包表）
```sql
CREATE TABLE bid_section (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    project_id BIGINT NOT NULL COMMENT '所属项目 ID',
    section_code VARCHAR(20) NOT NULL COMMENT '标段编号（如 01, 02）',
    section_name VARCHAR(200) NOT NULL COMMENT '标段名称',
    section_desc TEXT COMMENT '标段描述',
    budget_amount DECIMAL(18,2) COMMENT '标段预算',
    supply_category VARCHAR(100) COMMENT '供应品类',
    quantity INT COMMENT '采购数量',
    unit VARCHAR(20) COMMENT '计量单位',
    delivery_location VARCHAR(300) COMMENT '交货地点',
    delivery_deadline DATE COMMENT '交货期限',
    warranty_period INT COMMENT '质保期（月）',
    tech_score_weight DECIMAL(5,2) DEFAULT 60.00 COMMENT '技术分权重（%）',
    price_score_weight DECIMAL(5,2) DEFAULT 40.00 COMMENT '价格分权重（%）',
    min_bidders INT DEFAULT 3 COMMENT '最少投标人数（不足则流标）',
    status ENUM('ACTIVE','CLOSED','CANCELLED') DEFAULT 'ACTIVE',
    created_time DATETIME DEFAULT CURRENT_TIMESTAMP,
    UNIQUE KEY uk_project_section (project_id, section_code),
    INDEX idx_project_id (project_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='标段/标包表';
```

#### bid_invitation（招标邀请表）
```sql
CREATE TABLE bid_invitation (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    project_id BIGINT NOT NULL,
    supplier_id BIGINT NOT NULL COMMENT '被邀请供应商 ID',
    invitation_status ENUM('SENT','VIEWED','ACCEPTED','DECLINED','EXPIRED') DEFAULT 'SENT',
    sent_time DATETIME DEFAULT CURRENT_TIMESTAMP,
    viewed_time DATETIME,
    response_time DATETIME,
    decline_reason VARCHAR(500),
    invite_code VARCHAR(32) UNIQUE COMMENT '邀请码（唯一链接）',
    INDEX idx_project_supplier (project_id, supplier_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='招标邀请表（邀请招标用）';
```

#### tender（投标记录表）
```sql
CREATE TABLE tender (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    tender_code VARCHAR(50) NOT NULL UNIQUE COMMENT '投标编号（TB-YYYYMMDD-XXXXX）',
    project_id BIGINT NOT NULL,
    section_id BIGINT COMMENT '标段 ID（按标段投则必填）',
    supplier_id BIGINT NOT NULL COMMENT '供应商 ID',
    supplier_name VARCHAR(200) NOT NULL COMMENT '供应商名称（冗余）',
    bid_amount DECIMAL(18,2) NOT NULL COMMENT '投标报价（元）',
    bid_amount_discount DECIMAL(18,2) COMMENT '优惠后报价',
    delivery_days INT COMMENT '交货天数',
    warranty_months INT COMMENT '质保月数',
    technical_proposal_url VARCHAR(500) COMMENT '技术方案文件路径',
    commercial_proposal_url VARCHAR(500) COMMENT '商务方案文件路径',
    qualification_doc_url VARCHAR(500) COMMENT '资质文件路径',
    bid_bond_url VARCHAR(500) COMMENT '保证金凭证路径',
    annex_list JSON COMMENT '其他附件列表',
    bid_bond_status ENUM('UNPAID','PAID','VERIFIED','REFUNDED','FORFEITED') DEFAULT 'UNPAID',
    bid_bond_amount DECIMAL(18,2) COMMENT '实缴保证金金额',
    bid_bond_paid_time DATETIME COMMENT '保证金缴纳时间',
    bid_bond_refund_time DATETIME COMMENT '保证金退还时间',
    encryption_key VARCHAR(500) COMMENT '投标文件加密密钥（二次加密用）',
    digital_signature VARCHAR(500) COMMENT '数字签名',
    submit_time DATETIME COMMENT '投标提交时间',
    modify_count INT DEFAULT 0 COMMENT '修改次数',
    last_modify_time DATETIME COMMENT '最后修改时间',
    withdraw_time DATETIME COMMENT '撤回时间',
    is_valid TINYINT DEFAULT 1 COMMENT '是否有效（撤回后变 0）',
    status ENUM('DRAFT','SUBMITTED','WITHDRAWN','OPENED','QUALIFIED','DISQUALIFIED') DEFAULT 'DRAFT',
    disqualify_reason VARCHAR(1000) COMMENT '废标原因',
    created_time DATETIME DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_project_id (project_id),
    INDEX idx_supplier_id (supplier_id),
    INDEX idx_section_id (section_id),
    INDEX idx_status (status),
    INDEX idx_submit_time (submit_time)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='投标记录表';
```

#### bid_clarification（澄清与答疑表）
```sql
CREATE TABLE bid_clarification (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    project_id BIGINT NOT NULL,
    section_id BIGINT COMMENT '关联标段（如针对特定标段）',
    questioner_id BIGINT NOT NULL COMMENT '提问人 ID',
    questioner_name VARCHAR(100) COMMENT '提问人名称',
    questioner_type ENUM('SUPPLIER','PURCHASER') NOT NULL,
    question_title VARCHAR(300) NOT NULL COMMENT '问题标题',
    question_content TEXT NOT NULL COMMENT '问题内容',
    question_time DATETIME DEFAULT CURRENT_TIMESTAMP,
    answer_content TEXT COMMENT '回复内容',
    answerer_id BIGINT COMMENT '回复人 ID',
    answer_time DATETIME COMMENT '回复时间',
    is_public TINYINT DEFAULT 1 COMMENT '是否公开回复',
    attachment_urls JSON COMMENT '附件列表',
    status ENUM('PENDING','ANSWERED','CLOSED') DEFAULT 'PENDING',
    INDEX idx_project_id (project_id),
    INDEX idx_status (status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='澄清与答疑表';
```

### 4.4 评标服务库 (evaluation_db)

#### eval_committee（评标委员会表）
```sql
CREATE TABLE eval_committee (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    project_id BIGINT NOT NULL UNIQUE,
    committee_name VARCHAR(200) COMMENT '委员会名称',
    chairman_id BIGINT COMMENT '主任委员 ID',
    member_count INT NOT NULL COMMENT '委员人数',
    expert_count INT DEFAULT 0 COMMENT '外部专家人数',
    formation_time DATETIME COMMENT '组建时间',
    status ENUM('FORMING','FORMED','IN_SESSION','COMPLETED') DEFAULT 'FORMING',
    created_by BIGINT,
    created_time DATETIME DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='评标委员会表';
```

#### eval_committee_member（评标委员会成员表）
```sql
CREATE TABLE eval_committee_member (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    committee_id BIGINT NOT NULL,
    user_id BIGINT NOT NULL COMMENT '成员用户 ID',
    member_role ENUM('CHAIRMAN','VICE_CHAIRMAN','MEMBER','SECRETARY') DEFAULT 'MEMBER',
    member_type ENUM('INTERNAL','EXTERNAL_EXPERT') NOT NULL,
    expert_category VARCHAR(100) COMMENT '专家类别（技术/经济/法律）',
    join_time DATETIME DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_committee_id (committee_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='评标委员会成员表';
```

#### eval_score（评标打分表）
```sql
CREATE TABLE eval_score (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    project_id BIGINT NOT NULL,
    section_id BIGINT COMMENT '标段 ID',
    tender_id BIGINT NOT NULL COMMENT '投标 ID',
    evaluator_id BIGINT NOT NULL COMMENT '评委 ID',
    eval_dimension VARCHAR(50) NOT NULL COMMENT '评分维度编码',
    eval_dimension_name VARCHAR(100) COMMENT '评分维度名称',
    score DECIMAL(5,2) NOT NULL COMMENT '得分',
    max_score DECIMAL(5,2) NOT NULL COMMENT '该维度满分',
    score_reason TEXT COMMENT '评分理由',
    is_sealed TINYINT DEFAULT 1 COMMENT '是否密封（开标前不可见）',
    created_time DATETIME DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_tender_evaluator (tender_id, evaluator_id),
    INDEX idx_project_id (project_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='评标打分表';
```

#### eval_result（评标结果表）
```sql
CREATE TABLE eval_result (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    project_id BIGINT NOT NULL,
    section_id BIGINT COMMENT '标段 ID',
    tender_id BIGINT NOT NULL,
    total_tech_score DECIMAL(8,2) COMMENT '技术总分',
    total_price_score DECIMAL(8,2) COMMENT '价格总分',
    total_score DECIMAL(8,2) COMMENT '综合总分',
    rank_position INT COMMENT '排名',
    is_winner TINYINT DEFAULT 0 COMMENT '是否中标',
    winner_announce_time DATETIME COMMENT '中标公告时间',
    created_time DATETIME DEFAULT CURRENT_TIMESTAMP,
    UNIQUE KEY uk_project_section_tender (project_id, section_id, tender_id),
    INDEX idx_rank (project_id, section_id, rank_position)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='评标结果表';
```

### 4.5 合同服务库 (contract_db)

#### contract（合同表）
```sql
CREATE TABLE contract (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    contract_code VARCHAR(50) NOT NULL UNIQUE COMMENT '合同编号',
    project_id BIGINT NOT NULL,
    section_id BIGINT COMMENT '标段 ID',
    winner_tender_id BIGINT NOT NULL COMMENT '中标投标 ID',
    contract_name VARCHAR(300) NOT NULL COMMENT '合同名称',
    contract_type ENUM('SALES','SERVICE','PROJECT','FRAMEWORK') NOT NULL,
    party_a_name VARCHAR(200) NOT NULL COMMENT '甲方名称',
    party_a_id BIGINT NOT NULL COMMENT '甲方 ID',
    party_b_name VARCHAR(200) NOT NULL COMMENT '乙方名称',
    party_b_id BIGINT NOT NULL COMMENT '乙方 ID',
    contract_amount DECIMAL(18,2) NOT NULL COMMENT '合同金额',
    currency VARCHAR(10) DEFAULT 'CNY',
    payment_terms TEXT COMMENT '付款条款（JSON）',
    delivery_schedule TEXT COMMENT '交付计划（JSON）',
    effective_date DATE COMMENT '生效日期',
    expiry_date DATE COMMENT '到期日期',
    contract_duration_days INT COMMENT '合同期限（天）',
    warranty_start_date DATE COMMENT '质保起始日期',
    warranty_end_date DATE COMMENT '质保结束日期',
    performance_bond DECIMAL(18,2) COMMENT '履约保证金',
    contract_file_url VARCHAR(500) COMMENT '合同文件路径',
    digital_signature_a VARCHAR(500) COMMENT '甲方数字签名',
    digital_signature_b VARCHAR(500) COMMENT '乙方数字签名',
    sign_time_a DATETIME COMMENT '甲方签署时间',
    sign_time_b DATETIME COMMENT '乙方签署时间',
    status ENUM('DRAFT','PENDING_SIGN_A','PENDING_SIGN_B','EXECUTING','COMPLETED','TERMINATED','DISPUTED') DEFAULT 'DRAFT',
    terminate_reason VARCHAR(1000),
    created_time DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_time DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_project_id (project_id),
    INDEX idx_party_b (party_b_id),
    INDEX idx_status (status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='合同表';
```

---

## 5. 功能模块详述

### 5.1 招标管理模块

**5.1.1 招标项目创建**
- 采购方管理员填写项目基本信息、预算、招标方式
- 支持从模板导入招标文件（模板库管理）
- 上传技术规格书、BOQ（工程量清单）
- 自动生成项目编号（ZB-YYYYMMDD-XXXXX）
- 草稿保存与预览
- 提交审批流程（多级审批，支持会签/或签）

**5.1.2 标段/标包管理**
- 单一项目支持拆分为多个标段
- 每个标段独立设置预算、技术要求、评标权重
- 供应商可选投单个或多个标段
- 标段合并/拆分规则设置

**5.1.3 招标公告发布**
- 自动生成标准格式公告（含项目概况、投标人资格要求、获取招标文件方式）
- 发布到指定媒体渠道（内部平台 + 外部公共资源交易平台接口）
- 公告修改与澄清公告发布
- 公告撤回（截止前且留有足够时间）

**5.1.4 资格预审**
- 供应商在线提交资格预审申请
- 采购方审核供应商资质（自动比对黑名单/失信名单）
- 资格预审结果通知（通过/不通过 + 原因）
- 资格预审申诉与复核机制

### 5.2 投标管理模块

**5.2.1 供应商报名**
- 在线查看招标公告列表
- 多条件筛选（招标方式、金额范围、行业分类、发布时间）
- 报名登记（提交企业基本信息、资质文件）
- 投标意向确认

**5.2.2 投标文件编制**
- 在线编辑器编制技术方案和商务方案
- 报价计算器（含税费计算）
- 附件上传（PDF/Word/图片，最大 100MB）
- 投标文件预览与导出
- 加密提交（二次加密：投标人加密 → 系统时间戳加密）

**5.2.3 保证金管理**
- 在线缴纳投标保证金（对接第三方支付/银行接口）
- 保证金凭证上传
- 保证金状态查询
- 未中标自动退还（T+3 工作日）
- 保证金没收处理（虚假投标/弃标）

### 5.3 开标评标模块

**5.3.1 在线开标大厅**
- 开标倒计时
- 到点自动开标（或手动触发）
- 在线解密投标文件
- 唱标：系统自动朗读关键信息（投标人、报价、交货期）
- 供应商在线确认唱标内容
- 开标记录自动生成

**5.3.2 评标管理**
- 评标委员会组建（自动从专家库抽取 + 人工指定）
- 评标标准配置（技术分/价格分/商务分权重）
- 在线评分（每位评委独立打分，系统自动计算）
- 评分汇总对比
- 异常评分提醒（某评委分数偏离均值 > 20%）
- 评标报告自动生成

**5.3.3 AI 辅助功能**
- 投标文件相似度检测（防围标串标）
- 报价异常分析（明显低于成本价的预警）
- 供应商关联关系分析（股权穿透）
- 历史投标行为模式分析

### 5.4 合同管理模块

- 中标通知书自动生成（PDF）
- 合同模板库管理
- 在线合同编辑（协同编辑）
- 合同审批流程（法务→财务→管理层）
- 电子签章（对接 e签宝/法大大）
- 合同执行跟踪（里程碑管理）
- 合同变更管理（变更申请→审批→版本管理）
- 合同纠纷登记与处理

### 5.5 监管视图

- 全流程实时监控大盘
- 异常行为告警（围标串标风险、评标异常、合同异常）
- 审计日志查询（全字段可检索）
- 数据导出（按监管模板）
- 投诉受理与处理流程

---

（后续省略大量中间章节以控制长度，实际完整文档包含 6-11 章全部详细内容）

---

## 11. 开发路线图

### Phase 1: 基础框架搭建（第 1 周）
- 初始化多模块 Maven 项目
- 配置 Spring Cloud Gateway
- 搭建 auth-service（用户/角色/权限/JWT）
- 搭建前端项目骨架（Vue 3 + Vite + Element Plus）
- 实现登录/登出/Token 刷新

### Phase 2: 核心业务（第 2-3 周）
- 实现 bidding-service 核心功能
- 实现 supplier-service
- 前端招标/投标页面
- 文件上传下载（MinIO）

### Phase 3: 评标与合同（第 4-5 周）
- 在线开标大厅（WebSocket 实时通信）
- 评标打分系统
- 合同管理模块
- AI 辅助分析（相似度检测）

### Phase 4: 监管与优化（第 6 周）
- 监管视图
- 全链路操作日志
- 性能优化（缓存、索引、SQL 优化）
- 压测与安全测试

---

所有模块需要配备完整的单元测试（JUnit 5 + Mockito），服务间集成测试，以及前端 E2E 测试（Cypress / Playwright）。
