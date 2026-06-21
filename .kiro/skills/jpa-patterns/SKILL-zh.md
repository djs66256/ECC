---
name: jpa-patterns
description: 用于 Spring Boot 中实体设计、关系映射、查询优化、事务管理、审计、索引、分页和连接池的 JPA/Hibernate 模式。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# JPA/Hibernate 模式

用于 Spring Boot 中的数据建模、仓储（Repository）和性能调优。

## 何时激活

- 设计 JPA 实体和表映射
- 定义关系（@OneToMany、@ManyToOne、@ManyToMany）
- 优化查询（N+1 预防、加载策略、投影查询）
- 配置事务、审计或软删除
- 设置分页、排序或自定义仓储方法
- 调优连接池（HikariCP）或二级缓存

## 实体设计

```java
@Entity
@Table(name = "markets", indexes = {
  @Index(name = "idx_markets_slug", columnList = "slug", unique = true)
})
@EntityListeners(AuditingEntityListener.class)
public class MarketEntity {
  @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
  private Long id;

  @Column(nullable = false, length = 200)
  private String name;

  @Column(nullable = false, unique = true, length = 120)
  private String slug;

  @Enumerated(EnumType.STRING)
  private MarketStatus status = MarketStatus.ACTIVE;

  @CreatedDate private Instant createdAt;
  @LastModifiedDate private Instant updatedAt;
}
```

启用审计（Auditing）：
```java
@Configuration
@EnableJpaAuditing
class JpaConfig {}
```

## 关系映射与 N+1 预防

```java
@OneToMany(mappedBy = "market", cascade = CascadeType.ALL, orphanRemoval = true)
private List<PositionEntity> positions = new ArrayList<>();
```

- 默认使用懒加载；在查询中按需使用 `JOIN FETCH`
- 避免在集合上使用 `EAGER` 加载；为只读路径使用 DTO 投影

```java
@Query("select distinct m from MarketEntity m left join fetch m.positions where m.id = :id")
Optional<MarketEntity> findWithPositions(@Param("id") Long id);
```

> **注意：** 当以 fetch join 方式加载一对多集合时，必须使用 `DISTINCT` —— 否则在结果集中，根实体会每匹配一个子行就重复一次。对于单结果查询（`findById`）而言这种重复是无害的，但对于列表查询则会产生重复的根对象。Hibernate 6+ 在某些情况下会自动去重，但显式使用 `DISTINCT` 能使行为保持可移植且清晰。

## 仓储模式（Repository Patterns）

```java
public interface MarketRepository extends JpaRepository<MarketEntity, Long> {
  Optional<MarketEntity> findBySlug(String slug);

  @Query("select m from MarketEntity m where m.status = :status")
  Page<MarketEntity> findByStatus(@Param("status") MarketStatus status, Pageable pageable);
}
```

- 使用投影（Projections）进行轻量查询：
```java
public interface MarketSummary {
  Long getId();
  String getName();
  MarketStatus getStatus();
}
Page<MarketSummary> findAllBy(Pageable pageable);
```

## 事务管理

- 在服务方法上标注 `@Transactional`
- 对只读路径使用 `@Transactional(readOnly = true)` 以优化性能
- 谨慎选择传播行为；避免长时间运行的事务

```java
@Transactional
public Market updateStatus(Long id, MarketStatus status) {
  MarketEntity entity = repo.findById(id)
      .orElseThrow(() -> new EntityNotFoundException("Market"));
  entity.setStatus(status);
  return Market.from(entity);
}
```

## 分页

```java
PageRequest page = PageRequest.of(pageNumber, pageSize, Sort.by("createdAt").descending());
Page<MarketEntity> markets = repo.findByStatus(MarketStatus.ACTIVE, page);
```

对于类似游标的分页，在 JPQL 中包含 `id > :lastId` 并配合排序条件。

## 索引与性能

- 为常见筛选条件（`status`、`slug`、外键）添加索引
- 使用与查询模式匹配的复合索引（`status, created_at`）
- 避免 `select *`；只投影需要的列
- 使用 `saveAll` 和 `hibernate.jdbc.batch_size` 进行批量写入

## 连接池（HikariCP）

推荐配置：
```
spring.datasource.hikari.maximum-pool-size=20
spring.datasource.hikari.minimum-idle=5
spring.datasource.hikari.connection-timeout=30000
spring.datasource.hikari.validation-timeout=5000
```

针对 PostgreSQL LOB 处理，额外添加：
```
spring.jpa.properties.hibernate.jdbc.lob.non_contextual_creation=true
```

## 缓存

- 一级缓存属于 EntityManager 生命周期；避免在多个事务间保持实体对象
- 对于读密集的实体，请谨慎考虑二级缓存；务必验证失效策略

## 迁移

- 使用 Flyway 或 Liquibase；生产环境中绝不依赖 Hibernate 自动 DDL
- 保持迁移的幂等性和增量性；避免在没有计划的情况下删除列

## 测试数据访问层

- 优先使用 `@DataJpaTest` 配合 Testcontainers 以模拟生产环境
- 通过日志断言 SQL 效率：设置 `logging.level.org.hibernate.SQL=DEBUG` 和 `logging.level.org.hibernate.orm.jdbc.bind=TRACE` 以查看参数值

**记住**：保持实体精简、查询有明确意图、事务短小。通过加载策略和投影预防 N+1，针对读写路径合理建立索引。
