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



