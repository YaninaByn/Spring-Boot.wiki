### computeIfAbsent：https://blog.csdn.net/wsen1229/article/details/81511554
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