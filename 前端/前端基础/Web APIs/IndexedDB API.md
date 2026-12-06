一种底层 API, 用来在客户端储存大量的结构化数据, 甚至是文件或者二进制数据.

![image](../../../_attachments/image-20260227203756-vqy7swu.png)

## 核心概念与基础认知

### 什么是 IndexedDB

一句话概括的话, 它是浏览器提供的一个本地的, 非关系型的, 支持大容量数据储存的数据库.

- 非关系型: 不需要像 MySQL 一样建表, 写 SQL 语句, 可以想象为一个巨大的 Object 或者 Map, 存入的是完整的 JS 对象, 读取的也是 JS 对象, 符合直觉
- 异步 API 与事件驱动: LocalStorage 是同步的, 但是 IndexedDB 是异步的, 因为它可能需要处理海量数据, 比如一个几百兆的文件, 这会让浏览器直接卡死. 我们使用 IndexedDB 的时候, 一般都是通过监听是否成功来获取结果的.

这里可以对不同的存储方式进行一个对比:

|特性|Cookies|LocalStorage|IndexedDB|
| --------| ------------------------------------| ------------------------------| --------------------------------------------|
|储存容量|极小 (4KB)|小 (5MB)|极大 (100+MB, 取决于磁盘空间)|
|数据类型|纯文本 String|纯文本 (需要使用 `JSON.stringify`)|任意结构化数据, 甚至 Blob, File 这种原生数据|
|执行方式|同步|同步 (大文件卡死)|异步 (不阻塞 UI 渲染)|
|网络行为|每次 HTTP 请求自动携带, 增加带宽负担|仅留存在本地, 不参与网络请求|仅留存本地, 不参与网络请求|
|核心定位|身份凭证, 用户追踪|简单的 UI 状态缓存, 小型配置项|复杂应用的数据持久化层|

### 核心适用场景

了解了如上内容, 我们就知道了: IndexedDB 绝对不是一个简单的, 用来储存配置的东西, 它主要可以用于:

- 海量数据储存与结构化缓存: 比如一个复杂的组件库平台, 我们可以把成百上千个组件的配置树存在本地, 实现页面秒开.
- 大文件/二进制数据流缓存: 最强的功能之一, 比如跑 FFmpeg 的 WASM 版本, 或者前端生成了一批用于营销的大数据, 就可以直接存在 IndexDB 里面, 下次用户查看无需下载或者重新渲染, 直接读取就可以了.
- 离线应用与草稿箱: 比如一个复杂的在线编辑器, 用户在弱网或者断网环境中编辑了大量内容, 就可以通过 IndexedDB 直接异步存下来, 网络恢复后再自动的读取, 并且同步给后端

---

总结来说, 只要前端开始涉及大量数据, 复杂对象或者多媒体文件流的本地处理, 就一定要选择 IndexedDB

## 数据库核心结构体系

IndexedDB 的最重要的骨架部分, 只要理解了这五个层级, 那么我们后面书写代码就很轻松了.

### 数据库: 命名空间与版本核心

最外层的容器, 一个域名可以有多个数据库; 不同的数据库之间是完全隔离的.

- 核心特性: 版本控制, 这是 IndexedDB 的最特别的设计之一
- 数据库的结构只能在数据库版本升级时进行, 如果需要改变存储结构, 就必须要提升版本号, 触发特定的升级事件. 这保证了用户浏览器的本地数据结构永远是可控, 可追溯的.

### 对象仓库: 存储数据的 "表"

关系型数据库中叫做 Table, 但是再 IndexedDB 中叫做 Object Store. 一个数据库可以有多个对象仓库.

- 可以理解为一个存放 JS 对象的大收纳箱
- 多个箱子之间互不干扰

### 键与键路径: 数据的身份证

既然存放了数据, 那么我们怎么拿出来? 这里就需要一个唯一标识符了.

- 键 Key: 这条数据的 ID
- 键路径 KeyPath: 把一个 JS 对象存进去的时候, 我们可以告诉 IndexedDB, 以对象的 id 作为主键, 这个 id 就是 KeyPath
- 自增键 AutoIncrement: 如果没有合适的唯一标识符, 可以开启这个, 然后 IndexedDB 就会自动生成数字的自增主键了

### 索引: 查询引擎

