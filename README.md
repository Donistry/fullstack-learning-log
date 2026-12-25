# 全栈开发学习档案

从一台虚拟机到一份简历：全栈学习、踩坑与产出的完整记录。
过程即证据 —— 踩坑记录是简历素材，操作记录是复习资料。

## 环境与技术栈

**学习环境**：VMware Workstation + Ubuntu Server 26.04 LTS
**宿主机**：Intel i7-14650HX / 48GB RAM / 477GB SSD / Windows
**主攻方向**：Java 后端 + Vue 前端 + MySQL/Redis + Docker 部署

| 层 | 技术 | 版本 |
|---|---|---|
| 操作系统 | Ubuntu Server | 26.04 LTS |
| JDK | Eclipse Temurin | 25 LTS |
| 框架 | Spring Boot | 4.2.x |
| 构建工具 | Maven | 稳定版 |
| 主数据库 | MySQL | 8.4 LTS |
| 缓存 | Redis | 8.12.x |
| 第二数据库 | PostgreSQL | 稳定版 |
| 前端 | Vue 3 + Vite + TypeScript | 3.5+ |
| 组件库 / 状态管理 | Element Plus / Pinia | 稳定版 |
| 容器 | Docker + Docker Compose | 稳定版 |
| Web 服务器 | Nginx | 稳定版 |
| 版本控制 | Git + GitHub | 稳定版 |
| Node.js | Node.js | 26 LTS |

## 目录结构

```
fullstack-learning-log/
├── README.md
├── 01-基础设施/
│   ├── 1.1-虚拟机规划与创建.md
│   ├── 1.2-Ubuntu安装全过程.md
│   ├── 1.3-系统更新与静态IP.md
│   ├── 1.4-SSH远程连接.md
│   └── 1.5-网络故障排查实录.md
├── 02-开发环境/
│   ├── 2.1-Git安装与配置.md
│   ├── 2.2-Docker与Compose.md
│   ├── 2.3-JDK25与Maven.md
│   ├── 2.4-Node.js与前端工具链.md
│   └── 2.5-IDE远程开发配置.md
├── 03-数据库/
│   ├── 3.1-MySQL8.4安装与Docker部署.md
│   ├── 3.2-SQL基础与进阶.md
│   ├── 3.3-索引原理与实战.md
│   ├── 3.4-事务与锁.md
│   ├── 3.5-性能调优与explain.md
│   ├── 3.6-Redis8.12安装与使用.md
│   └── 3.7-PostgreSQL入门对比.md
├── 04-后端开发/
│   ├── 4.1-Java核心语法.md
│   ├── 4.2-集合与多线程.md
│   ├── 4.3-JVM内存与GC.md
│   ├── 4.4-SpringBoot4快速上手.md
│   ├── 4.5-MyBatis与RESTfulAPI.md
│   └── 4.6-SpringCloud微服务概览.md
├── 05-前端开发/
│   ├── 5.1-Vue3核心.md
│   ├── 5.2-Vite与工程化.md
│   ├── 5.3-Pinia与路由.md
│   └── 5.4-前后端联调.md
├── 06-全栈项目/
│   ├── 6.1-项目需求与技术选型.md
│   ├── 6.2-数据库设计.md
│   ├── 6.3-后端开发记录.md
│   ├── 6.4-前端开发记录.md
│   └── 6.5-踩坑与解决方案合集.md
├── 07-部署与运维/
│   ├── 7.1-DockerCompose编排.md
│   ├── 7.2-Nginx反向代理与HTTPS.md
│   ├── 7.3-上线到云服务器.md
│   └── 7.4-日志监控与备份.md
├── 08-加分项/
│   ├── 8.1-AI功能集成Agent.md
│   └── 8.2-双机部署实验.md
└── 09-求职准备/
    ├── 9.1-八股文整理.md
    ├── 9.2-算法刷题记录.md
    ├── 9.3-项目话术.md
    └── 9.4-简历.md
```

## 学习进度

| 阶段 | 内容 | 状态 | 完成日期 |
|---|---|---|---|
| 01 | 基础设施（虚拟机 → Ubuntu → SSH → 排错） | 进行中 | |
| 02 | 开发环境（Git/Docker/JDK/Node） | | |
| 03 | 数据库（MySQL/Redis/PostgreSQL） | | |
| 04 | 后端开发（Java/Spring） | | |
| 05 | 前端开发（Vue3） | | |
| 06 | 全栈项目 | | |
| 07 | 部署与运维 | | |
| 08 | 加分项（AI 集成/双机实验） | | |
| 09 | 求职准备 | | |

> 状态填"进行中/已完成"，日期完成一章填一章。

## 技术选型要点

面试高频问题"为什么选它"的答题库，选型时随手补：

- **Ubuntu Server**：学习资料最多、上手难度最低、apt 生态顺手
- **Java**：国内岗位覆盖最广；25 为当前 LTS，21 为企业新项目基线，Java 8 加速退出
- **MySQL 为主**：与 Java 岗位重合度最高，面试题库成熟；8.4 为当前 LTS（8.0 已 EOL）
- **PostgreSQL 为辅**：增长最快的第二选择，复杂查询/JSON/一致性场景更强
- **Vue3**：国内绝对主流，Element Plus 生态成熟
- **Docker**：环境可复制、部署可讲；数据库容器化干净省事
- **ed25519 密钥**：比 RSA 更短更快更安全，已是 SSH 事实标准

## 记录规范

每篇文档统一骨架：

```markdown
# 标题

## 目标
解决什么问题（一两句话）

## 环境与版本
软件及版本号

## 操作步骤
完整命令与操作（可复制重放）

## 验证
怎么确认成功

## 遇到的问题与解决
| 问题 | 原因 | 解决办法 |
|---|---|---|

## 知识点总结
原理与概念，标注面试点

## 参考资料
文档链接
```

## Git 约定

- 文件名：`阶段号.序号-标题.md`
- 提交信息：`docs: 完成 3.3 索引原理与实战`（feat/fix/chore 同理）
- 节奏：学完一节就 commit，完成大阶段 push；里程碑打 tag（如 `v0.1-infra`）