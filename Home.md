# TinkPyORM 技术文档

本目录是 TinkPyORM 的**技术文档**（wiki 形式，按主题分页）。
项目门面、安装、快速开始与更新记录见仓库根目录的 [`README.md`](https://github.com/zhaozigan666/TinkPyORM/blob/main/README.md)。

> 阅读建议：新用户先看 README 的「快速开始」，再按下表按需查阅；
> 上手前强烈建议先读 [注意事项与已知限制](24-注意事项与已知限制)。

---

## 入门

| 页面 | 内容 |
|---|---|
| [01-连接配置](01-连接配置) | 字典 / 路径 / Connection 三种配置方式、驱动与连接参数 |
| [26-Collection文档集合](26-Collection文档集合) | schemaless 文档存储：CRUD、路径条件、字段提升与索引、schema 校验 |
| [27-JSON自动建表](27-JSON自动建表) | `json: True` 模式：Db.table/Db.name 自动建表、缺失字段自动加列、类型推断 |
| [29-MySQL支持](29-MySQL支持) | MySQL 5.7/8.x/9.x：版本配置、差异矩阵、门禁与降级行为 |
| [30-MongoDB支持](30-MongoDB支持) | MongoDB 4.0–8.0：连接配置、集合增删改查、输入校验、异常归口、索引与分页性能实践 |
| [31-Redis支持](31-Redis支持) | Redis 4.0–8.x：连接与配置来源、版本/拓扑门禁、五种数据类型、过期与扫描、流水线与发布订阅 |

## 查询

| 页面 | 内容 |
|---|---|
| [02-查询构造器与条件](02-查询构造器与条件) | 链式入口、WHERE 条件全景（基础 / 逻辑组合 / 语义化快捷方法） |
| [03-聚合分组排序分页](03-聚合分组排序分页) | count·sum·max、group + having、order、limit 与分页 |
| [04-JOIN与UNION](04-JOIN与UNION) | join / inner / left / right、union 与 unionAll |
| [05-原生表达式](05-原生表达式) | raw() 在 WHERE、UPDATE、字段片段中的用法与安全边界 |
| [16-结果集与分页](16-结果集与分页) | Collection 行为与 Paginator 分页输出 |
| [17-camelCase别名](17-camelCase别名) | 蛇形列名映射为驼峰输出的规则 |
| [28-全文检索](28-全文检索) | FTS5 索引（external / standalone）、bm25 排序、高亮与摘要、中文 trigram |

## 写入

| 页面 | 内容 |
|---|---|
| [06-写入操作](06-写入操作) | insert / insertAll / save / update / inc / dec / delete 与自动分批 |
| [07-事务](07-事务) | 回调模式、上下文模式、嵌套事务与 savepoint |
| [11-JSON查询与格式化](11-JSON查询与格式化) | 对象自动序列化、结果自动解码为 dict、路径条件查询、路径选取与排序 |
| [12-JSON路径写入](12-JSON路径写入) | 路径级局部更新、操作列表入口、并发正确性、安全性与多库扩展 |

## 模型

| 页面 | 内容 |
|---|---|
| [08-模型](08-模型) | 定义、CRUD、序列化、隐藏字段、批量赋值 |
| [09-获取器与修改器](09-获取器与修改器) | 读取时转换与写入时处理 |
| [10-类型转换](10-类型转换) | 字段类型自动转换与自定义转换器 |
| [13-软删除与查询范围](13-软删除与查询范围) | withTrashed / onlyTrashed、恢复与物理删除、全局 Scope |
| [14-模型事件](14-模型事件) | before / after 各阶段事件的注册与触发 |
| [15-关联](15-关联) | 定义关联、懒加载、预载入（解决 N+1）、关联写入、级联保存 |

## 运行与调优

| 页面 | 内容 |
|---|---|
| [18-调试与SQL日志](18-调试与SQL日志) | fetchSql、getLastSql、SQL 日志上限与查询分析 |
| [19-查询缓存](19-查询缓存) | TTL、自动失效、自定义键与后端替换 |
| [20-流式读取与多线程](20-流式读取与多线程) | chunk / cursor 流式读取、连接级 RLock 与多线程要点 |
| [21-性能实践建议](21-性能实践建议) | 事务批量写入、索引与实测基准指引 |

## 参考

| 页面 | 内容 |
|---|---|
| [22-API速查表](22-API速查表) | Query / Model / Db 方法一览 |
| [23-与think-orm对照表](23-与think-orm对照表) | API 与语义迁移对照，标出差异 |
| [24-注意事项与已知限制](24-注意事项与已知限制) | 使用前必读的行为约定与限制清单 |
| [25-开发与测试](25-开发与测试) | 运行测试、项目结构与开发约定 |

---

## 设计文档与基准

以下文档位于仓库 [`docs/`](https://github.com/zhaozigan666/TinkPyORM/tree/main/docs) 目录，记录**为什么这样设计**，与上表的**怎么用**互补：

| 文档 | 内容 |
|---|---|
| [`docs/json-query.md`](https://github.com/zhaozigan666/TinkPyORM/blob/main/docs/json-query.md) | JSON 能力的驱动层契约、多库扩展映射与代码骨架 |
| [`docs/config-and-driver-refactor.md`](https://github.com/zhaozigan666/TinkPyORM/blob/main/docs/config-and-driver-refactor.md) | 配置层与驱动抽象层的重构设计（含取舍与遗留问题） |
| [`PERFORMANCE.md`](https://github.com/zhaozigan666/TinkPyORM/blob/main/PERFORMANCE.md) | 与原生 `sqlite3` 的 15 场景实测基准、优化记录 |

---

## 文档结构约定

| 位置 | 职责 |
|---|---|
| `README.md` | 项目门面：简介、特性、安装、快速开始、文档导航、更新记录、致谢、许可证 |
| `wiki/`（本目录） | 按主题拆分的技术文档（用法与语义），共 27 页 |
| `docs/` | 设计文档（架构决策、扩展映射、重构记录） |
| `PERFORMANCE.md` | 性能实测报告 |

**本目录页面的排序即建议阅读顺序**，各页顶部都有「上一页 / 下一页」与返回索引的导航。
