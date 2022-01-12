## [Circuit Edit](https://www.block.tw/bce/)

## Not
```js
CHIP Not {
    IN in;
    OUT out;

    PARTS:
    // Put your code here:
    Nand(a=in, b=in, out=out);
}
```
![Not](https://github.com/Akoko95/co110a/blob/master/photo/w1/Not.png)

## And
```js
CHIP And {
    IN a, b;
    OUT out;

    PARTS:
    // Put your code here:
    Nand(a=a, b=b, out=ab);
    Not(in=ab, out=out);
}
```
![And](https://github.com/Akoko95/co110a/blob/master/photo/w1/And.png)

## Or
```js
CHIP Or {
    IN a, b;
    OUT out;

    PARTS:
    // Put your code here:
    Nand(a=a,b=a,out=c);
    Nand(a=b,b=b,out=d);
    Nand(a=c,b=d,out=out);
}
}
```
![Or](https://github.com/Akoko95/co110a/blob/master/photo/w1/Or.png)

## Xor
```js
CHIP Xor {
    IN a, b;
    OUT out;

    PARTS:
    // Put your code here:
    Not(in=a, out=aa);
    Not(in=b, out=bb);
    And(a=b, b=aa, out=na);
    And(a=a, b=bb, out=nb);
    Or(a=na, b=nb, out=out);
}
```
![Xor](https://github.com/Akoko95/co110a/blob/master/photo/w1/Xor.png)

## Mux
```js
CHIP Mux {
    IN a, b, sel;
    OUT out;

    PARTS:
    // Put your code here:
    Not(in=sel,out=nsel);
    And(a=a,b=nsel,out=c);
	And(a=b,b=sel,out=d);
	Or(a=c,b=d,out=out);
}
```
![Mux](https://github.com/Akoko95/co110a/blob/master/photo/w1/Mux.png)

## DMux
```js
CHIP DMux {
    IN in, sel;
    OUT a, b;

    PARTS:
    // Put your code here:
    Not(in=sel,out=nsel);
    And(a=in,b=nsel,out=a);
    And(a=in,b=sel,out=b);
}

```
![DMux](https://github.com/Akoko95/co110a/blob/master/photo/w1/DMux.png)