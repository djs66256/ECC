---
name: jpa-patterns
description: JPA/Hibernate 模式，用于 Spring Boot 中的实体设计、关系映射、查询优化、事务、审计、索引、分页和连接池。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# JPA/Hibernate 模式

用于 Spring Boot 中的数据建模、仓库设计和性能调优。

## 何时激活

- 设计 JPA 实体和表映射
- 定义关系（@OneToMany、@ManyToOne、@ManyToMany）
- 优化查询（预防 N+1、抓取策略、投影）
- 配置事务、审计或软删除
- 配置分页、排序或自定义仓库方法
- 调整连接池 (HikariCP) 或二级缓存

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

启用审计：
```java
@Configuration
@EnableJpaAuditing
class JpaConfig {}
```

## 关系与 N+1 预防

```java
@OneToMany(mappedBy = "market", cascade = CascadeType.ALL, orphanRemoval = true)
private List<PositionEntity> positions = new ArrayList<>();
```

- 默认使用懒加载；在必要时使用 `JOIN FETCH` 进行查询
- 避免在集合上使用 `EAGER`；对读取路径使用 DTO 投影

```java
@Query("select m from MarketEntity m left join fetch m.positions where m.id = :id")
Optional<MarketEntity> findWithPositions(@Param("id") Long id);
```

## 仓库模式

```java
public interface MarketRepository extends JpaRepository<MarketEntity, Long> {
  Optional<MarketEntity> findBySlug(String slug);

  @Query("select m from MarketEntity m where m.status = :status")
  Page<MarketEntity> findByStatus(@Param("status") MarketStatus status, Pageable pageable);
}
```

- 使用投影进行轻量级查询：
```java
public interface MarketSummary {
  Long getId();
  String getName();
  MarketStatus getStatus();
}
Page<MarketSummary> findAllBy(Pageable pageable);
```

## 事务

- 使用 `@Transactional` 注解服务方法
- 对读取路径使用 `@Transactional(readOnly = true)` 以优化性能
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

对于游标类型的分页，在 JPQL 中包含 `id > :lastId` 并配合排序。

## 索引与性能

- 为常用筛选条件（`status`、`slug`、外键）添加索引
- 使用与查询模式匹配的复合索引（`status, created_at`）
- 避免 `select *`；仅投影所需的列
- 使用 `saveAll` 和 `hibernate.jdbc.batch_size` 进行批量写入

## 连接池 (HikariCP)

推荐配置：
```
spring.datasource.hikari.maximum-pool-size=20
spring.datasource.hikari.minimum-idle=5
spring.datasource.hikari.connection-timeout=30000
spring.datasource.hikari.validation-timeout=5000
```

对于 PostgreSQL 中的 LOB 处理，添加：
```
spring.jpa.properties.hibernate.jdbc.lob.non_contextual_creation=true
```

## 缓存

- 一级缓存按 EntityManager 管理；避免在事务之间持有实体
- 对于读密集型的实体，谨慎考虑使用二级缓存；验证驱逐策略

## 迁移

- 使用 Flyway 或 Liquibase；切勿在生产环境中依赖 Hibernate 的自动 DDL
- 保持迁移的幂等性和增量性；避免在无计划的情况下删除列

## 数据访问测试

- 优先使用 `@DataJpaTest` 配合 Testcontainers 来模拟生产环境
- 通过日志验证 SQL 效率：设置 `logging.level.org.hibernate.SQL=DEBUG` 和 `logging.level.org.hibernate.orm.jdbc.bind=TRACE` 以查看参数值

**请记住**：保持实体轻量、查询有目的性、事务简短。通过抓取策略和投影预防 N+1，并为读写路径建立索引。
