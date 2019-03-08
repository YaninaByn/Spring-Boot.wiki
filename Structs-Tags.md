[Structs Tag syntax](https://struts.apache.org/tag-developers/tag-syntax.html)<br/>
[OGNL](https://struts.apache.org/tag-developers/ognl.html#collections-maps-lists-sets)

###  1. No special characters are required

**Getting Started**<br/>
Because JSP support occurs through the Dispatcher Result, which is the default result type, you don’t need to specify the type attribute when configuring struts.xml:<br>

```html
<action name="test" class="com.acme.TestAction">
    <result name="success">test-success.jsp</result>
</action>
```

**Then in test-success.jsp:**<br>
```html
<%@ taglib prefix="s" uri="/struts-tags" %>

<html>
<head>
    <title>Hello</title>
</head>
<body>

Hello, <s:property value="name"/>

</body>
</html>
```
**[Where name is a property on your action. That’s it!](https://www.cnblogs.com/lechance/p/4373282.html)**

###  2. Special characters # need to be specified
**Servlet / JSP Scoped Objects**<br>
The following are ways to obtain **Application scope attributes, Session scope attributes, Request scope attributes, Request parameters and framework Context scope** parameters:<br/>

Application Scope Attribute
Assuming there’s an attribute with name myApplicationAttribute in the Application scope.

```html
<s:property value="%{#application.myApplicationAttribute}" />
```

Session Scope Attribute<br/>
Assuming there’s an attribute with name mySessionAttribute in the Session scope.<br/>

```html
<s:property value="%{#session.mySessionAttribute}" />
```

Request Scope Attribute<br/>
Assuming there’s an attribute with name myRequestAttribute in the Request scope.<br>

```html
<s:property value="%{#request.myRequestAttribute}" />
```

Request Parameter<br/>
Assuming there’s a request parameter myParameter (e.g. [http://host/myApp/myAction.action?myParameter=one]).<br/>

```html
<s:property value="%{#parameters.myParameter}" />
```

Context Scope Parameter<br/>
Assuming there’s a parameter with the name myContextParam in our context.<br/>

```html
<s:property value="%{#myContextParam}" />
```
### 3. Special characters %{} need to be specified <br>
**Just represents an expression**<br/>

```html
<s:select key="state.label" name="state" multiple="%{true}"/>
```
**Probably wrong!** <br/>
```html
<s:textfield key="state.label" name="state" value="ca"/>
```
If a textfield is passed the value attribute "ca", the framework will look for a property named getCa. Generally, this is not what we mean. What we mean to do is pass a literal String. In the expression language, literals are placed within quotes.<br/>

**Passing a literal value the right way** <br/>
```html
<s:textfield key="state.label" name="state" value="%{'ca'}" />
```
[Another approach would be to use the idiom value="'ca'", but, in this case, using the expression notation is recommended.](https://struts.apache.org/tag-developers/tag-syntax.html)<br/>
**Boiled down, the tag attributes are evaluated using three rules.**<br>

1. All String attribute types are parsed for the “%{ … }” notation.

1. All non-String attribute types are not parsed, but evaluated directly as an expression

1. The exception to rule #2 is that if the non-String attribute uses the escape notion “%{}”, the notation is ignored as redundant, and the content evaluated.<br>
### 4.value stack
Root / value stack − All your action variables are stored here<br/>
### 5. [Objects of OGNL](https://blog.csdn.net/canot/article/details/51107856)
**The ValueStack in Struts 2**
1. Step 1. Client send the request to server.
1. Step 2. Struts configuration file map to specific action class.
1. Step 3. Action class has business service class to operate business logic and return result data to the action class and action class set this data to self member variables.
1. Step 4. After setting result to member variable it send to the JSP to view.
1. Step 5. JSP using the some TAGS to display result.
1. Step 6. JSP prepare the response as HTML and return to client.