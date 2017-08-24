#  Algorithms-and-Data-Structures---Java
### Euclidean algorithm
**Description**  
This algorithm is designed to find the gcd (greatest common denominator) of two numbers. The functions outlined below take in two non-negative inputs and return their gcd as an output. This same algorithm can be expressed through either subtraction or modulo operations. 

**Pseudocode**  
Subtraction Implementation  
```
euclidean_algorithm_subtraction(a,b) {
    while (a is not equal to b) {
        if (a > b)
            a = a - b
        else (b > a)
            b = b - a
      }
    return a
}
```
Modulo Implementation  
```
euclidean_algorithm_mod(a,b) {
    while (b does not equal 0) {
        temporary variable =  b
        b = a mod b
        a = temporary variable
      }
    return a
}
```

**Example Problems**  
Find gcd of 24 and 36 - Subtraction Implementation

```
a = 24 b = 36  
euclidean_algorithm_subtraction(24,36) {
    Does 24 = 36? -> no {
        if (24 > 36) -> no
        if (36 > 24) -> yes
            b = 36 - 24 = 12
    }
    return a
}

a = 24 b = 12
euclidean_algorithm_subtraction(24,36) {
    Does 24 = 12? -> no {
        if (24 > 12) -> yes
            a = 24 - 12 = 12
        if (36 > 24) -> no
    }
    return a
}

a = 12 b = 12
euclidean_algorithm_subtraction(24,36) {
    Does 12 = 12? -> yes {
       (loop doesn't run)
    }
    return 12
}

gcd of 24 and 36 = 12
```

Find gcd of 24 and 36- Modulo Implementation

```
a = 24 b = 36  
euclidean_algorithm_mod(24,36) {
    Does 36 = 0? -> no {
        temp = 36
        b = 24 mod 36 = 12
        a = 36
    }
    return a
}

a = 36 b = 12  
euclidean_algorithm_mod(24,36) {
    Does 12 = 0? -> no {
        temp = 12
        b = 36 mod 12 = 0
        a = 12
    }
    return a
}

a = 12 b = 0  
euclidean_algorithm_mod(24,36) {
    Does 12 = 0? -> yes{
        (loop doesn't run)
    }
    return 12
}

The gcd of 24 and 36 is 12.
```