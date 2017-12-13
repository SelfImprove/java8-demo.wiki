## 1. 什么是Stream?
简单说Stream是java 8提供的遍历数据集合的高级迭代器, 可对集合中的数据进行复合链式操作且该操作可透明的并行执行.<br/>
通过Stream编写的代码具有声明性、可复合、可并行三个特点。
## 2. 简单示例
查询0到1千万之间所有偶数数字个数:
```java
/**
 * 查询集合中的所有以0结尾的数字个数. stream
 */
public static long count(List<Long> list){
    return list.stream().filter(a -> a % 2 == 0).count();
}
	
/**
 * 并行查询集合中的所有以0结尾的数字个数. parallelStream
 */
public static long countParallel(List<Long> list){
    return list.parallelStream().filter(a -> a % 2 == 0).count();
}

public static void main(String[] args) {
    List<Long> list = new ArrayList<Long>();
    long numberCount = 10000000;
    for (long i = 0; i < numberCount; i++){
	list.add(i);
    }
		
    // 单线程查询
    long start = System.currentTimeMillis();
    long count = count(list);
    System.out.println("count:" + count + ", time: " + (System.currentTimeMillis() - start));
	
    start = System.currentTimeMillis();
    count = countParallel(list);
    System.out.println("countParallel:" + count + ", time: " + (System.currentTimeMillis() - start));
}

// 输出
count:5000000, time: 83
countParallel:5000000, time: 43
```
## 3.流操作
流操作主要分为以下两类:<br/>
中间操作: map、fliter、limit、sorted、distinct<br/>
终端操作: forEach、count、collect
## 4.使用流
### 4.1 筛选
```java
/**
 * 筛选集合中前3个不同偶数 
 */
public static final List<Integer> select(List<Integer> list){
    return list.stream()
	       .filter(a -> a % 2 == 0)         //筛选偶数
	       .distinct()                      //去重
	       .limit(3)                        //截断流
	       .collect(Collectors.toList());   //以list集合方式输出结果
}
```
### 4.2 映射
**map**
```java
/**
 * 筛选Apple集合中所有Apple的颜色
 */
public static final List<String> map(List<Apple> appleList){
     return appleList.stream()
		     .map(Apple::getColor)
		     .collect(Collectors.toList());
}
```
**flatMap**
```java
/**
 * 计算集合中所有单词包含的字母. 输出: [H, e, l, o, W, r, d]
 */
public static final List<String> flatMap(List<String> wordList){
     return wordList.stream()
		    .map(word -> word.split(""))   // 拆分,注意该map返回的是Stream<String[]>
		    .flatMap(Arrays::stream)       // 合并流
		    .distinct()
		    .collect(Collectors.toList());
}
```
### 4.3 查找与匹配
anyMatch: 检查谓词中是否至少有一个匹配
```java
/**
 * 检查集合中是否至少有一个偶数
 */
public static final boolean anyMatch(List<Integer> list){
     return list.stream()
	        .anyMatch(a -> a % 2 == 0);
}
```
allMatch: 检查谓词是否匹配所有元素
```java
/**
 * 检查集合中的元素是否都小于10
 */
public static final boolean allMatch(List<Integer> list){
     return list.stream()
	        .anyMatch(a -> a < 10);
}
```
noneMatch: 与allMatch相反,均不匹配
```java
/**
 * 检查集合中的元素是否没有负数
 */
public static final boolean noneMatch(List<Integer> list){
     return list.stream()
		.noneMatch(a -> a < 0);
}
```
findAny: 返回当前流中的任意元素
```java
/**
 * 找出集合中任意一个大于5的数字,不存在则返回-1
 */
public static final int findAny(List<Integer> list){
		
	int result = -1;
		
	// 找出集合中任意一个大于5的数字
	Optional<Integer> optional = list.stream()
					 .filter(a -> a > 5)
					 .findAny();
	// 检查是否存在元素
	if (optional.isPresent()){
		// 存在,获取元素值
		result = optional.get();
	}
		
	return result;
}
```
findFirst: 找出第一个
```java
/**
 * 找出集合中第一个大于5的数字,不存在则返回-1
 */
public static final int findFirst(List<Integer> list){
		
	int result = -1;
		
	// 找出集合中第一个大于5的数字
	Optional<Integer> optional = list.stream()
					 .filter(a -> a > 5)
					 .findFirst();
	// 检查是否存在元素
	if (optional.isPresent()){
		// 存在,获取元素值
		result = optional.get();
	}
		
	return result;
}
```
### 4.4 归约
reduce: 求和
```java
/**
 * 计算集合中所有偶数元素的和
 */
public static final int sum(List<Integer> list){
        // 1. 写法1
	/*int result = list.stream()
		           .filter(a -> a % 2 == 0)
		           .reduce(0, (a, b) -> a + b);*/
	// 2. 简化写法
	int result = list.stream()
		         .filter(a -> a % 2 == 0)
		         .reduce(0, Integer::sum);   // 0是初始值
        return result;
}

/**
 * 计算集合中所有元素的最大值
 */
public static final int max(List<Integer> list){
        int result = list.stream()
		         .reduce(Integer::max)
		         .orElse(-1);     // 如果不存在则返回默认值: -1
	return result;
}
```
## 5.数值流
解决基本数据类型自动装箱拆箱问题,同时提供了比较方便的数据操作!常见数值流IntStream、LongStream、DoubleStream.
```java
List<Integer> list = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9);
		
// 使用数值流计算
int sum = list.stream().mapToInt(a -> a).sum();

// orElse设定默认值		
int max = list.stream().mapToInt(a -> a).max().orElse(-1);
		
int min = list.stream().mapToInt(a -> a).min().orElse(-1);

// 通过IntStream.rangeClosed生成范围在0-10之间的数值流
int[] evenNumbers = IntStream.rangeClosed(0, 10).filter(n -> n % 2 == 0).toArray();
```
## 6.构建流
以下是几种构建流的方式:
```java
// 由值构建流
Stream<String> stream1 = Stream.of("hello", "world", "!");
		
// 由数组构建流
int[] numbers = {1, 2, 3, 5};
IntStream intStream = Arrays.stream(numbers);
		
// 由文件构建流
Stream<String> fileStream = Files.lines(Paths.get("test.dat"));
		
//----------- 由函数构建流-----------------------------
		
// 由Stream.iterate构建无限流
Stream<Integer> iterateStream = Stream.iterate(0, a -> a + 2).limit(10);
		
// 由Stream.generate构建无限流
Stream<Double> generateStream = Stream.generate(Math::random).limit(10);
```

