###mybatis-plus是如何生成SQL

对Mybatis有一些了解的同学一定知道，对于Mapper的每个接口，Mybatis都会生成一个MappedStatement，
保存解析xml生成的SqlNode节点，在生成BoundSql过程中就会处理这些SqlNode节点，拼接成我们预执行的Sql



![](https://github.com/nullbull/picture/raw/master/image-20200923152006109.png)

具体代码可以查看mybatis源码 MappedStatemenrawt#getBoundSql, DynamicSqlSource#getBoundSql, MixedSqlNode#apply

通过查看Mybatis-plus源码，在com.baomidou.mybatisplus.core.injector的methods中有很多的method，这些method对应了Mybatis-plus的BaseMapper中的默认方法，在Mybatis-plus初始化的时候，通过调用DefaultSqlInjector#inspectInject对每一个生成的Mapper，对于每一个默认方法，生成一个mappedstatement。![image-20200923154024024](C:\Users\niuzhenhao\AppData\Roaming\Typora\typora-user-images\image-20200923154024024.png)

```java
@Override
public void inspectInject(MapperBuilderAssistant builderAssistant, Class<?> mapperClass) {
    Class<?> modelClass = extractModelClass(mapperClass);
    if (modelClass != null) {
        String className = mapperClass.toString();
        Set<String> mapperRegistryCache = GlobalConfigUtils.getMapperRegistryCache(builderAssistant.getConfiguration());
        if (!mapperRegistryCache.contains(className)) {
            List<AbstractMethod> methodList = this.getMethodList(mapperClass);
            if (CollectionUtils.isNotEmpty(methodList)) {
                TableInfo tableInfo = TableInfoHelper.initTableInfo(builderAssistant, modelClass);
                // 循环注入自定义方法
                methodList.forEach(m -> m.inject(builderAssistant, mapperClass, modelClass, tableInfo));
            } else {
                logger.debug(mapperClass.toString() + ", No effective injection method was found.");
            }
            mapperRegistryCache.add(className);
        }
    }
}
```

以SelectList为例，通过查看生成的Mappedstatement中的SqlSource，可以看到mybatis-plus生成了一长串xml文本，而这些文本交给mybatis解析成各种SqlNode

```xml
<script>
SELECT <choose>
<when test="ew != null and ew.sqlSelect != null">
${ew.sqlSelect}
</when>
<otherwise>id,username,password,name</otherwise>
</choose> FROM user 
<if test="ew != null">
<where>
<if test="ew.entity != null">
<if test="ew.entity.id != null">id=#{ew.entity.id}</if>
<if test="ew.entity.username != null"> AND username=#{ew.entity.username}</if>
<if test="ew.entity.password != null"> AND password=#{ew.entity.password}</if>
<if test="ew.entity.name != null"> AND name=#{ew.entity.name}</if>
</if>
<if test="ew.sqlSegment != null and ew.sqlSegment != '' and ew.nonEmptyOfWhere">
<if test="ew.nonEmptyOfEntity and ew.nonEmptyOfNormal"> AND</if> ${ew.sqlSegment}
</if>
</where>
<if test="ew.sqlSegment != null and ew.sqlSegment != '' and ew.emptyOfWhere">
 ${ew.sqlSegment}
</if>
</if> <choose>
<when test="ew != null and ew.sqlComment != null">
${ew.sqlComment}
</when>
<otherwise></otherwise>
</choose>
</script>
```

可以看到这些生成的xml文本中使用了${}，而${}在mybatis执行的时候直接就替换成了里面的内容，这样做的好处就是可以将用户自己定义的Sql直接拼接到生成的SQL中。

