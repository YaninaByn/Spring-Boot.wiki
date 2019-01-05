## 一: 简介
 Spring Boot来简化Spring应用开发，约定大于配置，去繁从简，just run就能创建一个独立的，产品级别的应用。<br>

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
2. 父项目只是版本仲裁，那么我们的jar包是由谁导进来的呢？
```java
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
```
没有写版本号因为springboot给我们版本仲裁。spring-boot-starter也叫场景启动器，点进去发现<dependencies>里面帮我们导入了web项目正常运行所依赖的组件starter/tomcat/webmvc。Spring Boot将所有的的功能场景抽取出来，做成一个个的starters（启动器），只需要在项目里面引入这些starter相关场景的依赖都会导入进来。
## 四：注解
1. @SpringBootApplication <br>
> 来标注一个主程序类， 说明这是个spring boot应用；<br>
```java
@SpringBootApplication
public class DemoApplication {

	public static void main(String[] args) {
		SpringApplication.run(DemoApplication.class, args);
	}

}
```
2. 

