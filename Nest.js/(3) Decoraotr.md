Decorator is nothing but just a simple function. It changes the behaviour of code logic.
Decorator has 3 parameters:
- **target** parameter usually points to class. It's data-type is usually **any**.
- **key** parameter refers to the name of the method above which the decorator is called. It's data-type is usually **string**.
- **desc** provides the information of the function/method which is decorated (means above which the decorator is called). Its data-type is **PropertyDescriptor**.

```
function [decorator_name](target: any, key: string, desc: PropertyDescriptor) {
    const originalMethod = desc.value; // desc.value is the reference of the method which is decorated.

    // this modifies the any method that is decorated using this deocrator
    desc.value = function(...args: unknown[] /* receives all the arguments of the decorated method*/ ) {
        console.log(`The ${key} method had been called!`);
        return originalMethod.apply(this /*'this' parameter must be passed to maintain the context of the method*/, args);
    }
}
```

- **desc.value** is the reference of the method which is being decorated.
- **...args: unknown[]** receives all the arguments of the decorated method.
- **this** parameter in **.apply()** method maintain the context of the actual/original method.
- **.apply()** method takes two arguments **this** and **args**.

It is defined/called with **@[Decorator-name]()**.
Decorators can be added above **classes, methods, parameters or properties**.

```
class ProductController {
    @Log
    create() {
        console.log('Product has been created');
    }

    @Log
    update() {
        console.log('Product has been updated');
    }
}
```