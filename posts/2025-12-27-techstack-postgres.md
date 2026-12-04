---
title: "PostgreSQL 面试题"
date: 2025-12-27
main: "面试"
sub: ["postgresql"]
summary: "PostgreSQL 面试题整理，涵盖基础到高级的各个方面，包括 SQL、索引、事务、MVCC、性能优化、主从复制、高级特性等"
---

# PostgreSQL 面试题

## 目录

- [基础概念](#基础概念)
- [SQL 基础](#sql-基础)
- [索引详解](#索引详解)
- [事务与锁](#事务与锁)
- [MVCC 机制](#mvcc-机制)
- [存储机制](#存储机制)
- [性能优化](#性能优化)
- [主从复制](#主从复制)
- [高级特性](#高级特性)
- [常见问题与解决方案](#常见问题与解决方案)

---

## 基础概念

### 1. 什么是 PostgreSQL？它有哪些特点？

**答案：**
PostgreSQL 是一个功能强大的开源关系型数据库管理系统（RDBMS），被誉为"世界上最先进的开源数据库"。

**主要特点：**
- **开源免费**：遵循 PostgreSQL License（类似 BSD）
- **标准兼容**：高度符合 SQL 标准
- **功能丰富**：支持复杂查询、窗口函数、JSON、数组等
- **扩展性强**：支持自定义数据类型、函数、操作符
- **ACID 特性**：完整支持事务的 ACID 特性
- **MVCC**：多版本并发控制，高并发性能好
- **跨平台**：支持 Windows、Linux、macOS 等

**与其他数据库对比：**
- **vs MySQL**：功能更丰富，标准兼容性更好（详见第 4 题）
- **vs Oracle**：开源免费，功能接近商业数据库
- **vs MongoDB**：关系型数据库，但支持 JSON 和数组

### 2. PostgreSQL 的架构是什么？

**答案：**
PostgreSQL 采用进程架构（Process-based Architecture）。

**核心组件：**

**1. Postmaster（主进程）**
- 系统启动时创建的第一个进程
- 负责监听连接、创建子进程
- 管理整个数据库系统

**2. Backend Process（后端进程）**
- 每个客户端连接对应一个后端进程
- 处理客户端的 SQL 请求
- 执行查询、事务等操作

**3. Background Process（后台进程）**
- **Background Writer**：把共享缓冲区里的脏页逐步刷到磁盘
- **Checkpointer**：执行检查点，保证检查点之前的脏页全部落盘
- **WAL Writer**：把 WAL 缓冲区写入 WAL 文件
- **Autovacuum Launcher / Worker**：调度并执行自动 VACUUM、ANALYZE
- **WAL Sender / WAL Receiver**：流复制时分别运行在主库和备库上
- **Archiver**：开启归档时，把写满的 WAL 段拷贝到归档位置
- **Logical Replication Launcher**：管理逻辑复制的订阅进程

> 注意：老资料里常见的 **Stats Collector** 在 PG 15 中已移除，统计信息改为存放在共享内存中。

**内存结构：** 所有进程共享 `shared_buffers`（数据页缓存）、WAL buffers 等共享内存；`work_mem`、`maintenance_work_mem` 是各个后端进程私有的。

**架构图：**
```
客户端
  ↓
Postmaster（监听连接）
  ↓
Backend Process（处理请求）
  ├─ Parser（解析器）
  ├─ Planner（规划器）
  ├─ Executor（执行器）
  └─ Storage（存储）
```

### 3. PostgreSQL 的数据类型有哪些？

**答案：**

**1. 数值类型**
- `SMALLINT`：2 字节整数
- `INTEGER` 或 `INT`：4 字节整数
- `BIGINT`：8 字节整数
- `DECIMAL` 或 `NUMERIC`：精确小数
- `REAL`：单精度浮点数
- `DOUBLE PRECISION`：双精度浮点数
- `SERIAL`：自增整数（INT + 序列）；PG 10+ 更推荐标准写法 `GENERATED ... AS IDENTITY`

**2. 字符串类型**
- `CHAR(n)`：固定长度字符串
- `VARCHAR(n)`：可变长度字符串
- `TEXT`：不限长度文本（单个值最大 1GB）；PG 中 `TEXT` 和 `VARCHAR` 性能相同，`CHAR(n)` 会补空格，一般不推荐使用
- `BYTEA`：二进制数据

**3. 日期时间类型**
- `DATE`：日期
- `TIME`：时间
- `TIMESTAMP`：时间戳
- `TIMESTAMPTZ`：带时区的时间戳（内部统一存成 UTC，读取时按会话时区转换，并不保存时区本身；业务上推荐使用）
- `INTERVAL`：时间间隔

**4. 布尔类型**
- `BOOLEAN` 或 `BOOL`：true/false

**其他常用：** `UUID`（原生类型，PG 13+ 内置 `gen_random_uuid()`）、`ENUM`、`MONEY` 等

**5. 数组类型**
- `INTEGER[]`：整数数组
- `TEXT[]`：文本数组
- 支持多维数组

**6. JSON 类型**
- `JSON`：存储 JSON 数据
- `JSONB`：二进制 JSON（推荐，支持索引）

**7. 网络类型**
- `INET`：IPv4 或 IPv6 地址
- `CIDR`：网络地址
- `MACADDR`：MAC 地址

**8. 几何类型**
- `POINT`：点
- `LINE`：线
- `POLYGON`：多边形
- `CIRCLE`：圆

**9. 范围类型**
- `INT4RANGE`：整数范围
- `TSRANGE`：时间戳范围
- `NUMRANGE`：数值范围

### 4. PostgreSQL 和 MySQL 的主要区别？

**答案：**

**一句话概括：** 两者都是行级 MVCC 的关系型数据库，根本差异在**存储组织方式**：InnoDB 是"聚簇索引 + 原地更新 + undo log"，PostgreSQL 是"堆表 + 追加新版本 + VACUUM 回收"。隔离级别语义、复制方式、运维痛点的差异，大多由这一点延伸出来。

**对比总表**（MySQL 以 8.0 / InnoDB 为准）：

| 维度 | PostgreSQL | MySQL (InnoDB) |
|------|-----------|----------------|
| 表组织 | 堆表（heap），行无序存放 | 聚簇索引，行按主键顺序存放在 B+ 树叶子节点 |
| 索引指向 | 所有索引都指向元组物理位置 `ctid` | 二级索引存主键值，查询需回表 |
| MVCC 实现 | UPDATE = 插入新元组 + 旧元组标记 `xmax`，旧版本留在表里 | 原地更新，旧版本写入 undo log，通过回滚指针串成版本链 |
| 旧版本清理 | VACUUM / autovacuum | 后台 purge 线程清理 undo |
| 默认隔离级别 | READ COMMITTED | REPEATABLE READ |
| 可串行化实现 | SSI（可串行化快照隔离，乐观检测冲突） | 普通 SELECT 自动变成加共享锁的读（悲观加锁） |
| 复制 | WAL 物理流复制；PG 10+ 支持逻辑复制 | binlog 逻辑复制（row / statement / mixed） |
| 连接模型 | 每连接一个进程，一般需要 PgBouncer 做连接池 | 每连接一个线程 |
| DDL | 支持事务性 DDL，可回滚 | DDL 会隐式提交事务；8.0 起单条 DDL 原子，但不能放进事务回滚 |
| 索引类型 | B-tree、Hash、GIN、GiST、SP-GiST、BRIN；支持部分索引、表达式索引、INCLUDE | B+ 树、全文索引、空间索引；8.0.13+ 支持函数索引，不支持部分索引 |
| 数据类型 | 数组、范围类型、JSONB、UUID、inet 等，可自定义类型 | 常规类型 + JSON（5.7+），无数组类型 |
| 全文检索 | 内置 tsvector + GIN，中文需 zhparser / pg_jieba 等扩展 | InnoDB FULLTEXT（5.6+），中文用 ngram 分词（5.7.6+） |
| 自增主键 | SEQUENCE / IDENTITY（序列不受事务回滚影响，会有空洞） | AUTO_INCREMENT |
| 存储引擎 | 单一（PG 12 起提供表访问方法接口） | 可插拔（InnoDB、MyISAM 等） |
| 扩展生态 | Extension 机制：PostGIS、TimescaleDB、pgvector 等 | 插件机制；分库分表中间件生态更成熟 |

**展开 1：存储结构与 MVCC（最常被追问）**

- **InnoDB**：数据就存在主键的 B+ 树里。UPDATE 直接改这条记录，改之前把旧值写进 undo log，记录里的 `DB_ROLL_PTR` 指向旧版本；一致性读沿版本链找到对当前 ReadView 可见的版本。主键要尽量单调递增，否则页分裂严重；二级索引查非索引列要回表。
- **PostgreSQL**：表是无序的堆。UPDATE 不改原元组，而是写一个新元组，旧元组的 `xmax` 设为当前事务 ID。可见性由 `xmin` / `xmax` 加事务快照判断（见第 15 题）。
- **由此带来的差异**：
  - **写放大**：PG 的索引指向物理位置，行一换位置，**所有索引都要跟着更新**。缓解手段是 **HOT（Heap-Only Tuple）**：被更新的列都不在任何索引上、并且同一个页里还有空间时，就不需要更新索引。可以调低 `fillfactor` 给页面留空间，提高 HOT 命中率。InnoDB 只有改到索引列时才动对应的二级索引。
  - **膨胀**：PG 的死元组留在表和索引里，靠 VACUUM 标记成可复用空间（普通 VACUUM 不会把空间还给操作系统，`VACUUM FULL` / `pg_repack` 才会）。长事务会卡住清理，导致表膨胀。InnoDB 的长事务则会导致 undo 堆积（history list length 变大）。
  - **XID 回卷**：PG 的事务 ID 是 32 位，必须定期 freeze 老元组，否则会触发强制的防回卷 VACUUM，极端情况下数据库拒绝写入。这是 PG 特有的运维风险。
  - **主键选择**：InnoDB 对主键是否有序很敏感；PG 是堆表，主键只是一个普通的唯一索引，用随机 UUID 的代价相对小一些（索引本身仍会离散写入）。

**展开 2：隔离级别的语义差异**

- MySQL 默认 **RR**：普通 SELECT 走快照读，事务内结果稳定；`SELECT ... FOR UPDATE`、UPDATE、DELETE 这类**当前读**用 next-key lock（记录锁 + 间隙锁）防止幻读，代价是间隙锁容易引发死锁、降低并发。
- PG 默认 **RC**，每条语句取一次新快照。PG 的 **RR 是快照隔离**，同样不会出现幻读；但如果两个事务并发更新同一行，后提交的那个会报错 `could not serialize access due to concurrent update`，**应用必须重试**。而 MySQL RR 下 UPDATE 读的是最新已提交版本，不报错，但要留意丢失更新这类问题。
- **SERIALIZABLE**：PG 用 SSI，不额外加锁，检测到读写依赖成环就让其中一个事务失败；MySQL 靠给读加锁实现，并发度低。
- PG 不支持真正的 READ UNCOMMITTED，设置后行为等同 RC（见第 12 题）。

**展开 3：复制与 CDC**

- MySQL：binlog 在 server 层，和 InnoDB 的 redo log 之间用两阶段提交保证一致。主从复制和 CDC（Canal、Debezium）都消费 binlog。
- PG：WAL 本身就是 redo 日志，流复制把 WAL 原样发给备库，备库在物理上与主库一致（hot standby 可以只读查询），但要求大版本相同。跨版本迁移、只同步部分表、CDC 用**逻辑复制 / 逻辑解码**（publication/subscription、`pgoutput`、`wal2json`，Debezium 也支持）。

**展开 4：其他高频点**

- **连接**：PG 每个连接一个进程，内存开销大，连接数通常控制在几百个以内，前面放 PgBouncer（事务模式）。MySQL 是线程模型，单机能撑更多连接。
- **事务性 DDL**：PG 可以 `BEGIN; ALTER ...; ROLLBACK;`，适合把迁移脚本整体包在一个事务里；`CREATE INDEX CONCURRENTLY` 等少数语句例外。MySQL 的 DDL 会隐式提交事务，在线改表通常借助 Online DDL 或 gh-ost / pt-osc。
- **SQL 能力**：窗口函数、CTE 两边都有（MySQL 8.0 起支持）；PG 还有 `RETURNING`、`ON CONFLICT`、`LATERAL`、`FILTER`、物化视图、部分索引等。MySQL 对应的写法是 `INSERT ... ON DUPLICATE KEY UPDATE`。

**选型建议（面试回答模板）：**
- **MySQL**：互联网高并发 OLTP、以主键 / 简单查询为主、需要成熟的分库分表方案和 DBA 生态。
- **PostgreSQL**：复杂查询和分析、需要丰富的数据类型（JSONB、数组、GIS、向量）、需要严格的事务语义或事务性 DDL、希望用扩展满足需求而不是再引入新的组件。
- 补一句经验：**PG 的运维重点是 VACUUM、膨胀和连接池；MySQL 的运维重点是主键设计、间隙锁死锁和大表 DDL。** 能答出这一句，说明真正用过两者。

---

## SQL 基础

### 5. PostgreSQL 的窗口函数有哪些？

**答案：**
窗口函数（Window Function）允许在查询结果的行上进行计算，而不需要分组。

**常用窗口函数：**

**1. 排名函数**
```sql
-- ROW_NUMBER()：行号
SELECT name, salary, ROW_NUMBER() OVER (ORDER BY salary DESC) as rank
FROM employees;

-- RANK()：排名（相同值相同排名，跳过后续排名）
SELECT name, salary, RANK() OVER (ORDER BY salary DESC) as rank
FROM employees;

-- DENSE_RANK()：密集排名（相同值相同排名，不跳过）
SELECT name, salary, DENSE_RANK() OVER (ORDER BY salary DESC) as rank
FROM employees;
```

**2. 聚合函数**
```sql
-- 累计求和
SELECT date, amount, 
       SUM(amount) OVER (ORDER BY date) as running_total
FROM sales;

-- 移动平均
SELECT date, amount,
       AVG(amount) OVER (ORDER BY date ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) as moving_avg
FROM sales;
```

**3. 偏移函数**
```sql
-- LAG()：前一行
SELECT date, amount,
       LAG(amount) OVER (ORDER BY date) as prev_amount
FROM sales;

-- LEAD()：后一行
SELECT date, amount,
       LEAD(amount) OVER (ORDER BY date) as next_amount
FROM sales;

-- FIRST_VALUE()：第一行
SELECT name, salary,
       FIRST_VALUE(salary) OVER (PARTITION BY department ORDER BY salary DESC) as max_salary
FROM employees;
```

**窗口子句：**
```sql
-- PARTITION BY：分区
SELECT name, department, salary,
       AVG(salary) OVER (PARTITION BY department) as dept_avg
FROM employees;

-- ORDER BY：排序
SELECT name, salary,
       SUM(salary) OVER (ORDER BY salary DESC) as cumulative
FROM employees;

-- ROWS/RANGE：范围
SELECT date, amount,
       SUM(amount) OVER (ORDER BY date ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) as total
FROM sales;
```

### 6. PostgreSQL 的 CTE（公共表表达式）是什么？

**答案：**
CTE（Common Table Expression，公共表表达式）是一个临时的命名结果集，可以在查询中多次引用。

**基本语法：**
```sql
WITH cte_name AS (
    SELECT ...
)
SELECT * FROM cte_name;
```

**示例：**
```sql
-- 简单 CTE
WITH high_salary AS (
    SELECT * FROM employees WHERE salary > 100000
)
SELECT * FROM high_salary;

-- 多个 CTE
WITH 
    dept_stats AS (
        SELECT department, AVG(salary) as avg_salary
        FROM employees
        GROUP BY department
    ),
    high_dept AS (
        SELECT department FROM dept_stats WHERE avg_salary > 50000
    )
SELECT e.* FROM employees e
JOIN high_dept h ON e.department = h.department;
```

**递归 CTE：**
```sql
-- 递归查询组织架构
WITH RECURSIVE org_tree AS (
    -- 基础查询
    SELECT id, name, parent_id, 1 as level
    FROM organizations
    WHERE parent_id IS NULL
    
    UNION ALL
    
    -- 递归查询
    SELECT o.id, o.name, o.parent_id, ot.level + 1
    FROM organizations o
    JOIN org_tree ot ON o.parent_id = ot.id
)
SELECT * FROM org_tree;
```

**优势：**
- **可读性**：复杂查询更易理解
- **可重用**：同一 CTE 可多次引用
- **递归**：支持递归查询

**高频追问：CTE 会影响性能吗？**
- PG 12 之前，CTE 总是被**物化**（先单独算完再使用），是一道"优化屏障"，外层的过滤条件推不进去，常常导致性能问题。
- PG 12 起，非递归、无副作用、且只被引用一次的 CTE 默认会被**内联**进外层查询；也可以用 `WITH x AS MATERIALIZED (...)` / `NOT MATERIALIZED` 显式控制。

### 7. PostgreSQL 的数组操作有哪些？

**答案：**
PostgreSQL 原生支持数组类型和丰富的数组操作。

**数组创建：**
```sql
-- 创建数组
CREATE TABLE products (
    id SERIAL PRIMARY KEY,
    name TEXT,
    tags TEXT[]
);

-- 插入数组
INSERT INTO products (name, tags) 
VALUES ('Laptop', ARRAY['electronics', 'computers', 'portable']);
```

**数组操作：**
```sql
-- 访问元素（从 1 开始）
SELECT tags[1] FROM products;

-- 数组长度
SELECT array_length(tags, 1) FROM products;

-- 包含检查：任一元素等于该值
SELECT * FROM products WHERE 'electronics' = ANY(tags);

-- 数组包含 / 重叠（可以走 GIN 索引，= ANY 不行）
SELECT * FROM products WHERE tags @> ARRAY['electronics', 'portable'];  -- 同时包含这两个
SELECT * FROM products WHERE tags && ARRAY['electronics', 'books'];     -- 至少包含一个

-- 注意：= ALL(tags) 的含义是"数组中每个元素都等于该值"，不是包含检查

-- 数组连接
SELECT array_cat(ARRAY[1,2], ARRAY[3,4]);  -- {1,2,3,4}

-- 数组去重
SELECT array(SELECT DISTINCT unnest(tags)) FROM products;
```

**数组函数：**
```sql
-- unnest()：展开数组
SELECT unnest(tags) FROM products;

-- array_agg()：聚合为数组
SELECT department, array_agg(name) FROM employees GROUP BY department;

-- array_remove()：移除元素
SELECT array_remove(tags, 'electronics') FROM products;
```

### 8. PostgreSQL 的 JSON 操作有哪些？

**答案：**
PostgreSQL 支持 JSON 和 JSONB 两种类型：
- `JSON`：原样保存文本，保留空格、键顺序和重复键，每次查询都要重新解析。
- `JSONB`：写入时解析成二进制格式，会去掉重复键、不保证键顺序；写入稍慢，但查询快，并且支持 GIN 索引。**绝大多数场景用 JSONB。**

**JSON 操作符：**
```sql
-- ->：获取 JSON 对象字段（返回 JSON）
SELECT data->'name' FROM users;

-- ->>：获取 JSON 对象字段（返回文本）
SELECT data->>'name' FROM users;

-- ->：获取数组元素
SELECT data->0 FROM users;

-- #>：路径查询
SELECT data#>'{address,city}' FROM users;

-- #>>：路径查询（返回文本）
SELECT data#>>'{address,city}' FROM users;
```

**JSON 函数：**
```sql
-- jsonb_set()：设置值
UPDATE users SET data = jsonb_set(data, '{age}', '25');

-- jsonb_insert()：插入值
UPDATE users SET data = jsonb_insert(data, '{email}', '"user@example.com"');

-- 删除键：用 - 操作符（PG 没有 jsonb_delete 函数）
UPDATE users SET data = data - 'old_field';

-- 删除嵌套路径：#- 操作符
UPDATE users SET data = data #- '{address,zip}';

-- jsonb_pretty()：格式化
SELECT jsonb_pretty(data) FROM users;
```

**JSON 查询：**
```sql
-- @>：包含
SELECT * FROM users WHERE data @> '{"age": 25}';

-- ?：键存在
SELECT * FROM users WHERE data ? 'email';

-- ?&：所有键存在
SELECT * FROM users WHERE data ?& ARRAY['name', 'age'];

-- ?|：任一键存在
SELECT * FROM users WHERE data ?| ARRAY['email', 'phone'];
```

**JSON 索引：**
```sql
-- GIN 索引（默认 jsonb_ops，支持 @>、?、?&、?|）
CREATE INDEX idx_data ON users USING GIN (data);

-- jsonb_path_ops：只支持 @>，但索引更小、更快
CREATE INDEX idx_data_path ON users USING GIN (data jsonb_path_ops);

-- 表达式索引
CREATE INDEX idx_email ON users ((data->>'email'));
```

---

## 索引详解

### 9. PostgreSQL 有哪些索引类型？

**答案：**

**1. B-Tree 索引（默认）**
- 最常用的索引类型
- 支持等值查询、范围查询、排序
- 适用于大多数场景

```sql
CREATE INDEX idx_name ON users(name);
```

**2. Hash 索引**
- 只支持等值查询
- 不支持范围查询、排序，也不能建唯一索引
- PG 10 之前不写 WAL（崩溃后需要重建、也不能复制），PG 10 起才可放心使用
- 实际中 B-Tree 的等值查询也很快，Hash 索引只在长字符串等值查询时有体积优势

```sql
CREATE INDEX idx_email ON users USING HASH (email);
```

**3. GiST 索引（Generalized Search Tree）**
- 支持多种数据类型（几何、全文搜索、范围等）
- 可扩展的索引框架

```sql
CREATE INDEX idx_location ON places USING GIST (location);
```

**4. GIN 索引（Generalized Inverted Index）**
- 适用于数组、JSONB、全文搜索
- 支持包含查询

```sql
CREATE INDEX idx_tags ON products USING GIN (tags);
CREATE INDEX idx_data ON users USING GIN (data);
```

**5. SP-GiST 索引（Space-Partitioned GiST）**
- 支持空间划分类的非平衡树结构（四叉树、k-d 树、基数树）
- 适用于点、IP 地址、文本前缀等分布不均匀的数据

```sql
CREATE INDEX idx_range ON events USING SPGIST (time_range);
```

**6. BRIN 索引（Block Range Index）**
- 只为每一组连续数据块（默认 128 个页）记录最小 / 最大值
- 适用于数据的物理顺序与列值高度相关的场景，例如按时间追加写入的日志、时序表
- 索引极小（可能只有 B-Tree 的千分之一），但精度低：命中的块需要逐行复查

```sql
CREATE INDEX idx_created ON orders USING BRIN (created_at);
```

### 10. PostgreSQL 的索引特性有哪些？

**答案：**

**1. 部分索引（Partial Index）**
```sql
-- 只为活跃用户创建索引
CREATE INDEX idx_active_users ON users(name) WHERE status = 'active';
```

**2. 表达式索引（Expression Index）**
```sql
-- 为表达式创建索引
CREATE INDEX idx_lower_name ON users(LOWER(name));
CREATE INDEX idx_json_email ON users((data->>'email'));
```

**3. 唯一索引**
```sql
CREATE UNIQUE INDEX idx_unique_email ON users(email);
```

**4. 多列索引（复合索引）**
```sql
CREATE INDEX idx_name_age ON users(name, age);
```

**5. 覆盖索引（Covering Index / INCLUDE）**
```sql
-- PostgreSQL 11+ 支持
CREATE INDEX idx_name_include_email ON users(name) INCLUDE (email);
```

**6. 并发创建索引**
```sql
-- 不阻塞写操作
CREATE INDEX CONCURRENTLY idx_name ON users(name);
```

### 11. PostgreSQL 索引的使用策略是什么？

**答案：**

**索引选择：**
- **B-Tree**：默认选择，适用于大多数场景
- **Hash**：等值查询，不支持范围查询
- **GIN**：数组、JSONB、全文搜索
- **GiST**：几何数据、范围数据
- **BRIN**：有序数据、时间序列

**索引优化：**
```sql
-- 分析索引使用情况
SELECT schemaname, tablename, indexname, idx_scan, idx_tup_read, idx_tup_fetch
FROM pg_stat_user_indexes
ORDER BY idx_scan;

-- 查找未使用的索引
SELECT schemaname, tablename, indexname
FROM pg_stat_user_indexes
WHERE idx_scan = 0;
```

---

## 事务与锁

### 12. PostgreSQL 的隔离级别有哪些？

**答案：**
PostgreSQL 支持 SQL 标准定义的四种隔离级别。

**1. READ UNCOMMITTED（读未提交）**
- PostgreSQL 实际上不支持此级别
- 会自动提升为 READ COMMITTED

**2. READ COMMITTED（读已提交，默认）**
- **每条语句**开始时取一个新快照
- 避免脏读
- 可能出现不可重复读和幻读

**3. REPEATABLE READ（可重复读）**
- **事务第一条语句**开始时取快照，整个事务都用它，本质是快照隔离（SI）
- 避免脏读、不可重复读，**也不会出现幻读**（比 SQL 标准要求的更严格）
- 并发更新同一行时，后提交的事务会报 `could not serialize access due to concurrent update`，应用需要重试
- 仍可能出现**写偏斜（write skew）**：两个事务各自读到对方修改前的数据，然后分别写入不同的行

**4. SERIALIZABLE（串行化）**
- 基于 **SSI（可串行化快照隔离）**：在快照隔离的基础上跟踪读写依赖，发现可能违反串行化时让其中一个事务失败
- 能避免包括写偏斜在内的所有异常，不靠阻塞，而是靠失败 + 重试
- 开销来自谓词锁跟踪和失败重试，事务越短、冲突越少，代价越小

**设置隔离级别：**
```sql
-- 事务级别（在事务内、第一条查询之前执行）
BEGIN;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

-- 或者开启事务时直接指定
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;

-- 会话级别（之后该会话的所有事务都生效）
SET SESSION CHARACTERISTICS AS TRANSACTION ISOLATION LEVEL REPEATABLE READ;
-- 等价于
SET default_transaction_isolation = 'repeatable read';
```

### 13. PostgreSQL 的锁有哪些类型？

**答案：**

**1. 表级锁**
- **ACCESS SHARE**：SELECT 时自动获取
- **ROW SHARE**：SELECT FOR UPDATE/SHARE
- **ROW EXCLUSIVE**：INSERT/UPDATE/DELETE
- **SHARE UPDATE EXCLUSIVE**：VACUUM（非 FULL）、ANALYZE、CREATE INDEX CONCURRENTLY
- **SHARE**：CREATE INDEX（非 CONCURRENTLY），会阻塞写
- **SHARE ROW EXCLUSIVE**：CREATE TRIGGER、部分 ALTER TABLE
- **EXCLUSIVE**：REFRESH MATERIALIZED VIEW CONCURRENTLY，只允许并发读
- **ACCESS EXCLUSIVE**：DROP TABLE、TRUNCATE、VACUUM FULL、CLUSTER、大多数 ALTER TABLE；会阻塞包括 SELECT 在内的所有操作

> 线上做 DDL 的坑：ACCESS EXCLUSIVE 锁要排队等前面的长事务结束，而它排队期间又会阻塞后面所有新的查询，容易引发雪崩。建议先设置 `SET lock_timeout = '3s'` 再执行 DDL，拿不到锁就失败重试。

**2. 行级锁**（普通 SELECT 不加行锁）
- **FOR UPDATE**：最强的排他锁；DELETE、修改唯一键列的 UPDATE、`SELECT ... FOR UPDATE` 会获取
- **FOR NO KEY UPDATE**：不修改键列的普通 UPDATE 获取；不阻塞 FOR KEY SHARE
- **FOR SHARE**：`SELECT ... FOR SHARE` 获取，阻止其他事务修改该行
- **FOR KEY SHARE**：外键检查时获取，只阻止删除行或修改键列

> 行锁信息记录在元组头（xmax）里，而不是内存锁表中，所以 PG 不存在"行锁升级为表锁"的问题。

**3. 咨询锁（Advisory Lock）**
```sql
-- 应用级锁
SELECT pg_advisory_lock(123);
-- 执行操作
SELECT pg_advisory_unlock(123);
```

**查看锁：**
```sql
-- 查看当前锁
SELECT * FROM pg_locks;

-- 查看谁在阻塞谁（PG 9.6+）
SELECT pid,
       pg_blocking_pids(pid) AS blocked_by,
       state,
       now() - query_start AS duration,
       query
FROM pg_stat_activity
WHERE cardinality(pg_blocking_pids(pid)) > 0;
```

### 14. PostgreSQL 如何处理死锁？

**答案：**

**死锁检测：**
- 等锁超过 `deadlock_timeout`（默认 1s）后，才会触发死锁检测（检测有开销，所以不是一等锁就查）
- 检测到等待环后，中止其中一个事务，其余事务继续执行
- 被中止的事务报错：`ERROR: deadlock detected`

**死锁示例：**
```sql
-- 事务 A
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;

-- 事务 B（同时执行）
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 2;
UPDATE accounts SET balance = balance + 100 WHERE id = 1;
COMMIT;
```

**避免死锁：**
- **按相同顺序访问资源**：所有事务按相同顺序访问表/行
- **减少事务时间**：尽快提交事务
- **使用咨询锁**：应用层控制锁顺序

---

## MVCC 机制

### 15. PostgreSQL 的 MVCC 是什么？

**答案：**
MVCC（Multi-Version Concurrency Control，多版本并发控制）是 PostgreSQL 实现高并发的核心机制。

**工作原理：**
- 每个事务看到数据库的一个快照
- 更新操作创建新版本，不直接修改旧数据
- 旧版本数据保留，直到不再需要

**优势：**
- **读不阻塞写**：读操作读取快照，不阻塞写操作
- **写不阻塞读**：写操作创建新版本，不阻塞读操作
- **高并发**：减少锁竞争

**实现机制：**

**1. 系统列**
- `xmin`：插入该行的事务 ID
- `xmax`：删除或更新该行（产生新版本）的事务 ID，加行锁时也会写入；为 0 表示没有被删除、更新或锁定
- `ctid`：行的物理位置

**2. 事务快照**
- RC 下每条语句取一个快照，RR / SERIALIZABLE 下整个事务共用一个快照
- 快照包含：`xmin`（最早仍活跃的事务 ID）、`xmax`（下一个将分配的事务 ID）、`xip`（取快照时仍活跃的事务列表）

**3. 可见性判断（简化）**

一个元组对当前快照可见，需要**同时满足**：
- 插入它的事务（`xmin`）对快照可见：已提交，且不在快照的活跃列表里、也不晚于快照；或者就是当前事务自己插入的
- 删除 / 更新它的事务（`xmax`）对快照不可见：`xmax` 为 0、已回滚、在快照时尚未提交，或者只是加了行锁

事务是否提交从 `pg_xact`（旧称 clog）中查询，结果会以 hint bits 的形式缓存在元组头里。

### 16. PostgreSQL 的 VACUUM 是什么？

**答案：**
VACUUM 用于清理 MVCC 产生的死元组（Dead Tuples）。

**问题：**
- 更新和删除操作产生死元组
- 死元组占用空间，影响性能
- 需要定期清理

**VACUUM 类型：**

**1. VACUUM**
```sql
-- 普通 VACUUM，不阻塞读写
VACUUM;
VACUUM table_name;
```
- 把死元组占用的空间标记为可复用（记录在 FSM 空闲空间映射中）
- 更新可见性映射（VM），让 Index Only Scan 生效
- 冻结（freeze）足够老的元组，防止事务 ID 回卷
- 一般不把空间还给操作系统，只有表末尾整页都为空时才会截断归还
- **不会**更新优化器统计信息，那是 ANALYZE 做的事

**2. VACUUM FULL**
```sql
-- 完全 VACUUM，阻塞读写
VACUUM FULL;
VACUUM FULL table_name;
```
- 把整张表重写一遍，回收空间给操作系统
- 持有 ACCESS EXCLUSIVE 锁，期间表完全不可读写，还需要额外一份表大小的磁盘空间
- 线上一般用 `pg_repack` 代替，它只需要短暂加锁

**3. VACUUM ANALYZE**
```sql
-- VACUUM 并更新统计信息
VACUUM ANALYZE;
```
- 执行 VACUUM 并更新统计信息
- 帮助查询规划器选择更好的执行计划

**自动 VACUUM（Autovacuum）：**
```sql
-- 查看 autovacuum 配置
SHOW autovacuum;

-- 配置 autovacuum（大表建议调小比例，避免死元组堆积太多才触发）
ALTER TABLE users SET (autovacuum_vacuum_scale_factor = 0.1);

-- 查看哪些表死元组多、上次 autovacuum 是什么时候
SELECT relname, n_live_tup, n_dead_tup, last_autovacuum
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC
LIMIT 10;
```

**高频追问：**
- **长事务为什么危害大？** VACUUM 只能清理对所有活跃事务都不可见的死元组。一个长事务（包括 `idle in transaction` 状态的连接）会让全库的死元组都清理不掉，导致表膨胀。
- **事务 ID 回卷（wraparound）：** XID 只有 32 位，大约 21 亿个事务后就会回卷。VACUUM 会把足够老的元组标记为 frozen；如果一直没冻结，PG 会强制执行防回卷 VACUUM，最坏情况下拒绝新的写入。

---

## 存储机制

### 17. PostgreSQL 的存储结构是什么？

**答案：**

**逻辑层次：** 集群（Cluster，一个实例）→ 数据库（Database）→ 模式（Schema）→ 表 / 索引等对象

**1. 数据库（Database）**
- 一个实例下可以有多个数据库，彼此隔离
- 一条 SQL 不能直接跨库查询，需要借助 `postgres_fdw` / `dblink`

**2. 模式（Schema）**
- 数据库内的命名空间，默认是 `public`
- 同一个连接里可以跨 schema 查询，常用来做多租户或模块隔离

**3. 表空间（Tablespace）**
- 物理概念，对应文件系统上的一个目录，用来把某些表 / 索引放到指定磁盘上
- 与逻辑层次正交：同一个库里的不同表可以放在不同表空间

**4. 数据文件**
- 每个表 / 索引对应 `$PGDATA/base/<库 OID>/<relfilenode>` 文件
- 单个文件最大 1GB（编译期参数），超过后拆成 `.1`、`.2` 等分段文件
- 另有 `_fsm`（空闲空间映射）和 `_vm`（可见性映射）两个附属文件

**5. 页面（Page）**
- 数据文件由页面组成，默认 8KB（编译期参数）
- 页面是 I/O 和缓存的基本单位；一行数据不能跨页存储

**6. 元组（Tuple）**
- 页面中存储元组（行）
- 元组包含数据和系统列

### 18. PostgreSQL 的 TOAST 是什么？

**答案：**
TOAST（The Oversized-Attribute Storage Technique）用于存储大对象。

**问题：**
- PostgreSQL 页面大小固定（8KB），一行数据不能跨页
- 大字段（如 TEXT、BYTEA、JSONB）可能让一行超出页面大小

**TOAST 机制：**
- 一行超过约 **2KB**（`TOAST_TUPLE_THRESHOLD`）时触发
- 先尝试压缩（默认 pglz，PG 14+ 可选 lz4）；压缩后还是太大，就切块存到该表对应的 TOAST 表中，原行里只留一个指针
- 对应用完全透明；单个字段最大 1GB
- 查询时如果不需要这些大字段就不会去读 TOAST 表，所以避免 `SELECT *` 对宽表的收益很明显

**TOAST 策略：**
- **PLAIN**：不允许压缩或行外存储
- **EXTENDED**：允许压缩和行外存储（默认）
- **EXTERNAL**：允许行外存储，不允许压缩
- **MAIN**：允许压缩，行外存储只作为最后手段

```sql
-- 查看某张表对应的 TOAST 表
SELECT reltoastrelid::regclass FROM pg_class WHERE relname = 'users';

-- 设置 TOAST 策略
ALTER TABLE users ALTER COLUMN description SET STORAGE EXTENDED;
```

---

## 性能优化

### 19. 如何优化 PostgreSQL 查询性能？

**答案：**

**1. 使用 EXPLAIN 分析**
```sql
-- 查看执行计划
EXPLAIN SELECT * FROM users WHERE name = 'John';

-- 查看实际执行时间（注意：ANALYZE 会真正执行语句，分析 DML 时要包在事务里回滚）
EXPLAIN ANALYZE SELECT * FROM users WHERE name = 'John';

BEGIN;
EXPLAIN ANALYZE UPDATE users SET name = 'x' WHERE id = 1;
ROLLBACK;

-- 查看详细信息
EXPLAIN (ANALYZE, BUFFERS, VERBOSE) SELECT * FROM users WHERE name = 'John';
```

**2. 创建合适的索引**
```sql
-- 为 WHERE 条件创建索引
CREATE INDEX idx_name ON users(name);

-- 为 JOIN 条件创建索引
CREATE INDEX idx_user_id ON orders(user_id);

-- 为排序创建索引
CREATE INDEX idx_created ON orders(created_at DESC);
```

**3. 优化查询**
```sql
-- 避免 SELECT *
SELECT id, name FROM users;

-- 深分页用键集分页，不用大 OFFSET（OFFSET 会扫描并丢弃前面所有行）
SELECT * FROM orders WHERE id > 100000 ORDER BY id LIMIT 20;

-- IN (子查询) 和 EXISTS 在 PG 中通常都会被优化成半连接，性能基本一样；
-- 真正要避免的是 NOT IN：子查询结果里只要有 NULL，整个条件就返回空，而且无法优化成反连接
SELECT * FROM users u
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id);
```

**4. 统计信息更新**
```sql
-- 手动更新统计信息
ANALYZE users;

-- 配置自动 ANALYZE
ALTER TABLE users SET (autovacuum_analyze_scale_factor = 0.1);
```

**5. 连接池**
- 使用 PgBouncer 或 pgpool
- 减少连接开销

### 20. PostgreSQL 的配置优化有哪些？

**答案：**

**内存配置：**
```ini
# postgresql.conf

# 共享内存
shared_buffers = 256MB          # 建议为内存的 25%

# 工作内存
work_mem = 4MB                   # 每个排序 / 哈希节点各自可用的内存，一条复杂查询可能用到好几份，不要设得太大

# 维护工作内存
maintenance_work_mem = 64MB      # VACUUM、CREATE INDEX 等

# 有效缓存大小
effective_cache_size = 1GB       # 只是给优化器的估算值，并不实际分配内存；建议设为内存的 50%~75%
```

**WAL 配置：**
```ini
# WAL 级别
wal_level = replica              # minimal, replica, logical

# WAL 大小
max_wal_size = 1GB
min_wal_size = 80MB

# 检查点
checkpoint_timeout = 5min
checkpoint_completion_target = 0.9
```

**查询规划器：**
```ini
# 随机页面成本
random_page_cost = 1.1           # SSD 建议 1.1，HDD 建议 4.0

# CPU 成本
cpu_tuple_cost = 0.01
cpu_index_tuple_cost = 0.005
cpu_operator_cost = 0.0025
```

---

## 主从复制

### 21. PostgreSQL 的主从复制是什么？

**答案：**
PostgreSQL 支持流复制（Streaming Replication），实现主从数据同步。

**复制类型：**

**1. 物理复制（Physical Replication）**
- 复制 WAL 日志
- 主从数据完全一致
- 只读从库

**2. 逻辑复制（Logical Replication）**
- 复制逻辑变更（基于发布 / 订阅：publication / subscription，PG 10+）
- 可以选择性复制表，订阅端可读写
- 支持不同大版本之间复制，常用于不停机升级
- 不复制 DDL，表结构需要两边自己保持一致

**配置主从复制：**

**主库配置（postgresql.conf）：**
```ini
wal_level = replica
max_wal_senders = 10
wal_keep_size = 1GB        # PG 13+；老版本为 wal_keep_segments（已移除）
# 更推荐使用复制槽（replication slot），主库会保留备库还没消费的 WAL，
# 但备库长时间掉线会导致主库 WAL 堆积撑满磁盘，需要监控
```

**主库配置（pg_hba.conf）：**
```
host replication replica 192.168.1.100/32 scram-sha-256
```

**从库配置：**
```bash
# 基础备份；-R 会自动生成 standby.signal 并写入 primary_conninfo
pg_basebackup -h master_host -D /var/lib/postgresql/data -U replica -P -R

# 手动配置时（PG 12+）：在 postgresql.conf 中设置
#   primary_conninfo = 'host=master_host port=5432 user=replica'
# 然后在数据目录下创建空文件 standby.signal
# PG 11 及以前写在 recovery.conf 里，PG 12 起该文件已废弃
```

### 22. PostgreSQL 的流复制延迟如何处理？

**答案：**

**延迟原因：**
- 网络带宽或延迟
- 从库磁盘 / CPU 跟不上（回放是单进程的）
- 主库瞬时产生大量 WAL（批量导入、大表 DDL）
- 从库上的长查询与回放冲突：回放会等待查询结束，最多等 `max_standby_streaming_delay`

**解决方案：**
- **同步复制**：`synchronous_standby_names` + `synchronous_commit`（`on` 保证不丢数据，`remote_apply` 还能保证主库提交后从库立刻能读到），代价是写延迟增加
- **提升从库性能**：增加硬件资源
- **优化网络**：使用内网，减少延迟
- **监控延迟**：使用 `pg_stat_replication` 监控

```sql
-- 主库上查看：各阶段字节差 + PG 10+ 自带的时间延迟
SELECT client_addr, state, sync_state,
       pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS replay_lag_bytes,
       write_lag, flush_lag, replay_lag
FROM pg_stat_replication;

-- 从库上查看：距离最后一次回放的事务过了多久
SELECT now() - pg_last_xact_replay_timestamp() AS replay_delay;
```

---

## 高级特性

### 23. PostgreSQL 的扩展（Extension）是什么？

**答案：**
PostgreSQL 支持扩展（Extension），可以添加新功能。

**常用扩展：**

**1. PostGIS（地理空间）**
```sql
CREATE EXTENSION postgis;
```

**2. pg_trgm（三元组模糊匹配）**
```sql
-- 加速 LIKE '%xxx%' / ILIKE 和相似度查询，不是分词意义上的全文搜索
CREATE EXTENSION pg_trgm;
CREATE INDEX idx_name_trgm ON users USING GIN (name gin_trgm_ops);
SELECT * FROM users WHERE name ILIKE '%john%';
```

**3. hstore（键值对）**
```sql
CREATE EXTENSION hstore;
CREATE TABLE products (id SERIAL, attributes HSTORE);
```

**4. UUID 生成**
```sql
-- PG 13+ 内置，不需要扩展
SELECT gen_random_uuid();

-- 老版本可以用 uuid-ossp 扩展
CREATE EXTENSION "uuid-ossp";
SELECT uuid_generate_v4();
```

**5. pgcrypto（加密）**
```sql
CREATE EXTENSION pgcrypto;
SELECT crypt('password', gen_salt('bf'));
```

**6. pg_stat_statements（SQL 统计，线上必装）**：见第 28 题

**7. 其他热门扩展**：`pgvector`（向量检索）、`TimescaleDB`（时序）、`Citus`（分布式）、`postgres_fdw`（访问外部 PG）

### 24. PostgreSQL 的全文搜索是什么？

**答案：**
PostgreSQL 内置全文搜索功能，支持中文搜索（需要配置）。

**基本使用：**
```sql
-- 创建全文搜索索引
CREATE TABLE documents (
    id SERIAL PRIMARY KEY,
    title TEXT,
    content TEXT
);

-- 添加全文搜索列：PG 12+ 用生成列自动维护，不需要手动 UPDATE 或写触发器
-- 注意用 coalesce，否则任一字段为 NULL 时整个拼接结果都是 NULL
ALTER TABLE documents ADD COLUMN search_vector tsvector
    GENERATED ALWAYS AS (
        to_tsvector('english', coalesce(title, '') || ' ' || coalesce(content, ''))
    ) STORED;
CREATE INDEX idx_search ON documents USING GIN (search_vector);

-- 搜索
SELECT * FROM documents 
WHERE search_vector @@ to_tsquery('english', 'postgresql & database');
```

**中文全文搜索：**
```sql
-- 使用 zhparser（需要安装）
CREATE EXTENSION zhparser;
CREATE TEXT SEARCH CONFIGURATION chinese_zh (PARSER = zhparser);
ALTER TEXT SEARCH CONFIGURATION chinese_zh ADD MAPPING FOR n,v,a,i,e,l WITH simple;

-- 使用
SELECT * FROM documents 
WHERE to_tsvector('chinese_zh', content) @@ to_tsquery('chinese_zh', '数据库');
```

### 25. PostgreSQL 的分区表是什么？

**答案：**
PostgreSQL 10+ 支持原生分区表。

**分区类型：**

**1. 范围分区（Range Partitioning）**
```sql
CREATE TABLE orders (
    id SERIAL,
    order_date DATE,
    amount DECIMAL
) PARTITION BY RANGE (order_date);

CREATE TABLE orders_2024_01 PARTITION OF orders
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');
CREATE TABLE orders_2024_02 PARTITION OF orders
    FOR VALUES FROM ('2024-02-01') TO ('2024-03-01');
```

**2. 列表分区（List Partitioning）**
```sql
CREATE TABLE users (
    id SERIAL,
    region TEXT,
    name TEXT
) PARTITION BY LIST (region);

CREATE TABLE users_north PARTITION OF users
    FOR VALUES IN ('beijing', 'tianjin');
CREATE TABLE users_south PARTITION OF users
    FOR VALUES IN ('guangzhou', 'shenzhen');
```

**3. 哈希分区（Hash Partitioning）**
```sql
CREATE TABLE products (
    id SERIAL,
    name TEXT
) PARTITION BY HASH (id);

CREATE TABLE products_0 PARTITION OF products
    FOR VALUES WITH (MODULUS 4, REMAINDER 0);
CREATE TABLE products_1 PARTITION OF products
    FOR VALUES WITH (MODULUS 4, REMAINDER 1);
```

**优势：**
- **查询性能**：分区剪枝，只扫描相关分区（条件里要带上分区键）
- **维护方便**：删除历史数据直接 `DROP` / `DETACH` 分区，比 `DELETE` 快得多，也不产生死元组
- **并行查询**：不同分区可以并行扫描

**注意事项（高频追问）：**
- 主键和唯一约束**必须包含分区键**，例如上面的 orders 只能定义 `PRIMARY KEY (id, order_date)`
- PG 11+ 支持默认分区 `PARTITION OF orders DEFAULT`，用来兜底没有匹配分区的数据
- 分区数量过多（上千个）会让规划时间和内存开销明显上升；新分区通常用 `pg_partman` 或定时任务提前创建

---

## 常见问题与解决方案

### 26. PostgreSQL 连接数过多怎么办？

**答案：**

**查看连接数：**
```sql
-- 当前连接数
SELECT count(*) FROM pg_stat_activity;

-- 最大连接数
SHOW max_connections;

-- 按数据库统计
SELECT datname, count(*) FROM pg_stat_activity GROUP BY datname;
```

**解决方案：**
- **使用连接池（首选）**：PgBouncer 用 transaction 模式，几千个客户端连接可以复用几十个数据库连接
- **谨慎增加 max_connections**：需要重启；每个连接都是一个进程，连接数太多会因内存和上下文切换拖慢整体性能
- **清理异常连接**：设置 `idle_in_transaction_session_timeout`，自动断开开启事务后长时间不动的连接；必要时用 `pg_terminate_backend(pid)` 手动断开
- **优化应用**：缩短事务，避免在事务里做 RPC 等耗时操作

### 27. PostgreSQL 如何备份和恢复？

**答案：**

**1. pg_dump（逻辑备份）**
```bash
# 备份单个数据库
pg_dump -h localhost -U postgres -d mydb > backup.sql

# 备份所有数据库
pg_dumpall -h localhost -U postgres > all_backup.sql

# 自定义格式（自带压缩，可用 pg_restore 选择性、并行恢复，推荐）
pg_dump -h localhost -U postgres -d mydb -Fc -f backup.dump
```

**2. 恢复**
```bash
# 纯 SQL 格式的备份用 psql 恢复
psql -h localhost -U postgres -d mydb < backup.sql

# 自定义格式（-Fc）或目录格式（-Fd）的备份用 pg_restore，-j 指定并行度
pg_restore -h localhost -U postgres -d mydb -j 4 backup.dump
```

**3. 物理备份 + WAL 归档（支持 PITR 时间点恢复）**
```bash
# 基础备份
pg_basebackup -h localhost -D /backup/base -U replica -P -Ft -z

# postgresql.conf 开启 WAL 归档
#   archive_mode = on
#   archive_command = 'cp %p /backup/wal/%f'

# 恢复到指定时间点（PG 12+）：解压基础备份，然后配置
#   restore_command = 'cp /backup/wal/%f %p'
#   recovery_target_time = '2026-01-01 12:00:00'
# 再创建 recovery.signal，启动实例
```

**怎么选：** 逻辑备份适合小库、跨版本迁移、单表恢复；物理备份 + 归档适合大库，能恢复到任意时间点。生产环境常用 pgBackRest、Barman、WAL-G 等工具来管理。

### 28. PostgreSQL 如何监控性能？

**答案：**

**1. pg_stat_* 视图**
```sql
-- 表统计
SELECT * FROM pg_stat_user_tables;

-- 索引统计
SELECT * FROM pg_stat_user_indexes;

-- 数据库统计
SELECT * FROM pg_stat_database;

-- 当前活动会话、长事务
SELECT pid, state, now() - xact_start AS xact_duration, query
FROM pg_stat_activity
WHERE state <> 'idle'
ORDER BY xact_start;
```

**2. pg_stat_statements（需要启用）**
```sql
-- 1. postgresql.conf 中配置后重启：
--    shared_preload_libraries = 'pg_stat_statements'
-- 2. 在需要的库里创建扩展
CREATE EXTENSION pg_stat_statements;

-- 查看总耗时最高的 SQL（PG 13+ 字段名为 *_exec_time，老版本为 total_time / mean_time）
SELECT query, calls, total_exec_time, mean_exec_time, rows
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 10;
```

**3. 监控工具**
- **pgAdmin**：图形化管理工具
- **Grafana + Prometheus**：监控面板
- **postgres_exporter**：给 Prometheus 采集指标
- **pg_top**：类似 top 的命令行工具

---

## 总结

PostgreSQL 是一个功能强大的开源数据库，掌握其核心概念、SQL 特性、索引机制、MVCC、性能优化等知识，对于构建高性能、高可用的数据库系统至关重要。

**关键要点：**
- **SQL 特性**：窗口函数、CTE、数组、JSON
- **索引机制**：B-Tree、GIN、GiST 等
- **MVCC**：多版本并发控制
- **性能优化**：查询优化、配置优化
- **高可用**：主从复制、流复制
- **高级特性**：扩展、全文搜索、分区表

持续学习 PostgreSQL 的新特性和最佳实践，结合实际业务场景优化配置，是成为优秀 PostgreSQL 开发者的关键。

---

## 参考资料

- [PostgreSQL 官方文档](https://www.postgresql.org/docs/)
- [PostgreSQL 中文社区](http://www.postgres.cn/)
- [PostgreSQL 性能优化](https://wiki.postgresql.org/wiki/Performance_Optimization)
- [PostgreSQL 最佳实践](https://wiki.postgresql.org/wiki/Don%27t_Do_This)

