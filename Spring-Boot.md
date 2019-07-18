https://my.oschina.net/u/3080373/blog/1828589<br/>
https://segmentfault.com/a/1190000012346333?utm_source=tag-newest
## 一: 简介
 [Spring Boot](//spring.io/projects/spring-boot)是用来简化Spring应用开发，约定大于配置，去繁从简，just run就能创建一个独立的，产品级别的应用。<br>

**背景：**
  J2EE笨重的开发，繁多的配置，低下的开发效率，复杂的部署流程，第三方技术集成难度大。（创建一个spring应用，比如要做一个三大框架的整合spring， springMVC，MyBatis创建应用，导一堆jar包或者用maven导入一大堆的依赖，之后写一大堆的配置文件，写完之后测试开发业务逻辑，无论是开发还是部署，测试打war包在服务器上面配置好服务器环境将war包放入）<br>

**优点：**
1. 快速创建独立运行的Spring项目以及与主流框架集成。<br>
2. 使用嵌入式的Servlet容器，应用无需打成WAR包。(开发web应用无需将web应用打成war包放在服务器上面，有些服务器没有安装tomcat环境还需要安装.)<br>
3. Starters自动依赖与版本控制。(想用哪一块的功能就要有相应的starters启动器)<br>
4. 大量的自动配置，简化开发，也可修改默认值。<br>
5. 无需配置xml，无代码生成，开箱即用。（通过写好的API自动配置好）<br>
6. 准生产环境运行时应用监控。（运维期间的健康状况，每一个服务的状态进行监控）<br>
7. 与云计算的天然集成。<br>

**缺点:**
入门容易精通难，基于spring框架一个再封装，如果对spring框架整个不是很了解那么对整个springboot的封装机制也不会很了解，springboot原理里面有大量的配置自动配置都需要掌握到spring框架底层的这个API。<br>
## 二： 创建项目
1. 创建Maven工程(jar)工程
2. 导入spring boot所需要的依赖
3. 编写主程序（启动spring boot）
4. 编写Controller和Service(不需要做任何配置了)
5. 测试有没有成功
6. 在部署的时候更方便   (导入插件spring-boot-maven-plugin)<br>
```jave
	<build>
		<plugins>
			<plugin>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-maven-plugin</artifactId>
			</plugin>
		</plugins>
	</build>
```
Intelij右边的Maven Projects->Lifecycle->package java -jar demo-0.0.1-SNAPSHOT.jar --debug启动。<br>
## 三： 原理讲解 分析pom文件
1. 父项目的版本仲裁
```java
        <parent>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-parent</artifactId>
            <version>2.1.1.RELEASE</version>
            <relativePath/> <!-- lookup parent from repository -->
        </parent>
```
写jar包导入的依赖默认是不需要写版本的，没有包含在里面的需要自己写版本号。<br>
2. 启动器<br>
父项目只是版本仲裁，那么我们的jar包是由谁导进来的呢？
```java
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
```
没有写版本号因为springboot给我们版本仲裁。spring-boot-starter也叫场景启动器，点进去发现<dependencies>里面帮我们导入了web项目正常运行所依赖的组件starter/tomcat/webmvc。Spring Boot将所有的的功能场景抽取出来，做成一个个的starters（启动器），只需要在项目里面引入这些starter相关场景的依赖都会导入进来。
## 四：主程序类，主入口
```java
@SpringBootApplication
public class DemoApplication {

	public static void main(String[] args) {
		SpringApplication.run(DemoApplication.class, args);
	}

}
```
**1. @SpringBootApplication：** 来标注一个主程序类， 说明这个类是主配置类，说明这是个spring boot应用；<br>
@SpringBootApplicatio组合注解.
```java
@Target({ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Inherited
@SpringBootConfiguration
@EnableAutoConfiguration
@ComponentScan(
    excludeFilters = {@Filter(
    type = FilterType.CUSTOM,
    classes = {TypeExcludeFilter.class}
), @Filter(
    type = FilterType.CUSTOM,
    classes = {AutoConfigurationExcludeFilter.class}
)}
)
public @interface SpringBootApplication {
```
@**2. SpringBootConfiguration**: spring配置类；
标注在某个类上面，表示这是一个spring boot的配置类<br>
      @**Configuration**：配置类上标注这个注解；配置类----配置文件，配置类点进去其实就是一个组件@Component，所以说配置类也是容器中的一个组件。<br>
> (怎样让springboot知道这个类是配置类，加@SpringBootConfiguration和@Configuration都可以，区别只是一个是spring boot定义的一个是是spring定义的)<br>

**3. @EnableAutoConfiguration**:开启自动配置功能<br>
是什么意思呢？我们整个spring boot里面没有做任何配置，整个项目也就启动起来了，整个应用也能用了，包扫描这个包也能扫描进去了.<br>
以前我们需要自动配置的东西，spring boot帮我们自动配置，@EnableAutoConfiguration告诉springboot开启自动配置功能，这样自动配置才能生效。<br>
@EnableAutoConfiguration原理(组合注解)<br>
```java
@AutoConfigurationPackage
@Import({AutoConfigurationImportSelector.class})
public @interface EnableAutoConfiguration {
```
**4.@AutoConfigurationPackage**：自动配置包<br>
```java
@Import({Registrar.class})
```
@Import spring的底层注解，给容器导入些组件，导入的组件由后面的类指定。导入的组件点进类有个registerBeanDefinitions里面的new AutoConfigurationPackages.PackageImport(metadata)).getPackageName()得到将主配置类（@SpringBootApplication标注的类）的所在包及下面所有子包所有组件扫描到spring容器中,所以我们的@Controller才能被扫描进去.<br>
> 如果我们换包了，放到其它包下面，将会得到404<br>

