## 初始化 Client

### 安装依赖

新版本安装的东西还是比较多的:

```bash
pnpm install prisma @types/node @types/pg --save-dev
pnpm install @prisma/client @prisma/adapter-pg pg dotenv
```

这里我们使用的是 PostgreSQL, 所以安装的也是 pg, 根据实际需要查看不同的依赖.

这里的作用如下:

- `prisma`: 运行基础命令, 前面已经安装好了
- `@prisma/client`: 查询数据库的客户端库
- `@prisma/adapter-pg`: 将客户端连接到数据库的驱动程序适配器
- `pg`: node-postgres 数据库驱动程序
- `@types/pg`: 类型定义
- `dotenv`​: 用来从 `.env` 加载数据.

---

另外需要配置一下 `tsconfig`, 用来兼容 ESM.

```json
{
  "compilerOptions": {
    "module": "ESNext",
    "moduleResolution": "node",
    "target": "ES2023",
    "strict": true,
    "esModuleInterop": true,
    "ignoreDeprecations": "6.0"
  }
}
```

还要配置一下 `package.json`, 启用 ESM.

```json
{
  "type": "module",
}
```

### 实例化客户端

为了解决 HMR 下的多次连接问题, 我们一般把实例化写在单独的文件里面. 比如这里创建一个 `lib/prisma.ts`.

```ts
import "dotenv/config";
import { PrismaPg } from "@prisma/adapter-pg";
import { PrismaClient } from "../generated/prisma/client";

const connectionString = `${process.env.DATABASE_URL}`;
const adapter = new PrismaPg({ connectionString });

// 定义一个全局变量类型
const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined;
};

// 如果全局已有实例则复用，否则新建
export const prisma = globalForPrisma.prisma ?? new PrismaClient({ adapter });

// 在非生产环境中，将实例挂载到全局
if (process.env.NODE_ENV !== "production") {
  globalForPrisma.prisma = prisma;
}
```

这样, 我们就可以在代码中使用这个 prisma 了.

## 基础 CRUD

假设这里的 scheme 如下:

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

我们就用这个文章来实现增删改查.

### Create

#### 单条创建

创建单条数据非常简单, 最重要的是使用 Prisma 的类型推导.

创建一篇文章:

```ts
import { prisma } from "./lib/prisma";

// 创建单条数据
const newPost = await prisma.post.create({
  data: {
    title: "我的第一篇笔记内容",
  },
});

// 输出返回值
console.log(newPost);
```

创建的时候, 可以看到已经提供了非常完整的类型提示:

|普通字段|枚举类型|
| -----------------------------------------------------| -----------------------------------------------------|
|![image](../../../../_attachments/image-20260220120532-ks8qpb7.png)|![image](../../../../_attachments/image-20260220121254-u06yq4s.png)|

可以在控制台直接运行:

```bash
PS E:\WorkSpace\Test\prisma-test> npx tsx .\main.ts
{ id: 1, title: '我的第一篇笔记内容', status: 'DRAFT' }
```

这个时候, 数据库里面也已经存在这个数据了.

![image](../../../../_attachments/image-20260220120840-a9vlycq.png)

当然, 这里的 status 设置了可选, 所以也是可以不写的.

#### 批量创建

使用 `createMany` 方法, 传入一个数组, 绝对不要使用 for 循环.

```ts
import { prisma } from "./lib/prisma";

// 批量创建数据
const res = await prisma.post.createMany({
  data: [
    { title: "文章 A", status: "ARCHIVED" },
    { title: "文章 B", status: "PUBLISHED" },
    { title: "文章 C" },
  ],

  // 如果插入的数据包含了重复的唯一键, 一般会报错
  // 可以加一个参数, 防止报错, 直接跳过错误
  skipDuplicates: true,
});

// { count: 3 }
console.log(res);
```

### Update

#### 单条更新

需要注意, 单条更新的条件, where 必须使用带有 `@id`​ 或者 `@unique` 的字段, 否则无法精确定位.

```ts
import { prisma } from "./lib/prisma";

// 根据ID更新文章
const res = await prisma.post.update({
  where: {
    id: 1,
  },
  data: {
    status: "ARCHIVED",
  },
});

// { id: 1, title: '我的第一篇笔记内容', status: 'ARCHIVED' }
console.log(res);
```

这里 data 还是对应的数据类型. 更新以后, 返回完整的数据对象.

#### 批量更新

比如, 把所有的草稿改成已发布这种, 对于批量更新来说, where 没有任何限制.

```ts
import { prisma } from "./lib/prisma";

const res = await prisma.post.updateMany({
  where: {
    status: "DRAFT",
    // 甚至可以增加额外的条件, 比如标题包含某某某这种
    title: {
      contains: "Python",
    },
  },
  data: {
    status: "PUBLISHED",
  },
});

// 输出返回值
console.log(res);
```

### Delete

删除的逻辑和更新几乎一摸一样, 注意 where 的限制即可.

#### 单条删除

