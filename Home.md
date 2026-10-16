# audit-log —— 企业级可插拔日志审计框架

零侵入地为 Spring Boot 应用补齐**可审计**能力：谁、在什么时间、对什么资源、做了什么、
结果如何，并且这些记录**不可被静默篡改**。

- 源码：<https://github.com/pkyit/AuditLog>
- 中央仓库：<https://central.sonatype.com/artifact/io.github.pkyit/audit-log-spring-boot-starter>

## 它解决什么问题

多数项目的"审计日志"是散落在业务代码里的 `log.info`，存在四个共性缺陷：

| 缺陷 | 后果 |
|---|---|
| 记录点靠人写，漏写无人知 | 关键操作没有留痕 |
| 结果靠猜测或写死"成功" | 审计记录与事实不符，比没有更危险 |
| 异步/队列/异常路径丢事件 | 出问题时恰好没有记录 |
| 记录可被直接改库 | 无法作为证据 |

本框架围绕四条不变量设计：

1. **身份不可伪造** —— 主体来自可信来源，请求头伪造的身份被明确标记
2. **结果如实** —— 状态码与结果判定取自真实响应；拿不到就记"未知"，不填假值
3. **事件不丢** —— 队列打满时按背压策略降级到本地兜底日志，不静默丢弃
4. **历史可验** —— 序号 + 前序哈希构成链，可校验是否被篡改

## 快速开始

```xml
<dependency>
    <groupId>io.github.pkyit</groupId>
    <artifactId>audit-log-spring-boot-starter</artifactId>
    <version>1.0.2</version>
</dependency>
```

只加依赖、**不加任何注解**，边界通道就已开始采集（方法、URI、状态码、耗时、来源）。
需要业务语义时再标注：

```java
@AuditLog(name = "创建订单", actionType = ActionType.MUTATE,
          resourceType = "order", resourceIdParam = "orderId")
@PostMapping("/orders")
public Order create(@RequestBody CreateOrderRequest request) { ... }
```

生产环境**必须**配置持久化存储（默认只写应用日志）：

```yaml
audit:
  log:
    service-name: my-service
    store:
      type: jdbc          # 或 json-file
      table-name: audit_log
    chain:
      enabled: true       # 开启防篡改哈希链
      secret: ${AUDIT_CHAIN_SECRET}
```

## 文档导航

| 页面 | 内容 |
|---|---|
| [快速开始](快速开始) | 依赖、最小配置、如何确认已生效 |
| [配置参考](配置参考) | 全部配置项与取值含义 |
| [架构设计](架构设计) | 双通道采集、四条不变量、模块分层 |
| [环境适配](环境适配) | Servlet 与 Reactive 如何自动选择 |
| [验证与测试](验证与测试) | 如何复现验证，以及已验证的结论 |
| [常见问题](常见问题) | 接入时最容易踩的坑 |
| [发布流程](发布流程) | 版本发布与 CI |
| [版本记录](版本记录) | 各版本变更与已知局限 |

## 仓库中的深度文档

Wiki 只做入口与速查，设计与实测的完整论证在仓库 `docs/` 下：

- `docs/03-架构决策记录(ADR).md` —— 每个关键取舍的动机与替代方案
- `docs/13-双Web环境实测报告.md` —— 双环境实测数据
- `docs/15-ER系统实测问题与处理方案.md` —— 用真实业务系统压出来的问题与修复

## 许可证

Apache License 2.0
