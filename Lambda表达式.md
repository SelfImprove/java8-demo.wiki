## 1.什么是Lambda表达式
简单来说Lambda表达式就是接口函数调用的一种简化写法或者说是可传递匿名函数的一种表示方式.其目的就是使代码变得更清晰、灵活!
## 2.什么是函数式接口
函数式接口就是只定义一个抽象方法的接口!<br/>
如: java.util.function.Function
```java
/**
 * @FunctionalInterface 注解表示这是一个函数式接口.如果该接口中定义了多余一个的抽象接口函数,那么编译器会报错!
 * 该注解并不是必须的! 因此Comparator/Runnable等接口也可看作是函数式接口!
 */
@FunctionalInterface
public interface Function<T, R> {
    // 唯一接口函数
    R apply(T t);
    
    // 默认接口函数
    default <V> Function<V, R> compose(Function<? super V, ? extends T> before) {
        Objects.requireNonNull(before);
        return (V v) -> apply(before.apply(v));
    }

    default <V> Function<T, V> andThen(Function<? super R, ? extends V> after) {
        Objects.requireNonNull(after);
        return (T t) -> after.apply(apply(t));
    }

    static <T> Function<T, T> identity() {
        return t -> t;
    }
}
```

## 3.Lambda表达式的使用方式
以下是lambda表达式的两种写法, lambda参数 "->" lambda主体 <br/>
方式一:
```text
(parameters) -> expresssion
```
方式二:
```text
(parameters) -> {expresssion;}
```
示例:<br/>
1. 具有一个string类型参数并返回一个int. lambda主体中已经隐含了return语句
```java
(String s) -> s.length()
```
2. 接收一个Apple类型参数,并返回一个boolean类型
```java
(Apple a) -> a.getWeight() > 100
```
3. 多行语句且没有返回值
```java
(int x, int y) -> {
     System.out.println("Result:");
     System.out.println(x + y);
}
```
4. 没有输入参数,返回int
```java
() -> 99
```
## 4.何时使用Lambda表达式
当函数式接口作为一个方法的参数时,当该方法被调用时则可以使用lambda表达式!
## 5.自定义接口函数,并使用lambda表达式调用
如下一个方法可用来读取指定文件的首行内容
```java
public static String read(File file){
     BufferedReader reader = null;
     String line = null;
     try {
	reader = new BufferedReader(new FileReader(file));
	line = reader.readLine();
     } catch (Exception e){
	...
     } finally {
        ... // close stream
     }
     return line;
}
```
现需要读取文件的前两行或三行内容又或者将读取的内容转为大写方式.当然我们可以通过策略模式来实现这种需求.这里我们尝试使用lambda表达式来实现<br/>
定义一个函数式接口BufferedReaderProcessor
```java
/**
 * 文件读取函数式接口
 */
@FunctionalInterface
public interface BufferedReaderProcessor {
	
     /**
      * 读取函数
      */
      String readLine(BufferedReader reader) throws IOException;
	
}
```
接口调用
```java
/**
 * 读取文件. 将函数式接口BufferedReaderProcessor作为参数进行传递
 */
public static String read(File file, BufferedReaderProcessor processor){
	BufferedReader reader = null;
	String line = null;
	try {
	     reader = new BufferedReader(new FileReader(file));
	     line = processor.readLine(reader);
	} catch (Exception e){
	    ...
	} finally {
	    ...
	}
	return line;
}
```
调用测试:
```java
/**
 * 读取文件第一行
 */
@Test
public void testRead(){
       // 读取目标文件destFile第一行内容
       String line_1 = FileUtil.read(destFile, (BufferedReader reader) -> reader.readLine());
       // 读取目标文件destFile前两行内容
       String line_2 = FileUtil.read(destFile, (BufferedReader reader) -> reader.readLine() + "\n" + reader.readLine());
}

```
## 6.java8常用函数式接口
<i>[java.util.function.Predicate](https://docs.oracle.com/javase/8/docs/api/java/util/function/Predicate.html)</i> <br/>
<i>[java.util.function.Consumer](https://docs.oracle.com/javase/8/docs/api/java/util/function/Consumer.html)</i><br/>
<i>[java.util.function.Function](https://docs.oracle.com/javase/8/docs/api/java/util/function/Function.html)</i>
## 7.方法引用
java8中对方法引用也提供了相应的简化写法,主要有三种: 静态方法引用、指向任意实例的方法引用、指向现有实例方法的引用.<br/>
静态方法引用:
```java
(String str) -> Integer::parseInt
```
任意实例方法引用:
```java
(String str) -> String::length
```
构造函数引用:
```java
// 无参构造函数引用
Supplier<Apple> appleSupplier = Apple::new;
Apple apple = appleSupplier.get();
System.out.println(apple);
	
// 有参构造函数引用
BiFunction<String, Integer, Apple> biFunction = Apple::new;
apple = biFunction.apply("green", 10);
System.out.println(apple);
```
## 8.方法引用与lamba示例
使用lambda表达式对Apple集合排序,通过示例你可以看到lambda表达式一步步的简化用法:
```java
public class Apple {

      private final String color;
      private final int weight;
	
      public Apple(){
	 this(null, 0);
      }
	
      public Apple(String color, int weight){
	 this.color = color;
	 this.weight = weight;
      }

      public String getColor() {
	 return color;
      }

      public int getWeight() {
	 return weight;
      }

      @Override
      public String toString() {
	return "Apple [color=" + color + ", weight=" + weight + "]";
      }
	
}
```
排序:
```java
/**
 * 写法1,使用Comparator接口函数
 */
public static final void sort_1(List<Apple> appleList){
      appleList.sort((Apple a1, Apple a2) -> a1.getWeight() - a2.getWeight());
}
	
/**
 * 写法2,省略参数类型
 */
public static final void sort_2(List<Apple> appleList){
      appleList.sort((a1, a2) -> a1.getWeight() - a2.getWeight());
}
	
/**
 * 写法3,使用Comparator.comparing()静态方法,返回一个Comparator实例
 */
public static final void sort_3(List<Apple> appleList){
       Comparator<Apple> comparator = Comparator.comparing((Apple a) -> a.getWeight());
       appleList.sort(comparator);
}
	
/**
 * 写法4,使用Comparator.comparing()静态方法,结合方法引用
 */
public static final void sort_4(List<Apple> appleList){
      appleList.sort(Comparator.comparing(Apple::getWeight));
}
	
public static final <T> void printList(List<T> list){
      list.stream().forEach(t -> System.out.println(t));
}
```
## 9.复合lambda表达式
对于常用的如Comparator、Function、Predicate函数接口提供了一些方便的复合方法.如8中使用的Comparator可通过如下方式使用:
```java
// 先根据重量weight倒叙排列,再根据颜色排序		
 appleList.sort(Comparator.comparing(Apple::getWeight).reversed().thenComparing(Apple::getColor));
```
谓词复合: Predicate
```java
List<Apple> appleList = new ArrayList<Apple>();
appleList.add(new Apple("red", 10));
appleList.add(new Apple("red", 20));
appleList.add(new Apple("red", 15));
appleList.add(new Apple("green", 15));
appleList.add(new Apple("green", 10));
appleList.add(new Apple("red", 5));
		
// 谓词复合找出颜色为红色并且重量大于10的苹果集合 a && b
Predicate<Apple> predicateColor = (Apple a) -> a.getColor().equals("red");
appleList.stream()
	 .filter(predicateColor.and((Apple a) -> a.getWeight() > 10))
	 .forEach(a -> System.out.println(a));
		
// 找出颜色为红色并且重量大于10或小于10的苹果集合 a && (b||c)
Predicate<Apple> predicateWeight = (Apple a) -> a.getWeight() > 10;
appleList.stream()
	 .filter(predicateColor.and(predicateWeight.or((Apple a) -> a.getWeight() < 10)))
	 .forEach(a -> System.out.println(a));
```
函数复合:
```java
// 函数f(x)
Function<Integer, Integer> f = x -> x + 1;
		
// 函数g(x)
Function<Integer, Integer> g = x -> x * 2;
		
// f(g(x))
Function<Integer, Integer> composeFunction = f.compose(g);
		
// g(f(x))
Function<Integer, Integer> andThenFunction = f.andThen(g);
		
// g(1) -> f(2)  => 3
System.out.println(composeFunction.apply(1));
		
// f(1) -> g(2)  => 4
System.out.println(andThenFunction.apply(1));
```