**5. @Import({AutoConfigurationImportSelector.class})**
给容器导入组件？<br>
AutoConfigurationImportSelector.class: 导入哪些组件的选择器；
将所有需要导入的组件以全类名的方式返回；这些组件就会被添加到容器中；<br>
AutoConfigurationImportSelector.AutoConfigurationEntry getAutoConfigurationEntry里面的configurations最终的作用会给容器中导入非常多的自动配置类（xxxAutoConfiguration）;就是需要给容器中导入这个场景所需要的所有组件，配配置好这些组件；有了自动配置类，免去了我们手动编写配置注入功能组件等工作。<br>
> 那么从哪里扫描到这些自动配置类的？<br>
SpringFactoriesLoader.loadFactoryNames(EnableAutoConfiguration.class, classLoader)里面的loadSpringFactories从这个路径下面"META-INF/spring.factories"拿到Properties从Properties里面拿到factoryClassName，也就是EnableAutoConfiguration制定的值。
例如：autoconfigure jar包下面的META-INF/spring.factories文件下面的EnableAutoConfiguration属性就是我们导入的自动配置类，自动配置类就生效了。<br>
J2EE的整题整合解决方案和自动配置都在org\springframework\boot\spring-boot-autoconfigure\2.1.1.RELEASE\spring-boot-autoconfigure-2.1.1.RELEASE.jar!\org\springframework\boot\autoconfigure下面。如果希望实现自己的配置随着学习的深入也可以在这里面进行修改。<br>

**五. 配置文件**
**1. spring boot使用的两种默认的全局配置文件<br>**
.application.propertie<br>
.application.yml<br>
**2. 作用<br>**
修改spring boot自动配置的默认值

1)application.propertie可以配置server.port=8081来配置端口使得tomcat的端口进行改变<br>
2)**yml/yaml**:以数据为中心, 比json. xml等更适合做配置文件
```xml
server:
    port: 8001
```
**XML**
```xml
<server>
    <port>8001</port>
</server>
```
大量的数据都浪费在标签上面<br>
**3. YML语法<br>**
1)基本语法<br>
K:(空格)V：表示一对键值对(空格必须有)；<br>
如果有层级关系以空格缩进来控制层级关系：只要是左对齐的一列数据，都是同一层级的（几个空格没有都可以）;<br>
```yml
server:
    port: 8001
    path: /hello
```
port和path就是同一级的属性，**值kV之间一定要有空格,是一个将空格玩到极致的语法**<br>
属性和值的大小写也是敏感的的；<br>
2)值的写法<br>
.字面量：普通的值（数字，字符串，布尔）<br>
> K: V；字面值直接写<br>
     字符串默认不用加上单引号或者双引号。如果要加那么有特殊的意义。<br>
     双引号：不用转义字符串里面的特殊字符；name: "zhangsan \n lisi" 输出： zhangsan 换行 lisi<br>
     单引号：会转义特殊字符，特殊字符最终只是一个普通的字符串数据进行输出。name: "zhangsan \n lisi" 输出：zhangsan \n lisi<br>

.对象 Map（属性和值）(键值对)；<br>
      K: V；<br>
       对象还是K: V的方式
