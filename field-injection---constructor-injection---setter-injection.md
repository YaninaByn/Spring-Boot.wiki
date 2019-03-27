https://www.vojtechruzicka.com/field-dependency-injection-considered-harmful/
### 一. field injection harmful
1. Single Responsibility Principle Violation(加太多之后，开发人员并意识不到依赖的太多，但是用constructor开发人员会意识到并且拆分功能)
1. Dependency Hiding(开发人员在new对象的时候并意识不到有没有注入这个，用constructor的就能意识到)
1. DI Container Coupling(耦合性，如果写一个测试类还有写bean依赖等等)
1. Immutability(Unlike constructor, field injection cannot be used to assign dependencies to final fields effectively rendering your objects mutable.)
### 二. Constructor vs Setter Injection
1. Setters should be used to inject optional dependencies.
1. Constructor you can be sure that the object is ready to be used the moment it is constructed.
1. Constructor didn't support circular dependency.But Setters support.(A depends B, B depends A, setter new A有一个无参构造函数，new B可以set刚new的A然后A调用set方法setB).