```ts
import { prisma } from "./lib/prisma";

const res = await prisma.post.delete({
  where: {
    id: 1,
  },
});

// 返回删除的对象
// { id: 1, title: '我的第一篇笔记内容', status: 'ARCHIVED' }
console.log(res);
```

> [!warning]
> 如果数据不存在, 会报错.

#### 批量删除

比如一键清空回收站这种功能, 或者删除归档的文章等等.

```ts
import { prisma } from "./lib/prisma";

const res = await prisma.post.deleteMany({
  where: {
    // 清空草稿
    status: "DRAFT",
  },
});

// { count: 1 }
console.log(res);
```

### 总结 CUD

大致可以总结出来如下规律:

1. 名字里没有 Many 的:
   1. 只能操作一条数据
   2. where 必须使用 `@id`​ 或者 `@unique`
   3. 返回成功操作的那一条数据对象本身
   4. 操作失败会报错
2. 名字带 Many 的:
   1. 操作多条数据
   2. where 想写什么就写什么
   3. 返回值永远为 `{ count: num }` 的格式, 标识成功的数量.

### Read

读, 是日常开发中用的最为频繁的一部分.

这里分为三个部分: 精准过滤, 关联查询和按需挑选.

#### 精准过滤

Prisma 提供了非常丰富的条件操作符, 比如:

```ts
import { prisma } from "./lib/prisma";

const res = await prisma.post.findMany({
  where: {
    // 对标题筛选
    title: {
      // 包含某些字符串
      contains: "文章",
      // 是否忽略大小写
      mode: "insensitive",
    },

    // 对ID筛选
    id: {
      // 大于等于 5
      gte: 5,
    },

    // 筛选状态
    status: {
      // 在某几种之间
      in: ["DRAFT", "ARCHIVED"],
    },
  },
});

console.log(res);
```

另外, 也可以针对时间进行过滤, 假如我们的表结构为:

```scheme
enum PostStatus {
  DRAFT // 草稿
  PUBLISHED // 已发布
  ARCHIVED // 已归档
}

model Post {
  id         Int        @id @default(autoincrement())
  title      String
  status     PostStatus @default(DRAFT)
  created_at DateTime   @default(now())
}
```

> 别忘了进行表迁移和生成客户端, 否则没有这个字段.

那么就可以筛选时间了:

```ts
import { prisma } from "./lib/prisma";

const res = await prisma.post.findMany({
  where: {
    // 对时间进行筛选
    created_at: {
      // 找到过去七天内创建的文章
      gte: new Date(Date.now() - 7 * 24 * 60 * 60 * 1000),
    },
  },
});

/**
[
  {
    id: 2,
    title: '文章 A',
    status: 'ARCHIVED',
    created_at: 2026-02-20T04:58:36.521Z
  },
  {
    id: 3,
    title: '文章 B',
    status: 'PUBLISHED',
    created_at: 2026-02-20T04:58:36.521Z
  }
]
 */
console.log(res);
```

这里的操作符和普通的 MySQL 差不多:

- `equals` 等于
- `not` 不等于
- `in` 包含于
- `notIn` 不包含与
- `lt` 小于
- `lte` 小于等于
- `gt` 大于
- `gte` 大于等于
- `contains` 包含

#### 关联查询

这里以用户举例, 加入我们查找到了一个用户, 现在我们需要知道这个用户都有哪些角色, 就可以使用 include 进行查询.

```ts
import { prisma } from "./lib/prisma";

const res = await prisma.user.findUnique({
  where: {
    id: "cmlufnfmc0000t8kknw626ciq",
  },
  // 联表查询
  include: {
    // 关联到中间表
    userRoles: {
      // 再关联到另外一个表
      include: {
        role: true,
      },
    },
  },
});

/**
{
  id: 'cmlufnfmc0000t8kknw626ciq',
  username: 'Kaede',
  userRoles: [
    {
      userId: 'cmlufnfmc0000t8kknw626ciq',
      roleId: 1,
      grantedAt: 2026-02-20T05:13:16.891Z,
      grantedBy: 'System',
      role: [Object]
    }
  ]
}
 */
console.log(res);
```

#### 按需挑选

就是 select 了, 可以只读取数据库的某一部分字段.

但是需要注意, select 和 include 不能同级存在, 否则直接报错.

```ts
import { prisma } from "./lib/prisma";

const res = await prisma.user.findMany({
  select: {
    // 获取某部分内容
    id: true,

    // 可以直接关联中间表
    userRoles: {
      select: {
        roleId: true,
        grantedAt: true,
      },
    },
  },
});

// '[{"id":"cmlufnfmc0000t8kknw626ciq","userRoles":[{"roleId":1,"grantedAt":"2026-02-20T05:13:16.891Z"}]}]'
console.dir(JSON.stringify(res));
```

#### 高级嵌套过滤

有的时候我们不需要展示关联数据, 知识利用关联数据来查询.

比如: 找到所有被 Admin 赋予角色的用户, 这里就需要使用三个特殊的过滤词了:

