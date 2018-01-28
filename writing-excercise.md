
## Constant Inputs 

If you know that your primary inputs will not change at run time, overhead can be reduced in the generated code by specifying that the primary inputs are constant values.

Constant inputs are commonly used for values that specify the sizes or types of data, or flags that control how an algorithm executes.

**Create Constant Inputs**  
In general, constant inputs can be defined at the command line using the codegen command -args option.

```
-args {coder.Constant(constant-input)}
```

As an example, let's look at the MATLAB function myadd.m shown below that adds together its two primary inputs, u and v. 

```
function y = myadd(u,v) % #codegen  
y = u + v;
```

Now we will generate a configuration file:
```
cfg = coder.config('mex’)
```

Next, we will specify that the first input, u, has the input type of an integer by passing the argument 2, while we will use the coder.Constant function to specify that the second input, v, has a constant input value of 42. 
```
codegen  -config cfg -args {2, coder.Constant(42)} myadd
```

Finally, we can call the MEX function. We can give the first input any integer value, for example '4'. Then by default, you will have to provide the same value you specified as constant during the previous step for the second input value, v. In this case it would be 42. 
```
myadd_mex(4, 42) 
```
ans =  
      46  

**Configuration object property options**  

You can control whether a generated MEX function signature will include constant inputs. If you will be using the same test file to run the original MATLAB® function and the MEX function, then the MEX function signature must contain the constant inputs. 

You can also control whether the run-time values of the constant inputs must match the compile-time values. Checking that the values match can slow down execution speed.

The configuration object property **ConstantInputs** controls whether you will have to provide a value for the input that is a constant when you call the MEX function. There are three settings **ConstantInputs** can be set to: 'CheckValues', 'IgnoreValues', and 'Remove'.

If **ConstantInputs** is set to 'CheckValues' (the default), the constant input value must be provided when you call the MEX function and the value that you provide must be the same as the constant value.  
```
myadd_mex(4, 42) 
```

If **ConstantInputs** is set to 'IgnoreValues', the constant input must be provided when you call the MEX function but the value does not have to be the same as the constant value. 
``` 
mcadd_mex(4, 142) 
```  

If **ConstantInputs** is set to 'Remove', the constant value does not have to be provided when you call the MEX function.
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