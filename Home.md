Welcome to the mybatis-plus-plus wiki!

### Mybatis-Plus-Plus是如何做到多表关联查询的。

### mybatis-plus是如何生成SQL

​	对Mybatis有一些了解的同学一定知道，对于Mapper的每个接口，Mybatis都会生成一个MappedStatement，
保存解析xml生成的SqlNode节点，在生成BoundSql过程中就会处理这些SqlNode节点，拼接成我们预执行的Sql

![image-20200923152006109](C:\Users\niuzhenhao\AppData\Roaming\Typora\typora-user-images\image-20200923152006109.png)

具体代码可以查看mybatis源码 MappedStatement#getBoundSql, DynamicSqlSource#getBoundSql, MixedSqlNode#apply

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



### mybatis-plus-plus是如何生成SQL

​	按照使用mybatis-plus的使用方式，定义了一个Query对象，这个对象构造器需要传一个Class对象，这个Class就是后面返回结果的类型，同时，如果没有指定查询column，就会按照这个Class所有的field进行查询。同时需要指出，如果是多表查询的结果对象，需要在每个字段上使用@TableName指定表名。



```java
public Query(Class<?> resultType) {
    this.resultType = resultType;
    prepareGenerateSelectList();
}
```

```java
//根据查询结果类，构建查询条件
   private void prepareGenerateSelectList() {
       Field[] fields = this.resultType.getDeclaredFields();
       String tableName = "";
       //先看看类是否指定了表名，如果存在，作为字段默认表名
       TableName tableNameAnno = (TableName) this.resultType.getAnnotation(TableName.class);
       if (null != tableNameAnno) {
           tableName = tableNameAnno.value();
       }
		//如果字段声明了表名，就按字段的表名，否正按默认表名
       for (Field field : fields) {
           String filedTableName = "";
           ColumnTable tableNameAnnoTemp = field.getAnnotation(ColumnTable.class);
           if (null != tableNameAnnoTemp) {
               filedTableName = tableNameAnnoTemp.table();
           } else {
               filedTableName = tableName;
           }
           this.generateSelectList.add(new Select(camelToUnderline(field.getName()), filedTableName));
       }
   }
```

当然也可以通过select()指定查询哪些column，

mpp和mybatis-plus一样，都是通过解析Lambda表达式来获取column。

具体的方法是通过SerializedLambda来获取Lambda双冒号表达式中的方法名，类名，调用类名等信息。



```java
public Query select(IGet ...select ) {
    List<Select> selectList = Arrays.stream(select).map(a -> {
        SerializedLambda serializedLambda = getSerializedLambda(a);
        String field = getColumn(serializedLambda);
        String tableName = getTable(serializedLambda);
        String columnA = camelToUnderline(firstToLowerCase(field));
        return new Select(columnA, tableName);
    }).collect(Collectors.toList());
     this.selectList.addAll(selectList);
     return this;
}
```



```java
public static SerializedLambda getSerializedLambda(Serializable lambda) {
    SerializedLambda serializedLambda = null;
    try {
        Method writeReplace = lambda.getClass().getDeclaredMethod("writeReplace");
        writeReplace.setAccessible(Boolean.TRUE);
        serializedLambda = (SerializedLambda) writeReplace.invoke(lambda);
    } catch (NoSuchMethodException e) {
        e.printStackTrace();
    } catch (IllegalAccessException e) {
        e.printStackTrace();
    } catch (InvocationTargetException e) {
        e.printStackTrace();
    }
    return serializedLambda;
}
```





