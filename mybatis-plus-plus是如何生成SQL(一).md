
### mybatis-plus-plus如何获取查询的表名、列名


我按照使用mybatis-plus的使用方式，定义了一个Query对象，这个对象构造器需要传一个Class对象，这个Class就是后面返回结果的类型，同时，如果没有指定查询column，就会按照这个Class所有的field进行查询。同时需要指出，如果是多表查询的结果对象，需要在每个字段上使用@TableName指定表名。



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


这里就介绍完了mybatis-plus-plus如何生成查询范围select， 接下来我将跟大家分享下如何生成查询条件
