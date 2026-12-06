对比配置文件，使用注解会更加的方便。

之前我们的 SQL 语句写在配置文件中，而使用注解就是直接写在接口中了。常用注解有：

- 查询：@Select
- 添加：@Insert
- 修改：@Update
- 删除：@Delete

> [!tip]
> 当然，注解只能完成简单的功能，复杂功能还是需要使用配置文件。
>
> 因为复杂一些的语句，Java 其实是力不从心的，而且可能让大爱吗变得更加混乱。

之前我们的根据 ID 查找是这样的：

```xml
<!--查看详情-->
<select id="selectById" resultMap="brandResultMap">
    select *
    from tb_brand where id = #{id};
</select>
```

现在我们可以直接把他删掉了，然后在接口里面，使用注解实现：

```java
package com.lc.mapper;

import com.lc.pojo.Brand;
import org.apache.ibatis.annotations.Param;
import org.apache.ibatis.annotations.Select;

import java.util.List;
import java.util.Map;

public interface BrandMapper {
    /**
     * 查看详情
     */
    @Select("select * from tb_brand where id = #{id}")
    Brand selectById(int id);
}
```

这就是注解开发，别的也是同理。
