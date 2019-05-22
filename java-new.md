```java
public class Test {
    public static void main(String[] args) {
        staticFunction();
    }

    static Test st = new Test();

    static {
        out.println("1");
    }

    {
        out.println("2");
    }

    Test() {
        out.println("3");
        out.println("a="+ a + ", b=" + b);
    }

    static void staticFunction() {
        out.println("4");
    }

    int a = 110;
    static int b = 112;
}
2
3
a=110, b=0
1
4
```
第一点，所有的类都会优先加载基类<br/>
第二点，静态成员的初始化优先<br/>
第三点，成员初始化后，才会执行构造方法<br/>
第四点，静态成员的初始化与静态块的执行，发生在类加载的时候。<br/>
第四点，类对象的创建以及静态块的访问，都会触发类的加载。