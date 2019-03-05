[Structs Tag syntax](https://struts.apache.org/tag-developers/tag-syntax.html)

###  1. No special characters need to be specified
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
### 3. Special characters %{} need to be specified<br>
**Just represents an expression**
