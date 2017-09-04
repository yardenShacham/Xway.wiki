1. **.all() -** all the elements (give all the element with this style)
2. **. withStyles(styleObj) -** get an style object that represent which style are applied on the element that you want
3. **. withClasses(classList) -** get an array of classes(strings) that represent which classes are applied on the element that you want
4. **withAttribute(attrName,attrValue)**
5. **withText(text) -** get for example div with inner text of "test1"
6. **clear() -** clear the current xpath to his **deafult start**.
7. **startFrom(xpath) -** get an string of xpath starter the for the builder.
8. **hisParent() -** get the parent of the current element for instance
```
<div id="parent">
   <div id="child">
   </div>
</div>
var xpath = builder.div().withAttribute("id","child").hisParent().build();
```
9. **have() -** is like "//" in xpath for example:
```
var xpath = builder.div().have().input().withClasses(["class1"]).build();
xpath = "//div//input[contains(@class,class1)]"
```
10. **childOf(elementName) -* same like all the element function (uses for dynamic elements and complex element names).
11. **build() -** build your xpath and returning you the current xpath that has been build.**
12. **`[elementNames]() -`** you can use in all element like function to describe your xpath div().div() - is div inside div