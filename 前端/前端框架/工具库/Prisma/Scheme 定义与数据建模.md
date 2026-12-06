简单说, 就是我们需要定义好数据模型, 然后再进行操作.

后续的部分代码都是放在 `prisma/schema.prisma` 中, 比如按照这样进行分割:

```scheme
// ----------------------------------------
// 1. 基础配置区域
// ----------------------------------------
generator client {
  provider = "prisma-client"
  output   = "../generated/prisma"
}

datasource db {
  provider = "postgresql"
}

// ----------------------------------------
// 2. 数据模型区域
// ----------------------------------------
```

## 基础模型

在 Gorm 中, 我们通常使用 `gorm:"column:user_id"` 这种 Tag 来控制数据库字段, 但是 Prisma 中, 这种映射机制被提炼的更加声明式.

### 主键策略 (`@id`)

- `@default(autoincrement())`: 传统的自增 INT. 优点是查询快, 缺点是容易被恶意爬虫猜出业务量
- `@default(uuid())`: 生成标准的 UUID. 安全, 但是在 PostgreSQL 中由于无序性, 会导致 B-Tree 索引频繁页分裂, 影响写入性能
- `@default(cuid())`: 生成全局唯一字符串. 推荐, 它带有时间序列特性, 对数据库索引及其友好.

写的时候, 就是先 id, 再后面.

### 命名鸿沟

- 数据库 DBA 通常有代码洁癖, 强制要求表名和列名使用下划线分割形式.
- 但是, 前端使用的时候我们习惯使用小驼峰
- `@map`​ 用于字段, `@@map` 用于整表.

## 关系定义

在 Prisma 中, 必须要明确区分物理字段和虚拟关系字段.

### 一对多

比如部门与员工的关系:

```scheme
model Department {
  id   Int    @id @default(autoincrement())
  name String

  // 虚拟字段 方便进行跨表查询
  users User[]
}

model User {
  id   String @id @default(cuid())
  name String

  // 物理字段, 这是真正在PostgreSQL里面创建的INT类型的序列, 保存了部门ID
  departmentId Int

  // 虚拟关系字段 使用 relation 绑定物理外键和目标表的主键
  department Department @relation(fields: [departmentId], references: [id])
}
```

这里的虚拟字段会自动生成复杂的 JOIN SQL 语句.

### 多对多

比如用户与角色, 一个用户可以有多个权限, 一个权限也可以包含多个用户.

这里可以进一步划分, 分为隐式多对多和显式多对多.

#### 隐式多对多

```prisme
model User {
  id    String @id @default(cuid())
  // 最简单, 只需要互相放一个数组就行了, Prisma 会自动处理
  roles Role[]
}

model Role {
  id    Int    @id @default(autoincrement())
  users User[]
}
```

这个时候, Prisma 会自动创建一张叫做 `_RoleToUser` 的中间表, 里面只有两个列, 并且自动维护外键约束, 写代码的时候完全感觉不到这张表的存在. 这就是 Prisma 的一些内置处理.

#### 显式多对多

如果业务需求, 必须记录一下这些记录创建的时间, 则这个时候必须要显式处理了, 之前的没地方存额外的字段.

这里需要手动创建中间表:

```prisme
model User {
  id        String     @id @default(cuid())
  // 指向中间表, 而不是指向对方了
  roles     Role[]
  userRoles UserRole[]
}

model Role {
  id        Int        @id @default(autoincrement())
  users     User[]
  userRoles UserRole[]
}

model UserRole {
  userId String
  user   User   @relation(fields: [userId], references: [id])

  roleId Int
  role   Role @relation(fields: [roleId], references: [id])

  // 业务额外字段
  grantedAt DateTime @default(now())
  grantedBy String

  // 联合主键 一个用户不能同时被授予一个角色
  @@id([userId, roleId])
}
```

### 枚举

枚举的本质就是限制某个字段的值, 保证只能从提前定义好的几个选项里面挑.

可以理解为一种下拉单选框, 而不是一个文本输入框. 比如定义一个文章的状态:

```scheme
enum PostStatus {
  DRAFT // 草稿
  PUBLISHED // 已发布
  ARCHIVED // 已归档
}

model Post {
  id     Int        @id @default(autoincrement())
  title  String
  status PostStatus @default(DRAFT) // 绑定枚举类型
}
```