索引依附在 Object Store 上, 没有索引就只能通过主键来精准的查找一条数据.

有了索引, 我们可以直接给对象的某个字段建立索引, 提高查询的速度.

### 事务: 保证安全操作

在 IndexedDB 中, 没有任何读写操作是可以脱离事务独立存在的, 如果要操作数据, 则必须要先申请一个事务.

事务分为 <u>readonly</u> (只读, 性能高, 允许多并发) 和 <u>readwrite</u> (读写, 会锁住当前的 Object Store, 防止别人同时修改)

## 基础操作

让我们进入实战环节吧, 真正的操作一下这个叫做 IndexedDB 的东西.

### 连接数据库 & 版本管理

IndexedDB 中, 打开数据库和创建 or 升级表结构是绑定在一起发生的.

我们可以使用 `window.indexedDB.open('databaseName', 1)` 打开一个数据库.

> [!note]
> 如果数据库不存在或者版本号较高, 则触发 `onupgradeneeded`​ 升级, 之后才会触发 `onsuccess`.

不过, 考虑到日常开发, 我们更喜欢使用 React + TS, 所以这里再安装一个库: `idb`, 它可以帮助我们简化工作.

```bash
pnpm add idb
```

同时, 这里我们设计一个本地数据库文件 `utils/db.ts`:

```ts
import { openDB, type DBSchema } from "idb";

// 以学生, 班级, 学校为例
// 首先, 我们定义学生长什么样子
export interface Student {
  id: string; // 不一样的, 作为主键
  name: string;
  age: number;
}

// 定义学校的图纸
export interface SchoolDB extends DBSchema {
  // 告诉TS, 学校里面有多个学生
  students: {
    // 由于按照学号排, 学号是字符串, 所以key是字符串
    key: string;
    // 学号指定一个学生
    value: Student;
  };
}

// 最后, 我们需要建立这个学校
export async function initSchoolDB() {
  // 打开数据库
  const db = await openDB<SchoolDB>("MySchool", 1, {
    // upgrade, 对应了更新方法
    upgrade(database) {
      // 检查表是否存在
      if (!database.objectStoreNames.contains("students")) {
        // 不存在, 进行新建, 并且以学生的ID来作为主键
        database.createObjectStore("students", { keyPath: "id" });
      }
    },
  });

  return db;
}
```

这样我们就写好了一个表的结构了, 简洁明了.

### 操作数据

原生的 IndexedDB 中, 存取数据需要写一堆的代码来申请权限, 但是我们使用了 `idb` 库, 它帮我们全自动处理好了.

#### 新增数据

写入数据叫做 `put` 操作, 如果没有学号, 就直接写入; 学号存在, 就覆盖原有信息.

```tsx
import { initSchoolDB, type Student } from "./utils/db";

const App = () => {
  const addStudent = async () => {
    // 第一步, 获取数据库实例
    const db = await initSchoolDB();

    // 然后准备一个学生的信息
    const newStudent: Student = {
      id: "1001",
      name: "Takumi",
      age: 18,
    };

    // 第二步 写入学生信息
    await db.put("students", newStudent);
    console.log("写入成功");
  };

  return (
    <div>
      <button onClick={addStudent}>写入学生</button>
    </div>
  );
};

export default App;
```

> 因为使用了 TS, 所以这里的类型补全还是非常非常完善的, 可以上手敲一遍试试.

现在, 我们就写入数据了, 和 localStorage 差不多, 可以在浏览器的 应用 部分找到数据:

![image](../../../_attachments/image-20260227221618-x2wfyf7.png)

#### 查找单条数据

既然写入数据了, 自然也需要查找数据了, 获取数据顾名思义, `get` 即可.

这里抽象一下组件, 把查找的按钮独立出来方便记录.

```tsx
const GetArea = () => {
  const handleGet = async () => {
    // 第一步 还是进入学校
    const db = await initSchoolDB();

    // 然后去某个表查询学生 第二个参数就是主键
    const student = await db.get("students", "1001");

    // 判断是否找到
    if (student) {
      console.log("找到了", student);
    } else {
      console.log("没找到");
    }
  };

  return (
    <div style={{ border: "1px solid #333" }}>
      <div>Get Area:</div>
      <button onClick={handleGet}>Get Info</button>
    </div>
  );
};
```

