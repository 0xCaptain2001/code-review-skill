# code-review-skill

Java 专项 Code Review 技能，基于多子代理并行架构，对 Java 项目做系统性代码审查。适用于 Spring Boot、Spring XML、MyBatis、JPA 等各类技术栈，自动识别项目的类型并按实际栈调整审查侧重点。

## 功能

- 自动识别本次分支改动文件，无需手动指定
- 并行派出 5 个专项子代理，同时审查 5 个维度，不互相等待
- 按统一模板输出结构化审查报告，包含问题位置、严重级别和修改建议
- 内置 30 项 Checklist 兜底，确保无遗漏

**覆盖维度：**

| 维度 | 典型问题 |
|------|----------|
| 正确性 | NPE、空 catch、集合并发修改、整数溢出 |
| 并发 | SimpleDateFormat 静态共享、Bean 可变状态、锁粒度 |
| 数据库 | MyBatis `${}` 注入、N+1 查询、事务边界不当 |
| 安全 | 硬编码密钥、敏感字段日志泄露、权限校验缺失 |
| 架构 | 分层依赖方向、SOLID 违反、重复代码、魔法值 |

## 使用方式

在对话中直接说：

```
帮我 review 这次的改动
/code-review-skill
审查一下这个文件
```

也可以指定具体文件或范围：

```
review service/src/main/java/com/example/OrderFacadeImpl.java
审查一下这个 PR 的改动
```

## 工作原理

```
用户触发
   │
   ▼
Phase 1：读取改动文件，评估规模
   │
   ▼
Phase 2：并行派出 5 个子代理
   ├── 子代理 A：正确性与异常  ──► reference/correctness.md
   ├── 子代理 B：并发与线程安全 ──► reference/concurrency.md
   ├── 子代理 C：数据库与事务  ──► reference/database.md
   ├── 子代理 D：安全与日志    ──► reference/security.md
   └── 子代理 E：架构与可维护性 ──► reference/architecture.md
   │
   ▼
Phase 3：汇总结果
   ├── 对照 assets/review-checklist.md 逐项核查
   └── 按 assets/review-report-template.md 输出报告
```

**为什么用多子代理并行？**

每个子代理只读取与自己相关的参考文档和代码文件，上下文聚焦、互不干扰。5 个维度同时审查，相比串行逐一检查速度更快，且各维度专注度更高，不容易漏检。

## 目录结构

```
code-review-skill/
├── SKILL.md                        # 入口：流程编排 + 子代理分发
├── README.md                       # 本文件
├── reference/
│   ├── correctness.md              # 空指针、Optional、Stream、异常处理
│   ├── concurrency.md              # 线程安全、锁、原子操作
│   ├── database.md                 # MyBatis、N+1、事务、RPC
│   ├── security.md                 # 安全、日志规范、资源释放
│   └── architecture.md             # 分层架构、SOLID、性能、可维护性
└── assets/
    ├── review-checklist.md         # 30 项快速 Checklist
    └── review-report-template.md   # 审查报告输出模板
```

## 适用技术栈

不限定特定版本或框架，自动识别后调整审查侧重点：

| 类型 | 示例 |
|------|------|
| Java 版本 | Java 8 / 11 / 17 / 21 |
| Web 框架 | Spring Boot / Spring XML |
| ORM | MyBatis / JPA / Hibernate |
| RPC | SCF / Dubbo / gRPC / Feign |
| 其他 | 无框架的纯 Java 项目也适用 |

## 严重级别说明

| 标识 | 含义 | 处理建议 |
|------|------|----------|
| 🔴 | 必须修复，存在明显 bug 或安全风险 | 修复后才能合并 |
| 🟡 | 强烈建议修复，存在潜在风险 | 讨论后决定 |
| 🟢 | 轻微改进，代码风格或小优化 | 不阻塞合并 |
| 💡 | 可选的替代方案 | 供参考 |
| 📚 | 教育性说明，无需动作 | 仅供学习 |
| 🎉 | 做得好的地方 | 正向反馈 |