```yml
       friends：
            lastName: zhangsan
            age: 20
```
行内写法：
```yml
friends: (lastName: zhangsan,age: 18)
```
.数组（List Set）;<br>
> 用 - 值表示数组中的元素<br>
```yml
pets:
 - cat
 - dog
 - pig
```
行内写法<br>
```yml
pets: [cat,dog,pig]
```
**YML配置文件的注入**<br>
```yml
server:
    port:8001

person:
    lastName: zhangsan
    age: 18
    boss: false
    birth: 2017/12/12
    maps: {k1: v1,k2: v2}
    lists:
     - lisi
     - wangwu
    dog:
        name: 小狗
        age: 2
```
将配置文件中的每一个属性值映射到这个组件中。加**@ConfigurationProperties(prefix = "person")**作用告诉的Spring Boot将本类中的所有属性和配置文件中相关的配置进行绑定，@ConfigurationProperties默认从全局配置文件中获取值，**prefix =**配置文件中的哪个下面的所有属性进行映射；@ConfigurationProperties这个组件要起作用必须要把这个组件加到容器中，容器才能提供@ConfigurationProperties的功能所以加@Component注解。
```java
@Component
@ConfigurationProperties(prefix = "person")
public class Person {
    private String lastName;
    private Integer age;
    private Boolean boss;
    private Date birth;
    private Map<String, Object> maps;
    private List<Object> lists;
    private Dog dog;
```
Test:
```java
@RunWith(SpringRunner.class)
@SpringBootTest
public class SpringbootApplicationTests {
```
**@SpringBootTest**: 这个一个spring boot的单元测试<br>
**@RunWith**： 单元测试用spring的驱动器跑而不是原来的Junit<br>
```java
@RunWith(SpringRunner.class)
@SpringBootTest
public class SpringbootApplicationTests {
	@Autowired
	Person person;

	@Test
	public void contextLoads() {
		System.out.println(person);
	}
}
```
**XML配置文件的注入**<br>
```xml
person.lastName=zhangsan
person.age=18
person.birth=2017/12/12
person.boss=false
person.maps.k1=v1
person.maps.k2=v2
person.list=a,b,c
person.dog.name=小狗
person.dog.age=15
```
运行Test结果没问题但是出现乱码情况<br>
需要在IJ里面的settings->File Encodings里面的编码改成UTF-8并且勾选后面的check box<br>
**另一种注解配置方式 @Value() ** <br>
@Value(): spring底层注解，类似于：
```xml
     <bean class="Person">
         <property name="lastName" value="value/${key}/#{SpEL}"></property>
     </bean>
```
配置中的value="${key}/#{SpEL}的作用和@Value()是一样的。${key}是从环境变量,配置文件中获取值;#{SpEL}spring表达式语言 <br>
```java
@Component
//@ConfigurationProperties(prefix = "person")
public class Person {
    /**
     * <bean class="Person">
     *     <property name="lastName" value="value/${key}/#{SpEL}"></property>
     * </bean>
     *
     */
    @Value("${person.lastName}")
    private String lastName;
    @Value("#{11*2}")
    private Integer age;
    @Value("true")
    private Boolean boss;
    private Date birth;
    private Map<String, Object> maps;
    private List<Object> lists;
    private Dog dog;* 
```
**@ConfigurationProperties和@value区别**
@ConfigurationProperties可以批量绑定；但是支持松散语法绑定(lastName/last-name)；支持JSP303数据校验;支持一些复杂类型的封装(Map等)
```java
@Component
@ConfigurationProperties(prefix = "person")
@Validated
public class Person {
    @Email
    private String lastName;
```
@Validated @Email要求lastName写法必须是一个合法的电子邮件地址<br>
@value支持SpEL语言；不支持一些复杂类型的封装
```java
@Value("${person.maps}")
```
什么时候用@ConfigurationProperties或者@value？<br>
如果说我们只是在某个业务逻辑中需要获取一下配置文件中的某项值，使用@value
```java
@RestController
public class ValueController {
    @Value("${person.lastName}")
    private String name;

    @RequestMapping("/sayHello")
    @ResponseBody
    public String sayHello() {
        return "hello" + name;
    }
}
```
如果说我们专门编写了一个javaBean来和配置文件进行映射，我们就使用@ConfigurationProperties<br>
## 六：
** @PropertySource(value = {"classpath:person.properties"})**: 加载指定的配置文件<br>
**@ImportResource**: 导入Spring的配置文件，让配置文件里面的内容生效;<br>
不编写配置文件：<br>
```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:util="http://www.springframework.org/schema/util"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-3.2.xsd http://www.springframework.org/schema/util http://www.springframework.org/schema/util/spring-util-3.2.xsd">

    <bean id="helloService" class="com.augmentum.springboot.service.HelloService" />
</beans>
```

