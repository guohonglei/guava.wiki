# Math包

![image](E:\java\math.png)

### 有溢出检查的运算

java
```
System.out.println("Integer.MAX_VALUE + Integer.MAX_VALUE:"+(Integer.MAX_VALUE + Integer.MAX_VALUE));

// 运行结果
Integer.MAX_VALUE + Integer.MAX_VALUE:-2

```


IntMath.checkedAdd

```
System.out.println("IntMath.checkedAdd:"+IntMath.checkedAdd(Integer.MAX_VALUE, Integer.MAX_VALUE));

// 运行结果
Exception in thread "main" java.lang.ArithmeticException: overflow
	at com.google.common.math.MathPreconditions.checkNoOverflow(MathPreconditions.java:93)
	at com.google.common.math.IntMath.checkedAdd(IntMath.java:416)
	at com.didapinche.math.MathTest.checkAddOverByGuavaMethod(MathTest.java:14)
	at com.didapinche.math.MathTest.main(MathTest.java:9)
```
源码：

```
public static int checkedAdd(int a, int b) {
    long result = (long) a + b;
    checkNoOverflow(result == (int) result);
    return (int) result;
  }
```

方法总结：

IntMath | LongMath | Math(JDK)
---|---|---
int checkedAdd(int a, int b) | long checkedAdd(long a, long b)
int checkedSubtract(int a, int b) | long checkedSubtract(long a, long b)
int checkedMultiply(int a, int b) | long checkedMultiply(long a, long b)
int checkedPow(int b, int k) ==k>=0==| long checkedPow(long b, int k) ==k>=0== | double pow(double a, double b)

### Guava Math在设计上考虑了可读性和正确的编程习惯；
IntMath.log2(x, CEILING) 所表达的含义，即使在快速阅读时也是清晰明确的


## 以IntMath为例
## int ceilingPowerOfTwo(int x)
##### 返回2的幂里最小的接近于x的值，且==大于等于==x

x | return
---|---
2 | 2
4 | 4
8 | 8
5 | 8
<=0 | 异常
>2^30 | 异常


### int floorPowerOfTwo(int x)
##### 返回2的幂里最小的接近于x的值，且==小于等于==x



### boolean isPowerOfTwo
#### 是否是2的幂

### int log2(int x, RoundingMode mode) 
#### 返回基数为2,x的对数

### int log10(int x, RoundingMode mode)
#### 返回基数为10,x的对数

### int pow(int b, int k)
#### 返回b的第k幂

###  int sqrt(int x, RoundingMode mode)
#### 返回x的平方根

### int divide(int p, int q, RoundingMode mode)
#### 返回除以p由q

### int mod(int x, int m)
#### 返回x模m

### int gcd(int a, int b)
#### 返回a, b的最大公约数

### int factorial(int n)
#### 返回n个！，前n个正整数的乘积

### int mean(int x, int y)
#### 返回x和y的算术平均值，取整




## DoubleMath的特殊方法
### boolean isMathematicalInteger(double x)
#### 该方法是判断当前的double类型的值x是否也是一个整数，如果是返回true，否则返回false

### boolean fuzzyEquals(double a, double b, double tolerance)
#### 该方法是比较两个double类型的数是否在一定范围内相等，即a和b的差的绝对值是否小于tolerance，如果小于，返回true，否则返回false




# primitives

![image](E:\java\primitives.png)

## Ints
### int checkedCast(long value)
##### 返回int值

### int saturatedCast(long value)
##### 返回最接近的int值


### boolean contains(int[] array, int target)
##### target是否存在与数组中

### int indexOf(int[] array, int target)
### int indexOf(int[] array, int target, int start, int end)
### int indexOf(int[] array, int[] target)
### lastIndexOf(int[] array, int target)
### lastIndexOf(int[] array, int target, int start, int end)




### int min(int... array)
### int max(int... array)


### join(String separator, int... array)
### int[] toArray(Collection<? extends Number> collection)

### List<Integer> asList(int... backingArray)
##### 返回由指定数组支持的固定大小的列表，类似Arrays.asList(Object[])

