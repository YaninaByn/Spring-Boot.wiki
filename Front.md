Queryselector(6) X <br/>
getElementById("6") √<br/>

### 一：获取元素
1. document.getElementById('#xxId')//原生<br/>
1. $('.xxclass');//如果两个popover一块打开就会造成取多个<br/>
1. $element.parent();<br/>

### 二：css

```css
.css1.css2 {}
.css1 {
    &.css2{}
}
.css1 .css2 {}
.css1, .css2 {} //1和2都有这个css
```