点击后, 就会看到完整的对象了:

![image](../../../_attachments/image-20260227222121-l62imm2.png)

#### 查找多条数据

比如说, 我们想要知道总共有多少个人, 则可以使用 `getAll` 方法.

```tsx
const GetAllArea = () => {
  // 实际化一些, 比如渲染学生列表
  const [students, setStudents] = useState<Student[]>([]);

  const fetchData = async () => {
    // 仍然, 先获取数据库
    const db = await initSchoolDB();

    // 直接获取某个表的内容
    const allStudents = await db.getAll("students");
    setStudents(allStudents);
  };

  useEffect(() => {
    fetchData();
  }, []);

  return (
    <div style={{ border: "1px solid #333" }}>
      <div>Get All Area</div>
      <ul>
        {students.map((s) => (
          <li key={s.id}>
            {s.id} - {s.name} - {s.age}
          </li>
        ))}
      </ul>
    </div>
  );
};
```

这样数据就都拿回来了:

![image](../../../_attachments/image-20260227222540-somg0re.png)

> [!tip]
> 知道上面这三个, 已经可以应付 80% 的开发需求了, 剩下的虽然也用, 但是不多.

#### 修改数据

其实就是刚才用到的 `put`, 没啥变化, 这里不多说了.

毕竟我们已经用了最好用的库了, 就不要再使用最简单的方式了 (真要开发我们也不会使用这种方案)

#### 删除数据

这里我们使用 `delete` 方法来删除, 还是根据键进行删除.

```ts
const DeleteArea = () => {
  return (
    <button
      onClick={async () => {
        // 获取数据库
        const db = await initSchoolDB();

        // 根据键进行删除
        await db.delete("students", "1001");
      }}
    >
      Delete It
    </button>
  );
};
```

## 进阶操作

### 数据索引

我们找人只能靠学号, 但是这是不好的, 比如我们需要找到所有年龄在 15~18 的学生. 我们不可能也不应该获取全部然后通过 filter 遍历.

这个时候, 我们就需要使用索引了.

首先, 我们需要修改数据库结构了, 这个时候我们的数据库版本需要 +1.

```ts
import { openDB, type DBSchema } from "idb";

export interface Student {
  id: string;
  name: string;
  age: number;
}

export interface SchoolDB extends DBSchema {
  students: {
    key: string;
    value: Student;
    // 增加索引
    indexes: {
      // 年龄为数字, 所以这里为数字
      "by-age": number;
    };
  };
}

export async function initSchoolDB() {
  // 记得更新版本号
  const db = await openDB<SchoolDB>("MySchool", 2, {
    upgrade(database, _oldVersion, _newVersion, transaction) {
      let store;

      // 这里需要记录store
      if (!database.objectStoreNames.contains("students")) {
        store = database.createObjectStore("students", { keyPath: "id" });
      } else {
        // 存在了 直接保存
        store = transaction.objectStore("students");
      }

      // 进行索引 索引不存在才索引
      if (!store.indexNames.contains("by-age")) {
        // 没有则新建 指定哪个属性进行索引
        store.createIndex("by-age", "age");
      }
    },
  });

  return db;
}
```

### 精准查找

接下来, 就可以直接按照年龄来找人了.

```tsx
const GetByExactAge = () => {
  const fetchData = async () => {
    try {
      const db = await initSchoolDB();

      // 获取所有目标年龄的人
      const students = await db.getAllFromIndex("students", "by-age", 15);
      console.log(students);
    } catch (err) {
      console.error(err);
    }
  };
  return <button onClick={fetchData}>Get By Exact Age</button>;
};
```

### 范围查找

这里我们需要使用另外一个原生 API: `IDBKeyRange`, 专门用来生成查询区间的工具.

结合一下代码:

```tsx
const GetByExactAge = () => {
  const fetchData = async () => {
    try {
      const db = await initSchoolDB();

      // 获取一个区间
      const range = IDBKeyRange.bound(15, 18);

      // 获取所有目标年龄的人
      const students = await db.getAllFromIndex("students", "by-age", range);

      console.log(students);
    } catch (err) {
      console.error(err);
    }
  };
  return <button onClick={fetchData}>Get By Exact Age</button>;
};
```

这样, 我们就实现了最核心的 CRUD 和 高级的数据检索了.
