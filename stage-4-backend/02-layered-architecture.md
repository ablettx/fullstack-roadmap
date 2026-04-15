# 4.2 分层架构

> 目标：建立并严格遵守后端分层，保障可维护性与可测试性。

---

## 一、经典四层

```
┌──────────────────────────┐
│  Controller / Handler    │ HTTP 路由、参数绑定、序列化
├──────────────────────────┤
│  Service                 │ 业务编排、事务、权限
├──────────────────────────┤
│  Repository / DAO        │ 数据访问封装
├──────────────────────────┤
│  Model / Entity          │ ORM / 领域模型
└──────────────────────────┘
```

配套：
- **DTO / Schema**：请求/响应数据模型（与 Entity 区分）
- **中间件/拦截器**：横切关注点（日志、鉴权、限流）

## 二、每层的职责与红线

### Controller
**该做**：
- 解析请求参数
- 调 Service
- 返回响应 / 设置状态码

**不该做**：
- 直接查数据库
- 写业务规则（如"金额不能为负"）
- 多个 Service 串联的业务流程

### Service
**该做**：
- 业务规则校验
- 权限校验
- 事务边界
- 调用多个 Repository
- 调用外部服务

**不该做**：
- 直接处理 HTTP（response 对象）
- 直接拼 SQL

### Repository
**该做**：
- 单一数据源 CRUD
- 查询封装

**不该做**：
- 业务逻辑
- 多聚合根跨界操作

### Model / Entity
- 数据库映射（ORM）
- 或领域对象（含行为）

## 三、DTO vs Entity

```ts
// Entity（数据库映射）
@Entity()
class User {
  @PrimaryKey() id: string;
  @Column() email: string;
  @Column() passwordHash: string;   // 敏感
  @Column() createdAt: Date;
}

// 请求 DTO
class CreateUserDto {
  @IsEmail() email: string;
  @MinLength(8) password: string;
}

// 响应 VO
class UserVO {
  id: string;
  email: string;
  createdAt: string;  // ISO 字符串
}
```

**为什么要分开**：
- Entity 有敏感字段（passwordHash），不能直接返回
- 请求与存储结构不一致（比如 password 明文入参，哈希存库）
- 前端展示字段格式与库存储不同（时间戳、枚举）

## 四、依赖方向

```
Controller → Service → Repository → Entity
                ↓
          External Services
```

**上层依赖下层**；下层不能依赖上层。用接口解耦关键依赖（方便测试、替换实现）。

## 五、事务边界

**规则**：事务只在 Service 层开启。

```ts
// NestJS 示例
@Injectable()
class OrderService {
  constructor(
    private dataSource: DataSource,
    private orderRepo: OrderRepository,
    private stockRepo: StockRepository,
  ) {}

  async create(dto: CreateOrderDto) {
    return this.dataSource.transaction(async (tx) => {
      await this.stockRepo.decrement(tx, dto.productId, dto.quantity);
      const order = await this.orderRepo.create(tx, dto);
      return order;
    });
  }
}
```

### 原则
- 跨多表写操作必须事务
- 事务内不要调外部 HTTP（回滚只影响本库，外部已发出）
- 事务要短（避免锁时间长）

## 六、Clean / Hexagonal 进阶

```
         ┌──────────────────┐
         │   Controller     │
         │   (driving)      │
         └────────┬─────────┘
                  │
         ┌────────▼─────────┐
         │    UseCase       │ 业务用例（application 层）
         └────────┬─────────┘
                  │
         ┌────────▼─────────┐
         │   Domain         │ 实体 + 领域服务（不依赖任何框架）
         └────────┬─────────┘
                  │（通过接口）
         ┌────────▼─────────┐
         │   Repository     │
         │   (driven)       │
         └──────────────────┘
```

好处：
- 核心业务与框架/数据库解耦
- 易测试（Mock 适配器）
- 易替换基础设施

代价：
- 样板代码多
- 过度抽象风险

**建议**：中大型项目或领域复杂时采用；小项目用四层足够。

## 七、DDD 简介

- **聚合根**：一组实体的一致性边界
- **仓储**：按聚合根读写（不按表）
- **领域服务**：跨聚合的业务逻辑
- **领域事件**：状态变化发布，用于松耦合

适用：复杂业务领域；不适用：CRUD 为主的系统。

## 八、目录结构示例（NestJS）

```
src/
  main.ts
  app.module.ts
  common/
    decorators/
    filters/
    guards/
    interceptors/
    pipes/
  config/
  modules/
    auth/
      auth.module.ts
      auth.controller.ts
      auth.service.ts
      strategies/
    user/
      user.module.ts
      user.controller.ts
      user.service.ts
      user.repository.ts
      dto/
      entities/
    order/
      ...
```

## 九、常见违规与修复

| 违规 | 后果 | 修复 |
|------|------|------|
| Controller 直查 DB | 无法测试、耦合强 | 抽 Service + Repository |
| Service 返回 Entity | 敏感字段泄露 | 转成 VO |
| Repository 写业务 | 违反 SRP | 移到 Service |
| 事务散在 Repository | 跨表不一致 | 上移到 Service |
| 循环依赖 | 启动失败 / 混乱 | 抽共同依赖到第三模块 |

## 十、动手

1. 用主力框架搭四层结构，实现 User CRUD
2. 加入事务（创建用户 + 初始化钱包，二者必须一致）
3. 用接口 + 实现分离 Repository，在测试中替换为内存实现
4. 重构一段违反分层的老代码

---

← 返回 [阶段 4 README](./README.md)
