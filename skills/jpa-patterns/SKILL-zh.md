---
name: jpa-patterns
description: JPA/Hibernate 实体设计、关系映射、查询优化、事务管理、审计、索引、分页和连接池的实践模式，适用于 Spring Boot。
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: ECC
---

# JPA/Hibernate 模式 (JPA/Hibernate Patterns)

用于 Spring Boot 中的数据建模、仓库 (Repository) 和性能调优。

## 何时激活 (When to Activate)

- 设计 JPA 实体 (Entity) 和表映射
- 定义关系 (@OneToMany, @ManyToOne, @ManyToMany)
- 优化查询（N+1 问题预防、抓取策略 (Fetch Strategy)、投影 (Projection)）
- 配置事务 (Transaction)、审计 (Auditing) 或软删除 (Soft Delete)
- 设置分页 (Pagination)、排序或自定义仓库方法
- 调优连接池 (HikariCP) 或二级缓存 (Second-Level Cache)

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

启用审计 (Auditing)：
```java
@Configuration
@EnableJpaAuditing
class JpaConfig {}
```

## 关系映射与 N+1 预防 (Relationships and N+1 Prevention)

```java
@OneToMany(mappedBy = "market", cascade = CascadeType.ALL, orphanRemoval = true)
private List<PositionEntity> positions = new ArrayList<>();
```

- 默认使用懒加载 (Lazy Loading)；在需要时使用 `JOIN FETCH` 查询
- 避免在集合上使用 `EAGER`（立即加载）；对只读路径使用 DTO 投影 (DTO Projection)

```java
@Query("select m from MarketEntity m left join fetch m.positions where m.id = :id")
Optional<MarketEntity> findWithPositions(@Param("id") Long id);
```

## 仓库模式 (Repository Patterns)

```java
public interface MarketRepository extends JpaRepository<MarketEntity, Long> {
  Optional<MarketEntity> findBySlug(String slug);

  @Query("select m from MarketEntity m where m.status = :status")
  Page<MarketEntity> findByStatus(@Param("status") MarketStatus status, Pageable pageable);
}
```

- 使用投影 (Projection) 实现轻量查询：
```java
public interface MarketSummary {
  Long getId();
  String getName();
  MarketStatus getStatus();
}
Page<MarketSummary> findAllBy(Pageable pageable);
```

## 事务 (Transactions)

- 在服务方法上标注 `@Transactional`
- 对只读路径使用 `@Transactional(readOnly = true)` 以优化性能
- 谨慎选择传播行为 (Propagation)；避免长事务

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

对于游标式分页 (Cursor-like Pagination)，在 JPQL 中加入 `id > :lastId` 条件并配合排序。

## 索引与性能 (Indexing and Performance)

- 为常用过滤条件（`status`、`slug`、外键）添加索引
- 使用符合查询模式的复合索引（如 `status, created_at`）
- 避免 `select *`；只投影需要的列
- 使用 `saveAll` 和 `hibernate.jdbc.batch_size` 进行批量写入

## 连接池配置 (HikariCP) (Connection Pooling (HikariCP))

推荐的配置项：
```
spring.datasource.hikari.maximum-pool-size=20
spring.datasource.hikari.minimum-idle=5
spring.datasource.hikari.connection-timeout=30000
spring.datasource.hikari.validation-timeout=5000
```

针对 PostgreSQL 的大对象 (LOB) 处理，需添加：
```
spring.jpa.properties.hibernate.jdbc.lob.non_contextual_creation=true
```

## 缓存 (Caching)

- 一级缓存 (1st-Level Cache) 属于 EntityManager 级别；避免跨事务持有实体
- 对于读密集的实体，谨慎考虑二级缓存 (Second-Level Cache)；验证驱逐策略 (Eviction Strategy)

## 数据迁移 (Migrations)

- 使用 Flyway 或 Liquibase；生产环境中绝不依赖 Hibernate 的自动 DDL
- 保持迁移的幂等性和增量性；避免无计划地删除列

## 测试数据访问 (Testing Data Access)

- 优先使用 `@DataJpaTest` 配合 Testcontainers 以模拟生产环境
- 通过日志验证 SQL 效率：设置 `logging.level.org.hibernate.SQL=DEBUG` 和 `logging.level.org.hibernate.orm.jdbc.bind=TRACE` 以查看参数值

**记住**：保持实体精简、查询有目的、事务短小。通过抓取策略 (Fetch Strategy) 和投影 (Projection) 预防 N+1 问题，并为读写路径建立索引。
