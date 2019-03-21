### Map computeIfAbsent：https://blog.csdn.net/wsen1229/article/details/81511554
contact a new 
```java
private List<Student> getStudents(Map<int, List<Student>> classStudentsMap, int classId) {
    List<Student> theClassStudents = classStudentsMap(classId);
    if (null == theClassStudents) {
        Set<People> allStudents = studentDAO.getAllStudents(classId);
        theClassStudents = allStudents.stream().map(People:getPeople).collect(Collect.toList());
        classStudentsMap.put(classId, theClassStudents);
    }
    return theClassStudents;
}
```

```java
private List<Student> getStudents(Map<int, List<Student>> classStudentsMap, int classId) {
    return classStudentsMap.computeIfAbsent(classId, s-> {
        Set<People> allStudents = studentDAO.getAllStudents(classId);
        return theClassStudents = allStudents.stream().map(People:getPeople).collect(Collect.toList());
    });
}
```
### List .stream().filter
**1. .orElse(null)**
```java
@Test
	public void testStream() {
		List<TestPO> testPOs = new ArrayList<>();
		List<TestPO> tPs = testPOs.stream().filter(t -> t.getAge() == 12).collect(Collectors.toList());
		if (tPs.isEmpty()) { //true
			System.out.print(tPs);
		}

		TestPO tP = testPOs.stream().filter(t -> t.getAge() == 12).findFirst().get(); //NoSuchElementException

		TestPO test1 = testPOs.stream().filter(t -> t.getAge() == 12).findFirst().orElse(null);
		System.out.println(test1);// null

		TestPO test = new TestPO();
		test.setAge(12);
		testPOs.add(test);
		test1 = testPOs.stream().filter(t -> t.getAge() == 12).findFirst().orElse(null);
		System.out.println(test1); //size 1

		TestPO tp = testPOs.stream().filter(t -> t.getAge() == 12).findFirst().get();
		System.out.println(tp); //size 1
	}
```

filter list

```java
List<Apple> filterList = appleList.stream().filter(a -> a.getName().equals("香蕉")).collect(Collectors.toList());
```
**2. List to Map**

```java
		List<Apple> appleList = new ArrayList<>();//存放apple对象集合
		Apple apple1 =  new Apple(1,"苹果1",new BigDecimal("3.25"),10);
		Apple apple12 = new Apple(1,"苹果2",new BigDecimal("1.35"),20);
		Apple apple2 = new Apple(2,"香蕉",new BigDecimal("2.89"),30);
		Apple apple3 = new Apple(3,"荔枝",new BigDecimal("9.99"),40);
		appleList.add(apple1);
		appleList.add(apple12);
		appleList.add(apple2);
		appleList.add(apple3);
```
to Map<int, List<Apple>>
```java
		Map<Integer, List<Apple>> groupBy = appleList.stream().collect(Collectors.groupingBy(Apple::getId)) //size=3 groupBy.get(1) size =2;
```
to Map<int, Apple>
```java
		Map<Integer, Apple> appleMap = appleList.stream().collect(Collectors.toMap(Apple::getId, a -> a,(k1,k2)->k1));// have same key return first Apple size = 3
```
3. 计算某个属性的总和
```java
BigDecimal totalMoney = appleList.stream().map(Apple::getMoney).reduce(BigDecimal.ZERO, BigDecimal::add);// 17.48

```
4. 查找最值
```java
		Optional<Apple> maxMoneyApple = appleList.stream().collect(Collectors.maxBy(Comparator.comparing(Apple::getMoney))); // "9.99"Appple

```
