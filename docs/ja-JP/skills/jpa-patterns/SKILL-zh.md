---
name: jpa-patterns
description: 在 Spring Boot 中进行实体设计、关系映射、查询优化、事务管理、审计、索引、分页和连接池的 JPA/Hibernate 模式。
translated_from: SKILL.md
translated_at: 2026-06-21
---

# JPA/Hibernate 模式

用于 Spring Boot 中的数据建模、Repository 和性能调优。

## 实体设计 (Entity Design)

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

启用审计 (Auditing):
```java
@Configuration
@EnableJpaAuditing
class JpaConfig {}
```

## 关系映射与 N+1 问题预防 (Relationships and N+1 Prevention)

```java
@OneToMany(mappedBy = "market", cascade = CascadeType.ALL, orphanRemoval = true)
private List<PositionEntity> positions = new ArrayList<>();
```

- 默认使用延迟加载 (Lazy Loading)。必要时在查询中使用 `JOIN FETCH`
- 避免在集合上使用 `EAGER` 加载，读取路径使用 DTO (Data Transfer Object) 投影

```java
@Query("select m from MarketEntity m left join fetch m.positions where m.id = :id")
Optional<MarketEntity> findWithPositions(@Param("id") Long id);
```

## Repository 模式 (Repository Pattern)

```java
public interface MarketRepository extends JpaRepository<MarketEntity, Long> {
  Optional<MarketEntity> findBySlug(String slug);

  @Query("select m from MarketEntity m where m.status = :status")
  Page<MarketEntity> findByStatus(@Param("status") MarketStatus status, Pageable pageable);
}
```

- 轻量级查询使用投影 (Projection):
```java
public interface MarketSummary {
  Long getId();
  String getName();
  MarketStatus getStatus();
}
Page<MarketSummary> findAllBy(Pageable pageable);
```

## 事务管理 (Transactions)

- 在服务方法上添加 `@Transactional`
- 使用 `@Transactional(readOnly = true)` 优化读取路径
- 谨慎选择传播行为 (Propagation)。避免长时间运行的事务

```java
@Transactional
public Market updateStatus(Long id, MarketStatus status) {
  MarketEntity entity = repo.findById(id)
      .orElseThrow(() -> new EntityNotFoundException("Market"));
  entity.setStatus(status);
  return Market.from(entity);
}
```

## 分页 (Pagination)

```java
PageRequest page = PageRequest.of(pageNumber, pageSize, Sort.by("createdAt").descending());
Page<MarketEntity> markets = repo.findByStatus(MarketStatus.ACTIVE, page);
```

对于类似游标的分页 (Cursor-like Pagination)，在排序的 JPQL 中加入 `id > :lastId`。

## 索引创建与性能 (Indexing and Performance)

- 为常用过滤条件（`status`、`slug`、外键）添加索引
- 使用与查询模式匹配的复合索引（如 `status, created_at`）
- 避免 `select *`，仅投影需要的列
- 通过 `saveAll` 和 `hibernate.jdbc.batch_size` 进行批量写入

## 连接池（HikariCP）(Connection Pooling)

推荐属性:
```
spring.datasource.hikari.maximum-pool-size=20
spring.datasource.hikari.minimum-idle=5
spring.datasource.hikari.connection-timeout=30000
spring.datasource.hikari.validation-timeout=5000
```

对于 PostgreSQL LOB 处理，添加:
```
spring.jpa.properties.hibernate.jdbc.lob.non_contextual_creation=true
```

## 缓存 (Caching)

- 一级缓存 (First-level Cache) 按 EntityManager 管理。不要在事务之间保持实体
- 对于读取密集型实体，谨慎考虑二级缓存 (Second-level Cache)。验证驱逐策略

## 迁移 (Migrations)

- 使用 Flyway 或 Liquibase。不要在生产环境中依赖 Hibernate 自动 DDL
- 保持迁移的幂等性和增量性。未经计划不要删除列

## 数据访问测试 (Data Access Testing)

- 优先使用 Testcontainers 配合 `@DataJpaTest`，以反映生产环境
- 使用日志断言 SQL 效率: 设置 `logging.level.org.hibernate.SQL=DEBUG` 和 `logging.level.org.hibernate.orm.jdbc.bind=TRACE` 以查看参数值

**注意**: 保持实体轻量、查询有意图、事务简短。通过抓取策略 (Fetch Strategy) 和投影 (Projection) 预防 N+1 问题，为读取/写入路径创建索引。
