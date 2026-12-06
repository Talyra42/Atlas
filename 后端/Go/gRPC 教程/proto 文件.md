还是直接在代码里面写注释看吧.

```protobuf
syntax = "proto3"; // 指定版本
package grpc_proto; // 默认包名

// GoLang包名 最后编译出来的文件夹是什么
option go_package = "/hello_grpc";

// 定义rpc服务
// 随后需要注册服务, 并且实例化客户端来调用上面的方法
service HelloService {
  // 注意一下, 这里是returns, 高亮了就是对的, return直接报错
  rpc SayHello (HelloReq) returns (HelloRes){}
}

// message 就是消息的意思
message HelloReq {
  string name = 1;
  string message = 2;
}

message HelloRes {
  string name = 1;
  string message = 2;
}
```

## 生成 go 文件

这里我们能改的就是上面的 go_package, 这里我们可以指定生成的位置, 以及生成的包名.

上面直接 `/hello_grpc` 的意思, 就是包名是 hello_grpc, 并且在当前目录; 还有一种写法:

```txt
<目录>;<包名>
```

这样就可以很方便的指定一个目录了.

默认写法会简单一些.

## proto 语法

最重要的就是下面这三点:

- service 对应的就是 go 里面的接口, 可以作为服务端, 客户端
- rpc 对应的就是结构体中的方法
- message 对应的也是结构体

剩下的就比较简单了, 和 go 是查不太多的.

### 基本数据类型

基本的数据类型有:

```protobuf
double
float
int32
uint32
uint64
sint32
sint64
fixed32
fixed64
sfixed64
sfixed32
bool
string
bytes
```

double 就是 float64, float 自然就是 float32, 剩下的基本都是顾名思义了.

对于 s 开头的, 在计算负数的时候会更加高效. 比如我们的传参中存在一个负数, 那么我们会使用 sint32 来代替 int32.

对于 fixed, 只要数值总是大于 228 的话, 使用 fixed32 效率会更高; 大于 256 的话, 使用 fixed64 效率会更高.

---

如果没有被赋值的话, 就不会被序列化, 这个时候解析会得到一个默认值.

- string 空字符串
- bytes 空序列
- bool false
- 数值类型 0

### 数组类型

用的还是很多的. 我们使用重复来定义一个数组.

```protobuf
// message 也是可以嵌套的
message Item {
  string name = 1;
}

message ArrayRequest {
  // 一般使用下划线分割名称
  repeated int64 i6_list = 1;
  repeated string s_list = 2;

  // 使用message
  repeated Item item_list = 3;
}
```

转化为go代码后:

```go
type Item struct {
	state         protoimpl.MessageState `protogen:"open.v1"`
	Name          string                 `protobuf:"bytes,1,opt,name=name,proto3" json:"name,omitempty"`
	unknownFields protoimpl.UnknownFields
	sizeCache     protoimpl.SizeCache
}

type ArrayRequest struct {
	state protoimpl.MessageState `protogen:"open.v1"`
	I6List []int64  `protobuf:"varint,1,rep,packed,name=i6_list,json=i6List,proto3" json:"i6_list,omitempty"`
	SList  []string `protobuf:"bytes,2,rep,name=s_list,json=sList,proto3" json:"s_list,omitempty"`
	ItemList      []*Item `protobuf:"bytes,3,rep,name=item_list,json=itemList,proto3" json:"item_list,omitempty"`
	unknownFields protoimpl.UnknownFields
	sizeCache     protoimpl.SizeCache
}
```

可以看到, 上面的小写下划线已经在这里变成大驼峰的切片类型了.

### map类型

还是注意, map的键只能是基本类型, 不能是message这种类型了.

```protobuf
message MapRequest {
  map<int64, string> m_i_s = 1;
  map<string, bool> m_i_b = 2;
  map<string, ArrayRequest> m_i_arr = 3;
}
```

生成的go为:

```go
type MapRequest struct {
	state         protoimpl.MessageState   `protogen:"open.v1"`
	MIS           map[int64]string         `protobuf:"bytes,1,rep,name=m_i_s,json=mIS,proto3" json:"m_i_s,omitempty" protobuf_key:"varint,1,opt,name=key" protobuf_val:"bytes,2,opt,name=value"`
	MIB           map[string]bool          `protobuf:"bytes,2,rep,name=m_i_b,json=mIB,proto3" json:"m_i_b,omitempty" protobuf_key:"bytes,1,opt,name=key" protobuf_val:"varint,2,opt,name=value"`
	MIArr         map[string]*ArrayRequest `protobuf:"bytes,3,rep,name=m_i_arr,json=mIArr,proto3" json:"m_i_arr,omitempty" protobuf_key:"bytes,1,opt,name=key" protobuf_val:"bytes,2,opt,name=value"`
	unknownFields protoimpl.UnknownFields
	sizeCache     protoimpl.SizeCache
}
```

## 编写风格

和代码风格一样, 我们可以进行规范:

1. 文件名建议小写字母+下划线
2. 包名和目录名应当对应
3. 服务名, 方法名, 消息名均为大驼峰
4. 字段名为下划线
