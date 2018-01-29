
## Constant Inputs 

If you know that your primary inputs will not change at run-time, overhead can be reduced in the generated code by specifying that the primary inputs are constant values.

Constant inputs are commonly used for values that specify the sizes or types of data, and flags that control how an algorithm executes.

### Creating Constant Inputs  
In general, constant inputs can be defined at the command line using the codegen command  -args option.

```
-args {coder.Constant(constant-input)}
```
Specific Example:

1. Begin with a MATLAB function. For example, you can use the myadd.m function shown below that adds together its two primary inputs, u and v. 
```
function y = myadd(u,v) % #codegen  
y = u + v;
```
2. Create a code configuration object for MEX code generation.

```
cfg = coder.config('mex’)
```

3. Specify the argument types and constant inputs. For example, you can pass a 2 for the first input, u, to set the first input to the data type of integer. Then you can use the coder.Constant function to specify the second input, v, as a constant input value of 42. 
```
codegen  -config cfg -args {2, coder.Constant(42)} myadd
```

4. Configure the object property **ConstantInputs** to desired preference. The default is 'CheckValues'.
```
cfg.ConstantInputs = 'CheckValues';
```

5. Finally, call the MEX function according to its signature specification. 

```
myadd_mex(4, 42) 
```
ans =  
      46  

### ConstantInputs property and MEX Function Signature Specification

If you will be using the same test file to run the original MATLAB® function and the MEX function, then the MEX function signature must contain the constant inputs. Otherwise, you can control whether the generated MEX function signature will include constant inputs. 

You can also control whether the run-time values of the constant inputs must match the compile-time values. However, time spent checking for matched values can slow down execution speed.

The configuration object property **ConstantInputs** controls whether you will have to provide a value for the constant input argument when you call the MEX function. There are three **ConstantInputs** settings: 'CheckValues', 'IgnoreValues', and 'Remove'.

1. If you set **ConstantInputs** to the default 'CheckValues', a value must be provided for the constant input when you call the MEX function and that value must match the specified constant input value.

```
cfg.ConstantInputs = 'CheckValues';
myadd_mex(4, 42) 
```
ans =  
      46  

2. If you set **ConstantInputs** to 'IgnoreValues', a value must be provided for the constant input when you call the MEX function but that value does not have to match the specified constant input value. 
``` 
cfg.ConstantInputs = 'IgnoreValues';
mcadd_mex(4, 142) 
```  
ans =  
      46  

3. If you set **ConstantInputs** to 'Remove', the a value does not have to be provided for constant input when you call the MEX function.
```
cfg.ConstantInputs = 'Remove';
myadd_mex(4) 
```  
ans =  
      46 