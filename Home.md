欢迎大家使用Mybatis-plus-plus
下面我将跟大家分享一下我的实现原理和思想


Mybatis-Plus-Plus是如何做到多表关联查询的。

### mybatis-plus是如何生成SQL

对Mybatis有一些了解的同学一定知道，对于Mapper的每个接口，Mybatis都会生成一个MappedStatement，
保存解析xml生成的SqlNode节点，在生成BoundSql过程中就会处理这些SqlNode节点，拼接成我们预执行的Sql

具体代码可以查看mybatis源码 MappedStatemenrawt#getBoundSql, DynamicSqlSource#getBoundSql, MixedSqlNode#apply

通过查看Mybatis-plus源码，在com.baomidou.mybatisplus.core.injector的methods中有很多的method，这些method对应了Mybatis-plus的BaseMapper中的默认方法，在Mybatis-plus初始化的时候，通过调用DefaultSqlInjector#inspectInject对每一个生成的Mapper，对于每一个默认方法，生成一个mappedstatement。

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



### mybatis-plus-plus是如何生成SQL(一)

按照使用mybatis-plus的使用方式，定义了一个Query对象，这个对象构造器需要传一个Class对象，这个Class就是后面返回结果的类型，同时，如果没有指定查询column，就会按照这个Class所有的field进行查询。同时需要指出，如果是多表查询的结果对象，需要在每个字段上使用@TableName指定表名。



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
        //这里获取字段名
        String field = getColumn(serializedLambda);
        这里获取表名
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
       //通过serialized的writeReplace方法 生成 SerializedLambda对象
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



我在这定义了一个ISql接口，同时定义了一个方法toSql 来获取子类生成的sql片段

```java
public interface ISql {
    String toSql();
}
```



接下来是一个抽象类，这个抽象类，定义了表名和字段名。但是toSql方法是抽象方法，具体的实现交给子类去实现。

```java
public abstract class IStep implements ISql, SQLConstant {

    protected String column;

    protected String table;

    public IStep(String column, String table) {
        this.column = column;
        this.table = table;
    }

    @Override
    public abstract String toSql();
}
```



这个是具体的Select子类。实现很简单。

```java
public class Select extends IStep{
    
    public Select(String column, String table) {
        super(column, table);
    }

    @Override
    public String toSql() {
        return table + "." + column;
    }
}
```





### mybatis-plus-plus是如何生成SQL(二)

mybatis-plus-plus 是如何生成查询条件的



在com.github.mybatisplusplus.condition中我定义了一些常用的SQL查询条件



| Method      | contition             | param                                         |
| ----------- | --------------------- | --------------------------------------------- |
| Join        | join                  | joinOn(IGet a, IGet b)                        |
| LeftJoin    | left join             | leftJoin(IGet a, IGet b)                      |
| RightJoin   | right join            | rightJoin(IGet a, IGet b)                     |
| Between     | between               | between(IGet a, Object param1, Object param2) |
| Eq          | =                     | eq(IGet a, Object value)                      |
| Ge          | >=                    | ge(IGet a, Object value)                      |
| Gt          | >                     | gt(IGet a, Object value)                      |
| Le          | <=                    | le(IGet a, Object value)                      |
| Lt          | <                     | lt(IGet a, Object value)                      |
| Like        | like                  | like(IGet a, String value)                    |
| RightLike   | like    %             | rightLike(IGet a, String value)               |
| GroupBy     | group by              | groupBy(IGet ...a)                            |
| In          | in()                  | in(IGet a, Object... value)                   |
| OrderByAes  | order by  column aes  | orderByAes(IGet a)                            |
| OrderByDesc | order by  column desc | orderByDesc(IGet a)                           |

下面拿Eq 举例

首先需要获取表名和字段名，然后通过paramNo获取当前参数在参数数组中的下标。

```java
public Query eq(IGet a, Object value) {
    SerializedLambda serializedLambda = getSerializedLambda(a);
    String field = getColumn(serializedLambda);
    String tableName = getTable(serializedLambda);
    String columnA = camelToUnderline(firstToLowerCase(field));
    this.param[paramNo.get()] = value;
    this.conditionList.add(new Eq(columnA, tableName, value, paramNo.getAndIncrement()));
    return this;
}
```



下面我定义了一个抽象类，为什么要这么做呢，考虑到在sql中，主要的查询都是单个查询字段对某个值 大小判断，这个抽象类实现了IStep的toSql方法，子类只需指定查询条件就可以，不用再每个类中在编写toSql方法。

```java
public abstract class SingleCondition extends IStep {

    protected Object value;
    
    protected int param;

    protected String condition;
    
    public SingleCondition(String column, String table, Object value, int param) {
        super(column, table);
        this.value = value;
        this.param = param;
    }

    @Override
    public String toSql() {
        return  table + "." + column + condition + "#{query.param[" + param + "]}";
    }
}
```

```java
public class Eq extends SingleCondition {

    public Eq(String column, String table, Object value, int param) {
        super(column, table, value, param);
        this.condition = "=";
    }
}
```



接下来需要通过调用显示的调用end() 方法赋值Query中的sql字段。而这个字段非常重要，后面会介绍到。

我指定了几种SQL类型

查询列名列表  ```List<ISql> selectList List<ISql> generateSelectList ```

查询条件列表  ```  List<IStep> conditionList```

类似Group by等结尾SQL列表 ``` List<IStep> endList ```

关联查询  ```IStep join```

```java
public Query end() {
    this.sql = toSql();
    return this;
}

@Override
public String toSql() {
    StringBuilder sb = new StringBuilder();
    sb.append(selectSql());
    sb.append(fromSql());
    sb.append(SQLConstant.WHERE);
    sb.append(conditionSql());
    sb.append(endSql());
    return sb.toString();

}

拼接 select sql
private String selectSql() {
    StringBuilder sb = new StringBuilder();
    sb.append("select ");
    String collect = "";
    如果制定了 select字段
    if (!selectList.isEmpty()) {
        collect = selectList.stream().map(a -> (Select)a).map(Select::toSql).collect(Collectors.joining(","));
    } else {
        //如果没有指定，默认使用构造函数中解析出来的字段
        collect = generateSelectList.stream().map(a -> (Select) a).map(Select::toSql).collect(Collectors.joining(","));
    }
    sb.append(collect);
    return sb.toString();
}

拼接 from sql
private String fromSql() {
    StringBuilder sb = new StringBuilder();
    sb.append(SQLConstant.FORM);

   if (null == join) {
        sb.append(this.baseTable);
    } else {
        sb.append(join.getTable()).append(join.toSql());
    }
    this.sql = sb.toString();
    return sb.toString();
}

拼接查询条件 
private String conditionSql() {
    String condition = conditionList.stream().map(ISql::toSql).collect(Collectors.joining(" and "));
    return condition;
}

拼接结尾sql
private String endSql() {
    String endSql = endList.stream().map(IStep::toSql).collect(Collectors.joining(" "));
    return endSql;
}
```

下面是一个具体的示例 与 生成的sql

```java
List<Object> meetingList = meetingMapper.selectMulti(new Query(Meeting.class)
                     .joinOn(F.f(Meeting::getHostId), F.f(Room::getId))
                    .eq(F.f(Room::getName), "测试会议室")
                    .end());
```


生成的SQL

```sql
select meeting.id,meeting.meeting_id,meeting.host_id,meeting.topi,meeting.type,meeting.created_time from meeting join room on meeting.host_id = room.id and room.name=#{query.params[0]}
```

