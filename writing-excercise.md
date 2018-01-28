## Constant Inputs 

If you know that your primary inputs will not change at run time, overhead can be reduced in the generated code by specifying that the primary inputs are constant values.

Constant inputs are commonly used for flags that control how an algorithm executes and values that specify the sizes or types of data.

**Constant Input Creation**  
Constant inputs can be defined at the command line using the codegen command -args option.

```
-args {coder.Constant(constant-input)}
```

An example of a MATLAB function, myadd.m that has two inputs, u and v, where you specify that v is a constant with a value of 42.

```
function y = myadd(u,v) %#codegen  
y = u + v;
```

Create a configuration object for MEX code generation.
```
cfg = coder.config('mex’)
```

When generating code, the user specifies that the first input has the same type as the number 2.   
The user uses coder.Constant to specify that the second input will have constant value 42.
```
codegen  -config cfg -args {2, coder.Constant(42)} myadd
```

Call the MEX function giving u a value of 4. By default, you will have to provide a value for v when you call the MEX function and the value has to equal the constant value that you specified when you generated the MEX function.
```
myadd_mex(4, 42) 
```
ans =  
      46  

**Constant Inputs options **  

If you use the same test file to run the original MATLAB® function and the MEX function, then the MEX function signature must contain the constant inputs. Otherwise, you can control whether the signature of a generated MEX function will include constant inputs. 

You can also control whether the run-time values of the constant inputs must match the compile-time values. Checking that the values match can slow down execution speed.  

The configuration object property _ConstantInputs_ controls whether you will have to provide a value for the input that is a constant when you call the MEX function. 

* The default for _ConstantInputs_ is 'CheckValues', which specifies that you must provide a constant input when you call the MEX function and that the value must be the same as the constant value. 
```
myadd_mex(4, 42) 
```

* If _ConstantInputs_ is 'IgnoreValues', the constant input must be provided when you call the MEX function but the value does not have to be the same as the constant value. 
``` 
mcadd_mex(4, 142) 
```  
If you want to generate a MEX function so that you will not have to provide the constant value when you call the function, set ConstantInputs to 'Remove'
* If _ConstantInputs_ is 'Remove', the constant value does not have to be provided when you call the MEX function.
```
myadd_mex(4) 
```  


Create a code configuration object for MEX code generation.
cfg = coder.config('mex')
Configure ConstantInputs so that the MEX function does not include the constant input.  
```
cfg.ConstantInputs = 'Remove';
```


Generate the  MEX function for myadd_mex so that u has the type of the number 2 and v has constant value 42.
```
codegen  -config cfg -args {2, coder.Constant(42)}  myadd 
```  

Call myadd_mex. Provide a value for u (make it 3). Don’t provide a value for v.
```
mcadd_mex(3) 
```  
ans =     
45

