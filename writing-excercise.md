# Constants

If you know that your primary inputs will not change at run time, overhead can be reduced in the generated code by specifying that the primary inputs are constant values.

Constant inputs are commonly used for flags that control how an algorithm executes and values that specify the sizes or types of data.

**Create a constant**  
 Constant inputs can be defined at the command line using  the codegen command -args option.

```
-args {coder.Constant(constant-input)}
```

Here is an example of a MATLAB function, myadd.m that has two inputs, u and v, where you specify that v is a constant with a value of 42.

```
function y = myadd(u,v) %#codegen  
y = u + v;
```


