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