SpringBoot推荐给容器中添加组件的方式：全注解方式<br>
1. 配置类 **** Spring配置文件<br>
1. 使用@Bean给容器中添加组件<br>
```java
@Configuration
public class MyAppService {

    @Bean
    public HelloService helloService() {
        System.out.println("Add a Component");
        return new HelloService();
    }
}
```
### 七：配置文件占位符<br>
1. 随机数<br>
${random.uuid}, ${random.int}
2. 占位符获取之前配置的值，如果没有可以使用：指定默认值<br>
```xml
person.lastName=zhangsan${random.uuid}
person.age=${random.int}
person.birth=2017/12/12
person.boss=false
person.maps.k1=v1
person.maps.k2=v2
person.list=a,b,c
person.dog.name=${person.hello:hello}小狗
person.dog.age=15
```
### 八：Profile<br>
1. 多Profile文件<br>
我们在主配置文件编写的时候，文件名可以是application-{profile}.properties/yml<br>
默认使用application.properties的配置，
2. YML的多文档块方式<br>
```yml
server:
    port: 8001
spring:
    profiles:
        active: dev
---
server:
    port: 8002
spring:
    profiles: dev
---
server:
    port: 8004
spring:
    profiles: prod
```
3. 激活指定的profile<br>
1. 在配置文件中指定spring.profiles.active=dev
2. 命令行方式激活：<br>
```xml
    --spring.profile.active=dev
```
启动时在intellij里面Edit Configuration -> Program arguments配置--spring.profiles.active=prod<br>
或者在打成jar包启动jar包的时候命令行的方式java - jar xxxxxx ---spring.profiles.active=prod<br>
3.虚拟机参数：<br>
在Itellij里面VM options: -Dspring-profiles-active=dev<br>
### 八: 外部配置的加载顺序<br>
spring boot也可以从以下位置加载配置: 优先级从高到底：高优先级的配置覆盖低优先级的配置，所有的配置会形成互补.<br>
[官方文档](https://docs.spring.io/spring-boot/docs/2.1.2.RELEASE/reference/htmlsingle/#boot-features-external-config)
1. 命令行<br>
```xml
--server.port=8087
```
### 九：自动配置原理<br>
哪些属性可以在application-properties/yml里面指定?<br>
[官方文档](https://docs.spring.io/spring-boot/docs/2.1.2.RELEASE/reference/htmlsingle/#common-application-properties)<br>
自动配置原理
1. SpringBoot启动的时候加载配置类，开启了自动配置功能@EnableAutoConfiguration<br>
1. 以HttpEncodingAutoConfiguration(Http编码自动配置)为例<br>
```java
@Configuration//表示这是一个配置类，类似于以前写的配置文件一样，也可以给容器中添加组件
@EnableConfigurationProperties({HttpProperties.class})//启动指定类HttpProperties的ConfigurationProperties功能
@ConditionalOnWebApplication(//spring底层@Conditional注解，根据不同的条件，如果满足指定的条件里面的整个配置类里面的配置才会生效；判断当前应用是不是web应用
    type = Type.SERVLET
)
@ConditionalOnClass({CharacterEncodingFilter.class})//判断当前项目中有没有CharacterEncodingFilter这个类，CharacterEncodingFilter：springMVC里面解决乱码过滤器
@ConditionalOnProperty(//判断配置文件里面有没有某个配置spring.http.encoding
    prefix = "spring.http.encoding",
    value = {"enabled"},
    matchIfMissing = true
)
public class HttpEncodingAutoConfiguration {
    private final Encoding properties;
   //已经和springBoot的配置文件映射了
    public HttpEncodingAutoConfiguration(HttpProperties properties) {
        this.properties = properties.getEncoding();
    }
    @Bean//给配置文件里面添加组件，这个组件的某些值需要从properties里面拿
    @ConditionalOnMissingBean
    public CharacterEncodingFilter characterEncodingFilter() {
        OrderedCharacterEncodingFilter filter = new OrderedCharacterEncodingFilter();
        filter.setEncoding(this.properties.getCharset().name());
        filter.setForceRequestEncoding(this.properties.shouldForce(org.springframework.boot.autoconfigure.http.HttpProperties.Encoding.Type.REQUEST));
        filter.setForceResponseEncoding(this.properties.shouldForce(org.springframework.boot.autoconfigure.http.HttpProperties.Encoding.Type.RESPONSE));
        return filter;
    }

```
判断当前不同的的田间判断，决定这个配置类是不是生效？

1. 所有的配置文件中能配置的属性都是xxxProperties类中封装；配置文件能配置什么就可以参照某个功能对应的这个属性类
```java

@ConfigurationProperties(//从配置文件中获取指定文件的值和bean的属性进行绑定
    prefix = "spring.http"
)
public class HttpProperties {
```