```ts
import { prisma } from "./lib/prisma";

const res = await prisma.user.findMany({
  where: {
    userRoles: {
      // some: 只要该用户有任意一个角色记录符合以下条件，就把这个用户查出来
      some: {
        grantedBy: "Admin",
      },
    },
  },
  // 查出来之后，顺便把他的具体角色带上
  include: {
    userRoles: true,
  },
});

console.dir(JSON.stringify(res));
```

## 进阶 CRUD

### 嵌套写入

传统的 SQL 或者旧的 ORM 中, 我们如果需要新建一个用户, 并且分配一个角色, 一般需要三步:

1. 创建 User, 拿到 UserId
2. 开启事务
3. 在中间表写入 UserId 和 RoleId

但是在 Prisma 中, 只需要一次就行, 因为 Prisma 自带了事务保证, 要么全部成功要么全部失败.

#### 创建 + 分配已存在角色

假设数据库已经有了一个角色, Id 为 1, 则可以:

```ts
import { prisma } from "./lib/prisma";

const res = await prisma.user.create({
  data: {
    // 必要字段
    username: "Bai Ze",

    // 顺藤摸瓜, 直接操作中间表
    userRoles: {
      create: {
        roleId: 1,
        grantedBy: "Admin",
      },
    },
  },
  // 顺便把关联的数据拿回来进行确认
  include: {
    userRoles: true,
  },
});

// '{"id":"cmlug5k540000t0kkhzip4tf4","username":"Bai Ze","userRoles":[{"userId":"cmlug5k540000t0kkhzip4tf4","roleId":1,"grantedAt":"2026-02-20T05:25:57.675Z","grantedBy":"Admin"}]}'
console.dir(JSON.stringify(res));
```

#### 创建 + 创建新角色

一次性进行创建, 不需要单独创建角色.

```ts
import { prisma } from "./lib/prisma";

const res = await prisma.user.create({
  data: {
    username: "新用户",
    userRoles: {
      create: {
        grantedBy: "System",
        role: {
          create: {
            title: "普通用户",
          },
        },
      },
    },
  },
});

// '{"id":"cmlug87dn0000bwkk8qz5v1wv","username":"新用户"}'
console.dir(JSON.stringify(res));
```

#### 更新 + 追加 or 删除角色

对于更新来说, 可以同时的进行创建, 连接, 断开和删除操作.

```ts
import { prisma } from "./lib/prisma";

const res = await prisma.user.update({
  where: {
    id: "cmlug5k540000t0kkhzip4tf4",
  },
  data: {
    userRoles: {
      // 追加一个新的角色权限
      create: {
        roleId: 3,
        grantedBy: "SuperAdmin",
      },

      // 删除一个旧的授权
      delete: {
        userId_roleId: {
          userId: "cmlug5k540000t0kkhzip4tf4",
          roleId: 1,
        },
      },
    },
  },
});

console.dir(JSON.stringify(res));
```

### 排序与分页

当文章很多的时候, 我们不可能一次性全部查出来, 而是需要进行分页.

#### 排序

可以按照一个或者多个字段进行正序排序, 通过 `orderBy` 参数.

```ts
import { prisma } from "./lib/prisma";

const res = await prisma.post.findMany({
  orderBy: [
    // 状态升序 默认字母
    { status: "asc" },
    // ID降序, 新的在前面
    { id: "desc" },
  ],
});

/**
[
  {
    id: 3,
    title: '文章 B',
    status: 'PUBLISHED',
    created_at: 2026-02-20T04:58:36.521Z
  },
  {
    id: 2,
    title: '文章 A',
    status: 'ARCHIVED',
    created_at: 2026-02-20T04:58:36.521Z
  }
]
 */
console.dir(res);
```

#### Offset 分页

最常见的, 就是按照第几页, 每页多少条来实现.

这里的 offset 也是计算的出来的:

```ts
import { prisma } from "./lib/prisma";

// 第三页
const page = 1;
// 每页几个
const pageSize = 10;

const res = await prisma.post.findMany({
  // 跳过前面的
  skip: (page - 1) * pageSize,
  // 拿对应数量的数据
  take: pageSize,
  // 然后可以加各种筛选
  orderBy: {
    id: "desc",
  },
});

console.dir(res);
```

> [!note]
> 如果跳过的数据量非常大, 比如 100000, 那么数据库引擎仍然需要扫描前面的 10w 条数据
>
> 这回导致性能严重下降

#### Cursor 分页

高性能分页的最佳实践, 专门用来制作 App 的上拉加载更多或者 X 的信息流功能.

它不使用跳过多少条, 而是记住上一页最后一条数据的标识, 然后从这里继续找.

```ts
import { prisma } from "./lib/prisma";

// 每页几个
const pageSize = 10;
// 上一次最后一条的数据的ID
const lastSeenId = 1;

const res = await prisma.post.findMany({
  // 取多少条
  take: pageSize,
  // 固定跳过一条
  skip: 1,
  cursor: {
    // 光标指向上次的最后一条
    id: lastSeenId,
  },
  orderBy: {
    id: "asc",
  },
});

console.dir(res);
```

这样查询速度就是毫秒级别了.
