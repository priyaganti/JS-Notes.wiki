**What is "this"  in JS?**

"this" refers to the current execution context. Few cases where values of this differs:
1. In Global context, inside a function and within the setTimeOut function - window object
2. While executing a function in the context of an object - object
3. If new object is created using constructor (new keyword) - newly created object
4. you can set this value to any object by passing object as the first parameter of bind, call or apply
5. For Dom event handler - element that triggered the event



